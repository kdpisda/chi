---
title: "Python Running Old Code After an Edit? Check the Stale .pyc"
description: "Python running old code after you edit a file? A same-size edit in the same second reuses a stale .pyc. How to reproduce it, and which fixes really work."
date: 2026-12-30T02:35:16Z
draft: false
category: "Guide"
tags: ["python", "benchmarking", "evaluation", "coding agents", "autoresearch"]
toc: true
newsletter:
  subject: "I changed += to -= and it still passed"
  preheader: "Six different files, one result. Python was running the first one every time."
  body: |
    I gave my agent harness a candidate that was plainly wrong: a running total that subtracts instead of adds. In 8 of 15 runs it passed every correctness check, and in 6 it became the champion.

    The checker was fine. Python never ran the new file. It reused the compiled copy of the previous one, because both had the same size and were written in the same second. If a script or an agent sweeps constants in a Python file and benchmarks each value, your results can have the same problem.

    The new post has a short script that reproduces it, and a table of fixes I tested. One popular fix only works if you turn it on early enough, and waiting a few seconds before you rerun doesn't help at all.
---

You changed a Python file, ran it again, and got the old result. The file on
disk is right. You waited, reran it, and it was still wrong. Then you added a
print statement to debug it, and the problem went away.

## Why is Python running old code after an edit?

Python is running old code because it reused a stale `.pyc` file. When you
import a module, Python saves the compiled bytecode in `__pycache__`. On the
next import it decides whether that copy is current by comparing two things:
the source file's modification time and its size
([Python docs](https://docs.python.org/3/reference/import.html#cached-bytecode-invalidation)).

The time is stored in whole seconds. In CPython's import code it is
`int(st['mtime'])`. So if you import a file, then change it within the same
second without changing its length, both checks pass and Python loads the old
bytecode.

People rarely edit that fast. Scripts and coding agents do. `256` to `512` is
the same size. So is `+=` to `-=`, or `<` to `>`.

## How do you reproduce a stale .pyc?

Write six versions of a one-line module and import each one:

```sh
for n in 128 256 512 640 768 896; do
  printf 'CHUNK = %s\n' $n > candidate.py
  echo "wrote $n, ran $(python3 -c 'import candidate; print(candidate.CHUNK)')"
done
```

On Python 3.13.18 on Linux, on 2026-12-30, I got this:

```text
wrote 128, ran 128
wrote 256, ran 128
wrote 512, ran 128
wrote 640, ran 128
wrote 768, ran 128
wrote 896, ran 128
```

I ran the loop five times with the same result. Yours may switch partway
through if the loop crosses into a new second.

This is a parameter sweep, a normal thing for an agent to write when you ask it
to tune a constant. Replace the print with a benchmark and you have six timings
of one version, labeled as six. The numbers would differ a little, because
timings always do, so you might even pick a winner.

## What happens when a benchmark harness hits this?

It can approve code it never ran. I tried it on chi, my open-source harness that
runs coding agents against a benchmark (a setup usually called autoresearch).

The [example problem](https://github.com/kdpisda/chi/tree/main/problems/optimize_function)
asks for prefix sums. Its checker imports the candidate and compares it with a
reference on three seeds. I scripted two candidates that differ by one
character: a correct one with `total += x`, then a broken one with
`total -= x`. chi's scripted adapter plays them back with no model involved.

| Setup | Runs | Broken code passed | Broken code became champion |
|---|---|---|---|
| Default | 15 | 8 | 6 |
| `{python} -B` | 15 | 0 | 0 |
| Load from source with `runpy` | 15 | 0 | 0 |

In one of those runs, the ledger said the broken version was correct and took
0.0959 ms, against 0.0983 ms for the correct one. Both numbers timed the same
bytecode. The difference is noise, and it was enough to export the broken file
as the winner.

It isn't 15 out of 15 because each evaluation starts up to eight Python
processes. Sometimes a new second begins before the next candidate is written.
That makes it worse to debug, since the same run can go either way.

chi also caches results by a hash of the source, and it computes that hash from
the text on disk
([`chi/eval/runner.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py)).
So the wrong verdict is stored under the broken file's hash, and later
evaluations of that file in the run return it without running anything. That
cache has its own post:
[what counts as the same code](/blog/cache-agent-eval-results-by-code-hash/).

## Which fixes for a stale .pyc work?

I imported a module, rewrote it at the same size in the same second, and
imported it again. The first six rows are 20 tries each. The rest are single
checks.

| Fix | Got the new code? |
|---|---|
| Wait 1.1 seconds before writing the edit | yes |
| `python -B` on every run | yes |
| `PYTHONDONTWRITEBYTECODE=1` on every run | yes |
| `python -B` on the second run only | **no** |
| `--check-hash-based-pycs always` | **no** |
| An empty `-X pycache_prefix` directory for the second run | yes |
| `importlib.invalidate_caches()` | **no** |
| Wait 3 seconds after the edit, then rerun | **no** |
| Load it with `runpy.run_path()` | yes |

The failures are the useful part:

- **`-B` stops Python writing the cache, not reading it.** If anything imported
  the file earlier without the flag, the stale copy is still there and still
  used. Delete `__pycache__` when you turn it on.
- **`--check-hash-based-pycs`** only affects hash-based cache files. The normal
  ones are timestamp-based, and
  [the docs](https://docs.python.org/3/using/cmdline.html) say the option
  leaves those alone.
- **Rerunning later doesn't help.** The recorded time and size still match, so
  the stale copy stays valid until the file changes again. This is why adding a
  print statement "fixes" it: the size changed.

There is a second way in, without any speed. If a tool restores the original
modification time after changing a file, a same-size edit is invisible at any
distance. I set the old time back by hand, waited three seconds, and still got
the old code.

## What should a benchmark or agent loop do?

Load the candidate from its source, so no cache is involved. The standard
library has a one-liner for it:

```python
import runpy

candidate = runpy.run_path("candidate.py")
candidate["solve"]([1.0, 2.0, 3.0])
```

`run_path` compiled the current source in my test even with a stale `.pyc`
next to it. It returns a dictionary of the module's globals instead of a
module. It only covers that one file: anything the candidate imports still goes
through the normal cache.

If you can't change the loader, use `-B` from the first run. In a chi problem
pack the commands are in `problem.yaml`:

```yaml
entrypoints:
  correctness: "{python} -B check.py {candidate} --seed {seed}"
  benchmark: "{python} -B bench.py {candidate}"
```

That is the setup in the second row of the chi table. It has the gap described
above: if the agent runs `python bench.py` itself in the same directory, it can
leave a `.pyc` behind that your `-B` run will read. For an agent with a shell,
prefer the loader.

Then test it. Feed your harness a correct candidate and a same-length broken
one, back to back, and check that the second fails. It costs no tokens, and it
fits next to the other checks in
[dry-run your agent benchmark](/blog/dry-run-agent-benchmark-before-spending-tokens/).

## When can you ignore this?

Often. You are not affected if:

- **You run the file directly.** `python candidate.py` compiled the new source
  in my test. Only imported modules use the cache.
- **Each evaluation takes longer than a second** and nothing preserves
  modification times. The next edit then lands in a later second.
- **The edits change the file's length**, which most real rewrites do.

A coding agent that thinks for ten seconds between edits is unlikely to hit it.
The risk is in the fast parts: scripted replays, tests of the harness, and the
sweep scripts agents write for themselves. I first hit it in a replay, while
measuring [how noise hides real improvements](/blog/noisy-benchmark-hides-real-improvements/),
and had to throw that dataset away.

## Where chi falls short

The example packs still import the candidate the normal way, without `-B`, so
the default row in the table is what you get from the repo today. chi doesn't
clear `__pycache__` between evaluations or warn about it. Until that changes,
the fix goes in your own pack. Other known gaps are in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

If you want a small harness to try the broken-candidate test on, start with
[a first autoresearch loop that needs no API key](/blog/first-autoresearch-loop-no-api-key/).
It uses the same example problem, and you can swap in your own two candidates.
