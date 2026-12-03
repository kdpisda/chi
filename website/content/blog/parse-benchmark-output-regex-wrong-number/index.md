---
title: "Parse Benchmark Output With Regex? Mine Read the Error Bar"
description: "A regex that parses benchmark output can return the wrong number and pass every test. Mine read a 0.70 µs error bar as the score. How to catch it, with fixes."
date: 2026-12-03T02:32:30Z
draft: false
category: "Deep dive"
tags: ["benchmarking", "evaluation integrity", "noise", "autoresearch", "python"]
toc: true
newsletter:
  subject: "My noise check approved a kernel 10x slower"
  preheader: "One regex, three samples of 0.7 µs, and a verdict of 'real improvement' every time."
  body: |
    I found a bug in chi's leaderboard path where the code that should catch lucky benchmark numbers approves everything, including a candidate 10x slower than the champion.

    The cause is small and common. A regex parses the benchmark tool's text output and takes the first number followed by "µs". On real GPU benchmark output, that first number is the error bar on the smallest shape, not the score.

    If your agent loop scrapes a number out of a tool's stdout, it probably has the same weakness: tests written against made-up strings, and no check that the number is the right size. The post has the repro, a table of formats the regex gets wrong, and four checks that would have caught it. [Read it here](https://getchi.dev/blog/parse-benchmark-output-regex-wrong-number/).
---

If your eval harness runs a benchmark tool and pulls the score out of its
stdout with a regex, the regex is part of your measurement. When it grabs the
wrong number, nothing crashes. You just get a confident, wrong score, and every
decision downstream inherits it.

I found one in chi, my open-source autoresearch harness. On leaderboard
problems, the check that's supposed to catch lucky benchmark numbers
re-benchmarks the candidate and parses the timing out of the benchmark tool's
text. On real GPU benchmark output it reads `0.7`, the error bar on the first
shape, instead of the 636 µs score. I ran it on chi 0.2.0 on 2026-12-03, and
here is what it does and how to avoid writing the same parser.

## Why does a regex parse the wrong number from benchmark output?

Because benchmark output is written for people, and a regex like "the first
number followed by a time unit" answers a different question than "what is the
score". Benchmark tools print many numbers in the same units: per-shape means,
standard deviations, warmup times, min and max. A first-match regex returns
whichever comes first in the text, and the order is up to the tool's authors,
who can change it in any release.

The parser in question is
[`_parse_score`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn.py#L35-L47).
It tries each line as JSON first, looking for a top-level key like
`geomean_us` or `score`. If none matches, it falls back to this:

```python
match = re.search(r"([\d.]+)\s*(?:us|µs|microseconds)\b", text, re.I)
return float(match.group(1)) if match else None
```

The leaderboard tool chi drives here is popcorn-cli. Its benchmark mode output,
as captured in chi's own test suite
([`tests/test_popcorn_score.py`](https://github.com/kdpisda/chi/blob/main/tests/test_popcorn_score.py)),
is 15 shapes, each a mean with a ± spread, followed by a JSON line whose
`score` is `null`:

```text
n: 32; cond: 2; seed: 41032; batch: 4096
 ⏱ 26.3 ± 0.70 µs
n: 64; cond: 2; seed: 41064; batch: 1024
 ⏱ 32.0 ± 0.19 µs
...
n: 32768; cond: 2; seed: 48368; batch: 1
 ⏱ 35.2 ± 0.01 ms

{"done": true, "runs": [{"mode": "benchmark", "passed": true, "score": null}]}
```

Walk it through. The JSON line has no top-level score key (`score` is nested
inside `runs`, and it's null anyway). The other lines aren't JSON. So the regex
runs. `26.3` is followed by ` ±`, not a unit, so it doesn't match. The first
number that *is* followed by `µs` is `0.70`. The parser returns `0.7`.

The real score for this output is the geometric mean of the 15 shape means,
about 636 µs, which matches the 637 µs this kernel got on the ranked board.
chi has a parser that computes exactly that,
[`parse_geomean_us`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn_score.py#L40-L52),
and a test proving it lands within 630 to 645 µs on this output. Nothing on the
benchmark path calls it.

## What does the wrong number break?

The noise guard. When a round of chi's director looks like an improvement,
NoiseGuard re-runs the benchmark three times and believes the win only if the
median beats the old champion by the promote margin (0.5% by default). It
exists because the same kernel measured 636, 652 and 686 µs across runs on this
hardware, so one good number proves little
([`chi/eval/noise.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/noise.py#L35-L50)).
On a problem with a `leaderboard`,
[`build_noise_guard`](https://github.com/kdpisda/chi/blob/main/chi/session/director_runner.py#L41-L58)
wires the guard to `PopcornBackend.benchmark`, which runs popcorn-cli and
hands its output to `_parse_score`.

To test it without a GPU, I copied the `optimize_function` problem pack, added
`leaderboard`, `benchmark_cmd` and `submit_cmd`, and pointed `benchmark_cmd` at
a stand-in script. The script prints the captured output above with every shape
mean multiplied by a scale factor and the error bars left alone. Then I built
the guard with chi's own `build_noise_guard` and called `verify` against a
champion of 636.3 µs:

| Candidate (scale) | True geomean | Guard samples | Median | Verdict |
|---|---|---|---|---|
| 0.95 | 604.5 µs | 0.7, 0.7, 0.7 | 0.7 | real improvement |
| 1.0 (same kernel) | 636.3 µs | 0.7, 0.7, 0.7 | 0.7 | real improvement |
| 1.08 | 687.2 µs | 0.7, 0.7, 0.7 | 0.7 | real improvement |
| 1.5 | 954.5 µs | 0.7, 0.7, 0.7 | 0.7 | real improvement |
| 10 | 6,363.3 µs | 0.7, 0.7, 0.7 | 0.7 | real improvement |

Only the first row deserves that verdict. The median of 0.7 beats any champion
in the hundreds of microseconds, so the guard can't refute anything. In
[the director loop](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py#L103-L110),
a refuted win demotes the round to plateaued, and here that never happens. A
lucky row in the ledger counts as a verified improvement, and a verified win is
also what makes the director run the holdout check, on problems that have one. This is the guard that
[the noise post](/blog/agent-benchmark-improvement-is-noise/) describes, and on
this path it says yes to everything.

Two caveats. This used a stand-in for popcorn-cli and the captured output, not
a live B200 run. And the director never fires a ranked submission itself:
ranked submits [stay manual](/docs/concepts/). The damage is in what you're shown. Each
round line carries `noise_verified true`, and that's the signal that tells you
a win is worth spending a submission on.

## Which output formats does a first-match regex get wrong?

I fed `_parse_score` a handful of plausible formats. The second column is what
it returned:

| Output | Parsed | Right answer |
|---|---|---|
| `{"geomean_us": 500.5}` | 500.5 | 500.5 |
| `best time: 641.1 us` | 641.1 | 641.1 |
| `mean 641 µs (± 2.1 µs)` | 641.0 | 641 |
| `warmup 12 us` then `mean 641 us` | 12.0 | 641 |
| `⏱ 26.3 ± 0.70 µs` | 0.7 | 26.3 |
| `geomean: 0.637 ms` | None | 637 |
| `{"runs": [{"score": 636.3}]}` | None | 636.3 |
| `latency_us=641.0` | None | 641 |

Three kinds of failure show up. A number that comes earlier wins (warmup, the
error bar). A unit the pattern doesn't list makes it give up (`ms`). And
structure it doesn't descend into (a nested `score`) sends it back to the
regex. The `None` rows are the better failures: `benchmark` returns `ok=False`,
the guard records too few samples, and the win is refuted. A loud miss costs you
a round, while a quiet wrong number decides it.

Every test that reaches this parser
([`tests/test_submission_gate.py`](https://github.com/kdpisda/chi/blob/main/tests/test_submission_gate.py#L126-L129))
feeds it an invented string: `{"geomean_us": 641.1}`, `best time: 641.1 us`,
and one with no number. They all pass. The only test that uses real captured
output is for the other parser.

## How do you parse benchmark output safely?

Four habits, in order of how much they would have helped here.

1. **Ask the tool for a structured result.** If it can emit JSON with the
   score field set, use that and treat a missing or null field as an error. When
   it can't, as here, parse the specific line format it prints for each
   measurement, not "any number with a unit". chi's `parse_geomean_us` anchors
   on the `⏱ <mean> ± <spread> <unit>` shape and converts `ns`, `ms` and `s`.
2. **Test against captured real output.** Save a few real outputs from the
   tool, including the ugly ones, as fixtures. Invented strings pass because
   they were written to match the regex.
3. **Check the count and the scale.** If you expect 15 shape timings, assert
   15. If the baseline measured 636 µs, a re-benchmark of a similar kernel that
   reads 0.7 is a parse error, not a 900x speedup. A ratio bound on new vs
   baseline (say, outside 0.1x to 10x is suspicious) costs one line and catches
   this whole class of bug.
4. **Store the raw output next to the number.** When a score looks wrong, the
   first question is what text it came from. chi keeps the first 300
   characters of output only when the command fails or nothing parses, so
   the 0.7 above leaves no trace of where it came from.

The fix for chi is the first habit plus the third: call `parse_geomean_us` from
`PopcornBackend.benchmark` (the docstring of `popcorn_score.py` already calls the
null JSON score "the blocker that made chi fabricate scores"), and have the guard
reject samples far outside the champion's range instead of counting them.

## Where this falls short

- It only affects problems with a `leaderboard` set, run under the director.
  Local problems re-benchmark through their own benchmark entrypoint, which
  prints `{"score": ...}` JSON, and that path parses correctly.
- I tested the parser and the guard directly, with a stand-in for popcorn-cli
  and output captured from one kernel. I did not run a full director session
  against a live leaderboard, and other popcorn-cli versions may print
  differently.
- Until it's fixed, treat `noise_verified` on a leaderboard problem as
  meaningless, and check the champion's real geomean by hand before you submit.
  The open gaps are tracked in
  [the gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

## Next step

If your loop scrapes a number from stdout, grep for the regex today and feed it
a real output you captured last week. For how chi's scoring path is meant to
work when the evaluator speaks JSON, see
[problem packs and scoring](/docs/problems/).
