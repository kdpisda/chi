---
title: "Parse Claude Code stream-json Output Without Losing Tokens"
description: "Parse Claude Code stream-json output and keep the numbers right: cached input, repeated message IDs, killed runs. A 39-line Python parser, tested."
date: 2027-01-01T02:33:20Z
draft: false
category: "Deep dive"
tags: ["coding agents", "CLI", "python", "agent loops", "cost control"]
toc: true
newsletter:
  subject: "My harness logged 24 tokens. The run used 46,024."
  preheader: "Three ways to misread claude -p output, and a short parser that avoids them."
  body: |
    I pointed the real `claude` CLI at a fake local API that reports fixed token counts, then compared what the CLI printed with what my harness stored. The harness kept 24 input tokens out of 46,024.

    If you drive `claude -p` from a script, your parser decides what you know about each run: which tools ran, what it cost, and whether it finished. Most mistakes here are quiet. Nothing crashes, and the number you log is simply wrong.

    The new post covers the three I found, including the one that makes a killed run look free, and the small Python parser I tested against the captured output. The obvious fix for the first mistake causes the opposite one.
---

You run `claude -p` from a script with `--output-format stream-json`, read the
JSON, and log tokens and cost per run. The parser takes ten minutes to write
and never crashes. The numbers can still be wrong.

Mine were. chi, my open-source harness for running coding agents against a
benchmark, stored 24 input tokens for a run that used 46,024. It also recorded
a killed run as free.

## How do you parse Claude Code stream-json output?

To parse Claude Code stream-json output, split stdout on newlines, decode each
line as one JSON object, and switch on its `type`. Four types matter for most
scripts:

| `type` | What it holds |
|---|---|
| `system` (`subtype: init`) | Session setup, including the model |
| `assistant` | Text and `tool_use` blocks, plus `usage` for that response |
| `user` | `tool_result` blocks |
| `result` | Final status, `total_cost_usd`, `usage`, `modelUsage` |

In print mode, `stream-json` also needs `--verbose`. Without it, the version I
tested exits 1 and says so.

To see only the outcome, `jq` is enough:

```sh
claude -p "run two checks" --output-format stream-json --verbose |
  jq -c 'select(.type=="result")|{subtype,is_error,num_turns,total_cost_usd}'
```

```text
{"subtype":"success","is_error":false,"num_turns":3,"total_cost_usd":0.036972}
```

Don't replace `jq` with a `grep '^{"type":"result"'`. In my capture, the
`result` line started with `"duration_api_ms"`, and `type` came much later.
JSON keys have no promised order.

## How I tested it

I ran the real CLI, Claude Code 2.1.358, on 2027-01-01. Its
`ANTHROPIC_BASE_URL` pointed at a small local server with canned replies, and
the API key was fake, so the runs cost nothing. The CLI's output format is
real. The token counts are ones I made up, which helps: I know the right
answer.

Each fake response reports 12 uncached input tokens, 3,000 written to the
cache, 20,000 read from it, and 80 output tokens. The first response asks for
two Bash calls. The second says it's done. So a full run has two responses and
2 × 23,012 = 46,024 input tokens.

## Why is `input_tokens` so low?

Because `input_tokens` leaves out cached input. Cache writes and reads have
their own fields. Here is the `usage` object from the `result` line, trimmed:

```json
{"input_tokens": 24, "cache_creation_input_tokens": 6000,
 "cache_read_input_tokens": 40000, "output_tokens": 160}
```

Claude Code uses prompt caching automatically, so in an agent loop most of the
input can land in the two cache fields. chi reads only the first one
([`json_stream.py:98-103`](https://github.com/kdpisda/chi/blob/main/chi/agents/json_stream.py#L98-L103)),
which is how it stored 24. Its cost figure was right, because that comes from
`total_cost_usd`.

Keep the three input counts separate if you care about price, since each is
billed at a different rate. Add them up if you want to know how much the model
read.

## Why does adding up assistant messages double-count?

One model response can become several `assistant` lines. My first fake response
had a text block and two tool calls, and the CLI printed three lines for it.
All three had the same message `id` and the same `usage`.

Summing input over every `assistant` line gave 92,048, twice the real total.
Counting each `id` once gives 46,024.

The `output_tokens` on those lines is no use either. Mine said 1 on every line,
while the response really reported 80. Anthropic's
[cost tracking docs](https://code.claude.com/docs/en/agent-sdk/cost-tracking)
call the per-step value a placeholder, and say to take output from the result
message.

## What happens when the run is killed?

You get no `result` line, so there is no cost to read. I made the fake server
hang on the second request and ran it through chi with a 12-second iteration
timeout. The tool calls that had already streamed were kept. The accounting
was not:

| Run | chi: input | chi: output | chi: cost | Input actually reported |
|---|---|---|---|---|
| Finished | 24 | 160 | $0.036972 | 46,024 |
| Timed out | 0 | 0 | $0.00 | at least 23,012 |

chi does note `timeout` on that iteration, but it stores the cost as 0 when it
should be "unknown". That matters because chi's director, the part that plans
rounds of work, checks its cost ceiling against the sum of those stored costs
([`round.py:62-64`](https://github.com/kdpisda/chi/blob/main/chi/director/round.py#L62-L64)).
An agent that times out every round looks free to it.

The [headless docs](https://code.claude.com/docs/en/headless) say a run stopped
with SIGTERM leaves its turn unfinished and records no result for it. They
suggest sending SIGINT first to end the turn. Python's `subprocess.run` doesn't
give you that chance, because its `timeout` goes straight to `kill()`. I
haven't tested the SIGINT route.

What you can recover is a floor. Sum input over unique message ids, and leave
output and cost as unknown.

A limit set inside the CLI is easier to account for. With `--max-turns 1`, the
process exited 1 but still printed a `result` line, with `subtype:
error_max_turns`, `is_error: true` and a cost of $0.018486. So read the result
even when the exit code isn't zero.

## A parser that gets these right

```python
import json

STEP_KEYS = ("input_tokens", "cache_creation_input_tokens", "cache_read_input_tokens")
TOTAL_KEYS = ("inputTokens", "cacheCreationInputTokens", "cacheReadInputTokens")


def read_stream(raw: str) -> dict:
    steps, tools, result, bad = {}, [], None, 0
    for line in raw.split("\n"):          # not splitlines()
        if not line.strip():
            continue
        try:
            event = json.loads(line)
        except json.JSONDecodeError:
            event = None
        if not isinstance(event, dict):
            bad += 1                      # count it, don't hide it
            continue
        if event.get("type") == "assistant":
            message = event["message"]
            if event.get("parent_tool_use_id") is None:
                steps[message["id"]] = message.get("usage") or {}   # one entry per id
            tools += [b for b in message["content"] if b.get("type") == "tool_use"]
        elif event.get("type") == "result":
            result = event                # keep the last one
    if result:                            # running totals, subagents included
        usage, keys = list((result.get("modelUsage") or {}).values()), TOTAL_KEYS
    else:                                 # killed: main-loop input only, a floor
        usage, keys = list(steps.values()), STEP_KEYS
    return {
        "complete": result is not None,
        "ok": result is not None and not result.get("is_error"),
        "subtype": result.get("subtype") if result else None,
        "cost_usd": result.get("total_cost_usd") if result else None,
        "input_tokens": sum(u.get(k) or 0 for u in usage for k in keys),
        "output_tokens": sum(u["outputTokens"] for u in usage) if result else None,
        "tool_calls": len(tools),
        "bad_lines": bad,
    }
```

Its output on my three captures:

| Capture | `complete` | `ok` | `input_tokens` | `output_tokens` | `cost_usd` |
|---|---|---|---|---|---|
| Finished | true | true | 46024 | 160 | 0.036972 |
| `--max-turns 1` | true | false | 23012 | 80 | 0.018486 |
| Killed | false | false | 23012 | None | None |

Some choices in there need a reason:

- **`modelUsage` for finished runs.** The docs say the result's `usage` excludes
  subagents, while `modelUsage` and `total_cost_usd` include them.
- **The last `result` wins.** Background work can add a second one, and its
  cost is a running total. Adding them up would count the same spend twice.
- **`is_error` decides `ok`, not `subtype`.** Per the
  [agent loop docs](https://code.claude.com/docs/en/agent-sdk/agent-loop), a
  failed API request can end with `subtype: success` and `is_error: true`.
- **`bad_lines` is counted.** chi skips undecodable lines without a trace, and
  a line holding a bare `123` crashes its parser with an `AttributeError`.
- **`split("\n")`, not `splitlines()`.** Python's
  [`splitlines()`](https://docs.python.org/3/library/stdtypes.html#str.splitlines)
  also breaks on characters such as U+2028, which JSON allows unescaped inside
  a string. Claude Code 2.1.358 escaped the two I tried (U+2028 and U+0085), so
  chi's `splitlines()` got away with it. Another CLI might not escape them.

## Where this falls short

- I tested one CLI version, and the responses came from a stub. I didn't test
  subagents, resumed sessions or multiple results. Those rules come from the
  docs as of January 2027.
- `total_cost_usd` is an estimate the client computes from a built-in price
  table. The docs say not to bill anyone from it.
- A resumed session reports the earlier runs' spend too, so summing per-run
  costs over `--resume` counts some of it twice.
- The parser wants the whole output as a string. To act on tool calls while the
  agent works, read the pipe line by line.
- chi 0.2.0 still has the token and timeout problems described here. Its budget
  cap also never sees vendor-CLI spend, which I covered in
  [how to limit LLM API cost for coding agents](/blog/limit-llm-api-cost-coding-agents/).
  Other open gaps are in the
  [gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

If your loop kills slow agents, check for leftovers as well: a
[Python subprocess timeout leaves child processes running](/blog/python-subprocess-timeout-child-processes/).

If you'd rather not write the loop around this parser yourself, chi's
[adapter table](/docs/concepts/) shows how it drives `claude`, other vendor
CLIs and plain API models in one fleet.
