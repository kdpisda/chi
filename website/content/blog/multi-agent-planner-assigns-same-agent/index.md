---
title: "Multi-Agent Planner Assigns Work to the Same Agent Every Time"
description: "Multi-agent planner assigns work to the same agent every round? A replay of chi's director, three ways to pick a target, and why picking the worst starves too."
date: 2026-12-27T02:33:00Z
draft: false
category: "Deep dive"
tags: ["director", "multi-agent", "steering", "loop reliability", "coding agents"]
toc: true
newsletter:
  subject: "10 new ideas, all for one agent"
  preheader: "The obvious fix, give it to the worst agent, does the same thing."
  body: |
    New deep dive: why a multi-agent planner can hand every new direction to the same agent, and what to pick instead.

    If you run a planner over several coding agents, the "who gets the new idea" line is one you probably wrote in a minute. Mine was one line in chi's director. In a 10-round replay of a stuck fleet, one of three coders got all 10 new directions, and each idea lasted one round before the next one replaced it.

    The surprising part was the obvious fix. Picking the agent with the worst score gave all 10 to a different agent. The post walks through the replay, the pick that spread the work, and a second problem with how the direction is addressed. [Read the post](https://getchi.dev/blog/multi-agent-planner-assigns-same-agent/).
---

You run three coding agents under a planner. When the run stalls, the planner
asks a model for a fresh idea and hands it to one agent. Ten stalled rounds
later, the same agent has received all ten ideas, and the other two have been
grinding on their opening strategy the whole time. Your multi-agent planner
assigns work to the same agent, every round, and nothing errors.

That is what chi's director does today, and the cause is a single line of
code. This post replays it, compares three ways to choose which agent gets the
new direction, and covers a second problem: the agent being addressed may not
know it is the one being addressed.

## Why does a multi-agent planner assign work to the same agent?

Because the pick has to be deterministic and nobody gave it a reason to vary.
Any stable rule with no memory, such as "first by name", "first in config
order" or "lowest score", returns the same answer while the inputs stay the
same. And a stalled run is exactly the state where the inputs stay the same.
Round after round, the rule sees the same agents with the same standing and
makes the same choice.

The fix is to give the pick memory: track when each agent last got a new
direction, and give the next one to whoever waited longest.

## Where does this happen in chi?

chi's director is the loop that runs a fleet of coding agents in rounds with no
human in it. Each round it runs a short fleet slice, builds a digest from the
run store, and classifies the round as improving, plateaued or stuck. On a
plateaued or stuck round, when a brain (an LLM CLI such as `claude -p`) is
configured, the strategist asks the brain for one kebab-case label for a
different approach and assigns it to one coder
([`chi/director/strategy.py:54-70`](https://github.com/kdpisda/chi/blob/main/chi/director/strategy.py)):

```python
label = raw.splitlines()[0].strip() if raw else ""
if label:
    weakest = sorted(strategies)[0]  # deterministic pick without per-coder scores
    strategies[weakest] = label
    lines.append(f"## New direction\n- {weakest}: try `{label}`\n")
```

`strategies` maps coder id to strategy. `sorted()` on a dict returns its keys
in alphabetical order, so `weakest` is always the coder whose id sorts first.
The variable name and the [concepts page](/docs/concepts/) both say "the
weakest coder". The comment is the accurate part: the digest the strategist
reads has no per-coder fields at all
([`chi/director/types.py:22-31`](https://github.com/kdpisda/chi/blob/main/chi/director/types.py)),
even though the concepts page says it includes per-coder progress.

I first noted this in a section of
[the post on running the loop without an LLM planner](/blog/coding-agent-loop-without-llm-planner/).
This post goes further: what the pick does over a longer stall, what the
obvious alternatives do, and where the label ends up.

## What does the replay show?

The replay drives chi's real `Director` and `Strategist` against a real SQLite
run store. The fleet slice is a stub: each round, each of three coders records
one new correct candidate that is slower than the 40.0 ms champion, so the run
never improves. The brain is a stub that answers `idea-1`, `idea-2`, and so
on. Coders are listed in fleet order as `codex`, `claude`, `gemini`. No model
calls, $0.

```text
$ uv run python replay.py 10 main
mode main rounds 10 brain calls 10
states ['round 0: plateaued', 'round 1: stuck', ... 'round 9: stuck']
new directions per coder {'codex': 0, 'claude': 10, 'gemini': 0}
last 3 lines ['- claude: try `idea-8`', '- claude: try `idea-9`', '- claude: try `idea-10`']
final per_coder_strategy {'codex': 'vectorize', 'claude': 'idea-10', 'gemini': 'algorithmic'}
```

`claude` sorts first, so `claude` got all ten. Fleet order didn't matter. At 3
rounds the split was 3/0/0, and at 30 rounds it was 30/0/0.

Two consequences follow, and the second is easy to miss:

- **Two agents never get a new direction.** `codex` and `gemini` keep their
  starting strategies for the whole stall.
- **The one agent that does get them can't finish any of them.** The
  strategist rewrites `steering.md` every round
  ([`strategy.py:77-90`](https://github.com/kdpisda/chi/blob/main/chi/director/strategy.py)),
  so `idea-1` is replaced by `idea-2` one round later. The director runs two
  iterations per round by default
  ([`chi/director/loop.py:28`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py)),
  so each idea gets at most two attempts from one agent before it disappears
  from the file.

Ten brain calls, ten ideas, and the fleet tried each of them for one round at
most.

## Would picking the agent with the worst score fix it?

That was my first instinct, and it's what "the weakest coder" suggests. The
store already has what it needs: every experiment row carries its `author`, so
"each coder's best score" is one `GROUP BY` away. I wrote that variant as a
subclass of the real `Strategist` and gave the three coders different, stable
standings (`codex` best at 41.0 ms, `gemini` worst at 41.5 ms, all behind the
champion):

```text
$ uv run python replay.py 10 worst
new directions per coder {'codex': 0, 'claude': 0, 'gemini': 10}
```

Same failure, different victim. In a stall the standings don't change, so
"worst" is just as stable as "first by name". And there's a worse reading of
it: the worst agent may be worst *because* it keeps being told to abandon what
it was doing.

## What pick spreads the work?

Least recently reassigned: remember the round in which each coder last got a
new direction and pick whoever has waited longest, breaking ties by name. In my
replay variant it's this:

```python
pick = min(strategies, key=lambda c: (self._last.get(c, -1), c))
self._last[pick] = self._n
self._n += 1
```

Same 10 stuck rounds:

```text
$ uv run python replay.py 10 rotate
new directions per coder {'codex': 3, 'claude': 4, 'gemini': 3}
final per_coder_strategy {'codex': 'idea-8', 'claude': 'idea-10', 'gemini': 'idea-9'}
```

Each coder now holds a different idea in the director's map, and each idea
stays assigned for three rounds before its coder is reassigned. That only helps
if the coders can see it, though. My variant, like the real strategist, writes
only the latest "New direction" line to `steering.md`, so `idea-8` still
vanishes from the file a round later. The steering block should list every
coder's current direction, not just the newest one.

I'd still weight the pick with scores rather than ignore them: for example, rotate among the
coders that haven't beaten the champion recently. The point is that the pick
needs some state that changes when the run doesn't.

This variant is scratch code for the replay. It is not on chi's main branch.

## Does the agent know the direction is for it?

This is the second problem, and it applies to any shared-blackboard design.
chi has one `steering.md` per run, and every coder reads all of it before each
iteration ([`chi/orchestrator/steering.py:36-49`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/steering.py)).
So all three coders see:

```text
## New direction
- claude: try `idea-10`
```

Whether a coder can tell that line is meant for it depends on the adapter:

- **CLI adapters** (`claude -p`, `codex exec`): the prompt includes the coder's
  id inside the protocol commands, such as `chi eval --run-dir ... --agent
  claude`
  ([`chi/agents/cli_subprocess.py:26-29`](https://github.com/kdpisda/chi/blob/main/chi/agents/cli_subprocess.py)).
  A careful model can connect the two. Nothing tells it to.
- **The `litellm_loop` adapter**: the system prompt has no agent id anywhere
  ([`chi/agents/litellm_loop.py:44-64`](https://github.com/kdpisda/chi/blob/main/chi/agents/litellm_loop.py)).
  A coder reading "claude: try idea-10" has no way to know whether it is
  `claude`.

The label also never becomes the coder's task. Each slice builds the task from
the problem's strategy list or the coder's config, not from the director's map
([`chi/orchestrator/loop.py:412-416`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py),
[`chi/config.py:132-136`](https://github.com/kdpisda/chi/blob/main/chi/config.py)).
So that one line in a shared file is the whole delivery mechanism.

I haven't measured how often a model follows a direction addressed to a
different name, so I won't guess. If you build a planner like this, the safer
design is to address the agent in its own prompt ("You are `claude`. Your
direction: ...") rather than rely on it finding its name in a shared list.

## Where this falls short

- **The replay is a stub fleet.** The director, strategist, digest and store
  are chi's real code. The coders and the brain are scripted, so the replay
  shows who gets told what, not what real models do with it.
- **One coder means no problem.** The example fleet in
  [getting started](/docs/getting-started/) has a single coder, `c1`, and
  the pick is trivially right there. This bites fleets of two or more.
- **There's a workaround today.** Name the coder you'd most like to see churn
  so it sorts first, or steer the others yourself;
  [steering a running agent](/blog/steer-autonomous-coding-agent-mid-run/)
  covers how a typed directive survives the director's rewrites.
- **The strategist reasons over thin data generally.** Experiments store no
  per-run hypothesis, so the director can't see what each agent believed it
  was testing. That's gap 4 in the
  [autoresearch gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

On main as of today, the pick is still `sorted(strategies)[0]`. A rotating
pick, a steering block that lists every coder's direction, and a per-agent
address are all small changes. None of them has landed yet.

If you're running a fleet under the director, the
[director section of the concepts page](/docs/concepts/) explains the round
cycle this pick sits in, and what you can steer by hand while it runs.
