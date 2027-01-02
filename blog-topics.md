# chi blog topic backlog

Read by the daily blog routine (`.claude/skills/daily-blog/SKILL.md`). It picks
the first `open` topic that passes its rotation, cannibalization and evidence
checks, then marks it `published`. Add topics by hand anywhere in the list. Keep
new ones in the same shape.

Each topic has an `id` (stable), a `category` (Guide · Deep dive · Comparison ·
Release · Case study), a `funnel` stage, the `query` a real engineer would search
for, the `angle` (the one idea the post argues), and `evidence` (where the facts
come from). A topic without checkable evidence isn't ready.

## Who we write for

- **The agent-loop builder.** Already runs Claude Code, Codex or a homegrown
  loop against a benchmark, often overnight. Pain: loops that stall, "wins" that
  are noise, bills that surprise. Searches for fixes to those failures.
- **The perf/ML engineer with a score.** Has a kernel, a test suite or a model
  with a number to push (GPU kernel leaderboards, Kaggle-style evals, latency
  SLOs). Wants to know whether autoresearch works on *their* problem.
- **The autoresearch-curious.** Saw Karpathy's autoresearch or pi-autoresearch
  and wants to know what's different and what breaks at scale.

## Pillars

1. **Loop reliability**: stalls, loops, stuck detection, steering.
2. **Evaluation integrity**: noise, overfitting, proxy metrics, reward hacking.
3. **Autoresearch in practice**: evaluators, problem packs, budgets, fleets.
4. **Safety**: sandboxing, credential isolation, gated submissions.
5. **Ecosystem**: honest comparisons, where the field is going.
6. **Build in public**: releases, postmortems, real runs.

Funnel mix to aim for over any 7 days: about 3 TOFU (problem-first, chi appears
late), 3 MOFU (how chi solves it), 1 BOFU (install, get started, compare).

## Where new topics come from

- `angles.md` and the X log `posts.jsonl`: every angle can carry a long-form post.
- `docs/autoresearch-gap-analysis.md`: each shipped gap is a Release post, and
  each open gap is an honest "what's missing" post.
- `git log` on `main`: new `feat`/`fix` commits and releases (`website/content/docs/changelog.md`).
- `docs/superpowers/specs/` and `docs/product-spec-v1.md`: the failure modes chi
  was designed against.
- Questions and replies on the X account, and GitHub issues.

## Backlog

- id: stop-agent-looping
  status: published 2026-09-27 /blog/stop-coding-agent-looping/
  category: Deep dive
  funnel: TOFU
  query: "how to stop an AI coding agent from looping"
  angle: An agent's own "I'm done" is not a signal. Detect stalls from eval recency and repeated diff hashes, in code, with no model call.
  evidence: chi/orchestrator/watchdog.py, chi/config.py:31 (eval_recency_iters=10), angles.md `watchdog`, drafts/2026-09-13.md fact check

- id: benchmark-noise-agents
  status: published 2026-09-29 /blog/agent-benchmark-improvement-is-noise/
  category: Deep dive
  funnel: TOFU
  query: "LLM agent benchmark improvement is noise"
  angle: Most "wins" in an agent loop are inside the benchmark's own spread. Re-run, take the median, and require a margin before promoting.
  evidence: chi/eval/noise.py, angles.md `noiseguard` (636/652/686µs), problems/noisy_bench, drafts/2026-09-16.md

- id: overfit-benchmark-holdout
  status: published 2026-09-25 /blog/coding-agent-overfits-benchmark/
  category: Case study
  funnel: TOFU
  query: "coding agent overfits benchmark"
  angle: Show a candidate that scores 99.7% faster on the benchmark's exact input and gains nothing on a held-out workload, and how a holdout gate flags it.
  evidence: docs/holdout.md, chi/eval/holdout.py, `chi run examples/holdout.yaml` ($0), examples/holdout_overfit.json and holdout_honest.json, drafts/2026-09-24.md

- id: proxy-metric-bias
  status: published 2026-10-01 /blog/goodhart-law-ai-agents-benchmark/
  category: Deep dive
  funnel: TOFU
  query: "Goodhart's law AI agents benchmark proxy metric"
  angle: The score is a proxy with its own bias. The noisy_bench pack ranks an O(n) rewrite below the O(n²) baseline. A fleet optimizes the metric, not the goal.
  evidence: problems/noisy_bench, angles.md `proxymetric`, drafts/2026-09-20.md

- id: write-an-evaluator
  status: published 2026-09-28 /blog/write-an-evaluator-for-autoresearch/
  category: Guide
  funnel: MOFU
  query: "how to write an evaluator for autoresearch"
  angle: A good evaluator is three commands: a hard correctness gate on held-out seeds, a benchmark that prints one number, and a direction. Walk through problems/optimize_function line by line.
  evidence: website/content/docs/problems.md, problems/optimize_function/{problem.yaml,check.py,bench.py}

- id: negative-results-ledger
  status: published 2026-10-04 /blog/multi-agent-system-repeats-failed-approaches/
  category: Deep dive
  funnel: MOFU
  query: "multi-agent system repeats failed approaches"
  angle: Dead ends are first-class data, but an unscoped dead end can kill the winner. So a rule-out needs evidence and a scope, and agents can challenge it.
  evidence: chi/store/ledger.py, website/content/docs/concepts.md (ledger), angles.md `ledger`, drafts/2026-09-17.md

- id: blackboard-vs-agent-chat
  status: published 2026-10-08 /blog/multi-agent-shared-memory-vs-message-passing/
  category: Deep dive
  funnel: MOFU
  query: "multi-agent coordination shared memory vs message passing"
  angle: Agents that never talk to each other. A store keyed by code hash gives dedup for free and lets any agent be rebuilt from scratch, which answers context rot.
  evidence: chi/store/db.py, chi/eval/hashing.py, angles.md `blackboard`, drafts/2026-09-18.md

- id: rule-based-stuck-detection
  status: published 2026-10-11 /blog/detect-agent-loop-plateau-rules/
  category: Deep dive
  funnel: MOFU
  query: "detect when an agent loop has plateaued"
  angle: Classify each round as improving, plateaued or stuck with ~40 lines of explicit rules. The LLM's read is advisory, so the loop can't argue itself in circles.
  evidence: chi/director/review.py, docs/director.md, angles.md `classify`, drafts/2026-09-15.md

- id: autonomous-director-goal
  status: published 2026-11-13 /blog/run-coding-agent-unattended-overnight/
  category: Guide
  funnel: MOFU
  query: "run a coding agent unattended overnight with a budget"
  angle: Give the director one sentence ("get it under 500µs, don't spend over $5") and walk away. How rounds, self-stop and resume work.
  evidence: docs/director.md, chi/director/loop.py, website/content/docs/changelog.md v0.2.0 (self-stop)

- id: heterogeneous-fleet
  status: published 2026-10-29 /blog/use-multiple-llms-together-for-coding/
  category: Deep dive
  funnel: MOFU
  query: "use multiple LLMs together for coding"
  angle: Why a fleet mixes Claude, Codex, Grok and open models on purpose, and how adapters (vendor CLIs vs a LiteLLM tool loop) make that one config line.
  evidence: chi/agents/{cli_subprocess.py,litellm_loop.py,registry.py}, chi/providers/catalog.py, examples/fleet.yaml, angles.md `heterogeneous`

- id: sandbox-no-credentials
  status: published 2026-10-14 /blog/sandbox-ai-coding-agents-safely/
  category: Deep dive
  funnel: MOFU
  query: "sandbox AI coding agents safely"
  angle: The safest submit button is one the agent can't reach. Credentials are never mounted, eval can run in a jail, and ranked submissions stay manual.
  evidence: website/content/docs/security.md, chi/agents/sandbox.py, chi/eval/submission.py, angles.md `sandbox`, drafts/2026-09-23.md

- id: budgets-hard-caps
  status: published 2026-10-02 /blog/limit-llm-api-cost-coding-agents/
  category: Guide
  funnel: MOFU
  query: "limit LLM API cost for agents"
  angle: Dollar caps per run and per role, enforced by the harness rather than by asking the model to be frugal. What a real four-round run cost.
  evidence: chi/providers/budgets.py, website/content/docs/getting-started.md, angles.md `numbers` ($1.71, 812µs→636µs)

- id: steering-mid-run
  status: published 2026-09-30 /blog/steer-autonomous-coding-agent-mid-run/
  category: Guide
  funnel: MOFU
  query: "steer an autonomous coding agent while it runs"
  angle: Two-layer steering. Type a directive into a live run, and the coders hot-reload steering.md between iterations. No restart, no lost context.
  evidence: chi/orchestrator/steering.py, website/content/docs/concepts.md (steering), README.md session commands

- id: mechanism-not-wired
  status: published 2026-11-12 /blog/agent-harness-bug-postmortem-wiring/
  category: Case study
  funnel: TOFU
  query: "agent harness bug postmortem"
  angle: A mechanism in the repo isn't a mechanism on the path you ship. How a deliberately noisy pack showed NoiseGuard only ran under the director.
  evidence: angles.md `wiring`, drafts/2026-09-19.md, problems/noisy_bench, git log for the fix

- id: postmortem-hand-run-fleet
  status: published 2026-11-15 /blog/lessons-running-multi-agent-llm-fleet/
  category: Case study
  funnel: TOFU
  query: "lessons from running a multi-agent LLM fleet"
  angle: Four ways a hand-run multi-model fleet failed (dead ends, wasted evals, silent stalls, no steering), and the mechanism each failure turned into.
  evidence: docs/superpowers/specs/2026-07-25-chi-v1-design.md, docs/product-spec-v1.md (pain points), angles.md `postmortem`

- id: autoresearch-explained
  status: published 2026-10-07 /blog/what-is-autoresearch-ai-agents/
  category: Guide
  funnel: TOFU
  query: "what is autoresearch"
  angle: A plain-language explainer of the autoresearch loop (edit, evaluate, keep the best, repeat), where it works, where it breaks, and what a harness adds. Must not duplicate /blog/what-is-chi-autoresearch-harness/, which is about chi.
  evidence: karpathy/autoresearch README (fetch and date it), docs/autoresearch-gap-analysis.md (sources)

- id: when-not-to-use-chi
  status: open
  category: Comparison
  funnel: BOFU
  query: "pi-autoresearch alternative"
  angle: An honest decision guide. Which tool fits "make my test suite faster this afternoon" and which fits "push a leaderboard score for a week". Where chi loses today.
  evidence: docs/autoresearch-gap-analysis.md, the existing comparison post, pi-autoresearch README (fetch and date it)

- id: offline-demo-internals
  status: published 2026-10-05 /blog/test-agent-harness-without-api-key/
  category: Guide
  funnel: BOFU
  query: "test an agent harness without an API key"
  angle: What the scripted adapter replays, what's real in the run (evaluator, store, champion, watchdog), and how to read the run store afterwards with chi status and chi ledger.
  evidence: chi/agents/scripted.py, examples/offline.yaml, examples/demo_candidates.json, run it ($0). Must go deeper than /blog/first-autoresearch-loop-no-api-key/

- id: gap-analysis-roadmap
  status: published 2026-12-18 /blog/chi-autoresearch-roadmap-whats-missing/
  category: Release
  funnel: MOFU
  query: "chi autoresearch roadmap"
  angle: The public gap list, ranked. What shipped (holdout gate), what's next (zero-config repo mode, git-backed history), and why that order.
  evidence: docs/autoresearch-gap-analysis.md, website/content/docs/changelog.md

- id: v0-2-0-release
  status: published 2026-10-03 /blog/getchi-0-2-0-release-notes/
  category: Release
  funnel: BOFU
  query: "getchi 0.2.0"
  angle: What 0.2.0 changed for someone who tried 0.1.0. Director self-stop, sandboxed eval, the offline demo, NoiseGuard for local evals, a verified export.
  evidence: website/content/docs/changelog.md, git log v0.1.0..v0.2.0

- id: naming-chi
  status: published 2026-10-09 /blog/install-getchi-chi-cli/
  category: Guide
  funnel: BOFU
  query: "getchi chi cli install"
  angle: Short and useful. It's pronounced "kai", it installs as getchi, it runs as chi, and it isn't the Go router. Install paths, first command, where the docs are.
  evidence: README.md, website/static/llms.txt, angles.md `naming`, pyproject.toml

- id: cli-substrate-probe
  status: published 2026-09-26 /blog/agent-cli-installed-but-not-working/
  category: Guide
  funnel: MOFU
  query: "AI agent CLI installed but not working"
  angle: shutil.which only checks PATH, not the account or command template. Walk through chi's one-shot probe, the exact dogfood error it was built to catch, and the watchdog backstop for CLIs it doesn't cover.
  evidence: chi/providers/substrate.py, tests/test_substrate.py, chi/cli.py:99-111, chi/orchestrator/watchdog.py, chi/config.py:31, website/content/docs/getting-started.md, website/content/docs/concepts.md, angles.md `substrate`, drafts/2026-09-25.md, chi providers --probe @ 2026-09-26 (live run)

- id: director-cost-ceiling-accounting
  status: published 2026-10-06 /blog/agent-loop-cost-ceiling-stops-early/
  category: Deep dive
  funnel: MOFU
  query: "agent loop cost ceiling stops early"
  angle: The director sums the whole run's event costs each round and adds that to its own counter (chi/director/round.py:62-64, loop.py:92). Verify with a multi-round run whether the ceiling double-counts, then say what a user should set.
  evidence: chi/director/round.py, chi/director/loop.py, tests/test_director_loop.py:337, a multi-round director run with a scripted adapter ($0)

- id: dedup-race-fix
  status: open
  category: Release
  funnel: MOFU
  query: "sqlite unique constraint failed experiments dedup race agents"
  angle: Once the check-then-insert race in record_experiment (chi/store/ledger.py:29-31) is fixed on main, a short Release/Deep-dive post with before/after counts over the same 10-run repro (scratchpad: two coders, identical script).
  evidence: drafts/blog run 2026-10-08 (2 of 10 runs failed one agent), fix commit, rerun of the repro

- id: correctness-gate-exit-code
  status: published 2026-10-30 /blog/agent-passes-correctness-check-exit-code/
  category: Case study
  funnel: TOFU
  query: "coding agent pass correctness check exit code"
  angle: A candidate that exits 0 before the comparison passes chi's gate. Repro, cause, and a child-process checker pattern.
  evidence: chi/eval/runner.py returncode test, problems/optimize_function/check.py, repro 2026-10-30, drafts/2026-10-29.md

- id: autoresearch-on-test-suite
  status: published 2026-11-20 /blog/speed-up-slow-test-suite-ai-agent/
  category: Guide
  funnel: TOFU
  query: "speed up slow test suite with an AI coding agent"
  angle: A test-suite runtime is a clean score (seconds, lower is better) with a built-in correctness gate (tests pass). How to write that evaluator and where it goes wrong (flaky tests, cached runs).
  evidence: docs on evaluators, problems/optimize_function/check.py pattern, run a $0 offline pack to show the evaluator output. Must differ from /blog/write-an-evaluator-for-autoresearch/ by targeting the test-suite reader.

- id: read-the-run-store
  status: published 2026-11-04 /blog/inspect-coding-agent-run-history/
  category: Guide
  funnel: BOFU
  query: "inspect coding agent run history chi status ledger"
  angle: After a run, what chi status, chi ledger and the SQLite store tell you (champion, rejected candidates, reasons). Must go beyond /blog/test-agent-harness-without-api-key/.
  evidence: chi/store/, chi/cli.py, run examples/offline.yaml and quote the output

- id: resume-agent-run-after-crash
  status: published 2026-11-11 /blog/resume-coding-agent-run-after-crash/
  category: Guide
  funnel: MOFU
  query: "resume autonomous coding agent run after crash"
  angle: What state survives a killed run (store, ledger, champion) and how resume picks up. Verify in code and with a $0 kill-and-resume test before writing.
  evidence: docs/director.md, chi/director/loop.py, chi/store/ — needs a local kill/resume repro
  note: 2026-11-06 premise check. /resume reattaches and replays only (chi/session/engine.py:641). It does not restart a killed run. Reframe as "what a killed run leaves in the store" or drop.
  done: 2026-11-11 reframed per the 11-06 note. Post says plainly there is no in-place resume; shows a SIGKILL/SIGINT kill repro and restart-from-champion via chi champion --export.

- id: lucky-sample-target-stop
  status: published 2026-11-05 /blog/agent-loop-stops-lucky-benchmark-score/
  category: Deep dive
  funnel: TOFU
  query: "agent stops at target score lucky benchmark sample"
  angle: The director's target stop reads the raw ledger champion, not the NoiseGuard verdict. Repro and workarounds.
  evidence: chi/director/loop.py:72-80,102-115,176, chi/director/review.py:16-17, replay 2026-11-05

- id: kill-and-restart-fleet
  status: published 2026-11-21 /blog/multi-agent-fleet-crash-recovery/
  category: Case study
  funnel: MOFU
  query: "multi agent fleet crash recovery sqlite"
  angle: Follow-up to the crash post. Kill a two-coder scripted fleet mid-run and check whether the shared store and champions/ archive stay consistent (dedup, leases, partial rows).
  evidence: chi/orchestrator/loop.py _launch_fleet, chi/store/tasks.py expire_stale_leases (not called on the run path), a $0 two-coder scripted kill repro

- id: director-saturation-stop
  status: published 2026-11-22 /blog/agent-loop-stop-when-metric-stops-improving/
  category: Deep dive
  funnel: TOFU
  query: "agent loop keeps running after metric stops improving"
  angle: A per-agent watchdog stops a coder; nothing stops the loop above it when the score goes flat. What a saturation-aware stop needs (window, noise band, a loud halt like the dead-eval rule), shown against chi's director, where it is still open gap #6.
  evidence: chi/director/loop.py:89-194 (no flat-metric stop), chi/director/review.py classify_state, docs/autoresearch-gap-analysis.md gap 6, $0 director run 2026-11-13 (13 rounds, 12 stuck, 10 WATCHDOG_KILL, stopped only by request_stop). Best after a fix lands on main, else frame as design + open gap.

- id: director-without-brain
  status: published 2026-11-16 /blog/coding-agent-loop-without-llm-planner/
  category: Guide
  funnel: MOFU
  query: "autonomous coding agent loop without llm planner"
  angle: What chi's director still does with no brain (rule-based state, dead-class blocks, near-miss promotion) and what only the brain adds (research on stuck, a new strategy for one coder). How operator_cli wires it, and the sorted(strategies)[0] reassignment quirk.
  evidence: chi/director/strategy.py:207-250, chi/director/research.py:34-46, chi/session/engine.py:519-532, drafts/2026-11-03.md (strategypick replay), a $0 director run with a stub brain
  done: 2026-11-16 also found a failing brain CLI's stderr becomes the New direction label, and an exception in Strategist.plan (strategy.py:65, unwrapped) ends the director with handle.error never shown; near-miss block never fires (mark_near_miss only called in tests).

- id: director-brain-failure-fix
  status: open
  category: Release
  funnel: BOFU
  query: "llm planner call fails agent loop silently"
  angle: Once main wraps the strategist brain call, surfaces DirectorHandle.error in /director, and treats a nonzero CLI exit as no answer, a short before/after post with the same fake-CLI repro.
  evidence: chi/director/strategy.py:65, chi/session/operator.py:482-483, chi/session/director_runner.py:150-152, chi/session/engine.py director_status; fix commit; rerun of the 2026-11-16 fake-claude and raising-brain repros (scratch scripts drove SessionEngine.start_director with CHI_CONFIG_DIR + a fake claude on PATH)

- id: agent-edits-own-benchmark
  status: published 2026-11-17 /blog/coding-agent-edits-its-own-benchmark/
  category: Case study
  funnel: TOFU
  query: "coding agent edits its own benchmark"
  angle: The scorer lives in the agent's writable workdir. A candidate that rewrites bench.py on import becomes champion, and one that also rewrites holdout_bench.py gets a "generalizes" holdout verdict, because the holdout runs the candidate inside chi's private holdout dir.
  evidence: chi/orchestrator/loop.py:334-335,404, chi/eval/runner.py:34,137, chi/cli.py:282, chi/eval/holdout.py:178-184, chi/eval/sample.py:26, chi/agents/{cli_subprocess.py:25,litellm_loop.py:49,156-172}, $0 scripted repros 2026-11-17
  added: 2026-11-17 by the blog routine (not in backlog before; every other open topic failed rotation, evidence or cannibalization)

- id: evaluator-tamper-fix
  status: open
  category: Release
  funnel: BOFU
  query: "protect evaluator from coding agent tampering"
  angle: Once main scores from a read-only pack copy outside every workdir, re-copies holdout files per sample, hashes scoring files at run start, and stops chi eval rereading problem.yaml from the workdir, a before/after post rerunning the 2026-11-17 tamper repros.
  evidence: fix commit; rerun of the three scripted tamper candidates (bench.py only, bench.py + holdout_bench.py, problem.yaml correctness edit via chi eval)

- id: killed-run-sweep-fix
  status: open
  category: Release
  funnel: BOFU
  query: "agent run stuck in running status after crash"
  angle: Once main marks killed runs (or sweeps them on /resume or chi status) and calls expire_stale_leases, a short before/after post rerunning the 2026-11-21 fleet kill harness (28 kills; status running and tasks claimed in all of them today).
  evidence: chi/orchestrator/loop.py:447 (only place ended_at is set), chi/store/tasks.py:75 expire_stale_leases (no caller on the run path), fix commit, rerun of the scratch kill harness (two scripted coders, random SIGKILL/SIGINT, checks integrity, rows=events=mirror=archives, tasks, run status)

- id: plain-run-champion-noise
  status: published 2026-11-24 /blog/verify-coding-agent-speedup-is-real/
  category: Deep dive
  funnel: MOFU
  query: "best score from agent loop is just benchmark noise"
  angle: chi run picks its champion as the single best median in the ledger (ledger.champion, ORDER BY score_value LIMIT 1); the NoiseGuard re-measure lives in the director. In the 2026-11-21 fleet kills, 6 of 17 "champions" were still-quadratic variants 0.5-3.2 ms under a baseline that itself ranged 27.7-45.9 ms. Show when plain chi run vs the director protects you. Check overlap with /blog/agent-benchmark-improvement-is-noise/ first and take the plain-run-vs-director angle only.
  evidence: chi/store/ledger.py champion(), chi/director NoiseGuard code, a $0 offline run with repeated baselines
  done: 2026-11-24 published under query "verify a coding agent's speedup is real" (narrower than the original query, to stay clear of /blog/agent-benchmark-improvement-is-noise/). Scripted identical and ~3.9%-slower variants on optimize_function; 24 of 30 plain runs exported a fake champion.

- id: director-raw-baseline-after-confirm
  status: published 2026-11-26 /blog/noisy-benchmark-hides-real-improvements/
  category: Deep dive
  funnel: MOFU
  query: "noise guard baseline lucky score agent loop"
  angle: After NoiseGuard confirms a win, chi's director sets prev_best to the raw ledger best (chi/director/loop.py:155-157), not the confirmed median. In the 2026-11-22 stop-rule simulation that variant stopped early more often than no confirmation at all. Measure the effect on classify_state labels in a $0 director run on noisy_bench before writing; frame as a fix if one lands.
  evidence: chi/director/loop.py:102-110,155-157, chi/eval/noise.py, chi/session/director_runner.py:27-57, 2026-11-22 sim (confirm vs confirm_raw), a $0 director run on problems/noisy_bench
  added: 2026-11-22 by the blog routine
  done: 2026-11-26 published under query "noisy benchmark hides real improvements". Hypothesis mostly refuted in a live director run: median-baseline patch moved improving labels 127 -> 131 of 220; score.repeats 5 -> 148; 10% steps -> 177. Reframed around false plateaued/stuck labels on real progress.

- id: flaky-benchmark-timeout
  status: published 2026-11-25 /blog/flaky-benchmark-timeout-agent-loop/
  category: Case study
  funnel: TOFU
  query: "flaky benchmark timeout in an agent loop"
  angle: A benchmark timeout records the candidate correct with a null score, and evaluate() serves that row from the code-hash cache forever, so a one-off host stall removes the run's best candidate. A correctness timeout caches a correct candidate as incorrect. Workarounds: post-run query, retry inside the entrypoint, timeout headroom.
  evidence: chi/eval/runner.py:70-78,95-100,122-128, chi/eval/hashing.py, chi/store/schema.sql (no detail column), angles.md staleresult, drafts/2026-10-08.md, $0 scripted repros 2026-11-25 (flaky_host wrapper)
  added: 2026-11-25 by the blog routine (yesterday was Deep dive/MOFU; every open topic failed rotation, waited on an unlanded fix, or cannibalized chi-vs-pi)

- id: stale-result-fix
  status: open
  category: Release
  funnel: BOFU
  query: "agent loop retries failed benchmark"
  angle: Once main stops serving a cache hit whose score is null (or retries benchmark/correctness timeouts) and stores the eval failure reason, a short before/after post rerunning the 2026-11-25 flaky_host repro (stall on call 7: champion = baseline, 7 bench calls; correctness stall: correct 0, seeds [11]).
  evidence: chi/eval/runner.py:70-78,95-100,122-128, fix commit, rerun of the flaky_host stall repro (scratch pack copy of optimize_function, timeout_seconds 10, scripted adapter resubmitting the accumulate candidate)
  added: 2026-11-25 by the blog routine

- id: dry-run-problem-before-tokens
  status: published 2026-11-27 /blog/dry-run-agent-benchmark-before-spending-tokens/
  category: Guide
  funnel: BOFU
  query: "dry-run an agent benchmark before spending tokens"
  angle: chi validate is a schema check. Zero seeds, repeats 0, negative tolerance, a misspelled key and deleted scripts all print OK. A three-candidate scripted dry run (baseline copy, deliberate wrong answer, known-good) through the real evaluator catches the worst of them at $0. With seeds [], the wrong answer became champion.
  evidence: chi/cli.py:69-80, chi/config.py:97,145-153, chi/eval/runner.py:90-108,122-143, angles.md validateschema, $0 scripted dry runs 2026-11-27
  added: 2026-11-27 by the blog routine (yesterday was Deep dive/MOFU; every open topic failed rotation, waited on an unlanded fix, or cannibalized chi-vs-pi; no BOFU post in the last 7 days)

- id: validate-semantic-checks-fix
  status: open
  category: Release
  funnel: BOFU
  query: "chi validate checks problem files"
  angle: Once chi validate refuses zero seeds, repeats < 1, unknown keys and missing entrypoint/candidate files (or chi run stops on a null baseline score), a short before/after post rerunning the 2026-11-27 broken-copy table and scripted dry runs.
  evidence: chi/cli.py:69-80, chi/config.py (ProblemConfig extra handling), chi/eval/runner.py:90-108,122-143, fix commit, rerun of the five broken optimize_function copies
  added: 2026-11-27 by the blog routine

- id: maximize-signed-metric
  status: published 2026-11-28 /blog/maximize-metric-coding-agent-loop/
  category: Deep dive
  funnel: MOFU
  query: "maximize a metric with a coding agent loop"
  angle: direction maximize is honored by every score comparison, but the evaluator drops any sample <= 0 regardless of direction (runner.py:137, sample.py:39), so a signed metric (percent faster than reference) leaves a run with no baseline and no champion. Three pack copies (throughput, percent, ratio) replayed offline; fix is a positive-by-construction ratio.
  evidence: chi/eval/runner.py:133-140, chi/eval/sample.py:39, chi/store/ledger.py:56-64, chi/eval/noise.py, chi/director/review.py:31-41, chi/eval/autosubmit.py:58-63, chi/eval/holdout.py:81-87, scripted runs on optimize_function copies
  added: 2026-11-28 by the blog routine (from angles.md maximizesign; X post 10-28 text not reused; yesterday was Guide/BOFU, so gap-analysis-roadmap (Release, no newly shipped evidence) was passed over again)

- id: auto-submit-no-floor
  status: published 2026-11-29 /blog/auto-submit-agent-loop-leaderboard/
  category: Case study
  funnel: TOFU
  query: "auto-submit from an agent loop"
  angle: AutoSubmitter's floor is current_best (default None), not the measured baseline, so the first scored candidate is submitted even if it is a regression, and the 1-per-1800s gate then rations the real wins. ration_per_window/ration_window_seconds are never read, the gate is per process, and auto-submit fires before the holdout gate. Docs (problems.md, security.md) say "beats the champion by more than the measured noise" and "require a human".
  evidence: chi/eval/autosubmit.py:48,50,58-60,81, chi/orchestrator/loop.py:128-145,258-265,442-444, chi/config.py:115-119, chi/eval/popcorn.py:65, chi/eval/submission.py:86-99, website/content/docs/problems.md:81-88, $0 scripted runs on an overfit_demo copy with a logging submit_cmd 2026-11-29
  added: 2026-11-29 by the blog routine (from angles.md autosubmitseed + submitbeforegate; yesterday was Deep dive/MOFU; every open topic failed rotation, waited on an unlanded fix, or cannibalized chi-vs-pi)

- id: auto-submit-floor-fix
  status: open
  category: Release
  funnel: BOFU
  query: "agent loop auto-submit regression guard"
  angle: Once main seeds AutoSubmitter with the measured baseline when current_best is unset, passes ration_per_window/ration_window_seconds to the gate, and holds submission until the holdout verdict on packs with a holdout, a short before/after post rerunning the 2026-11-29 fake-submit repros.
  evidence: chi/eval/autosubmit.py, chi/orchestrator/loop.py:128-145, chi/eval/popcorn.py:65, fix commit, rerun of the as-noseed/as-seeded/as-overfit scripted runs (overfit_demo copy, fake_submit.py logging submit_cmd)
  added: 2026-11-29 by the blog routine

- id: operator-ssrf-secret-guards
  status: published 2026-12-01 /blog/ssrf-ai-agent-fetch-tool/
  category: Deep dive
  funnel: MOFU
  query: "SSRF in an AI agent fetch tool"
  angle: The operator's fetch tool blocks internal hosts with an is_private/loopback/link-local/reserved/multicast deny-list after getaddrinfo, and explore refuses secrets by file name. 100.100.100.200 (Alibaba ECS metadata, in 100.64.0.0/10 where is_private and is_global are both False) passes; a second resolution at connect time lets DNS rebinding through; 13 of 22 credential-style files are read. Fixes: is_global allow test, connect to the validated IP, scope explore to session dirs.
  evidence: chi/session/operator.py:272-282,285-315,318-341,344-384,475-485, website/content/docs/security.md:83-85, SECURITY.md:29-30, angles.md operatorguards, $0 scripted checks 2026-12-01 (_blocked_host table, stub-resolver rebind, fake-home explore table, CliOperatorChat scripted chain with stub opener), Alibaba Cloud ECS metadata doc, Python ipaddress docs, OWASP SSRF cheat sheet
  added: 2026-12-01 by the blog routine (from angles.md operatorguards, drafted for X but never posted; yesterday was Case study/TOFU; every open topic waits on an unlanded fix, has no new evidence, or cannibalizes chi-vs-pi)

- id: operator-guards-fix
  status: open
  category: Release
  funnel: BOFU
  query: "AI agent fetch tool DNS rebinding fix"
  angle: Once main switches _blocked_host to an is_global allow test, pins the connection to the validated IP, and scopes explore to session directories, a short before/after post rerunning the 2026-12-01 URL table, stub-resolver rebind and fake-home explore table.
  evidence: chi/session/operator.py, fix commit, rerun of the scratch scripts (guards.py, rebind.py, explore.py, chain.py)
  added: 2026-12-01 by the blog routine

- id: bare-python-entrypoint
  status: published 2026-12-02 /blog/subprocess-filenotfounderror-python-not-found/
  category: Guide
  funnel: TOFU
  query: "subprocess FileNotFoundError python"
  angle: A bare `python` in a subprocess raises FileNotFoundError where no `python` is on PATH (uv tool envs, python3-only systems); the fix is sys.executable or a {python} placeholder. Wrapped in a shell it becomes exit 127, which an eval harness reads as a wrong answer: chi ran 4 candidates, marked all incorrect, exit 0.
  evidence: chi/eval/runner.py:31-35,70-78,82-86,101, chi/orchestrator/loop.py:347, angles.md barepython, PEP 394, uv tools docs, Python sys docs, $0 scripted runs 2026-12-02 (uv tool install, PATH = chi shim + python3 only; {python} / bare / sh -c copies of optimize_function)
  added: 2026-12-02 by the blog routine (yesterday was Deep dive/MOFU; every open topic waited on an unlanded fix, repeated yesterday's funnel, or cannibalized chi-vs-pi; TOFU was 1 of the last 7)

- id: eval-env-error-fix
  status: open
  category: Release
  funnel: BOFU
  query: "eval harness exit code 127 command not found"
  angle: Once main stops a run whose baseline fails correctness, treats exit 126/127 from an entrypoint as an environment error, stores the eval detail, and closes a run whose baseline evaluation raised, a short before/after post rerunning the 2026-12-02 bare / sh -c python repros.
  evidence: chi/eval/runner.py, chi/orchestrator/loop.py:347, fix commit, rerun of the three optimize_function copies with PATH = chi shim + python3 only
  added: 2026-12-02 by the blog routine

- id: popcorn-parse-error-bar
  status: published 2026-12-03 /blog/parse-benchmark-output-regex-wrong-number/
  category: Deep dive
  funnel: MOFU
  pillar: Evaluation integrity
  query: "parse benchmark output with regex"
  angle: PopcornBackend.benchmark parses popcorn-cli text with a first-match regex; on the real 15-shape output it returns 0.7 (the first shape's ± error bar), not the ~636 µs geomean. parse_geomean_us gets it right but has no non-test caller. On leaderboard problems the director's NoiseGuard re-benchmarks through this path, so every apparent win is "noise_verified true". General lesson: structured output, real fixtures, count and scale checks, keep the raw text.
  evidence: chi/eval/popcorn.py:35-47,82-96, chi/eval/popcorn_score.py:24,40-52, chi/session/director_runner.py:41-58,138, chi/eval/noise.py:35-50, chi/director/loop.py:103-110,143-150, tests/test_popcorn_score.py, tests/test_submission_gate.py:126-129, angles.md popcornparse, $0 runs 2026-12-03 (build_noise_guard on an optimize_function copy with leaderboard + stand-in popcorn script replaying the captured output scaled 0.95-10x; _parse_score format table)
  added: 2026-12-03 by the blog routine (yesterday was Guide/TOFU; every open topic waited on an unlanded fix, had no new evidence, or cannibalized chi-vs-pi)

- id: popcorn-parse-fix
  status: open
  category: Release
  funnel: BOFU
  query: "noise guard benchmark parse fix"
  angle: Once main routes PopcornBackend.benchmark through parse_geomean_us (or rejects guard samples far outside the champion's range), a short before/after post rerunning the 2026-12-03 scaled stand-in table (every row "real improvement" at median 0.7 today).
  evidence: chi/eval/popcorn.py, chi/eval/popcorn_score.py, fix commit, rerun of the scratch guard script (optimize_function copy + leaderboard/benchmark_cmd pointing at a stand-in popcorn script)
  added: 2026-12-03 by the blog routine

- id: pin-action-commit-sha
  status: published 2026-12-15 /blog/pin-github-action-commit-sha-not-tag/
  category: Case study
  funnel: TOFU
  pillar: Build in public
  query: "pin github action to commit sha"
  angle: getchi's first PyPI publish failed with 'docker: manifest unknown' because pypa/gh-action-pypi-publish was pinned to the annotated v1.14.2 tag object (a892a5a), not its commit (dc37677). The Docker action builds its image tag from github.action_ref. Timeline from git + Actions API, live ls-remote/rev-parse/cat-file, GHCR manifest status (404 vs 200), and a pin-checker script run on old and current workflows.
  evidence: commits 07ef3ee, fc700cc; publish runs 30659000122, 30659393726 (failed), 30659558957 (success); PyPI upload 0.1.0 2026-07-31T19:34:16Z; create-docker-action.py + action.yml @ dc37677; ghcr.io manifests 2026-12-15; angles.md tagpin, drafts/2026-11-05.md
  added: 2026-12-15 by the blog routine (only 3 open topics, all Release posts waiting on unlanded fixes; X log quiet since 11-05)

- id: code-hash-eval-cache
  status: published 2026-12-16 /blog/cache-agent-eval-results-by-code-hash/
  category: Deep dive
  funnel: MOFU
  query: "cache agent eval results by code hash"
  angle: What counts as "the same candidate". chi's code hash normalizes CRLF, trailing whitespace and trailing blank lines, so a reformatted copy hits the experiments cache and is never re-benchmarked, while a comment-only edit pays a full eval. When that's right, when it hides a flaky first measurement, and what to hash instead (AST, normalized tokens).
  evidence: angles.md samecode, chi/ledger hashing code (find the normalizer), chi/eval/runner.py cache lookup, $0 repro on problems/optimize_function. Check overlap with /blog/multi-agent-shared-memory-vs-message-passing/ and /blog/lessons-running-multi-agent-llm-fleet/ first
  added: 2026-12-15 by the blog routine

- id: agent-evidence-truthiness
  status: published 2026-12-19 /blog/validate-structured-output-coding-agent/
  category: Deep dive
  funnel: TOFU
  query: "validate structured output from coding agent"
  angle: "Evidence is mandatory" was a truthiness test: chi deadend rejected '', {}, [], 0 but accepted "trust me" and true as evidence. A general post on validating what an agent hands back (schema, not truthiness), rerun on current main to see what changed.
  evidence: angles.md evidencecheck, chi/cli.py deadend/challenge (re-locate lines), $0 CLI repro. Check overlap with /blog/multi-agent-system-repeats-failed-approaches/ first
  added: 2026-12-15 by the blog routine

- id: block-command-keep-feedback-loop
  status: published 2026-12-17 /blog/block-command-ai-agent-without-breaking-it/
  category: Case study
  funnel: TOFU
  query: "block a command for an AI agent without breaking it"
  angle: The first popcorn-cli shim refused every `submit`, but popcorn routes benchmark/test/profile through `submit --mode ...`, so it cut the agents' feedback loop and the live dogfood produced fabricated scores. Guard the irreversible call (--mode leaderboard), not the command name. Old vs current shim replay.
  evidence: angles.md shimoverblock, commits 10f7362 and 7da84c7, current shim source, drafts/2026-10-19.md. Check overlap with /blog/sandbox-ai-coding-agents-safely/ and /blog/auto-submit-agent-loop-leaderboard/ first
  added: 2026-12-15 by the blog routine

- id: export-best-candidate
  status: published 2026-12-23 /blog/agent-loop-result-to-pull-request/
  category: Guide
  funnel: BOFU
  query: "turn agent loop result into a pull request"
  angle: From run directory to merged code. Export the champion, branch from the run's starting commit, run the repo's own tests, put ledger evidence in the commit message. Re-angled 2026-12-23 from "where the champion lives", which /blog/inspect-coding-agent-run-history/ already covers.
  evidence: angles.md championexport, chi CLI export/status commands (verify they exist on 0.2.0), `chi run examples/offline.yaml` ($0). Check overlap with /blog/inspect-coding-agent-run-history/ first
  added: 2026-12-15 by the blog routine

- id: popcorn-shim-gaps-fix
  status: open
  category: Release
  funnel: BOFU
  query: "agent command guard case sensitive bypass"
  angle: Once main lowercases the mode in the popcorn shim, treats `--profile`/`--profile-brev` as non-ranked modes, and installs the shim under both `popcorn-cli` and `popcorn`, a short before/after post rerunning the 2026-12-17 replay table (current shim: --profile refused, --mode LEADERBOARD and --mode=Leaderboard passed as ranked, `popcorn` alias resolves to the real binary).
  evidence: chi/eval/popcorn_shim.py:29-44,61-71, fix commit, rerun of the scratch replay (old/new SHIM_SOURCE + agent_env against a stand-in following popcorn-cli f8d6a39 src/cmd/mod.rs:265, src/service/mod.rs:1129-1135, install.sh:93-100)
  added: 2026-12-17 by the blog routine

- id: context-guard-unregistered-models
  status: published 2026-12-21 /blog/llm-agent-context-overflow-local-model/
  category: Guide
  funnel: MOFU
  query: "llm agent context window overflow local model"
  angle: chi's litellm_loop ends an iteration at 80% context fill, but it reads the limit from litellm's model registry, and build_adapter never passes the context_limit override, so a model the registry doesn't list (ollama_chat/*, openai/<custom>) runs with the guard off. Verified 2026-12-20 on litellm 1.91.4 with the bundled map: claude-sonnet-4-5 200000, gpt-4o 128000, ollama/llama3 8192, ollama_chat/qwen2.5:1.5b None, openai/my-local-model None. Pair with what the server does on overflow (fetch Ollama's num_ctx docs and date them).
  evidence: chi/agents/litellm_loop.py:72-91,117-128 (CONTEXT_GUARD 0.8, registry lookup), chi/agents/registry.py build_adapter (no context_limit kwarg), chi/config.py coder fields, LITELLM_LOCAL_MODEL_COST_MAP=True lookup script, a scripted completion_fn run showing context_pct stays None
  added: 2026-12-20 by the blog routine

- id: local-llm-coding-agent-loop
  status: open
  category: Guide
  funnel: MOFU
  query: "run coding agent loop with local LLM ollama"
  angle: Point a chi litellm_loop coder at a local model, step by step, and say plainly what changes: $0 cost so the dollar budget never trips, the context guard is off for unregistered model names, and small models often don't call tools. Needs a real local-model run.
  evidence: chi/agents/litellm_loop.py, chi/providers/llm.py:19-30 (unpriced -> $0), a real `chi run` against a local Ollama model. Blocked 2026-12-20: auto mode refused starting `ollama serve` and pulling weights inside the routine, so this needs the owner's approval or a pre-provisioned model
  added: 2026-12-20 by the blog routine

- id: context-limit-config-fix
  status: open
  category: Release
  funnel: BOFU
  query: "set context window limit for local model agent loop"
  angle: Once main lets a coder set context_limit in fleet.yaml (CoderCfg field passed through build_adapter) and/or checks the prompt size before each call, a short before/after post rerunning the 2026-12-21 three-fleet scripted guard repro (local name: context_pct null, 15 calls; gpt-4o: guard at 94% after the call; overflow: coder failed). Note the limit must match the Ollama server's num_ctx, since prompt_eval_count is post-truncation.
  evidence: chi/agents/litellm_loop.py:71-91,117-131, chi/agents/registry.py:74-78, chi/config.py:10-19, fix commit, rerun of scratch guard.py (start_run with a fake completion_fn on problems/optimize_function)
  added: 2026-12-21 by the blog routine

- id: subprocess-timeout-orphans
  status: published 2026-12-22 /blog/python-subprocess-timeout-child-processes/
  category: Deep dive
  funnel: TOFU
  query: "python subprocess timeout child processes still running"
  angle: subprocess.run's timeout kills one process. Workers the candidate started survive, share the CPU with the next measurement, and can make a really faster candidate lose; a timed-out agent CLI's background job can edit and score the next iteration. Fix is a session plus killpg.
  evidence: chi/eval/runner.py:31-35, chi/eval/sample.py:26, chi/agents/sandbox.py:41-44, Python 3.15 subprocess docs, $0 scripted runs 2026-12-22 (hang x0/x1/x3 then a 2x candidate, 6 runs each; fake agent CLI with a late job)
  added: 2026-12-22 by the blog routine

- id: timeout-process-group-fix
  status: open
  category: Release
  funnel: BOFU
  query: "kill process group on timeout benchmark harness"
  angle: Once main runs eval and agent commands in their own session and kills the group on exit (and kills the named container for the Docker sandbox), a short before/after post rerunning the 2026-12-22 hang table (3 hangs - 12 leftovers, good candidate beat baseline 0 of 6; with killpg 6 of 6) and the late-job agent repro.
  evidence: chi/eval/runner.py:31-35, chi/eval/sample.py:26, chi/eval/popcorn.py:70,79, chi/agents/sandbox.py:41-44,110-119, fix commit, rerun of the scratch scripts (optimize_function copy with timeout_seconds 2, four-process hanging candidate; fake agent CLI with a 5s job against a 4s iteration timeout)
  added: 2026-12-22 by the blog routine

- id: session-champion-export-fix
  status: open
  category: Release
  funnel: BOFU
  query: "export champion from chi session"
  angle: Once main makes the in-session /champion honor --export (the docs say it does; the handler ignores its args), a short note folded into the next release post.
  evidence: chi/session/engine.py:800-813, website/content/docs/getting-started.md:60, fix commit, rerun of `/champion --export out.py` (no file written on 2026-12-23)
  added: 2026-12-23 by the blog routine

- id: sqlite-shared-connection-threads
  status: published 2026-12-24 /blog/sqlite-check-same-thread-false-thread-safe/
  category: Case study
  funnel: TOFU
  query: "sqlite check_same_thread=False thread safe"
  angle: The flag removes an exception, not the race. chi needed two fixes two days apart (b1e234e, then the lock in a128515), and the unlocked version returns wrong rows with no error.
  evidence: chi/store/db.py, chi/store/tasks.py:36-50, commits b1e234e + a128515, drafts/2026-10-26.md, angles.md `heartbeat`, scratch hammer/store/rollback scripts
  added: 2026-12-24 by the blog routine

- id: agent-loop-busy-spin
  status: published 2026-12-25 /blog/agent-loop-calls-llm-with-nothing-new/
  category: Deep dive
  funnel: MOFU
  query: "agent loop calls LLM repeatedly with nothing new"
  angle: A control loop with no idle path turns an empty round into a paid planner call. Replan only when something moved, and wait when nothing did. Needs a fresh replay before writing; check overlap with coding-agent-loop-without-llm-planner.
  evidence: angles.md `fastspin`, commit 10fa142, chi/director/loop.py, drafts/2026-10-30.md
  added: 2026-12-24 by the blog routine

- id: planner-starves-agents
  status: published 2026-12-27 /blog/multi-agent-planner-assigns-same-agent/
  category: Deep dive
  funnel: MOFU
  query: "multi-agent planner assigns work to same agent"
  angle: On a stuck round the strategist gives its new direction to sorted(strategies)[0], so one coder churns and the others never move. Replay it, then compare a least-recently-reassigned pick. Check main first, since it may be fixed by then.
  evidence: angles.md `strategypick`, chi/director/strategy.py, drafts/2026-11-03.md
  added: 2026-12-24 by the blog routine

- id: director-brain-cost-tracking
  status: open
  category: Release
  funnel: BOFU
  query: "track llm planner cost in agent loop"
  angle: Once main records the director brain's spend (strategist/researcher CLI calls) as events so cost_ceiling_usd sees it, a short before/after post rerunning the 2026-12-25 busy-spin replay (old loop: 20,001 brain calls in 6s with cumulative_cost $0.00).
  evidence: chi/session/operator.py:475-485, chi/director/loop.py:183, chi/director/round.py:62-64, fix commit, rerun of scratch replay2.py (pre-fix loop.py from ed1b17b vs main, real Strategist/Researcher, counting brain)
  added: 2026-12-25 by the blog routine

- id: guard-retry-until-pass
  status: published 2026-12-26 /blog/rerun-benchmark-check-until-it-passes/
  category: Case study
  funnel: TOFU
  pillar: Evaluation integrity
  query: "rerun benchmark check until it passes"
  angle: A NoiseGuard refutation demotes the round but leaves the lucky row as ledger champion, so every later round looks improving and re-runs the guard against the old best until one 3-sample median passes. Measured on unchanged code with the real evaluator, guard and Director.
  evidence: chi/store/ledger.py:58-66, chi/director/review.py:54-55, chi/director/loop.py:103-110,131-134,155-159, chi/eval/noise.py:35-50, chi/session/director_runner.py:27-58, chi/eval/runner.py:122-143, angles.md refutedchamp, $0 runs 2026-12-26 (same.py, guard.py, replay_real.py, replay.py)
  added: 2026-12-26 by the blog routine (from angles.md refutedchamp; yesterday was Deep dive/MOFU; every open topic waited on an unlanded fix, repeated yesterday's category/funnel, needed a local model, or cannibalized chi-vs-pi)

- id: guard-retry-fix
  status: open
  category: Release
  funnel: BOFU
  query: "noise guard pooled samples benchmark"
  angle: Once main pools guard samples per code hash, stores the refuted median as the row's score (or demotes the row), and/or scales promote_margin_pct to measured noise_std, a before/after post rerunning the 2026-12-26 replays (lucky row confirmed in 7/8 real-director runs; identical code passed the guard 21/40 vs its typical score).
  evidence: chi/director/loop.py:103-110,155-159, chi/eval/noise.py, chi/store/ledger.py:58-66, fix commit, rerun of scratch replay_real.py / guard.py on optimize_function
  added: 2026-12-26 by the blog routine

- id: strategist-rotation-fix
  status: open
  category: Release
  funnel: BOFU
  query: "rotate planner directions across agents"
  angle: Once main picks the reassigned coder by least-recently-reassigned (optionally weighted by per-coder scores from experiments.author), lists every coder's current direction in the steering block instead of only the newest, and addresses each coder by id in its own prompt (litellm_loop has no agent id today), a short before/after post rerunning the 2026-12-27 replay (10 stuck rounds: alphabetical 0/10/0, worst-score 0/0/10, rotation 3/4/3). Also fold in the concepts.md wording ("weakest coder", "per-coder progress" in the digest).
  evidence: chi/director/strategy.py:66-70, chi/director/types.py:22-31, chi/agents/litellm_loop.py:44-64, website/content/docs/concepts.md:20-30, fix commit, rerun of scratch replay.py (real Director/Strategist/Store, stub fleet slice + stub brain, coders codex/claude/gemini)
  added: 2026-12-27 by the blog routine

- id: benchmark-min-or-median
  status: published 2026-12-28 /blog/benchmark-minimum-or-median/
  category: Guide
  funnel: TOFU
  pillar: Evaluation integrity
  query: "benchmark minimum or median"
  angle: Which statistic to report from repeated timings, measured. Minimum finds a real 5% gain on a busy host where the median misses 9 of 56; both approve a candidate that is slow on 30% of calls, and only the mean charges for it.
  evidence: chi/eval/runner.py:122-144, problems/optimize_function/bench.py, timeit docs, pyperf docs, arXiv 1608.04295, scratch timing runs 2026-12-28 (900 quiet + 284 busy rounds, real evaluator replay)
  added: 2026-12-28 by the blog routine

- id: noise-std-warning
  status: open
  category: Release
  funnel: BOFU
  query: "benchmark standard deviation warning bimodal timings"
  angle: Once main surfaces experiments.noise_std (in chi ledger / chi champion, or as a warning when a champion's spread is far above the baseline's) and/or lets problem.yaml choose the statistic, a short before/after post rerunning the 2026-12-28 spiky candidate (beat the baseline 30/40 through the real evaluator; noise_std over 1 ms in 39/40 vs 3/40 for the baseline).
  evidence: chi/eval/runner.py:142-144, chi/store/schema.sql noise_std (written, never read outside the eval cache), fix commit, rerun of the scratch evalchi.py
  added: 2026-12-28 by the blog routine

- id: env-vars-api-keys
  status: published 2026-12-29 /blog/coding-agent-environment-variables-api-keys/
  category: Deep dive
  funnel: MOFU
  pillar: Safety
  query: "coding agent environment variables API keys"
  angle: Every subprocess in an agent loop inherits the loop's provider keys, including the code being benchmarked. A careless error message sends a key to the model provider. `env -i` in problem.yaml fixes the environment path; files and /proc stay open.
  evidence: chi/userconfig.py:165-172, chi/eval/runner.py:31-35, chi/eval/popcorn_shim.py:74-88, Claude Code and Codex docs, scratch runs 2026-12-29 with fake keys
  added: 2026-12-29 by the blog routine

- id: eval-env-allowlist-fix
  status: open
  category: Release
  funnel: BOFU
  query: "benchmark subprocess env allowlist api keys"
  angle: Once main starts evaluator commands with an allowlisted environment (and gives coders an env setting in fleet.yaml), a short before/after post rerunning the 2026-12-29 fake-key probes (default - both keys visible in 5 of 5 samples and in the run_eval tool result; `env -i` - none).
  evidence: chi/eval/runner.py:31-35, chi/config.py CoderCfg, fix commit, rerun of the scratch probe and crash candidates on an optimize_function copy
  added: 2026-12-29 by the blog routine

- id: stale-pyc-same-second
  status: published 2026-12-30 /blog/python-running-old-code-stale-pyc/
  category: Guide
  funnel: TOFU
  pillar: Evaluation integrity
  query: "python running old code after edit"
  angle: A same-size edit in the same second reuses a stale .pyc, so a benchmark can score code it never ran. Which fixes work (-B from the first run, runpy) and which don't (-B late, waiting, --check-hash-based-pycs).
  evidence: Python import and cmdline docs, CPython _bootstrap_external.py, chi/eval/runner.py, problems/optimize_function, scratch runs 2026-12-30
  added: 2026-12-30 by the blog routine

- id: stale-pyc-fix
  status: open
  category: Release
  funnel: BOFU
  query: "benchmark harness stale pyc candidate"
  angle: Once main loads candidates from source in the example packs (or clears __pycache__ before each evaluation), a short before/after post rerunning the 2026-12-30 replay (default - broken code passed 8 of 15 runs, champion in 6).
  evidence: problems/*/check.py and bench.py, chi/eval/runner.py, fix commit, rerun of the scripted `+=` / `-=` replay
  added: 2026-12-30 by the blog routine

- id: parse-claude-stream-json
  status: published 2027-01-01 /blog/parse-claude-code-stream-json/
  category: Deep dive
  funnel: MOFU
  pillar: Loop reliability
  query: "parse claude code stream-json output"
  angle: Three quiet misreadings of `claude -p --output-format stream-json` - input_tokens leaves out cached input, one response spans several assistant lines with the same id, and a killed run has no result line. chi makes the first and third. Tested parser included.
  evidence: chi/agents/json_stream.py:69-104,164-201, chi/director/round.py:62-64, real Claude Code 2.1.358 against a local stub Messages API with a fake key 2027-01-01, code.claude.com headless / cost-tracking / agent-loop docs
  added: 2027-01-01 by the blog routine

- id: stream-json-accounting-fix
  status: open
  category: Release
  funnel: BOFU
  query: "track claude -p token usage after timeout"
  angle: Once main counts cached input in json_stream token totals, records a timed-out iteration's cost as unknown (with an input-token floor from the streamed messages), and counts undecodable lines, a short before/after post rerunning the 2027-01-01 stub runs (today - finished run stored 24 of 46,024 input tokens; timed-out run stored 0 tokens and $0.00 after 23,012 reported).
  evidence: chi/agents/json_stream.py:69-104,170-201, chi/director/round.py:62-64, fix commit, rerun of the scratch stub.py runs through chi run with the real claude CLI
  added: 2027-01-01 by the blog routine

- id: parallel-agents-benchmark-contention
  status: published 2027-01-02 /blog/run-benchmarks-in-parallel-coding-agents/
  category: Guide
  funnel: TOFU
  query: "run benchmarks in parallel"
  angle: Agents sharing a machine time each other. Measure the contention, show real speedups scored as losses, and serialize the benchmark with flock -F.
  evidence: chi/orchestrator/loop.py (one thread per coder, baseline measured first, no eval lock), chi/eval/runner.py, scripted fleets of 1/4/8 through start_run, flock timeout test
  added: 2027-01-02 by the blog routine

- id: eval-lock-fix
  status: open
  category: Release
  funnel: BOFU
  query: "serialize benchmarks across parallel agents"
  angle: Once main serializes benchmark commands across a fleet's coders (or warns when they overlap), a short before/after post rerunning the 2027-01-02 fleet table (8 agents - 18 of 20 real 20% speedups scored slower than the baseline; flock -F - 1 of 20).
  evidence: chi/eval/runner.py, chi/orchestrator/loop.py, fix commit, rerun of scratch fleet.py (16 candidates, 4 with 20% less work, 5 shuffled runs per setup)
  added: 2027-01-02 by the blog routine
