---
title: "Run Benchmarks in Parallel? Your Coding Agents Skew the Scores"
description: "Should you run benchmarks in parallel when several coding agents share a machine? I measured it: 8 agents hid 18 of 20 real speedups. A file lock fixed it."
date: 2027-01-02T02:38:35Z
draft: false
category: "Guide"
tags: ["benchmarking", "benchmark noise", "fleets", "coding agents", "autoresearch"]
toc: true
newsletter:
  subject: "18 of 20 real speedups scored as slower"
  preheader: "Same code, same machine. The only change was how many agents were benchmarking."
  body: |
    I gave my agent harness 16 candidates, four of them truly 20% faster. With one agent, every real speedup beat the baseline. With eight agents on the same 4-vCPU machine, 18 of 20 across five runs scored slower than the code they were improving.

    Nothing was wrong with the candidates. The agents were running their benchmarks at the same moment and timing each other. If you run several coding agents on one box and any of them measures speed, you can be throwing away good work without seeing an error.

    The new post has a ten-line script to check your own machine, why CPU time didn't save me, and a one-line lock that did. There is one flag on that lock you don't want to forget, because without it a single hung benchmark can block all the others.
---

You have several coding agents working on the same performance problem, each in
its own worktree. They don't touch each other's files. But they share a CPU, and
when two of them benchmark at the same moment, each one is timing the other.

## Should you run benchmarks in parallel?

Not on one machine, if the score is a time. Run the agents in parallel and the
benchmarks one at a time. On my 4-vCPU box, four copies of the same benchmark
took a median of 1.87 times as long as one copy. An agent's real 20% improvement
disappears inside that.

If the score doesn't depend on the clock, such as accuracy, output size or a
count of operations, parallel runs are fine.

## How much do parallel benchmarks slow each other down?

Save this as `work.py`:

```python
import time

def work():
    total = 0.0
    for i in range(1_500_000):
        total += i * 0.5

work()  # warm up
start = time.perf_counter()
work()
print(round((time.perf_counter() - start) * 1000, 1))
```

Then run 1, 2, 4 and 8 copies at once:

```sh
for n in 1 2 4 8; do
  echo "$n at once:" $(for i in $(seq $n); do python3 work.py & done | sort -n)
done
```

One run on my machine (4-vCPU Intel Xeon cloud VM, Python 3.13.18, 2027-01-02),
in milliseconds:

```text
1 at once: 38.1
2 at once: 44.8 68.4
4 at once: 60.6 63.5 65.8 68.6
8 at once: 54.8 70.4 99.3 105.0 113.0 113.3 140.9 141.2
```

A single pass like this is rough. When I repeated it, even the lone copy once
took 82 ms, because a cloud VM has neighbors too. So I also ran a longer version
that shuffles the order, and added a second workload that copies 64 MB buffers.
These are medians, over 10 rounds for the loop and 5 for the copy:

| Copies at once | Loop, wall time | Loop, CPU time | Memory copy, wall time |
|---|---|---|---|
| 1 | 36.9 ms | 36.9 ms | 169 ms |
| 2 | 37.1 ms | 37.0 ms | 181 ms |
| 4 | 69.2 ms | 69.2 ms | 208 ms |
| 8 | 74.5 ms | 66.5 ms | 441 ms |
| 8, one at a time | 36.8 ms | 36.8 ms | 162 ms |

Two things surprised me.

**The slowdown started before I ran out of CPUs.** Four processes on four vCPUs
should fit. But a vCPU is often a hardware thread, not a core. AWS, for example,
[describes an m5.xlarge](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-optimize-cpu.html)
as four vCPUs on two cores. My VM doesn't say what it has underneath, but the
numbers look like two cores shared four ways.

**CPU time didn't fix it.** Switching to
[`time.process_time()`](https://docs.python.org/3/library/time.html#time.process_time)
is the usual advice, since it doesn't count time spent waiting for a turn.
It does count the time a process spends running slowly on a shared core. At four
copies it was inflated exactly as much as the wall clock.

## What does this do to a fleet of coding agents?

It makes good candidates look bad. I tested this on chi, my open-source
autoresearch harness. Autoresearch means agents edit code, a script scores each
version, and the best one is kept. chi starts one thread per agent, and nothing
in it stops two agents from benchmarking at once
([`chi/orchestrator/loop.py`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py)).
It measures the baseline first, before any agent starts. So the baseline gets a
quiet machine and the candidates get a busy one.

I wrote 16 candidates for a copy of the example problem. Four do 20% less work
than the baseline. The other twelve do the same work. chi's scripted adapter
plays them back with no model and no API key, and each score is the median of
five samples. (I ran Python with `-B` to rule out
[stale bytecode](/blog/python-running-old-code-stale-pyc/).) I split the same 16 across different numbers of agents, in
shuffled order, five runs each:

| Setup | Real speedups scored slower than baseline | Runs won by a real speedup | Time per run |
|---|---|---|---|
| 1 agent | 0 of 20 | 5 of 5 | 11.0 s |
| 4 agents | 11 of 20 | 4 of 5 | 4.2 s |
| 8 agents | 18 of 20 | 2 of 5 | 4.4 s |
| 8 agents, locked benchmark | 1 of 20 | 5 of 5 | 9.7 s |
| 8 agents, locked benchmark and checks | 0 of 20 | 5 of 5 | 11.4 s |

With eight agents, three of the five runs ended with the baseline still on top.
One of the two "good" runs only worked because its baseline was also measured
during a slow moment. With four agents, one run crowned a candidate that wasn't
faster at all.

Eight agents also finished no sooner than four. The machine was already full.

There is a longer tail to this. chi stores each score under a hash of the
source and returns the stored score if an agent submits the same code again. A
candidate that had an unlucky moment keeps its bad score. And
chi's NoiseGuard, which reruns the benchmark before believing a win, only looks
at apparent winners. It never sees a real win that was scored as a loss.

## How do you make agents take turns benchmarking?

Put a file lock in front of the benchmark command. On Linux, `flock` comes with
util-linux. In a chi problem pack it's a change to one line of `problem.yaml`:

```yaml
entrypoints:
  correctness: "{python} check.py {candidate} --seed {seed}"
  benchmark: "flock -F /tmp/bench.lock {python} bench.py {candidate}"
```

Use an absolute path for the lock file. Each agent works in its own directory,
so a relative path would give each of them a private lock.

**Don't leave out `-F`.** Without it, `flock` starts your benchmark as a child
process. If the harness kills `flock` on a timeout, the child survives and keeps
holding the lock. I tried it with a benchmark that hangs and a one-second
timeout:

| Command | Could the next benchmark start? |
|---|---|
| `flock` | **no**, still blocked two seconds later |
| `flock -F` | yes, immediately |

With `-F`, `flock` is
[replaced by your command](https://man7.org/linux/man-pages/man1/flock.1.html),
so killing one kills the other. This is a cousin of
[timeouts that leave child processes running](/blog/python-subprocess-timeout-child-processes/).

**Raise the timeout.** The time spent waiting for the lock counts against
`timeout_seconds`. With eight agents, allow for at least eight benchmark runs.
Otherwise a candidate can time out while standing in line, and chi
[won't retry it](/blog/flaky-benchmark-timeout-agent-loop/).

**Lock the correctness checks too if they're heavy.** They load the CPU while
someone else is being timed. In my runs this made little difference, and it
cost about 1.7 seconds per run.

## When is the lock not enough?

- **Agents do other work.** A compile, a test suite, or an agent running
  `python bench.py` by hand in its own shell doesn't take the lock.
- **Sandboxed evaluation.** If each benchmark runs in its own container, `/tmp` is
  private to that container and so is the lock. Lock outside the container, or on
  a shared mount.
- **Other people's work.** In two of the five fully locked runs, the baseline
  itself came out near 65 to 70 ms instead of 41. All twelve no-change candidates
  then looked more than 5% faster. Nothing in chi was running at the time, so I
  blame the VM host. Rerun the baseline at the end, and distrust the run if it
  moved.
- **Long benchmarks.** One at a time means a queue. If each run takes ten
  minutes, eight agents spend most of their time waiting. At that point, give the
  benchmark its own machine, or use fewer agents.

My test is also close to the worst case. Scripted agents don't think, so they
benchmark back to back. Real agents spend time waiting on a model between
benchmarks and will collide less often. That means fewer bad scores, but they
will be harder to spot. I haven't measured how often it happens with live
agents.

## Where chi falls short

chi has no built-in benchmark lock, and it doesn't warn you when agents overlap.
The example problems ship without one, so the "4 agents" and "8 agents" rows are
what you get by default. It stores the spread of the five samples, but doesn't
use it to flag a score taken under load. Other known gaps are in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md),
and [how a noisy benchmark hides real improvements](/blog/noisy-benchmark-hides-real-improvements/)
covers the same failure when the noise is random.

To try the lock on something small, run
[a first autoresearch loop with no API key](/blog/first-autoresearch-loop-no-api-key/),
then add `flock -F` to its `problem.yaml`, and a second agent with its own
candidates to the fleet file.
