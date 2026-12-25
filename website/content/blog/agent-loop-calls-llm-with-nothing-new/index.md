---
title: "When an Agent Loop Calls the LLM Repeatedly With Nothing New"
description: "Your agent loop calls the LLM repeatedly with nothing new to say? Why a loop with no idle path does that, a replay of chi's old loop, and the 10-line fix."
date: 2026-12-25T02:34:59Z
draft: false
category: "Deep dive"
tags: ["director", "loop reliability", "llm cost", "autoresearch", "coding agents"]
toc: true
newsletter:
  subject: "20,001 planner calls in six seconds"
  preheader: "Nothing was wrong with the planner. The loop had no way to wait."
  body: |
    New deep dive: why an agent loop calls the LLM over and over when nothing has changed, and how I stopped chi's director doing it.

    If you run a planner on top of coding agents, the pattern is easy to build by accident. The loop asks the model what to do after every round, whether or not the round produced anything. That works while each round takes minutes. Once a round comes back instantly, say because every agent is erroring out, the model's own latency is the only thing slowing the loop down.

    I replayed the old loop against the current one this week, with a stub planner that answers instantly. In six seconds the old loop made 20,001 planner calls. The current one made one. The fix is about ten lines, and the post also covers why a dollar cap wouldn't have caught it. [Read the post](https://getchi.dev/blog/agent-loop-calls-llm-with-nothing-new/).
---

Your agent loop has a planner on top: after each round, a model reads the
results and says what to try next. One night the agents stop producing anything,
and the agent loop calls the LLM repeatedly with nothing new to tell it, as
fast as the model can answer. Nothing crashes, and every call counts against your API bill or plan limits.

I shipped that bug in chi's director, and the fix is small enough to copy into
any loop. This post replays the broken loop against the fixed one, shows the
ten lines that changed, and covers where the fix still leaves gaps.

## Why does an agent loop call the LLM repeatedly with nothing new?

Because the loop has no idle path. Every pass through it ends with a planner
call, whether or not the round produced new information. While each round takes
minutes, nobody notices. When a round returns instantly, the loop's speed is
set by the planner's latency alone, and it asks the model the same question
again and again.

The fix has two parts. Call the planner only when something it would read has
changed. When a round produced nothing, wait before running the next one.

## What did the bug look like in chi?

chi's director is the loop that runs a fleet of coding agents in rounds without
a human. Each round it runs a short fleet slice, builds a digest from the run
store (champion score, dead approach classes), classifies the round as
improving, plateaued or stuck, and then asks the strategist what to change.
On a stuck round it calls the researcher first. Those are the two "brain"
calls: the researcher on stuck rounds, and the strategist on plateaued or
stuck rounds when a brain is configured
([`chi/director/strategy.py:54`](https://github.com/kdpisda/chi/blob/main/chi/director/strategy.py)).
Each one shells out to the vendor CLI you
configured, `claude -p <prompt>` or `codex exec <prompt>`
([`chi/session/operator.py:475-485`](https://github.com/kdpisda/chi/blob/main/chi/session/operator.py)).

Before commit `10fa142` (July 2026), the end of the round looked like this:

```python
findings = ""
if state == DirectorState.STUCK and self._researcher is not None:
    findings = self._researcher.research(digest.champion_score or 0.0,
                                         digest.dead_classes)
update = self._strategist.plan(digest, state, self._strategies, findings)
self._strategist.apply(update)
```

No condition on whether the round did anything, and no wait before the next
`while` pass. An end-to-end smoke test on a fast, cached problem found it. The
commit message says the loop "spun 26+ rounds in 6s, calling the
strategy/research brain every round for zero new info." The case I cared about
was worse than a fast problem. If every coder errors out on launch (a broken CLI
install, say), each fleet slice returns almost at once with nothing
benchmarked.

## How many calls does the old loop make on a stalled fleet?

I replayed it on 2026-12-25. I fetched `chi/director/loop.py` at the commit
before the fix (`ed1b17b`) and ran both versions against current chi modules:
the real `Strategist` and `Researcher`, a real run store seeded with one
baseline result at 636, and two coders with strategies. Two things were
stubbed. The round runner returns instantly with zero new benchmarks, which
stands in for a fleet whose coders all fail on launch. The brain function
counts its calls and returns a fixed label, with either no delay or a 1-second
sleep standing in for a CLI round trip.

| Loop | Window | Brain delay | Rounds | Strategist calls | Researcher calls |
|---|---|---|---|---|---|
| before `10fa142` | 6 s | none | 10,001 | 10,001 | 10,000 |
| current `main` | 6 s | none | 2 | 1 | 0 |
| before `10fa142` | 30 s | 1 s | 16 | 16 | 15 |
| current `main` | 30 s | 1 s | 6 | 1 | 0 |

The no-delay rows are an upper bound, since no real CLI answers that fast. The
round count also varies with the machine. An earlier run the same day, with a
counting stub in place of the real strategist, got 17,393 rounds in 6 seconds. The 1-second rows are
the realistic shape: the old loop makes a brain call about every second, for as
long as nobody stops it. Every round after the first was classified `stuck`, so
each round paid for two calls, research plus strategy.

The current loop makes one strategist call, on the first round, and then wakes
every 5 seconds to record a round and go back to sleep.

## What changed in the loop?

Two things, both in
[`chi/director/loop.py`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py).
First, the brain runs only when the round produced new information (lines
127-137):

```python
key = (digest.best_score, tuple(digest.dead_classes))
changed = result.benchmarks_run > 0 or key != last_key
last_key = key
findings = ""
if changed:
    if state == DirectorState.STUCK and self._researcher is not None:
        findings = self._researcher.research(digest.champion_score or 0.0,
                                             digest.dead_classes)
    update = self._strategist.plan(digest, state, self._strategies, findings)
    self._strategist.apply(update)
```

"New information" means at least one new candidate was evaluated this round, or
the best score moved, or the list of dead approach classes changed.
`benchmarks_run` is the number of new rows in the experiments table, and a row
is keyed by the candidate's code hash
([`chi/director/round.py:52-68`](https://github.com/kdpisda/chi/blob/main/chi/director/round.py)).
A coder that resubmits a file it already submitted doesn't count.

Second, a round that evaluated nothing waits before the next one (lines
193-194):

```python
if result.benchmarks_run == 0 and self._idle_sleep > 0:
    stop_event.wait(self._idle_sleep)
```

`idle_sleep_seconds` defaults to 5. The wait is on the same `threading.Event`
that `/stop` sets, so stopping the director doesn't have to sit out the pause.

One thing didn't change on purpose. The director still writes a
`DIRECTOR_ROUND` event every round, quiet or not. That's the liveness signal.
If the director only logged when it spent money, a stalled run and a dead
process would look the same from the outside.

## Why wouldn't a cost ceiling catch this?

chi's director can stop itself at a dollar cap. The cap compares
`cumulative_cost`, which the loop adds up from `RoundResult.cost_usd`
(`loop.py:183`), and the round runner reads that from cost recorded on events
in the run store (`round.py:62-64`). That sum has its own problem, covered in
[why an agent loop's cost ceiling stops early](/blog/agent-loop-cost-ceiling-stops-early/).
The fleet's coders record their spend there. The brain doesn't. It runs a CLI subprocess and keeps its stdout, and
nothing writes down what the call cost. In the replay above, `cumulative_cost`
stayed at $0.00 through all 20,001 brain calls.

So the cap in chi measures the fleet, not the planner. Whatever the planner
costs lands on your CLI plan or API account without chi seeing it. That's worth
checking in your own loop too: if the planner's spend isn't in the number your
budget guard reads, the guard can't stop a planner storm.

## How do I add an idle path to my own loop?

The pattern doesn't depend on chi. Here it is with the director's specifics
taken out:

```python
import threading

def control_loop(run_round, snapshot, plan, stop: threading.Event,
                 idle_seconds: float = 5.0) -> None:
    last_key = None
    while not stop.is_set():
        new_work = run_round()           # how many new results this round produced
        key = snapshot()                 # e.g. (best_score, tuple(dead_ends))
        if new_work > 0 or key != last_key:
            plan(key)                    # the paid model call
        last_key = key
        if new_work == 0:
            stop.wait(idle_seconds)      # back off; returns early on stop
```

I ran it for 3 seconds with a `run_round` that always returns 0, a constant
snapshot and `idle_seconds=0.5`: 6 rounds, 1 `plan` call.

What to put in the snapshot is the real design decision. Use exactly what the
planner reads. If the key leaves out something the planner reacts to, the loop
will miss real changes. If the key includes something that changes every
round, like a timestamp or a running counter, the gate never closes. chi's key
is the best score and the dead classes. It leaves out near misses, and
`benchmarks_run > 0` covers most of what would otherwise slip through.

Use an interruptible wait (`Event.wait`, not `time.sleep`). Otherwise a stop
request waits out the full pause.

## Where this falls short

- **A dead fleet stays dead.** The gate stops the call storm, but it doesn't
  revive anything. With a scored baseline in the store and every coder failing,
  the current director wakes every 5 seconds, records a stuck round and never
  calls the researcher again. The dead-eval halt only fires when no candidate
  has a score at all (`loop.py:164-174`), and the target and cost stops can't
  trip at $0. It runs until you `/stop` it. The tell is a run of `round N:
  stuck` lines with the benchmark total not moving.
- **Any new candidate counts as news.** A round where a coder submits a new
  candidate that fails correctness still sets `benchmarks_run > 0` and buys a
  brain call. That's on purpose, since a failure is information, but a fleet
  that churns out broken candidates still pays for a planner call every round.
- **The pause isn't configurable from a session.** `idle_sleep_seconds` is a
  constructor argument, and the session's director runner doesn't pass it
  ([`chi/session/director_runner.py:139-147`](https://github.com/kdpisda/chi/blob/main/chi/session/director_runner.py)),
  so it's always 5 seconds there.
- **This was a replay, not a live run.** The round runner and the brain were
  stubs. I didn't measure a real CLI's latency or what a storm would cost on a
  given plan, so I won't put a dollar figure on it.

Planner cost tracking and other open director work are listed in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).
If you're deciding whether you need a planner at all, I ran the director with
no brain, a stub brain and a failing one in [coding agent loop without an LLM
planner](/blog/coding-agent-loop-without-llm-planner/). How the director decides
a round is stuck is covered in [detecting a plateau without an
LLM](/blog/detect-agent-loop-plateau-rules/).

## Next step

The director, its round states and how `/stop` works are on the
[concepts page](/docs/concepts/). It's the page to read before you leave a
director running on a problem of your own.
