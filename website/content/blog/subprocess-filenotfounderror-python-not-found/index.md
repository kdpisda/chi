---
title: "Subprocess FileNotFoundError: 'python'? Use sys.executable"
description: "Fix subprocess FileNotFoundError for 'python' when a tool or eval harness shells out, and catch the quieter shell=True variant that marks every run a failure."
date: 2026-12-02T02:34:27Z
draft: false
category: "Guide"
tags: ["python", "subprocess", "problem packs", "autoresearch", "loop reliability"]
toc: true
newsletter:
  subject: "My eval said every candidate was wrong. Python was missing."
  preheader: "One missing symlink, two failure modes, and the quiet one exits 0."
  body: |
    A benchmark script that calls bare `python` works on your laptop and dies the day it runs from a `uv tool install`, a slim container, or a distro with no `python` command. That's a one-line fix once you see the traceback.

    The worse case has no traceback. Wrap the same command in a shell and the missing interpreter comes back as exit code 127, which an evaluator reads as "wrong answer". In my $0 repro, chi ran four candidates, marked all four incorrect, including one about 650x faster than the baseline, and exited 0 with status done.

    The post has both repros, the fix, and the three places it still bites. [Read the post](https://getchi.dev/blog/subprocess-filenotfounderror-python-not-found/).
---

You run a script that shells out to Python and get
`FileNotFoundError: [Errno 2] No such file or directory: 'python'`. Python is
clearly installed, because Python raised the error. The fix for a subprocess
`FileNotFoundError` on `'python'` is to stop asking `PATH` for an interpreter
and use the one already running: `sys.executable`. That covers most cases. The
case worth a whole post is the one where the same mistake raises nothing at
all, and an evaluation harness quietly reports that every candidate failed.

## Why does subprocess raise FileNotFoundError for 'python'?

Because there is no executable named `python` on the `PATH` of the process
doing the spawning. It doesn't matter that `python3` exists, or that a virtual
environment somewhere has a `python`. `subprocess.run(["python", ...])` asks the
OS to find exactly that name, and when the lookup fails, Python raises
`FileNotFoundError` in the parent before any child runs.

Three common setups have no `python` on `PATH`:

- **Some systems have no `python` command at all.**
  [PEP 394](https://peps.python.org/pep-0394/) says "Depending on a
  distribution or system configuration, `python` may or may not be installed,"
  and "Some Linux distributions will not provide a `python` command at all by
  default." The PEP encourages distributions to call `python3` explicitly.
- **Tool installers hide the venv.** `uv tool install` creates a virtual
  environment for the tool and puts only the package's own executables on your
  `PATH`. The [uv docs](https://docs.astral.sh/uv/concepts/tools/) say tool
  executables are the package's "console entry points, script entry points,
  and binary scripts", and that executables from dependencies are not
  installed. The tool runs under its venv's `python`, but that `python` is not
  on your `PATH`.
- **Slim container and CI images** may ship only `python3`. Check yours with
  `command -v python`.

Here is the whole thing in one small script. I ran it with `PATH` set to a
single directory that holds a `python3` symlink and nothing else (Ubuntu 24.04
container, December 2, 2026):

```python
import subprocess, sys, shutil
print("which python:", shutil.which("python"))
try:
    subprocess.run(["python", "-c", "print(1)"])
except FileNotFoundError as e:
    print("list argv:     ", type(e).__name__ + ":", e)
p = subprocess.run("python -c 'print(1)'", shell=True, capture_output=True, text=True)
print("shell=True:    ", "returncode", p.returncode, "stderr", repr(p.stderr.strip()))
p = subprocess.run([sys.executable, "-c", "import sys; print(sys.version.split()[0])"], capture_output=True, text=True)
print("sys.executable:", "returncode", p.returncode, "stdout", repr(p.stdout.strip()))
```

```text
which python: None
list argv:      FileNotFoundError: [Errno 2] No such file or directory: 'python'
shell=True:     returncode 127 stderr '/bin/sh: 1: python: not found'
sys.executable: returncode 0 stdout '3.13.18'
```

Two different failures from one missing name. The list form raises. The shell
form returns normally with exit code 127 and a message on stderr, which is the
shell's convention for "command not found". Keep that difference in mind,
because it decides whether you find out.

## How do I fix it?

Run child Python processes with the interpreter that is already running:

```python
import subprocess, sys

subprocess.run([sys.executable, "bench.py", "candidate.py"], check=True)
```

`sys.executable` is the absolute path of the current interpreter, so the child
gets the same version and the same installed packages as the parent. Inside a
`uv tool` venv, that is the venv's `python`, which is what you want.

One caveat from the
[`sys` docs](https://docs.python.org/3/library/sys.html#sys.executable): "If
Python is unable to retrieve the real path to its executable, `sys.executable`
will be an empty string or `None`." That's rare (embedded interpreters, odd
freezers). If you support those, fall back to `shutil.which("python3")` and
fail loudly when both are empty.

If the command string comes from a config file a user writes, give them a
placeholder instead of hardcoding either name. That's what chi does, and it's
where the rest of this post comes from.

## Where does this bite in an eval harness?

chi is my autoresearch harness: coding agents edit a candidate file, and chi
scores each version with a correctness check and a benchmark defined in the
problem's `problem.yaml`, then keeps the best. The bundled example's
entrypoints look like this
([`problems/optimize_function/problem.yaml`](https://github.com/kdpisda/chi/blob/main/problems/optimize_function/problem.yaml)):

```yaml
entrypoints:
  correctness: "{python} check.py {candidate} --seed {seed}"
  benchmark: "{python} bench.py {candidate}"
```

chi fills `{python}` with `sys.executable`
([`chi/eval/runner.py:82-86`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py)).
The comment there gives the reason: a bare `python` "isn't [on PATH] in uv
tool environments". Commands are split with `shlex` and run without a shell
(lines 31-35).

So the shipped problem is safe. A problem you write yourself is not, if you
type `python` out of habit. I tested both ways on chi 0.2.0, installed with
`uv tool install`, with `PATH` holding only the `chi` shim and a `python3`
symlink. Each run used the offline fleet from `examples/offline.yaml`: a
scripted adapter replays three canned candidates, so no model or API key is
involved, but every evaluation is real.

| Entrypoints | `chi validate` | `chi run` exit | Run status | Baseline | Champion |
|---|---|---|---|---|---|
| `{python} check.py ...` | OK | 0 | done | 35.4 ms | 0.054 ms |
| `python check.py ...` | OK | 1 | running (never closed) | none | none |
| `/bin/sh -c 'python check.py ...'` | OK | 0 | done | none | none |

### Bare `python`: loud, and leaves a stale run

`chi run` died about half a second in, on the baseline evaluation, with the
same `FileNotFoundError: [Errno 2] No such file or directory: 'python'`,
raised from `_run` in `chi/eval/runner.py:33` via `start_run` in
`chi/orchestrator/loop.py:347`. Exit code 1. You'll notice this one.

What you might not notice: the run's row in its `chi.db` still says
`status: running` with `ended_at: null`, and it has zero experiments and zero
events. `chi status` on that run directory prints the same. If you script
anything over your run directories, a crashed run looks like a live one.

`chi validate` passed both the problem and the fleet. It checks that
`problem.yaml` has the right types. It doesn't run the commands, so it can't
know `python` is missing on this machine. I wrote about what validate does and
doesn't catch in
[dry-run your agent benchmark before it spends tokens](/blog/dry-run-agent-benchmark-before-spending-tokens/).

### Shell-wrapped `python`: quiet, and wrong

People wrap entrypoints in a shell to get `cd`, `&&` or an environment
variable. Since chi doesn't use a shell, that means writing `sh -c '...'`
yourself. With bare `python` inside, the run finished with exit 0 and status
`done`, and every one of the four evaluations (the baseline plus three
candidates) was recorded as `correct: 0`, with no score.

One of those four was the `itertools.accumulate` rewrite that became champion
in the `{python}` run, at about 0.054 ms against a 35.4 ms baseline. Same code
hash (`3b0056…`) in both runs. In the shell run it was filed as a wrong answer.

The reason is the 127 from the first section. chi's correctness gate treats any
nonzero exit as a failed check (`runner.py:101`), which is the right rule for a
checker. It just can't tell "your code is wrong" from "the shell couldn't find
the interpreter". When I called the evaluator directly on that problem, the
detail string was explicit:

```text
correctness failed on seed 11:  /bin/sh: 1: python: not found
```

But that string never reached me during the run. `chi run` didn't print it,
and the `RESULT` events in the run store hold only the code hash, `correct`
and `score_value`. From the outside, this run looks like a problem where the
agents never produced a correct candidate.

There's a second cost. Results are cached by code hash
(`runner.py:70-78`), so within that run, the same code is never re-checked.
Fixing `PATH` halfway through a long run won't rescue candidates that were
already marked wrong. Start a new run.

## What should a harness author take from this?

Three habits, none specific to chi:

1. **Resolve the interpreter, don't name it.** `sys.executable` for child
   processes, and a placeholder for user-written commands.
2. **Make "couldn't run the check" different from "the check failed."** Exit
   code 127 (and 126, "found but not executable") from a shell almost always
   means the environment is broken, not the candidate. A harness can stop the
   run on it, or at least surface stderr.
3. **Evaluate the untouched baseline first and stop if it fails.** The baseline
   is supposed to be correct. If it isn't, the eval setup is broken, and every
   later "incorrect" is noise. chi evaluates the baseline before any agent
   runs; in the shell repro it simply didn't stop when the baseline failed.

## Where this falls short

- **The `{python}` placeholder has its own limit.** With an eval sandbox
  enabled, `sys.executable` is a host path that doesn't exist inside the
  container, so chi substitutes plain `python3` there (`runner.py:84-86`). Your
  sandbox image needs a `python3` on its `PATH`.
- **chi 0.2.0 doesn't catch either failure for you.** It doesn't flag a
  failing baseline, doesn't treat exit 127 as an environment error, doesn't
  store the eval detail, and doesn't close a run whose baseline crashed. Those
  are my bugs to fix, not your setup to blame. The
  [gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md)
  tracks what's still missing.
- **My repro forced the missing `python`** by setting `PATH` to two
  directories. On a machine that has `python` (as this container does), all
  three rows succeed, which is exactly why the bug survives local testing.

If you're writing a new problem pack, copy the entrypoints from the bundled
example and change the script names. The
[problem pack docs](/docs/problems/) list every field. To see the `{python}`
version run end to end at $0 before you write your own, start with
[your first autoresearch loop with no API key](/blog/first-autoresearch-loop-no-api-key/).
