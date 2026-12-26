---
title: "Rerun a Benchmark Check Until It Passes, and It Will Pass"
description: "My agent loop re-checked one lucky benchmark score every round. In 7 of 8 runs the check passed on unchanged code. Why retries break a noise check, measured."
date: 2026-12-26T02:39:39Z
draft: false
category: "Case study"
tags: ["benchmark noise", "NoiseGuard", "evaluation integrity", "director", "autoresearch"]
toc: true
newsletter:
  subject: "The check failed. So my loop asked it again."
  preheader: "Same code, eight rounds, one lucky score. Guess how it ended."
  body: |
    I measured what happens after chi's noise guard rejects a lucky benchmark score. The short answer: the lucky score stays the champion, and the director asks the guard about it again next round, and the round after that.

    If you run agent loops on a benchmark that wobbles, this is the part nobody tunes. A re-check that is allowed to retry is a check that eventually says yes.

    I ran the real director, guard and evaluator on unchanged code. In 7 of 8 runs the guard ended up confirming a score the code can't repeat. The one run where it held firm went wrong a different way: the loop never called for research. The post has the numbers, the three bits of code behind it, and what I'd change.
---

If you rerun a flaky check until it passes, it will pass. Everyone knows this
about CI tests. I found my agent loop doing it to a benchmark: chi's noise
check rejected a lucky score, the lucky score stayed on top, and the loop asked
the same check again every round until one draw came up low enough.

## Why does rerunning a benchmark check until it passes prove nothing?

Because each rerun is a fresh coin flip, and you stop at the first heads. A check
that passes a no-op change 50% of the time passes it at least once in three
tries 87.5% of the time (1 − 0.5³). A check is only as strict as the number of
times you let it run. In an agent loop nobody asks for the reruns; the loop
makes them on its own.

*Autoresearch* is the loop where agents edit code, a benchmark
scores it, and the best version is kept. In chi, the *director* runs that loop in
rounds and labels each one `improving`, `plateaued` or `stuck`
([concepts: the director](/docs/concepts/#the-director)). *NoiseGuard* is its
re-check: before a round counts as `improving`, it re-benchmarks the champion
three times and believes the win only if the median beats the previous best by
0.5% ([`chi/eval/noise.py:35-50`](https://github.com/kdpisda/chi/blob/main/chi/eval/noise.py#L35-L50)).

## How big is a lucky score on unchanged code?

I took the shipped `optimize_function` problem (the
O(n²) prefix-sum baseline) and scored the **same unchanged file** 40 times with
chi's real evaluator. Each score is already a median of 5 benchmark processes
([`chi/eval/runner.py:122-143`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py#L122-L143)).
Three batches of 40, on a 4-vCPU x86 cloud VM, Python 3.13.18, December 26, 2026:

| Batch | Median (ms) | Best (ms) | Best vs median | Scores 0.5% under median |
|---|---|---|---|---|
| 1 | 39.42 | 31.05 | −21.2% | 18 / 40 |
| 2 | 39.57 | 31.11 | −21.4% | 17 / 40 |
| 3 | 40.10 | 30.95 | −22.8% | 17 / 40 |

A loop that keeps the lowest stored score would report a 21% speedup on a file
that never changed. Raising `repeats` from 5 to 15
barely moved it: best 32.53 against a median of 40.28, −19.2%. For that score, at
least 8 of the 15 separate benchmark processes in one evaluation had to run fast,
so the fast spells outlast a whole evaluation. I didn't find the cause on this
host.

I covered that selection bias in
[Is Your LLM Agent's Benchmark Improvement Just Noise?](/blog/agent-benchmark-improvement-is-noise/).
This post is about what happens *after* the guard catches one.

## What happens after the guard says no?

1. The champion is the lowest correct score in the store, period
   ([`chi/store/ledger.py:58-66`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py#L58-L66)).
   A refuted score is never removed or re-measured.
2. Each round, the director compares that champion to the last *confirmed* best,
   and "improving" is checked before anything else
   ([`chi/director/review.py:54-55`](https://github.com/kdpisda/chi/blob/main/chi/director/review.py#L54-L55)).
3. A refuted round is demoted to `plateaued`, and the confirmed best stays where
   it was ([`chi/director/loop.py:103-110`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L103-L110),
   [`155-159`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L155-L159)).

So next round the lucky champion still beats the confirmed best, the round looks
`improving` again, and the guard re-benchmarks the same file against the old
best. That repeats until the guard says yes or the run ends.

How often does it say yes? I ran the real guard (`build_noise_guard`, three
single benchmark runs, 0.5% margin) 40 times on the unchanged file:

- Against a typical score (39.42 ms), it called the unchanged code a real
  improvement **21 of 40** times.
- Against the lucky score itself (31.05 ms), **0 of 40**.

A coin flip in the comparison the director makes.

## What did the real director do with it?

I drove chi's real `Director`, ledger, evaluator and local NoiseGuard over a real
workdir. A stub stood in for the agents: each round it recorded the unchanged
baseline file, scored by the real evaluator, plus one new dead end. In round 1 it
recorded 31.05 ms instead, the best score I'd seen from this file. Eight rounds
per run, $0. A typical run:

```text
round 0: plateaued · best 41.11 · Σ 1 benches $0.00
round 1: plateaued · best 31.05 · noise_verified false · Σ 5 benches $0.00
round 2: improving · best 31.05 · noise_verified true · Σ 9 benches $0.00
round 3: plateaued · best 31.05 · Σ 10 benches $0.00
round 4: stuck · best 31.05 · Σ 11 benches $0.00
```

(Scores trimmed to two decimals.) The guard refused in round 1 and accepted the
same file in round 2. From there the run treats 31.05 ms as its baseline.

Across 8 runs with the lucky row, the guard confirmed it in **7**, after one to
four checks. In the eighth, the baseline's own first score happened to come in
low (31.29 ms), so every check compared against that and failed: seven refusals
in a row, 21 extra benchmark runs, and **zero research calls**. Research only
runs on a `stuck` round ([`loop.py:131-134`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L131-L134)),
and a round that looks `improving` and then gets demoted lands on `plateaued`,
never `stuck`.

In 6 control runs with no injected row, the champion still ended at
30.95–32.47 ms in 4, from the director's own measurements, and the guard
confirmed unchanged code as an improvement at least once in 3.

## Can a lucky score hide a real win?

Yes. This needs a really faster candidate, so I used a scripted replay: fixed
scores, and a guard that samples each file's true value with ±3% noise. Baseline 636, one lucky 590 that is really 640, then in round 4 a
candidate that is really about 5% faster and scores 604:

| Run | Rounds labeled `improving` | Research calls | Guard benches | Final champion |
|---|---|---|---|---|
| Real 5% win, no lucky row | round 4 | 7 | 3 | the real win, 604 |
| Same, plus one lucky 590 | none | 0 | 24 | the lucky 590 |

604 isn't below 590, so the real win never becomes champion. The guard keeps
re-checking the lucky file, the one the run exports
([`chi/orchestrator/loop.py:289-298`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py#L289-L298)).
Export the champion in the morning and you get baseline-speed code.

## Where this falls short

- **One problem, one machine.** A single-call Python timing on a shared VM. A
  quiet bare-metal box or a GPU kernel will have its own spread, where 0.5% may
  be fine. I haven't measured one.
- **Stub agents.** Real coders change the code each round, which changes how
  often a lucky row appears, not what the director does with one.
- **Known, partly.** The [gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md#5-confidence-is-binary-and-only-computed-on-apparent-winners)
  already lists the guard as a binary verdict on apparent winners only. The
  retry-until-pass loop isn't in it yet.

## What would I change, and what can you do today?

Nothing here is fixed on main yet (chi 0.2.0). The changes I'd make:

- **Pool the samples**, so a second check adds evidence instead of a new coin
  flip.
- **Demote the row, not just the round**: store the guard's median as that
  file's score when it refutes.
- **Scale the margin to the noise.** chi records a `noise_std` for every
  evaluation, and the director doesn't read it.

Until then, on your own problem:

1. **Measure your spread first.** Score your unchanged baseline 20–40 times. If
   best-vs-median is bigger than the gains you hope for, fix the benchmark first.
2. **Read the round lines.** `noise_verified false` followed later by
   `noise_verified true` with the same `best` is this exact pattern.
3. **Re-measure the champion yourself** before you merge it.
   [Verify a Coding Agent's Speedup Is Real](/blog/verify-coding-agent-speedup-is-real/)
   has the procedure.

## Try it at $0

See the evaluator and champion export work with no API key: start with [the offline demo](/blog/first-autoresearch-loop-no-api-key/),
then score its baseline a few dozen times and see how wide your own spread is.
