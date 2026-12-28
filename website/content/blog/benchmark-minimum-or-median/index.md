---
title: "Benchmark: Minimum or Median? 1,184 Rounds of Timings"
description: "Should a benchmark report the minimum or median? I timed four functions on a quiet and a busy machine. The minimum won, except where it hides a slow path."
date: 2026-12-28T02:38:16Z
draft: false
category: "Guide"
tags: ["benchmark noise", "evaluation integrity", "evaluators", "python", "autoresearch"]
toc: true
newsletter:
  subject: "The statistic that never missed, and what it hid"
  preheader: "Minimum, median and mean on the same timings, on a quiet machine and a busy one."
  body: |
    Every benchmark script ends with a small decision: you have five timings and need one number. I collected 1,184 rounds of timings and checked how often the minimum, the median and the mean pick the faster code.

    If an agent loop optimizes against your benchmark, that one line decides which candidates it keeps. It gets applied to every candidate, so a small bias adds up.

    On a busy machine the minimum found a real 5% speedup 56 times out of 56, and the median missed 9. Then I planted a candidate that is slow on 30% of its calls. The minimum called it a win every time on a quiet machine. The median, which I expected to catch it, mostly didn't. The post has the tables, a rule for choosing, and the gap this exposed in chi's own default.
---

You time a function five times and get five different numbers. Now you need one.
Should the benchmark report the minimum or the median? Python's own docs say
one thing, plenty of tools do another, and if a coding agent is optimizing
against that number, the choice decides which code it keeps.

## Should a benchmark report the minimum or the median?

Use the **minimum** when the code does the same work on every call and the noise
comes from the machine. Use the **median** when you want the typical call and
can keep the machine quiet. Use the **mean**, or a high percentile, when the
code itself is sometimes slow and that slowness counts.

In my test, the minimum of five runs spotted a real 5% speedup every time, even
on a busy machine. The median spotted it every time on a quiet machine and 84%
of the time on a busy one. But the minimum also approved a candidate that does
23% more work on average, and the median approved it most of the time too.

## Why does the Python docs' advice favor the minimum?

The [`timeit` docs](https://docs.python.org/3/library/timeit.html) (read
December 2026) warn against the mean and standard deviation. The lowest value,
they say, "gives a lower bound for how fast your machine can run the given code
snippet", and higher values are typically caused by "other processes interfering
with your timing accuracy". So `min()` is "probably the only number you should
be interested in".

The argument rests on one assumption: noise only ever adds time. If the code
does fixed work, the fastest run is the one with the least interference.
[Chen and Revels (2016)](https://arxiv.org/abs/1608.04295) model timing noise the
same way and pick the minimum too, over the mean and the median. Their method is
in Julia's BenchmarkTools package.

Not everyone agrees. The
[pyperf docs](https://pyperf.readthedocs.io/en/latest/analyze.html) report mean
and standard deviation by default, and suggest median and median absolute
deviation when results won't settle. They also link to both sides of the
minimum-versus-average argument.

## How I tested it

I wrote four pure-Python functions that differ only in how many times they run
the same inner loop:

| Function | Outer loops per call | What it stands for |
|---|---|---|
| `a` | 1,000 | the baseline |
| `same` | 1,000 | a change that does nothing |
| `b` | 950 | a real 5% saving |
| `spiky` | 900 on about 70% of calls, 2,000 on the rest | faster usually, 23% more work on average |

Each timing is a fresh process running the `bench.py` that ships with chi's
[`optimize_function` problem](https://github.com/kdpisda/chi/blob/main/problems/optimize_function/bench.py):
one warmup call, then one timed call. Every round timed all four functions in
random order. I ran 900 rounds on an otherwise idle machine (in two sessions),
then 284 rounds with six background processes spinning on and off across its
four vCPUs.

Then I cut the rounds into blocks of five, reduced each block to one number, and
asked whether the candidate beat `a` by more than 0.5%. This was December 28,
2026, on a 4-vCPU Intel Xeon cloud VM with Python 3.13.18. One timing of `a`
takes about 12.4 ms.

## Which one finds a real 5% speedup?

How often `b` was called faster than `a`, five timings each:

| Machine | Minimum | Median | Mean |
|---|---|---|---|
| Quiet | 180 / 180 | 180 / 180 | 170 / 180 |
| Busy | 56 / 56 | 47 / 56 | 37 / 56 |

On a quiet machine, minimum and median tie. If your benchmark host is idle, this
debate matters less than its reputation suggests.

On the busy one they split. The mean of `a` rose from about 12.5 ms to 14.5 ms,
and some timings doubled. One clean run in five is enough for the minimum. The
median needs three. The mean needs all five.

More timings didn't rescue the median here. With blocks of nine on the busy
machine it found the speedup in 25 of 31 blocks, and the minimum in 31 of 31.

## Does either one stop fake wins?

No. `same` does exactly the work `a` does, so every "win" for it is false:

| Machine | Minimum | Median | Mean |
|---|---|---|---|
| Quiet | 37 / 180 | 40 / 180 | 48 / 180 |
| Busy | 16 / 56 | 24 / 56 | 22 / 56 |

About one in five no-op changes cleared a 0.5% bar on a quiet machine, whichever
of the first two I used. That bar was smaller than the noise. Changing the
statistic won't fix that. A wider margin will, or a fresh
[re-measure of the apparent winner](/blog/verify-coding-agent-speedup-is-real/).

## When does the minimum lie?

When the slow runs are the code's fault. `spiky` is 10% faster on most calls and
twice as slow on the others. Think of a cache that sometimes misses, or a
fallback path that some inputs trigger. How often it was called faster than `a`:

| Machine | Minimum | Median | Mean |
|---|---|---|---|
| Quiet | 180 / 180 | 147 / 180 | 22 / 180 |
| Busy | 55 / 56 | 38 / 56 | 16 / 56 |

The minimum is blind to it. All five timings would have to hit the slow path,
which happens 0.3⁵ of the time, or about 0.2%.

I expected the median to catch it, and it mostly didn't. A median only turns
slow when more than half the timings are slow. At a 30% slow rate and five
timings that's 16% of blocks, close to what I saw. More timings make it worse:
the more you take, the more reliably the median reports the fast path.

Only the mean priced in the slow calls, and the mean was also the worst at
finding `b`. No single statistic did both jobs. The minimum answers "how fast can
this code run?" The mean answers "what will this cost me in total?"

## What should an agent loop use?

An **autoresearch** loop is an agent that edits code, scores each version with a
benchmark, keeps the best, and repeats. It applies your statistic to every
candidate, so a blind spot becomes something the agent can drift into. It
doesn't need to intend it: if a fast path with a slow tail scores well, it gets
kept.

[chi](/blog/what-is-chi-autoresearch-harness/), the harness I build, runs the
benchmark command `score.repeats` times (default 5) and stores the **median**
([`chi/eval/runner.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py#L122-L144)).
I ran versions of these functions that return correct output through chi's real
evaluator, 40 times each on the quiet machine. `b` beat the baseline 40 out of
40. `spiky` beat it 30 out of 40, so chi's default has the hole described above.

There is a clue, though. chi also stores the standard deviation of the timings
as `noise_std`. Its median was 0.13 ms for `a` and 5.76 ms for `spiky`, and it
was over 1 ms in 39 of `spiky`'s 40 evaluations against 3 of `a`'s. Nothing in chi
acts on that column today, but you can read it:

```sh
sqlite3 path/to/run/chi.db \
  "SELECT substr(code_hash,8,8), score_value, noise_std
   FROM experiments WHERE correct = 1 ORDER BY score_value LIMIT 10"
```

A champion with a spread far above the baseline's deserves a look at its raw
timings. This works only on a quiet machine. Under load, nearly every candidate
had a large spread, honest ones included.

## How do you switch to the minimum?

Take it inside your benchmark script, which owns the number it prints. In
`bench.py`, replace the single timed call:

```python
times = []
for _ in range(5):
    start = time.perf_counter()
    candidate.solve(list(xs))
    times.append((time.perf_counter() - start) * 1000.0)
print(json.dumps({"score": min(times)}))
```

chi then takes the median of five such minimums. I tried it on the busy machine.
It found `b` in 16 of 22 evaluations, against 13 of 22 with the stock script.
That's a small gain on a small sample, not a cure: five calls in one process
take about 60 ms, and my interference lasted up to 600 ms, so a whole process
could land in a bad patch. It also approved `spiky` 21 times out of 22, against
11. Spreading the timings out helps more than adding calls back to back, and a
quiet machine helps most.

So, in order:

1. **Quiet the machine first.** On an idle host, minimum and median found
   `b` equally well.
2. **Fixed work per call:** minimum.
3. **Work that varies by input or by luck:** run many inputs in one timed call
   and score the total. That is a mean, and it charges for the slow path.
4. **Latency targets:** score the percentile you promised. None of these three
   numbers is a p99.
5. **Always print the spread** next to the score.

## Where this falls short

This is one VM, one Python version and four synthetic functions. My background
load is artificial, and `spiky`'s 30% rate is a number I picked: at 60% the
median would usually catch it. Code whose noise can also make a run *faster*,
such as CPU turbo or a warm cache, breaks the minimum's core assumption, and I
didn't test that. chi has no setting for the statistic, and it only computes
confidence for apparent winners, which is
[gap #5 on the public list](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md#5-confidence-is-binary-and-only-computed-on-apparent-winners).

To see a benchmark score drive a real loop,
[run the offline demo](/blog/first-autoresearch-loop-no-api-key/). It needs no
API key and costs nothing.
