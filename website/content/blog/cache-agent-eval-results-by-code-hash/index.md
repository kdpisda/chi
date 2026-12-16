---
title: "Cache Agent Eval Results by Code Hash: What Counts as Same?"
description: "Caching agent eval results by code hash saves real time, but the key decides what counts as the same candidate. What chi hashes, what it misses, what to use."
date: 2026-12-16T02:32:49Z
draft: false
category: "Deep dive"
tags: ["autoresearch", "coding agents", "evaluation integrity", "benchmarking", "fleets"]
toc: true
newsletter:
  subject: "Two programs, different output, one cache entry"
  preheader: "What a five-line hash function decides about your agent loop's results."
  body: |
    New post: a close look at the eval cache in chi, the thing that stops a coding agent from paying for the same benchmark twice.

    If you run agent loops, you already cache by code hash or you will soon. Agents resubmit code they already tried, often reformatted. A cache hit costs nothing. A full eval of my small example took about 210 ms. On a remote GPU benchmark, it's a whole remote job.

    The catch is the key. My normalizer merges two programs that return different answers, and it pays full price for a copy that differs only in a comment. The post runs both cases at $0 and ends with the key I'd use instead.

    [Read it on getchi.dev](https://getchi.dev/blog/cache-agent-eval-results-by-code-hash/)
---

Coding agents resubmit code they already tried. Sometimes they reformat it first,
sometimes they just forget. If every submission pays for a full benchmark, a loop
burns time re-measuring candidates it has already scored. The obvious fix is to
cache agent eval results by code hash. The harder question is what the hash
should treat as "the same candidate".

## How do you cache agent eval results by code hash?

You hash the candidate's source, look the hash up before running anything, and
return the stored result on a hit. That's the whole idea, and it's what
[chi](/docs/concepts/#the-blackboard-store) does. chi is an autoresearch harness:
it runs coding agents in a loop that proposes a change, measures it with your
evaluator, and keeps what wins. A candidate's evaluation goes through
`evaluate()` in
[`chi/eval/runner.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py),
and the first thing it does is this (lines 66-78):

```python
source = candidate.read_text()
chash = code_hash(source)

if store is not None:
    prior = ledger.get_experiment(store, chash)
    if prior is not None:
        return EvalResult(
            code_hash=chash, correct=bool(prior["correct"]),
            seeds_passed=json.loads(prior["seeds_passed_json"]),
            score_value=prior["score_value"], noise_std=prior["noise_std"],
            detail="cached", cached=True,
        )
```

The experiments table uses `code_hash` as its primary key
([`chi/store/schema.sql`](https://github.com/kdpisda/chi/blob/main/chi/store/schema.sql),
line 41), and `record_experiment` refuses to write a hash it already has
([`chi/store/ledger.py`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py),
lines 29-31). So in practice the hash function decides what the
cache treats as one candidate.

## What does chi's code hash normalize?

All of it is five lines in
[`chi/eval/hashing.py`](https://github.com/kdpisda/chi/blob/main/chi/eval/hashing.py):

```python
def code_hash(text: str) -> str:
    """sha256 of source normalized for line endings and trailing whitespace."""
    lines = [line.rstrip() for line in text.replace("\r\n", "\n").split("\n")]
    while lines and lines[-1] == "":
        lines.pop()
    normalized = "\n".join(lines)
    return "sha256:" + hashlib.sha256(normalized.encode()).hexdigest()
```

Three things collapse to one hash: CRLF versus LF, trailing whitespace on any
line, and trailing blank lines at the end of the file. Everything else counts.
A new comment, a blank line in the middle, a re-indent, or `f( x )` instead of
`f(x)` gives a new hash and a full evaluation.

## What does the cache save in a real run?

I wrote five candidates for chi's `optimize_function` pack, a prefix-sum function
whose shipped baseline is O(n²). All five are the same O(n)
`itertools.accumulate` solution from the
[offline demo](/blog/first-autoresearch-loop-no-api-key/), written five ways:

1. the solution as-is
2. the same, with CRLF line endings, three trailing spaces per line and extra blank lines at the end
3. the same, plus one comment line
4. the same, with spaces inside the parentheses
5. the solution as-is, again

Then I ran them through chi's real evaluator with a store attached (correctness
on 3 seeds, then the median of 5 benchmark runs), on a 4-vCPU cloud container,
on December 16, 2026. I also hashed each one with `ast.dump`, for comparison:

```text
candidate                            chi hash      AST hash      cached  score     eval wall
accumulate                           3b0056916372  36e01b17c103  False   0.0681ms  216ms
same + CRLF/trailing ws/blank lines  3b0056916372  36e01b17c103  True    0.0681ms  0ms
same + one comment line              6341f11570bb  36e01b17c103  False   0.0646ms  207ms
same + spaces inside parens          e9d8090e4ac6  36e01b17c103  False   0.0651ms  210ms
accumulate again                     3b0056916372  36e01b17c103  True    0.0681ms  0ms
```

A second pass gave the same hashes and cache pattern, with full evals at about
210 ms each. A cache hit takes well under a millisecond. Through the CLI,
the same five candidates as a scripted fleet (`chi run` with the `scripted`
adapter, $0) ran 5 iterations and wrote 4 experiment rows and 4 `RESULT`
events: the baseline plus three distinct hashes. The two cache hits left no
trace in the experiments table.

On this toy pack, 210 ms is nothing. On a GPU kernel leaderboard, where one
benchmark is a remote job, each hit saves a full remote run.

## Why is a comment-only edit a problem?

Look at the score column. The comment-only copy scored 0.0646 ms against 0.0681
ms for identical code: about 5% "faster", which is pure measurement noise. In the
second pass the comment copy came out slower and the spacing copy faster. A plain `chi run` crowns the lowest recorded score
([`chi/store/ledger.py`](https://github.com/kdpisda/chi/blob/main/chi/store/ledger.py),
lines 58-66, called from
[`chi/orchestrator/loop.py`](https://github.com/kdpisda/chi/blob/main/chi/orchestrator/loop.py)
line 437), so a commented copy of the champion can take the champion's place
without changing a single instruction. I hit the same thing by accident in
[lessons from my hand-run fleet](/blog/lessons-running-multi-agent-llm-fleet/).
[Benchmark noise](/blog/agent-benchmark-improvement-is-noise/) is its own
problem, but an exact hash makes it cheaper for an agent to stumble into: every
cosmetic edit is a free extra draw from the noise distribution.

The other side is that this is sometimes what you want. A comment edit is the
cheapest way to force a re-measurement of a candidate you suspect got a lucky or
unlucky number, since the cache otherwise serves the first measurement for the rest of the run.
That includes a failed one, as I found in
[a flaky benchmark timeout that cost my loop its best candidate](/blog/flaky-benchmark-timeout-agent-loop/).

## Can normalization merge two different programs?

Yes. Stripping trailing whitespace is safe for code and unsafe for string
literals. Here are two candidates that differ only by two trailing spaces inside a
triple-quoted string:

```python
# candidate A                 # candidate B
PAD = """x  \n"""             PAD = """x\n"""
def solve(xs):                def solve(xs):
    return len(PAD)               return len(PAD)
```

(Written with an escaped `\n` here so the spaces are visible. In the real files
the string spans two lines and the spaces sit at the end of the first.)
`solve` returns 4 for A and 2 for B. chi's `code_hash` gives both the same
hash, so whichever is evaluated second gets the first one's score and
correctness verdict. An AST hash tells them apart, because the string constant
differs.

It's contrived, and I haven't seen an agent produce it. But it shows the trade-off
clearly: every normalization rule buys cache hits by betting that a difference
doesn't matter, and the bet is only as good as the rule.

## What else is missing from the key?

The cache key is the candidate source and nothing else. The schema has a
`config_hash` column next to `code_hash`, but nothing in `chi/` passes one, so
it's NULL in every row. In my run all four rows had `config_hash = NULL`. The
problem's seeds, its `check.py` and `bench.py`, the Python version and the
sandbox mode don't enter the key.

Today that's mostly fine because of scope. Each `chi run` opens a fresh store in
its own run directory, named `<run_name>-<6 hex>` (`chi/orchestrator/loop.py`
lines 312-314), so the cache never outlives the run, and the problem pack
doesn't change during a run. If you build a cache that lives across runs (a
shared results database, a team-wide store), the config has to be in the key, or
a result measured against last week's benchmark gets served against this week's.

One thing the shared hash gets right: the watchdog uses the same `code_hash`
(`chi/orchestrator/loop.py` line 234), so a coder that resubmits with only
line-ending or trailing-whitespace changes doesn't look like it's making progress.

## What should you hash instead?

Here is how four possible keys compare on the cases above. The chi and AST
rows match the hashes I ran. The other two follow from what each key includes:

| key | CRLF / trailing ws | comment, re-indent, spacing | string-literal whitespace | changed benchmark |
|---|---|---|---|---|
| raw bytes | miss | miss | correct | served stale |
| chi's normalized text | hit | miss | merged (wrong) | served stale |
| `ast.dump` of the source | hit | hit | correct | served stale |
| AST + hash of the eval config | hit | hit | correct | miss (correct) |

For a Python candidate, I'd use two hashes and keep them separate:

- **Cache key:** a hash of `ast.dump(ast.parse(source))` plus a hash of
  everything that defines the measurement (the problem config, the scoring
  files, the interpreter version). Comments and formatting stop costing evals,
  string contents still count, and a changed benchmark invalidates old results.
  Note that Python's docs say the abstract syntax
  [might change with each release](https://docs.python.org/3/library/ast.html)
  (fetched December 2026), which is one more reason the interpreter version
  belongs in the key.
- **Re-measurement as a decision, not an accident.** If you want a second
  number for a candidate, ask for it with an explicit "re-run" flag that records
  another sample under the same key. Don't make agents change a comment to get
  one.

Two caveats. AST hashing only works when the candidate parses as Python. A
candidate that is CUDA or C++ source needs a tokenizer-level normalizer for that
language, or plain bytes. And a docstring is part of the AST, so editing one
still costs an eval. I checked: two versions differing only in docstring text
get different AST hashes.

## Where this falls short

To be plain about chi today: the cache key is the five-line normalizer above,
the config isn't in it, a failed measurement is cached like a real one, and
there's no explicit re-run. None of that is on a release yet, so treat the
recommendations above as what I'd build, not what ships in getchi 0.2.0. The
known gaps are tracked in the
[autoresearch gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

What the current design does get right: the cache is per run, it's one
primary-key lookup, and it never re-runs an exact resubmit.

To see how the experiments table fits with the event log, the negative
ledger and the watchdog, read
[the blackboard store in chi's concepts docs](/docs/concepts/#the-blackboard-store).
