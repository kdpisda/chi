---
title: "chi Autoresearch Roadmap: What Shipped, What's Still Missing"
description: "The chi autoresearch roadmap, checked against the code in December 2026: the one gap that shipped, seven that are still open, and why repo mode comes next."
date: 2026-12-18T02:33:42Z
draft: false
category: "Release"
tags: ["autoresearch", "roadmap", "pi-autoresearch", "evaluation integrity", "coding agents"]
toc: true
newsletter:
  subject: "Seven things chi doesn't do yet, in order"
  preheader: "I checked my own gap list against the code. One item shipped. The rest are still open."
  body: |
    chi has kept a public list of what it doesn't do since September. I hadn't re-checked it against the code in a while, so I did that this week, one gap at a time, with `grep` and a $0 offline run.

    One gap is closed: the holdout gate that catches a champion that only moved the benchmark. Seven are still open, and the top one is the most likely to stop you trying chi. If your speedup lives in a repo and not in one file, chi can't express it yet.

    The post covers each gap, what the code shows today, where pi-autoresearch is already ahead, and the known bugs that aren't on the list yet. [Read the roadmap](https://getchi.dev/blog/chi-autoresearch-roadmap-whats-missing/).
---

If you're deciding whether to point chi at your own benchmark, the features
page won't tell you much. What you need is the list of what it can't do yet,
and whether that list is honest. chi has kept one in public since September.
This week I checked every item against the code on `main`.

## What is on the chi autoresearch roadmap?

The chi autoresearch roadmap is the ranked list of eight gaps in
[`docs/autoresearch-gap-analysis.md`](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).
(Autoresearch is the loop where an agent edits code, a fixed evaluator scores
it, and the loop keeps what's better.) I wrote the list in September 2026
after reading pi-autoresearch, karpathy/autoresearch and the community's
write-ups on where these loops fail. As of December 18, 2026, with getchi 0.2.0
current:

| # | Gap | Status on `main` |
|---|---|---|
| 1 | Held-out validation of the score | Shipped |
| 2 | Zero-config mode for an existing repo | Open, next design pass |
| 3 | Git-backed history, reviewable output | Open |
| 4 | Structured reasoning per experiment | Open |
| 5 | Continuous confidence, not pass/fail | Open |
| 6 | Stop when the metric saturates | Open |
| 7 | Dashboard or run report | Open |
| 8 | Hooks at iteration boundaries | Open |

Rows 2 to 8 are roadmap. None has a date.

## What shipped: the holdout gate

Before this gate, the only score chi had was the benchmark the fleet optimized
against, so a champion could move that benchmark without getting faster. The
fix is an opt-in `holdout:` block: a second workload whose files never enter an
agent's workdir. chi re-scores a confirmed winner on it and returns
`generalizes`, `overfit` or `regressed`, and the director won't count a target
score as met while the holdout says the champion isn't shippable
([`_target_met`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L72-L81)).
The [overfitting post](/blog/coding-agent-overfits-benchmark/) shows it catch a
99.8% "win" that gained nothing on held-out data.

The gate holds only while the scoring files are intact. A candidate that
rewrites the scorer fools it too, as the
[tampering repro](/blog/coding-agent-edits-its-own-benchmark/) shows.

## Why is repo mode next?

The gap analysis calls it the biggest single lever on adoption. A problem
today is a `problem.yaml`, the scripts its commands call, and one editable
file
([`chi/config.py:100`](https://github.com/kdpisda/chi/blob/main/chi/config.py#L100)):

```python
class ProblemConfig(BaseModel):
    name: str
    description: str = ""
    candidate: str = "candidate.py"
```

That shape came from GPU kernel leaderboards, where the answer is one file.
Most autoresearch wins I read about were repo-shaped: test-suite time, build time,
bundle size. As of December 2026, the
[pi-autoresearch README](https://github.com/davebcn87/pi-autoresearch) has you
write `.auto/measure.sh`, which prints `METRIC name=number`, plus an optional
`.auto/checks.sh` whose failures block a keep. That's "speed up my test suite
this afternoon" versus "port my project into a harness first."

The planned shape: `measure` and `checks` commands, keep and revert in git, and
an allowlist of editable paths. The candidate stops being one file, which
changes chi's core model, so it gets a design pass before any code. Meanwhile,
the [slow test suite post](/blog/speed-up-slow-test-suite-ai-agent/) shows how
far a single-file pack stretches.

## Which gaps are about trusting the output?

Gaps 3 and 4, the morning-after problems.

**Gap 3: no reviewable diff.** chi archives every correct, scored candidate by
hash. After `chi run examples/offline.yaml` today:

```text
$ ls ~/.local/share/chi/runs/offline-demo-4c8932/champions
sha256:3b0056916372213710da17ded2b9591efc86b8f69300689222b1e3df200a144e.py
sha256:410b80234e4e13041476cbdf3934da97682ea67fc414a974cf80f52b88232e61.py
sha256:5dcafb15912b4bb0a5e0592dd03ef11661fcb0d1fbabbb3059d6705c5cc373cd.py
sha256:650927feba59bc43d24f0521b6c75d89157ceba75574f6b0e0c8992f405c6fc9.py
```

That's enough for `chi champion --export` to ship the verified winner. It's not
enough to review the change. pi-autoresearch commits each kept experiment, and
its `autoresearch-finalize` skill regroups them into independent branches off
the merge-base. chi has no equivalent. The complaint I found most often about
autoresearch output is that it's hard to review, not that it's wrong.

**Gap 4: thin experiment rows.** chi's
[`experiments` table](https://github.com/kdpisda/chi/blob/main/chi/store/schema.sql#L40-L57)
stores a hash, a `strategy` label, correctness, score and noise, but not what
the agent believed it was testing. pi-autoresearch logs fields like
`hypothesis` and `next_focus` per experiment. chi's negative ledger of
ruled-out approaches, with evidence, partly makes up for it.

## Which gaps are about knowing when to stop?

**Gap 5: confidence is pass/fail.** NoiseGuard re-benchmarks an apparent
winner and accepts it only if the median beats the champion by a margin
([`noise.py:35-50`](https://github.com/kdpisda/chi/blob/main/chi/eval/noise.py#L35-L50)).
Every eval already stores the spread of its benchmark repeats
([`runner.py:144`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py#L144)).
My offline run, from `chi ledger` (ms, five repeats, 4 vCPU container):

| Candidate | Score | noise_std |
|---|---|---|
| baseline `5dcafb15` | 48.29 | 16.63 |
| `650927fe` | 49.44 | 21.01 |
| `410b8023` | 0.120 | 0.036 |
| `3b005691` (champion) | 0.087 | 0.030 |

The second row is 1.15 ms off a baseline whose own spread is 16.6 ms. It's
noise, and the column that says so is right there, but nothing turns it into a
verdict. pi-autoresearch does: after three runs it divides the best
improvement by the median absolute deviation and color-codes the result at 1×
and 2×. The [noisy benchmark post](/blog/noisy-benchmark-hides-real-improvements/)
shows what that noise does to chi's director.

**Gap 6: no saturation stop.** The director stops on a target score, a cost
ceiling, or (by default) three scoreless rounds in a row
([`loop.py:160-187`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L160-L187)),
not because the metric stopped moving. When I
[tested four stop rules on real noise](/blog/agent-loop-stop-when-metric-stops-improving/),
the obvious ones quit while the loop was still improving. A good saturation
stop needs gap 5's noise estimate first.

## What about dashboards and hooks?

They rank last on purpose. pi-autoresearch has a live results table,
`/autoresearch export` for a browser dashboard, and optional `before.sh` /
`after.sh` hooks with ten example scripts. chi has `chi status`, `chi ledger`
JSON and `chi steer`. A pretty view of output you can't review (gap 3) doesn't
help much.

## What isn't on the list but should be?

Bugs I found while writing this blog, each with a repro, none fixed on `main`:

- A candidate can rewrite `bench.py` on import and become champion
  ([repro](/blog/coding-agent-edits-its-own-benchmark/)).
- A killed fleet stays marked `running` with tasks still claimed
  ([28 kills](/blog/multi-agent-fleet-crash-recovery/)).
- One cached benchmark timeout keeps the best candidate from ever being
  re-scored ([repro](/blog/flaky-benchmark-timeout-agent-loop/)).
- Two candidates differing only in trailing whitespace inside a multi-line
  string share a cache entry, even when their output differs
  ([code-hash post](/blog/cache-agent-eval-results-by-code-hash/)).

For a harness whose pitch is the rails around the loop, I'd rank the first one
above most of the feature gaps.

## Where this falls short

This is me grading my own list, from the code and one offline run, not an
outside audit. The pi-autoresearch details come from its README, not from
running it. If your problem is repo-shaped, pi-autoresearch fits it better
today. The [comparison post](/blog/chi-vs-pi-autoresearch-vs-karpathy-autoresearch/)
covers the rest. chi's ground is a parallel fleet, a shared ledger with dedup
and a negative ledger, a deterministic watchdog, the holdout gate, and rationed
leaderboard submission.

## Check whether your problem fits today

The quickest test of whether gap 2 blocks you is to write a problem pack for
your own score. The [problem pack docs](/docs/problems/) cover the layout,
scaffolding from an existing evaluator, and two-tier eval. If your score fits
in one candidate file and one number, chi runs it today.
