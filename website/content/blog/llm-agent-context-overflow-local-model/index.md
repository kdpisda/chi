---
title: "LLM Agent Context Window Overflow on a Local Model: What Breaks"
description: "Context window overflow on a local model fails silently in an LLM agent loop. What Ollama drops, why the harness guard stays off, and the settings that help."
date: 2026-12-21T02:34:55Z
draft: false
category: "Guide"
tags: ["coding agents", "local llm", "ollama", "litellm", "loop reliability"]
toc: true
newsletter:
  subject: "The context guard that never ran on my local model"
  preheader: "No error, no warning. Ollama drops the oldest messages and the loop keeps going."
  body: |
    I traced what happens when a tools-in-a-loop coding agent runs on a local Ollama model and its prompt outgrows the context window. Nothing fails. Ollama quietly drops the oldest messages, and the token count it reports back can never go past the window.

    That matters if you run agent loops on local models to save money. The harness can't see the overflow, and in chi 0.2.0 the 80% context guard doesn't run at all for `ollama_chat/*` model names, because the model registry it reads from has no context size for them.

    The post shows the source lines on both sides, a $0 scripted run comparing a local name with a hosted one, and the server setting that helps most today. [Read the post](https://getchi.dev/blog/llm-agent-context-overflow-local-model/).
---

You point your coding-agent loop at a local model to stop paying per token. It
runs and costs $0. Partway through an iteration, the model stops seeing the
instruction you gave it and the tool results it already got, because those
messages are gone. Nothing in the logs says so.

That's context window overflow on a local model, and with an LLM agent the
failure is quiet on both sides. Ollama doesn't return an error when the prompt
is longer than its context window. It drops the oldest messages and answers
anyway. The harness, which might have stopped the iteration before that point,
often can't, because it doesn't know how big the window is. Here is what each
side does, traced through Ollama's source, litellm and my own harness, chi. At
the end are the settings that help today.

## What does Ollama do when a prompt is longer than the context window?

It truncates from the front. By default, Ollama's `/api/chat` handler drops
whole messages, oldest first, until the rendered prompt fits in `num_ctx`. It
always keeps the system messages and the latest message. The code is
[`chatPrompt` in `server/prompt.go`](https://github.com/ollama/ollama/blob/8a71c43b48a2f3adc89651b62d0ee95060f08cea/server/prompt.go)
(I read it at commit `8a71c43`, December 2026):

```go
if truncate {
    // Start with all messages and remove from the front until it fits in context
    for i := 0; i <= lastMsgIdx; i++ {
        ...
        if ctxLen <= opts.NumCtx {
            currMsgIdx = i
            break
        }
```

Truncation is on unless the request explicitly sets `"truncate": false`
(`truncate := req.Truncate == nil || *req.Truncate` in `server/routes.go`).
When it happens, the only trace is a `slog.Debug` line, which a server at the
default log level doesn't print.

How big is `num_ctx`? Ollama's
[context length docs](https://docs.ollama.com/context-length) (as of December
2026) say the default depends on VRAM: 4k tokens under 24 GiB, 32k from 24 to
48 GiB, and 256k at 48 GiB or more. The same page recommends at least 64000
tokens for agents and coding tools. On a laptop GPU you start at 4k, and a
tools-in-a-loop agent adds a message for every tool call and every result.

## What does litellm send to Ollama?

Nothing that changes either default. I pointed `litellm.completion` (1.91.4,
the version in chi's lockfile) with model `ollama_chat/qwen2.5-coder:7b` at a
small local HTTP stub instead of a real Ollama server, and printed the request
it received:

```text
path: /api/chat
request keys: ['messages', 'model', 'options', 'stream']
truncate in body: False | options: {}
usage.prompt_tokens: 4096
cost: 0.0
```

There's no `num_ctx` in `options` and no `truncate` field, so the server
defaults apply. litellm fills `usage.prompt_tokens` from Ollama's
`prompt_eval_count`. That is the count of what Ollama evaluated, which comes
after truncation. So the token count your harness gets back can't show you the
messages that were dropped, and it can't climb past the window.

## How does an agent harness guard against context overflow?

One approach is to measure each call's prompt size against the model's context
limit and stop before the window fills. In chi, the tools-in-a-loop
coder ends the iteration at 80% fill. The next iteration starts from a fresh
seed context built from the run's store instead of the chat history
([`chi/agents/litellm_loop.py`](https://github.com/kdpisda/chi/blob/main/chi/agents/litellm_loop.py),
lines 71 and 125-131):

```python
CONTEXT_GUARD = 0.8  # stop the iteration when the prompt passes this fill ratio
...
if limit:
    context_pct = 100.0 * result.tokens_in / limit
    if result.tokens_in >= self.CONTEXT_GUARD * limit:
        note = f"context guard at {context_pct:.0f}% — fresh context next iteration"
        break
```

That fresh start is chi's answer to context rot: the agent's memory lives in
the store, not in the chat history, which I covered in
[shared memory vs message passing](/blog/multi-agent-shared-memory-vs-message-passing/).
The catch is the `if limit:` line. The limit comes from an explicit override,
or else from litellm's static model map (lines 80-91):

```python
info = litellm.model_cost.get(self.model) or {}
limit = info.get("max_input_tokens") or info.get("max_tokens")
```

Here is what that lookup returns today for a few model names, with the map
bundled in litellm 1.91.4:

| Model name | Limit chi reads |
|---|---|
| `claude-sonnet-4-5` | 200000 |
| `gpt-4o` | 128000 |
| `ollama/llama3` | 8192 |
| `ollama/qwen2.5-coder:7b` | None |
| `ollama_chat/qwen2.5-coder:7b` | None |
| `ollama_chat/qwen2.5:1.5b` | None |
| `openai/my-local-model` | None |

Most local tags aren't in the map, and the `ollama_chat/` prefix, the one
litellm routes to `/api/chat`, had no context size for any tag I tried. Even
after a real completion through my stub, `litellm.model_cost` still had no
entry for the model.

There is an override, a `context_limit` argument on the adapter, but in 0.2.0
nothing sets it. `build_adapter` in
[`chi/agents/registry.py`](https://github.com/kdpisda/chi/blob/main/chi/agents/registry.py)
doesn't pass one, and the coder config has no such field. Adding
`context_limit: 8192` to a coder in `fleet.yaml` is dropped without an error:

```text
CoderCfg with context_limit: {'id': 'coder-1', 'model': 'ollama_chat/x',
  'adapter': 'litellm_loop', 'command': None, 'script': None, 'strategy': None,
  'sandbox': 'none', 'sandbox_image': None, 'sandbox_network': 'none'}
```

## What does that look like in a run?

I ran three $0 fleets through chi's real orchestrator and evaluator on
`problems/optimize_function`, with a fake `completion_fn` standing in for the
model. Every call asks to read the candidate file again, and the reported
prompt size grows with the conversation: 2,500 tokens per round for the local
name, 30,000 for the hosted one. Two iterations each:

| Fleet | Model name | What happened |
|---|---|---|
| local | `ollama_chat/qwen2.5-coder:7b` | 15 tool calls per iteration (the cap), `context_pct` null, no note |
| hosted | `gpt-4o` | guard ended each iteration after 4 calls: "context guard at 94%" |
| overflow | `gpt-4o`, call 3 raises `ContextWindowExceededError` | coder stopped, run status `failed` |

The local fleet ran to the hardcoded 15-tool-call cap (`max_tool_calls`,
line 77) every iteration. With these fake sizes, its last prompt was 37,500
tokens, nine times a 4k window. A real Ollama server would have been dropping
messages for most of that iteration, and the run's events show nothing unusual.

The hosted fleet shows a second limit worth knowing. The guard checks the
prompt *after* the call returns. The third call was at 90,000 tokens (70% of
128k), so it continued. The fourth was at 120,000, so the guard fired at 94%,
after that call was already sent. One large tool result, say a `read_file` on a
big file, can push the next prompt past 100% in a single step. A hosted
provider then raises an error, and chi treats an exception from an iteration as
that coder failing
([`chi/orchestrator/loop.py`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py),
lines 229-233). In my single-coder fleet, that ended the run with status
`failed` and the baseline as champion.

## How do you keep a local model's context from overflowing today?

None of these are a fix, but together they cover most of the gap on chi 0.2.0.

**1. Raise the server's context length.** This is the setting that helps most,
because the defaults are where truncation starts. Per Ollama's docs:

```sh
OLLAMA_CONTEXT_LENGTH=65536 ollama serve
```

Then run `ollama ps` and check the `PROCESSOR` column. If the bigger context
pushed the model partly onto the CPU, each call gets much slower, and the
iteration timeout (`iteration_timeout_seconds`, default 600) can start ending
iterations instead.

**2. Count what's in the system prompt.** chi's coder system prompt embeds the
full candidate source, the dead-ends list and the steering text
(`SYSTEM_PROMPT` in `litellm_loop.py`). Ollama never drops system messages, so
that block takes up room for the whole iteration. A 4k window minus a
large candidate file leaves very little for tool results.

**3. Check whether the guard ran.** After a run, look at `context_pct` on each
iteration:

```sh
sqlite3 runs/<run-id>/chi.db "SELECT agent_id,
  json_extract(payload_json, '$.iteration'),
  json_extract(payload_json, '$.context_pct'),
  json_extract(payload_json, '$.note')
  FROM events WHERE type = 'ITERATION_COMPLETE'"
```

A null `context_pct` means the coder ran with no context guard. On my local
fleet, both iterations had a null `context_pct` and an empty note.

**4. Bound the run by iterations, not dollars.** An unpriced model reports
$0 per call (`_cost_of` in
[`chi/providers/llm.py`](https://github.com/kdpisda/chi/blob/main/chi/providers/llm.py)
treats a pricing error as free), so `budgets.total_usd` never stops a local
run. `policies.max_iterations` does. The
[cost-ceiling post](/blog/limit-llm-api-cost-coding-agents/) covers the dollar
side for hosted models.

## Where this falls short

- **I didn't run a real local model for this post.** The Ollama behavior comes
  from reading its source at one commit, and the litellm request comes from a
  stub server. Ollama changes quickly, so check `server/prompt.go` on the
  version you run.
- **Even a configured limit would need to match the server.** Because Ollama
  reports the post-truncation count, a `context_limit` set to the model card's
  trained context (say 32k) on a server running at 4k would never reach 80%.
  The number that matters is the server's `num_ctx`.
- **There's no config knob in chi 0.2.0.** Passing `context_limit` through the
  coder config, and checking the prompt size *before* each call, are both
  unbuilt. Known gaps are tracked in the
  [autoresearch gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).
- **Small local models often don't call tools reliably.** That's a separate
  problem, and this post doesn't measure it.

If you want to see where the tools-in-a-loop coder fits among chi's other
adapters, and how the store-seeded fresh context works, the
[concepts page](/docs/concepts/) has the whole picture.
