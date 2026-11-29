---
title: "Auto-Submit From an Agent Loop Sent a Slower Candidate First"
description: "I turned on auto-submit in an agent loop with a fake leaderboard. It submitted a candidate 2x slower than baseline, then rationed the real win. Repro and fixes."
date: 2026-11-29T02:33:35Z
draft: false
category: "Case study"
tags: ["evaluation integrity", "autoresearch", "coding agents", "agent loops", "benchmarking"]
toc: true
newsletter:
  subject: "My loop submitted its worst candidate to the leaderboard"
  preheader: "Then it held back a 400x faster one for 30 minutes. Both are config, and both are fixable."
  body: |
    Auto-submit sounds like the last piece of an unattended agent loop: the fleet finds a win and ships it. I pointed chi's auto-submit at a fake leaderboard command that just logs what it receives, and ran a $0 scripted loop.

    The first thing it submitted was a candidate about twice as slow as the code I started with. The two genuinely fast candidates that came after it were held back by the submission ration. In a second run, a candidate that overfit the benchmark was submitted before the holdout gate called it overfit.

    None of this needs a GPU or an API key to see. The post has the four-line config, the two settings that change the outcome, and the one you set that chi ignores. [Read the post](https://getchi.dev/blog/auto-submit-agent-loop-leaderboard/).
---

You have a loop that finds faster code overnight, and a leaderboard that only
counts what you submit. The obvious next step is to let the loop submit its
wins itself. Before I trusted auto-submit from an agent loop with a real
leaderboard, I pointed it at a fake one. The first candidate it submitted was
about twice as slow as the code I started with.

## What does auto-submit from an agent loop actually check?

In chi, my autoresearch harness, less than the docs suggest. Auto-submit is a
per-iteration check in
[`chi/orchestrator/loop.py`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py#L258-L265):
after a coder benchmarks a candidate, chi asks the `AutoSubmitter` whether to
submit it. The rules live in
[`chi/eval/autosubmit.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/autosubmit.py):

- The candidate must pass the correctness seeds and have a score.
- It must beat the *last submitted score* by `promote_margin_pct` (default
  0.5%, clamped to at least 0.1%, line 48).
- If there is no last submitted score, it passes (lines 58-60).
- The submit itself goes through a mutex and a token bucket: one submission per
  1,800 seconds.

The "last submitted score" starts as `current_best` from `problem.yaml`
(line 145 of `loop.py`), which defaults to empty. The baseline chi measures at
the start of every run is never used as the floor.

## How I tested it without a leaderboard

chi's leaderboard backend runs whatever `submit_cmd` you configure as a
subprocess. So I copied the `overfit_demo` problem pack into a scratch
directory and added four lines:

```yaml
leaderboard: fake-board
benchmark_cmd: "python3 /scratch/fake_submit.py {candidate}"
submit_cmd: "python3 /scratch/fake_submit.py {candidate}"
auto_submit: true
```

`fake_submit.py` logs the time, a hash and the first line of the file it
receives, and prints `submitted ok`. Scoring still comes from the pack's own
`bench.py`; nothing on the `chi run` path calls `benchmark_cmd`. The coder was chi's `scripted`
adapter, which replays hand-written candidates through the real evaluator,
store and auto-submit path. No model, no key, $0. I ran this with chi 0.2.0 on
a 4 vCPU box on November 29, 2026.

The script had three candidates, in this order:

1. The naive baseline, computed twice. Correct, and slower.
2. A running-total loop. Correct, and hundreds of times faster.
3. `itertools.accumulate`. Correct, and a bit faster again.

## The slow candidate went first

From one run (`as-noseed-55ccb5`), straight from chi's store:

| Candidate | Score (ms) | Auto-submit |
|---|---|---|
| baseline (not considered) | 42.7 | — |
| naive, twice | 83.9 | submitted |
| running-total loop | 0.107 | rationed, retry in 1800s |
| `itertools.accumulate` | 0.077 | rationed, retry in 1799s |

The fake leaderboard log had exactly one line, the slow candidate. I ran the
same config four more times. Baselines were 41.8 to 43.0 ms, and all five runs
submitted the slow candidate and nothing else.

Nothing here is a crash. With no floor, the first correct candidate with a
score always passes the margin check, and the slow one happened to be first.
Then the token bucket did its job and blocked everything after it for 30
minutes. The run itself ended fine: champion 0.077 ms, holdout verdict
"generalizes". The run summary doesn't mention submissions at all, and
`chi status` prints only the last 10 events, which by the end of this run
were the two "rationed" lines. The submission itself is an earlier `STATUS`
event in the run's `chi.db`.

Whether a slower submission hurts you depends on the board. If rank is your
best submission, you lost a token and a window, not rank. Either way, the
candidate you would have wanted to submit wasn't.

## Setting current_best fixes the first problem

I added `current_best: 40.0` to the problem, standing in for a live best a bit
better than the baseline, and reran (`as-seeded-bbdeb7`):

- naive, twice (84.3 ms): held, "not a >0.5% improvement over 40.0".
- running-total loop (0.108 ms): submitted.
- `itertools.accumulate` (0.075 ms): rationed, retry in 1800s.

The first two are what you want. The third is the ration again.

## The ration settings in problem.yaml are ignored

`ProblemConfig` has `ration_per_window: 1` and `ration_window_seconds: 1800`
([`chi/config.py`](https://github.com/kdpisda/chi/blob/main/chi/config.py#L115-L116)).
In the seeded run I set them to 10 and 5 seconds. The third candidate was still
rationed with "retry in 1800s".

Nothing reads those two fields. The leaderboard backend gets its gate from
`gate_for(leaderboard)` with the defaults
([`chi/eval/popcorn.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn.py#L65)),
and `_build_auto_submitter` never passes the config values through.

The gate is also per process. It lives in a module-level dict in
[`chi/eval/submission.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/submission.py),
so each new `chi run` starts with a fresh token. My five unseeded runs were
under a minute apart, and each one submitted. A loop that restarts often can submit
more often than one per window.

## Auto-submit fires before the holdout gate

A holdout is a second workload the agents never see, used to check that a win
transfers. chi runs it once, on the final champion, after the loop ends
(`loop.py` lines 442-444). Auto-submit runs per iteration, before that.

I replayed chi's own overfit demo candidate, which takes a fast path only for
the benchmark's exact input length, with `current_best: 40.0`
(`as-overfit-4cb121`). Event 11: `submitted ok` at 0.081 ms. Event 12, about
1.7 seconds later: holdout verdict `overfit`, "claims +99.8% on the benchmark
but realises only -0.9% held out". The submission was already gone.

## What the docs say, and what I saw

The [problem pack docs](/docs/problems/) say the authoritative tier spends a
token only on a candidate that "beats the current champion by more than the
measured noise", and that ranked submissions "additionally require a human".
In a plain `chi run` with `auto_submit: true`, the margin is a fixed percentage
over the last submission, or nothing, and my submit command ran with no prompt.
I haven't tested the director path for this post. Until the docs and code
agree, read the code.

## How I'd run auto-submit today

- Leave `auto_submit` off unless you need it. It is off by default.
- If you turn it on, set `current_best` to your live leaderboard score. That
  one line removes the "anything goes first" case.
- Don't rely on `ration_per_window` or `ration_window_seconds`. Assume one
  submission per 30 minutes per process.
- On a pack with a holdout, prefer submitting by hand after the run, once the
  verdict says "generalizes". The [holdout post](/blog/coding-agent-overfits-benchmark/)
  covers what that verdict means.
- After any run, check what went out. From the run directory:

```python
import sqlite3
db = sqlite3.connect("chi.db")
for ts, payload in db.execute(
    "SELECT ts, payload_json FROM events WHERE payload_json LIKE '%auto-submitted%'"
):
    print(ts, payload)
```

On the first run that printed one line, `auto-submitted 83.85953500000198 to
the leaderboard`.

## Where this falls short

This is a scripted replay against a fake submit command, not a real
leaderboard, and three hand-written candidates in a fixed order. Real coders
rarely produce a regression as their first scored candidate, so the unseeded
case is a worst case. It's also the case the code allows. The NoiseGuard, the
director and the popcorn shim aren't exercised here. Known gaps in chi are
tracked in
[`docs/autoresearch-gap-analysis.md`](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

If you haven't run chi yet, the [offline demo](/blog/first-autoresearch-loop-no-api-key/)
takes about 10 seconds and needs no key. Add the four lines above to a copy of
the pack and you can watch auto-submit decide for yourself.
