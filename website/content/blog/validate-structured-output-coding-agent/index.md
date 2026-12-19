---
title: "Validate Structured Output From a Coding Agent: Beyond Non-Empty"
description: "My harness accepted \"trust me\" as evidence from a coding agent. How to validate structured agent output in three layers: parse, shape, and provenance."
date: 2026-12-19T02:33:56Z
draft: false
category: "Deep dive"
tags: ["coding agents", "evaluation integrity", "loop reliability", "python", "multi-agent"]
toc: true
newsletter:
  subject: "My harness took \"trust me\" as measured evidence"
  preheader: "A non-empty check stops the lazy answer. It doesn't stop the wrong one."
  body: |
    chi asks its coding agents for evidence before they can rule out an approach. I tested what "evidence" means to the code, today, on a fresh offline run. A JSON string reading "trust me" passes. So does `true`.

    That matters more than it looks. No prompt or director rule reads the evidence, yet two such entries in one class mark that idea as a hard block for the director and push the run into its stuck state.

    The post walks through the check, why the tool schema can't catch it, and a short validator that checks shape and then checks the claim against the run's own records. [Read the post](https://getchi.dev/blog/validate-structured-output-coding-agent/).
---

You asked a coding agent to hand back something structured: a JSON blob, a
tool call, a "here's my evidence" field. You check that it's there and move on.
Then a downstream step acts on it, and nothing ever checked that it meant
anything. I found this in my own harness, in a check whose docstring says
"Evidence is mandatory".

## How do you validate structured output from a coding agent?

Check it in three layers, in order, and reject at the first failure:

1. **Parse.** Is it valid JSON (or whatever the format is)? A parse error is
   a rejection with a message the agent can act on, not a crash.
2. **Shape.** Does it match a schema: the right type at the top level,
   required keys present, no unknown keys, numbers that are numbers and are
   finite? Use strict mode, so `"35.19"` is not silently coerced to a float.
3. **Provenance.** Does every claim point at something *you* recorded, and
   does it agree with your record? If the agent says "experiment X scored
   35.19", look up experiment X.

"Non-empty" is none of these. It is a truthiness test: it asks whether
Python's `bool()` is true for the parsed value, which rejects `{}` and `0` and
lets almost everything else through.

## What did "evidence is mandatory" actually check?

chi is my autoresearch harness: it runs coding agents in a loop that edits a
candidate, evaluates it, and keeps the best. Agents can record a dead end, a
ruled-out approach, so the rest of the fleet stops retrying it. The
[negative-results ledger](/docs/concepts/#the-negative-results-ledger) that
stores them, and why it needs evidence at all, are covered in
[an earlier post](/blog/multi-agent-system-repeats-failed-approaches/). This
one is about the check itself. Here it is, from
[`chi/cli.py:298-318`](https://github.com/kdpisda/chi/blob/main/chi/cli.py):

```python
"""Record a ruled-out approach. Evidence is mandatory — no prose-only dead ends."""
evidence = json.loads(evidence_json) if evidence_json else {}
if not evidence:
    typer.echo("REJECTED: dead-end entries require non-empty --evidence-json")
    raise typer.Exit(1)
```

I ran `chi run examples/offline.yaml` on getchi 0.2.0 (main at `4715297`,
December 19, 2026), copied the finished run directory, and fed `chi deadend`
a range of `--evidence-json` values:

| `--evidence-json` | Result |
|---|---|
| `''`, `{}`, `[]`, `""`, `0`, `false`, `null` | `REJECTED`, exit 1 |
| `not json` | `JSONDecodeError` traceback, exit 1 |
| `"trust me"` | accepted, `n_a842ad90` |
| `true` | accepted |
| `1` | accepted |
| `[0]` | accepted |
| `{"seed": null}` | accepted |
| `{"max_abs_err": "lol"}` | accepted |
| `{"seed":7,"max_abs_err":0.013}` | accepted |

Every accepted value is stored as an active dead end.
`chi query prose` returns the "trust me" entry with
`"evidence_json": "\"trust me\""` and `"status": "active"`.
`add_negative` is annotated `evidence: dict`
([`chi/store/ledger.py:117-136`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py)),
but Python doesn't enforce annotations, so a string goes straight into the
column.

The LiteLLM tool path (`report_deadend`,
[`chi/agents/litellm_loop.py:185-196`](https://github.com/kdpisda/chi/blob/main/chi/agents/litellm_loop.py))
handles the parse layer better: it catches `JSONDecodeError` and returns
`REJECTED` to the model instead of a traceback. After that it runs the same
`if not evidence` test. I read that path; I didn't drive it with a model.

This isn't new. My notes from an October 15 run record the same
accept/reject split I got today.

## Why does a bad entry matter if nobody reads the evidence?

Here is the part I didn't expect. When chi renders dead ends into a coder's
prompt, it uses three fields, and evidence isn't one of them
([`chi/agents/cli_subprocess.py:49-52`](https://github.com/kdpisda/chi/blob/main/chi/agents/cli_subprocess.py),
and the same line in `litellm_loop.py` and `json_stream.py`):

```python
f"- [{d['approach_class']}] {d['summary']} (scope: {d['ruled_out_scope']})"
```

Under a heading that reads `## Dead ends — do NOT retry these`. So the other
agents see the claim in their prompt, and the support for it only if they go
looking with `chi query`, which returns the full row.

The director, the loop's rule-based supervisor, doesn't read evidence either.
It counts entries per `approach_class`, at any status
([`chi/store/ledger.py:86-90`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py)).
A class with two or more entries is "repeated"
([`chi/director/review.py:18-19`](https://github.com/kdpisda/chi/blob/main/chi/director/review.py)).
A repeated class is printed to the strategist as `(repeated — hard block)`
([`chi/director/strategy.py:36-40`](https://github.com/kdpisda/chi/blob/main/chi/director/strategy.py)),
and it makes `classify_state` return STUCK
([`review.py:66-67`](https://github.com/kdpisda/chi/blob/main/chi/director/review.py)),
which is the state that triggers the director's research call
([`chi/director/loop.py:132`](https://github.com/kdpisda/chi/blob/main/chi/director/loop.py)).

I checked that on a second copy of the run. Two `chi deadend` calls in one
class, both with `--evidence-json '"trust me"'`, then the real `build_digest`
and `classify_state`:

```text
dead_classes ['numpy-vectorize'] repeated ['numpy-vectorize']
- [numpy-vectorize] too slow (scope: )
- [numpy-vectorize] too slow (scope: )
state stuck
```

Two unsupported claims closed an idea for the whole fleet and changed the
director's state. That is the general lesson: the evidence field's whole job
was to make a downstream action trustworthy, and the downstream action never
looks at it. If you collect a field to justify a decision, validate it at write
time, and show it wherever the decision is made. chi checks presence at write
time and leaves evidence out of both the prompt and the director's count.

## Why can't the tool schema catch it?

Because the schema was told evidence is a string. The `report_deadend` tool
definition
([`litellm_loop.py:34-41`](https://github.com/kdpisda/chi/blob/main/chi/agents/litellm_loop.py))
declares:

```python
"evidence_json": {"type": "string"}
```

JSON inside a string is opaque to the tool schema. Any provider that enforces
the schema can only enforce "it's a string". The fix is to declare the object
itself in the tool's `parameters`, with its keys, types and `required`, so the
first layer of shape checking happens before your code runs. Then validate
again on your side, because not every provider or CLI enforces tool schemas,
and a CLI agent calling `chi deadend` from a shell goes through no tool schema
at all.

The CLI agents' prompt asks for `--evidence-json '{"delta_pct": <n>}'`
([`cli_subprocess.py:28-30`](https://github.com/kdpisda/chi/blob/main/chi/agents/cli_subprocess.py)).
Nothing checks that key either.

## What does a shape-plus-provenance check look like?

Here's a sketch with pydantic, which chi already depends on. It is not in
chi. I wrote it in a scratch directory against the offline run's `chi.db`,
where experiments are keyed by `code_hash`
([`chi/store/schema.sql:40-57`](https://github.com/kdpisda/chi/blob/main/chi/store/schema.sql)):

```python
class DeadEndEvidence(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    code_hash: str = Field(pattern=r"^sha256:[0-9a-f]{64}$")
    score: float = Field(allow_inf_nan=False)

def check(raw: str, db: sqlite3.Connection) -> str:
    try:
        ev = DeadEndEvidence.model_validate_json(raw)
    except ValidationError as e:
        return f"rejected (shape): {e.errors()[0]['type']}"
    row = db.execute("SELECT score_value FROM experiments WHERE code_hash=?",
                     (ev.code_hash,)).fetchone()
    if row is None:
        return "rejected (provenance): no such experiment"
    if row[0] is None or abs(row[0] - ev.score) > 1e-9 * max(1.0, abs(row[0])):
        return f"rejected (provenance): ledger says {row[0]}"
    return "accepted"
```

Output on pydantic 2.13.4 (hashes truncated):

```text
"trust me"                                   rejected (shape): model_type
true                                         rejected (shape): model_type
{"seed": null}                               rejected (shape): extra_forbidden
{"delta_pct": 3.1}                           rejected (shape): extra_forbidden
{"code_hash": "sha256:6509…", "score": "35.19"}    rejected (shape): float_type
{"code_hash": "sha256:0000…", "score": 35.19}      rejected (provenance): no such experiment
{"code_hash": "sha256:6509…", "score": 12.0}       rejected (provenance): ledger says 35.190018999998074
{"code_hash": "sha256:6509…", "score": 35.190018999998074}  accepted
```

Three design choices carry most of the weight:

- **`extra="forbid"`** turns a typo or an invented field into a rejection
  instead of silent acceptance.
- **`strict=True`** stops `"35.19"` from becoming `35.19`. An agent that
  quotes a number may be quoting something it didn't measure.
- **The provenance step makes the claim cheap to verify and expensive to
  fake.** The agent no longer supplies the number; it supplies a pointer, and
  the number comes from your store. If the store already has the score, you
  could drop the `score` field and keep only the pointer.

Put the error type in the rejection message. An agent can fix
`extra_forbidden: delta_pct` on its next turn. It can't do much with "invalid".

## Are references part of the output too?

Yes, and they need the same check. `chi challenge` files a hypothesis against
a dead end by `--neg-id`. I passed one that doesn't exist:

```text
$ chi challenge --run-dir $R --agent probe --neg-id n_doesnotexist --hypothesis x
ch_b5d9b70e
exit=0
```

A challenge row now points at nothing. `add_challenge` inserts it and then
runs an `UPDATE` that matches zero rows
([`ledger.py:170-183`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py)).
SQLite doesn't enforce the reference because the schema declares no foreign
key there. Any ID an agent hands back should be looked up before you write
anything that depends on it.

## Where this falls short

- **The validator above is a sketch, not chi behavior.** As of 0.2.0, chi
  checks dead-end evidence for truthiness only. Treat that as a known gap
  alongside the others in the
  [gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).
- **Provenance proves the record exists, not that the claim is right.** My
  check confirms the experiment and its score. It can't tell whether that
  code really used the approach named in `approach_class`, or whether the
  regime it was tested in generalizes. That is the scope problem from the
  [ledger post](/blog/multi-agent-system-repeats-failed-approaches/).
- **I wrote every entry by hand.** This shows what the code accepts, not how
  often a live model writes "trust me". In practice a model is more likely to
  send plausible-looking numbers it didn't measure, which a shape check
  passes and only the provenance step catches.
- **Strict schemas cost retries.** Each rejection is another agent turn. Keep
  the schema small, and return errors the agent can act on.

## Try it

The table above came from a `$0` offline run. You can reproduce it with no
API key: [run your first autoresearch loop offline](/blog/first-autoresearch-loop-no-api-key/),
then point `chi deadend --run-dir` at the finished run and try your own
evidence values.
