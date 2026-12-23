---
title: "Turn an Agent Loop's Result Into a Pull Request You Can Merge"
description: "How to turn an agent loop's result into a pull request: export the champion, branch from the right commit, run your own tests, and commit the evidence."
date: 2026-12-23T02:32:57Z
draft: false
category: "Guide"
tags: ["autoresearch", "coding agents", "evaluation integrity", "CLI", "getting started"]
toc: true
newsletter:
  subject: "The 500x speedup that failed my unit test"
  preheader: "The loop's gate said correct on every seed. My repo's test disagreed in the last digit."
  body: |
    An agent loop leaves you with one fast file and a score. Your team merges pull requests. I wrote up the steps between the two, and ran them on chi's offline demo in a scratch git repo.

    Two things went wrong on the way. Exporting straight onto `main` silently deleted a function a teammate could have added during the run. And the winning rewrite, which passed the loop's correctness gate on every seed, failed a unit test I'd put in the repo.

    The second one is a change in what Python's `sum()` does with floats, and it's easy to hit. The post has the commands, the diff, and a short script that builds the commit message from the run's ledger. [Read the walkthrough](https://getchi.dev/blog/agent-loop-result-to-pull-request/).
---

The loop ran, the score dropped, and you have a winning file in a run directory.
Your team merges pull requests, not run directories. The steps in between are
short, but two of them can go wrong without any error message.

To turn an agent loop's result into a pull request: export the winning file from
the run's archive, commit it on a branch cut from the commit the run started
from, rebase onto `main`, run your repo's own tests, and put the measurements in
the commit message. I did this on December 23, 2026 with chi, my autoresearch
harness (it runs coding agents in a loop against a benchmark and keeps the best
version). Every command and output below is from that session, on Python 3.13.

## What do you have when the loop ends?

I ran chi's offline demo, which replays three canned rewrites of a slow prefix-sum
function and evaluates each one for real. There's no model and no API key:

```text
$ chi run examples/offline.yaml --runs-root runs
  "run_id": "offline-demo-46ad42",
  "baseline_score": 40.12167199999794,
  "champion_score": 0.07609499999716718,
  "champion_hash": "sha256:3b005691...",
```

That's about 500 times faster, in milliseconds. For the git side I made a scratch
repo whose `prefix.py` is a copy of the baseline, with a small unit test next to
it. Then I played the part of a teammate and added a `total()` helper to
`prefix.py` on `main`, as if it had landed while the loop was running.

## Step 1: Export the champion, not the file on disk

The champion is the best correct candidate in the run. Get it with one command:

```sh
chi champion runs/offline-demo-46ad42 --export prefix.py
```

Don't copy a file out of a coder's working directory. In a fleet, each coder has
its own `workdir-<id>/`, and that file is whatever the coder tried last. I ran a
two-coder fleet where one coder found the fast version and then went back to the
slow one. Its working file was the slow one, while `chi champion` still named the
fast one. The export reads the copy archived when the candidate was scored, and
refuses if its hash doesn't match
([`chi/cli.py`](https://github.com/kdpisda/chi/blob/main/chi/cli.py)).

Three behaviors matter if you script this:

- **If nothing beat the baseline, the export is your original code.** I ran a
  fleet whose only candidate was slower. The export exited 0, printed no warning,
  and wrote a file identical to the baseline. An empty `git diff` is how you find
  out.
- **A bad holdout verdict doesn't stop the export.** A holdout is a second
  workload the agents never see. On `examples/holdout.yaml` the champion claimed
  +99.8% and measured -6.8% on the holdout. chi printed a warning to stderr,
  wrote the file and exited 0. In CI, read `holdout.verdict` from the JSON on
  stdout.
- **Use the shell command.** The in-session `/champion` prints the winner but
  ignores `--export` today, although the docs say it supports it.

## Step 2: Branch from the commit the run started from

This is the step I'd have skipped. chi exports a whole file, so writing it onto
the current `main` overwrites anything that changed there since the run began. In
my scratch repo, the diff against `main` included this:

```diff
-def total(xs: list[float]) -> float:
-    """Last prefix sum, or 0.0 for an empty list."""
-    return solve(xs)[-1] if xs else 0.0
```

The agent never deleted `total()`. It never saw it. Git has no way to know that,
so the deletion looks like part of the optimization.

Branch from the starting commit and let git do the merge:

```sh
git switch -c chi/prefix-sum "$BASE"      # the commit you copied the file from
chi champion "$RUN" --export prefix.py
git diff                                  # only what the agent changed
git commit -a -F message.txt              # see step 4
git rebase main
```

Now the diff shows the rewrite alone, including the docstrings it dropped. The rebase stopped with a conflict in
`prefix.py`, because the two edits touch neighboring lines. That's the outcome
you want: a conflict you resolve in a minute, where the direct export would have
dropped the function without a word. I kept `total()` and the new `solve()`, and put its docstring back.

chi doesn't record your git commit in its run store, so write it down yourself
when you build the problem pack: `git rev-parse HEAD > BASE`.

## Step 3: Run your own tests, not only the loop's gate

Before chi scores a candidate, it has to pass the
[problem pack](/docs/problems/)'s correctness command on every seed. This champion passed all three. Then I ran the repo's tests on the branch:

```text
FAIL: test_tenths_reach_one (test_prefix.PrefixTest.test_tenths_reach_one)
    self.assertEqual(solve([0.1] * 10)[-1], 1.0)
AssertionError: 0.9999999999999999 != 1.0
```

The same test passes on `main`. This is the line that matters:

```diff
-    return [sum(xs[: i + 1]) for i in range(len(xs))]
+    return list(itertools.accumulate(xs))
```

Those look equivalent, and for integers they are. For floats they stopped being
equivalent in Python 3.12, when `sum()`
[switched to a more accurate algorithm](https://docs.python.org/3/library/functions.html#sum)
for floats. `itertools.accumulate` adds one value at a time and keeps the rounding
error. On the demo's own 4,000-element benchmark input, 3,877 of the 4,000 outputs
differ, by at most about 2e-11.

The gate wasn't broken. Its tolerance is 1e-6, and at that tolerance the rewrite
is correct. The gate checks the contract I wrote into the problem pack, and the
repo's test checks a stricter one that I'd left out. I wrote that test knowing
where the difference was, so treat it as a demonstration and not a bug I
stumbled on. Exact float assertions, golden files and snapshot tests in real
repos do the same job.

What you do next is a decision, not a fix. If a last-digit difference is fine,
loosen the test in the same pull request and say why. If it isn't, tighten the
pack's check and run the loop again. A stricter gate gives the agents a target
you can merge. The guide to
[writing an evaluator](/blog/write-an-evaluator-for-autoresearch/) covers that side.

## Step 4: Put the evidence in the commit message

A reviewer will ask how much faster, measured how, and out of how many tries. The
run's ledger has all of that. This builds the message, assuming a lower score is
better:

```sh
{ echo "Speed up prefix sums (chi run $(basename "$RUN"))"; echo
  chi ledger "$RUN" | jq -rs '
    (map(select(.author=="baseline"))[0]) as $b
    | (map(select(.correct==1 and .score_value!=null))
       | min_by(.score_value)) as $c
    | "Baseline: \($b.score_value) \($b.score_metric) (std \($b.noise_std))
Champion: \($c.score_value) \($c.score_metric) (std \($c.noise_std))
Coder: \($c.author)
Seeds passed: \($c.seeds_passed_json)
Code hash: \($c.code_hash)
Candidates evaluated: \(length - 1)"'
} > message.txt
```

On my run it wrote:

```text
Speed up prefix sums (chi run offline-demo-46ad42)

Baseline: 40.12167199999794 runtime_ms (std 0.9026948462395566)
Champion: 0.07609499999716718 runtime_ms (std 0.005490824222124875)
Coder: replay
Seeds passed: [11, 27, 43]
Code hash: sha256:3b0056916372213710da17ded2b9591efc86b8f69300689222b1e3df200a144e
Candidates evaluated: 3
```

"Candidates evaluated" is worth keeping. The best of 300 noisy measurements is
more likely to be luck than the best of 3. For a gain of a few percent, re-measure
before you open the pull request, using the script in
[verify a coding agent's speedup](/blog/verify-coding-agent-speedup-is-real/).
The hash is chi's own, taken after trimming trailing whitespace, so it won't match
`sha256sum` on the file.

## Where this falls short

You're doing by hand what chi should do for you. As of December 2026,
[pi-autoresearch](https://github.com/davebcn87/pi-autoresearch) is ahead here: it
commits each kept experiment as it goes, and its `autoresearch-finalize` skill
groups the kept changes into independent branches cut from the merge-base. If you
want small reviewable branches from a loop that edits a whole repo, use it.

chi's candidate is a single file, and its output is one version of that file. If
the winner stacks five ideas, you get one diff with all five in it. Git-backed
experiment history is an open gap in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md),
not something that ships today. My example is also a six-line function. A real
champion will take longer to read, and you should read all of it.

## Try it on the demo

The run takes seconds and costs nothing:

```sh
uv tool install getchi
git clone https://github.com/kdpisda/chi && cd chi
chi run examples/offline.yaml --runs-root runs
chi champion runs/offline-demo-* --export problems/optimize_function/candidate.py
git diff
```

That last command shows you the diff a reviewer would see. If it's useful, a star
on the [repo](https://github.com/kdpisda/chi) helps other people find it.
