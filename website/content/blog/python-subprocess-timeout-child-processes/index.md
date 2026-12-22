---
title: "Python subprocess Timeout Leaves Child Processes Running"
description: "A Python subprocess timeout kills one process, not its children. In my agent loop, leftover workers made a 2x faster candidate lose. The repro and a short fix."
date: 2026-12-22T02:38:08Z
draft: false
category: "Deep dive"
tags: ["python", "benchmarking", "evaluation integrity", "loop reliability", "coding agents"]
toc: true
newsletter:
  subject: "The timeout fired. The benchmark kept running."
  preheader: "Twelve leftover processes, and a 2x faster candidate that lost every time."
  body: |
    When a benchmark hangs, my harness times it out and moves on. This week I checked what "times it out" does. It kills one process. The workers that process started keep running, at full CPU, next to whatever gets measured next.

    If you run an agent loop on one machine, that means a hung candidate can change the score of the candidates after it. I ran chi on a problem where three candidates hang and the fourth is about twice as fast as the baseline. The fourth one lost in 6 runs out of 6.

    The post has the repro, the documented Python recipe that has its own problem here, and a short function that brought the result back to 6 wins out of 6. [Read the post](https://getchi.dev/blog/python-subprocess-timeout-child-processes/).
---

You run a command with `subprocess.run(..., timeout=60)`. It hangs, you get
`TimeoutExpired`, and your code moves on. Then you look at `top` and something
you started is still using a full core. A Python subprocess timeout leaves
child processes running whenever the command had started any of its own. In a
benchmark loop, those leftovers share the machine with your next measurement.

## Why does a subprocess timeout leave child processes running?

Because `subprocess.run` kills the process it started and nothing else. The
[Python docs](https://docs.python.org/3/library/subprocess.html#subprocess.run)
say it precisely: "the child process will be killed and waited for." That is
one process. Its children are not mentioned, and on Linux and macOS killing a
parent doesn't kill what the parent started.

The fix is to start the command in its own session, then kill the whole
process group when you're done with it. The code is [below](#how-do-you-kill-the-whole-process-tree).

Here is the smallest version. `parent.py` stands in for a benchmark that
starts a worker and waits for it:

```python
import subprocess, sys
subprocess.run([sys.executable, "-c", "while True: pass"])
```

I ran it with a two-second timeout, then looked at `ps` (Python 3.13, Linux):

```text
subprocess.run: TimeoutExpired after 2.0s
  still running: 866     1 R    python3 -c while True: pass
```

The second column is the parent PID. It's 1, because the real parent is dead
and the worker was handed to init. Nothing in your program has a handle on it
now.

## What does that do to a benchmark loop?

It makes one candidate's failure part of the next candidate's score. I tested
this in chi, my autoresearch harness: it lets coding agents edit a candidate
file, scores each version, and keeps the best. By default, every scoring
command goes through a plain `subprocess.run` with a timeout, in
[`chi/eval/runner.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py)
(lines 31-35). So chi has this bug today.

I copied the shipped `optimize_function` problem (compute prefix sums, lower
runtime wins, median of 5 timings) and cut its timeout from 60 seconds to 2.
Then I scripted the candidates, so there was no model and no API cost:

- **The hanging candidate** splits the work over four processes, and a bug
  keeps the workers from ever finishing.
- **The good candidate** computes one slice sum for every two outputs instead
  of one per output. That's a real improvement of about 2x.

Each run measures the baseline, plays the hanging candidate zero, one or three
times, then measures the good one. The machine has 4 cores. Six runs per row;
I ran the first two rows as one batch and the last two as another:

| Before the good candidate | Leftover processes | Good candidate, median (range) | Beat the baseline |
|---|---|---|---|
| nothing | 0 | 19.0 ms (17.5–30.2) | 6 of 6 |
| 1 hang | 4 | 26.4 ms (17.4–31.7) | 6 of 6 |
| 3 hangs | 12 | 74.8 ms (62.4–96.3) | **0 of 6** |
| 3 hangs, group kill | 0 | 18.3 ms (17.9–24.1) | 6 of 6 |

The baseline measured between 34.7 and 52.1 ms across these runs. It's a noisy
shared VM, and the single-hang row overlaps the clean one, so I wouldn't lean
on that row. The three-hang row doesn't overlap anything. Twelve busy
processes on four cores made the better code look about twice as slow as the
code it should have replaced, and chi kept the baseline as champion every time.

It's also sticky. chi stores scores by code hash and returns the stored row if
the same code comes back (lines 70-78), so the bad timing isn't retried. I
wrote about that cache in
[the post on flaky benchmark timeouts](/blog/flaky-benchmark-timeout-agent-loop/).
There, one stall buried a good candidate. Here, the harness creates the slow
machine itself.

## Can a timed-out agent keep working?

Yes, by the same route. chi can also run a vendor CLI as the agent, one session
per iteration, with a 600-second default timeout. That goes through
`subprocess.run` too, in
[`chi/agents/sandbox.py`](https://github.com/kdpisda/chi/blob/main/chi/agents/sandbox.py).

I wrote a fake agent CLI that starts a background job and waits on it. The job
sleeps 5 seconds, writes a new `candidate.py`, and runs `chi eval`. I set the
iteration timeout to 4 seconds. In the next iteration the fake agent only
reads the file, waits 3 seconds, and reads it again. From the two logs, with my
comments added:

```text
note=timeout                          # iteration 0, killed at 4s
start of iter 1 False                 # is the new code there? no
3s later, untouched by me: True       # now it is
```

The job from iteration 0 outlived its agent, changed the file underneath
iteration 1, and recorded a score. chi credited that result to iteration 1,
and it became the champion. In this case the late work was good. It could just
as easily have overwritten an edit in progress. I haven't checked how often
real vendor CLIs leave jobs behind when they're killed; this shows only that
chi doesn't stop them.

## How do you kill the whole process tree?

Start the command as the leader of a new session, and signal its group instead
of its PID:

```python
import os, signal, subprocess

def run_group(argv, timeout, **kw):
    with subprocess.Popen(argv, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
                          text=True, start_new_session=True, **kw) as proc:
        try:
            out, err = proc.communicate(timeout=timeout)
        finally:
            try:
                os.killpg(proc.pid, signal.SIGKILL)
            except ProcessLookupError:
                pass  # everything already exited
    return subprocess.CompletedProcess(argv, proc.returncode, out, err)
```

`start_new_session=True` calls `setsid()` in the child, so the child's PID is
also its group ID, and the processes it starts join that group by default. The
`finally` matters: it cleans up after a timeout, after Ctrl-C, and after a
command that exits normally but leaves a worker behind.

This is POSIX only. For the last row of the table I swapped this in for chi's
runner in a scratch script. It isn't merged into chi yet.

## Why not use the recipe in the Python docs?

The docs for
[`Popen.communicate`](https://docs.python.org/3/library/subprocess.html#subprocess.Popen.communicate)
suggest catching the timeout, calling `proc.kill()`, then calling
`communicate()` again to collect output. With a surviving child, that second
call waits. The child inherited the stdout pipe, and `communicate()` reads
until every holder closes it.

I tried it with a worker that sleeps 8 seconds and a timeout of 2. The recipe
returned after 8.0 seconds. If the worker never exits, neither does your
timeout. `subprocess.run` avoids that on POSIX by only waiting for the process
it killed, which is why it returns on time and leaves the worker behind
quietly.

## Where this falls short

- **A child can leave the group.** If the command starts something with its
  own `setsid()`, `killpg` misses it. I checked: a worker started with
  `start_new_session=True` survived `run_group`. For code you don't trust, use
  a container or a cgroup. On recent Linux kernels, writing `1` to a cgroup's
  [`cgroup.kill`](https://docs.kernel.org/admin-guide/cgroup-v2.html) file
  kills everything in it.
- **Docker needs its own cleanup.** chi's opt-in Docker sandbox applies the
  timeout to the `docker run` client. That client gets SIGKILL, which a process
  can't catch or forward, so I'd expect the container to keep running. I had no Docker
  daemon to test it on. Naming the container and calling `docker kill` on
  timeout is the direct fix.
- **My hanging candidate is the bad case.** It starts one busy worker per core.
  A single-process candidate that hangs is killed cleanly, and idle leftovers
  would cost far less than busy ones.

To see if this is happening to you, run your loop with a candidate that hangs
on purpose, then check `ps -eo pid,ppid,pcpu,args` for processes whose parent
is 1. Other open problems in chi are in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

If you want a loop to try it on, you can
[run your first autoresearch loop](/blog/first-autoresearch-loop-no-api-key/)
offline, with no API key, and swap in a hanging candidate.
