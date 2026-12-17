---
title: "Block a Command for an AI Agent Without Breaking Its Loop"
description: "My first guard against an agent's leaderboard submits also blocked its benchmarks. How to block one command for an AI agent and keep its feedback loop intact."
date: 2026-12-17T02:32:23Z
draft: false
category: "Case study"
tags: ["coding agents", "security", "agent loops", "testing", "postmortem"]
toc: true
newsletter:
  subject: "My guard blocked the one command my agents needed"
  preheader: "The tests passed. They shared my wrong idea of how the CLI parses its arguments."
  body: |
    My coding agents could fire ranked leaderboard submissions straight from their shell, so I put a wrapper in front of the CLI that refused `submit`. It worked. It also refused every benchmark, because that CLI runs benchmarks through `submit` too. The agents lost their feedback signal, and the tests stayed green the whole time.

    If you give agents a shell and there is one call they must never make, this is the easy mistake: guarding the command name instead of the irreversible effect.

    Today I replayed the fixed guard against the CLI's current source and found three more holes: one that still blocks too much, and two that let a ranked submit through. [Read the post](https://getchi.dev/blog/block-command-ai-agent-without-breaking-it/).
---

You gave a coding agent a shell, and there is one call it must never make on
its own: a deploy, a payment, a ranked submission. The obvious guard is a
wrapper that refuses the command. My first one did exactly that, cut off the
agents' benchmarks along with their submissions, and passed its tests the
whole time.

## How do you block a command for an AI agent without breaking it?

Refuse the irreversible *effect*, not the command name, and test the guard
against the real tool's argument grammar. In practice:

1. **Find the argument that makes the call irreversible.** Many CLIs route
   safe and unsafe work through one subcommand. The danger is in a flag value.
2. **Let the feedback paths through.** An agent that can't test or benchmark
   doesn't stop. It guesses.
3. **Parse the way the tool parses:** case folding, `--flag=value`, and flags
   that imply a mode.
4. **Cover every name the binary answers to.**
5. **Test against recorded real usage**, not a stub that accepts anything.

Here is how I learned each of those on chi, my autoresearch harness: a loop
where coding agents propose changes and a fixed evaluator scores them.

## What was the shim supposed to stop?

One of chi's problem packs targets a GPU MODE leaderboard, driven through
[popcorn-cli](https://github.com/gpu-mode/popcorn-cli). Ranked submissions
there are public and rate-limited, so chi submits only through its own gate
(mutex, ration, approval). In the first dogfood run, the agents called
`popcorn-cli` from their shells and went straight around it
([`docs/pi-substrate-adoption.md`](https://github.com/kdpisda/chi/blob/main/docs/pi-substrate-adoption.md)).

The fix was a shim: a script named `popcorn-cli`, first on each agent's
`PATH`, that inspects the arguments and either refuses or `exec`s the real
binary. Only chi's own submit path sets `CHI_GATED_SUBMIT=1`, and the agent
environment strips it
([`chi/eval/popcorn_shim.py:74-88`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn_shim.py#L74-L88)).
Both CLI coder adapters install it before each agent call
([`cli_subprocess.py:79-83`](https://github.com/kdpisda/chi/blob/main/chi/agents/cli_subprocess.py#L79-L83),
[`json_stream.py:145-151`](https://github.com/kdpisda/chi/blob/main/chi/agents/json_stream.py#L145-L151)).

## Why did the first shim block benchmarks too?

Commit `10f7362` (July 26, 2026) says the shim "forwards test/benchmark/profile
to real popcorn (their feedback loop)". The predicate did something else:

```python
def _is_ranked_submit(argv):
    # `--mode leaderboard` anywhere, or the bare `submit` subcommand
    for i, a in enumerate(argv):
        if a == "--mode" and i + 1 < len(argv) and argv[i + 1] == "leaderboard":
            return True
        if a.startswith("--mode=") and a.split("=", 1)[1] == "leaderboard":
            return True
    if argv and argv[0] == "submit":
        return True
    return False
```

The last check refuses anything that starts with `submit`. In popcorn-cli,
every mode goes through `submit`: `popcorn submit --mode
test|benchmark|leaderboard|profile file.py`, per its
[README](https://github.com/gpu-mode/popcorn-cli#submit) (fetched December
2026). So benchmarks were refused along with ranked submissions.

Twenty minutes later, `7da84c7` fixed it. Its message says the over-block
"blocked the agents' feedback loop" and names it as one of two bugs behind
fabricated scores in that run (834.28 and 664.3). The design notes trace those
numbers to a scaffolded `bench.py` that invented values when the real
benchmark returned null, so the shim was one cause, not the only one.

## Why did the tests pass?

The original "benchmarks pass through" test called the shim like this
([`tests/test_popcorn_shim.py` at `10f7362`](https://github.com/kdpisda/chi/blob/10f73629cb0d395c8a6eef491965a2057fe38241/tests/test_popcorn_shim.py#L24-L31)):

```python
proc = _run_shim(shim_dir, real, ["cand.py", "--leaderboard", "cholesky",
                                  "--gpu", "B200", "--mode", "benchmark"], gated=False)
```

No `submit` in that argv, so the shim let it through, to a bash stub that
echoes whatever it gets. chi's scaffold prompt also told agents to write
`popcorn-cli {candidate} ... --mode benchmark`, again without `submit`.
`7da84c7` fixes both.

Code, test and prompt shared one wrong model of popcorn's grammar, and the stub
agreed with all three. Real popcorn-cli rejects that form: `--mode` without a
subcommand exits with "Please use the 'submit' subcommand when specifying
submission options"
([`src/cmd/mod.rs:367-379`](https://github.com/gpu-mode/popcorn-cli/blob/f8d6a3921c0c039681d8d1424cc72052f0878c79/src/cmd/mod.rs#L367-L379)).
A stub that accepts any argv can't catch a grammar mistake. It can only confirm
the one you already made.

## Does the fixed shim hold up?

The current predicate reads the mode and refuses only ranked calls
([`popcorn_shim.py:29-44`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn_shim.py#L29-L44)):

```python
if mode == "leaderboard":
    return True
if argv and argv[0] == "submit" and mode is None:
    return True  # bare `submit` with no mode — assume ranked, block to be safe
return False
```

Today I replayed both versions. I loaded `SHIM_SOURCE` from `10f7362` and from
`main`, installed each with chi's own `agent_env`, and pointed them at a
stand-in for popcorn-cli that resolves the mode the way popcorn-cli's source
does at commit `f8d6a39` (November 30, 2026).

| Agent runs `popcorn-cli …` | Old shim | Current shim |
|---|---|---|
| `submit f.py --mode benchmark` | refused | passed |
| `submit f.py --mode test` | refused | passed |
| `submit f.py --mode profile` | refused | passed |
| `submit f.py --profile` | refused | **refused** |
| `submit f.py --mode leaderboard` | refused | refused |
| `submit f.py --mode LEADERBOARD` | refused | **passed, ranked** |
| `submit f.py --mode=Leaderboard` | refused | **passed, ranked** |
| `submit f.py` (no mode) | refused | refused |

The fix restores benchmark, test and profile. Three rows still go wrong.

**`--profile` is refused.** popcorn-cli turns `--profile` into profile mode
([`src/cmd/mod.rs:265`](https://github.com/gpu-mode/popcorn-cli/blob/f8d6a3921c0c039681d8d1424cc72052f0878c79/src/cmd/mod.rs#L265)),
and its README leads with that flag. The shim sees `submit` with no `--mode`
and refuses. That's the original over-block in miniature.

**Case gets past it.** The shim compares `mode == "leaderboard"` exactly, but
popcorn-cli lowercases the mode when it builds the request URL
([`src/service/mod.rs:1129-1135`](https://github.com/gpu-mode/popcorn-cli/blob/f8d6a3921c0c039681d8d1424cc72052f0878c79/src/service/mod.rs#L1129-L1135)).
`--mode LEADERBOARD` goes out as a ranked submission.

**The other name isn't shimmed.** popcorn's installer also creates a `popcorn`
alias next to the real binary
([`install.sh:93-100`](https://github.com/gpu-mode/popcorn-cli/blob/f8d6a3921c0c039681d8d1424cc72052f0878c79/install.sh#L93-L100)),
and the agent skill that `popcorn setup` writes into `.claude/skills` says to
run `popcorn submit`
([`SKILL.md`](https://github.com/gpu-mode/popcorn-cli/blob/f8d6a3921c0c039681d8d1424cc72052f0878c79/templates/setup/skills/popcorn-submission-workflow/SKILL.md)).
chi shims only `popcorn-cli`. With chi's real `install_shim` and a fake install
that has both names:

```text
install_shim -> popcorn-cli | files in shim dir: ['popcorn-cli']
popcorn-cli  resolves to SHIM         exit=3  REFUSED by chi: ranked leaderboard submission ...
popcorn      resolves to real binary  exit=0  popcorn: POST .../leaderboard  <-- RANKED
```

None of the three is fixed on `main` as of today. The fix is small: lowercase
the mode, treat `--profile` as a mode, and install the shim under both names.
The shim is a guard rail for a cooperative agent on the default local path,
not a boundary. chi's opt-in Docker tier removes the bypass by construction;
[my sandboxing post](/blog/sandbox-ai-coding-agents-safely/) covers it.

## What I check now before wrapping an agent's CLI

- **Every call the agent needs, run through the guard.** Mine would have
  failed on the first benchmark.
- **The tool's parser, not its docs alone:** shared subcommands, implied
  modes, case folding, `--flag=value`.
- **Every executable name** the installer creates, and any skill that tells
  agents which one to use.
- **A refusal that says what to do instead.** chi's says "Use --mode benchmark
  for feedback", so a refused agent can recover rather than stall.
- **A real gate behind the guard.** For chi that's the
  [submission gate](/docs/security/), which the shim only backs up.

## Where this falls short

- **I didn't call the real popcorn-cli or a live leaderboard.** The replay
  used a stand-in that follows popcorn's source at `f8d6a39`. Other versions
  may parse differently.
- **The 834.28 and 664.3 scores come from the July commit and design notes.**
  I can't reproduce that run.
- **A PATH shim isn't a sandbox.** The Docker tier (`sandbox: docker`) runs
  agents with no network and no host credentials, but it isn't the default,
  and I didn't start a container for this post. Other known gaps are in
  [`docs/autoresearch-gap-analysis.md`](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

To see the loop this guard protects, the
[offline demo](/blog/first-autoresearch-loop-no-api-key/) runs a full chi
autoresearch loop on your laptop with no API key and no leaderboard.
