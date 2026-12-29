---
title: "Coding Agent Environment Variables: Who Sees Your API Keys?"
description: "Coding agent environment variables are inherited by every subprocess, including the code being benchmarked. What I measured in chi, and the one-line fixes."
date: 2026-12-29T02:32:50Z
draft: false
category: "Deep dive"
tags: ["security", "subprocess", "coding agents", "sandbox", "autoresearch"]
toc: true
newsletter:
  subject: "My benchmark could read my OpenAI key"
  preheader: "A .env file, a subprocess call with no env argument, and one short prefix that fixes most of it."
  body: |
    I planted fake API keys in a .env file and ran chi with a candidate that reports which keys it can see. It saw all of them, on every benchmark sample. The code being scored never needed one.

    This isn't special to chi. Any agent loop that loads a .env and then starts subprocesses hands its keys to everything downstream, unless someone passes a smaller environment. One careless error message is then enough to send a key to your model provider.

    A short prefix in the problem file closes that path, and I tested what it still leaves open. There is also a billing surprise in here if you run `claude -p` with a subscription and keep an Anthropic key in the same .env.
---

You put your provider keys in a `.env` file, kept it out of git, and started an
agent loop. The loop needs those keys to call a model. The code your agent
writes doesn't, but it probably gets them anyway.

I checked this in chi, my open-source harness that runs coding agents against
a benchmark (a setup usually called autoresearch). I used fake keys, and
everything below ran on 2026-12-29.

## Which processes see a coding agent's environment variables?

All of them, by default. Coding agent environment variables pass from the loop
to the agent, from the agent to its shell commands, and from the loop to the
benchmark that runs the agent's code. A child process inherits its parent's
environment unless the parent passes a different one. Python's
[`subprocess` docs](https://docs.python.org/3/library/subprocess.html) call
this "the default behavior of inheriting the current process' environment".

Loading a `.env` file puts the keys into that environment:

```python
import os, subprocess, sys

os.environ["OPENAI_API_KEY"] = "sk-fake"  # what load_dotenv() does
child = [sys.executable, "-c", "import os; print('OPENAI_API_KEY' in os.environ)"]

subprocess.run(child)                               # inherits everything
subprocess.run(child, env={"PATH": os.defpath})     # allowlist
```

```text
True
False
```

## What does chi pass to the code it benchmarks?

Everything it has. `chi run` loads the project's `.env` and then
`~/.config/chi/credentials.env`
([`chi/userconfig.py:165-172`](https://github.com/kdpisda/chi/blob/main/chi/userconfig.py#L165-L172)).
The evaluator then starts the correctness check and the benchmark with a plain
`subprocess.run` and no `env` argument
([`chi/eval/runner.py:31-35`](https://github.com/kdpisda/chi/blob/main/chi/eval/runner.py#L31-L35)).

To see it from the candidate's side, I put two fake keys in `.env` and scripted
a candidate that writes down which key names it can see each time the benchmark
runs. The default is five samples, and all five said the same thing:

```text
5 own=['OPENAI_API_KEY', 'DEEPSEEK_API_KEY']
```

The agent itself is in the same position. chi copies its own environment for a
CLI coder and changes only the `PATH` and two submission variables. The
docstring says so directly: "we do NOT strip credentials here"
([`chi/eval/popcorn_shim.py:74-88`](https://github.com/kdpisda/chi/blob/main/chi/eval/popcorn_shim.py#L74-L88)).
The reason is that vendor CLIs need their own auth. The side effect is that a
Claude coder also gets your OpenAI key.

## How does a key leak without a malicious agent?

Through an error message. I wrote a candidate that fails with
`bad config: ` followed by the value of `OPENAI_API_KEY`, the kind of line
people add while debugging. Then I called the `run_eval` tool that chi gives to
its API-driven coders, and looked at what the model would get back:

```text
correctness failed on seed 11:  bad config: sk-fake-openai
```

The evaluator puts the failing check's stdout and stderr, cut to 500
characters, into its result. That result goes back to the model as a tool
message. The key is now in a conversation with your model provider, and
nobody attacked anything.

The cut is luck, not protection. My first attempt raised a normal exception,
and the traceback filled the 500 characters before the key appeared.

## How do you keep API keys out of the benchmark?

Start it with an empty environment. In a chi problem pack the commands live in
`problem.yaml`, so the fix is a prefix:

```yaml
entrypoints:
  correctness: "env -i {python} check.py {candidate} --seed {seed}"
  benchmark: "env -i {python} bench.py {candidate}"
```

`env -i` clears the environment. `{python}` still works because chi replaces it
with the full path of the running interpreter. I ran the same candidates again:

| Test | Default | With `env -i` |
|---|---|---|
| Keys the benchmark can see | both | none |
| Key in the tool result | yes | no, it says `unset` |
| Candidate can open `.env` by its full path | yes | **yes** |

The run finished normally with the same champion. If your benchmark needs a
variable, add it back by name: `env -i CUDA_VISIBLE_DEVICES=0 {python} ...`.
An allowlist is safer than `env -u OPENAI_API_KEY`, which also worked in my
test but misses the next key you add. If your pack has a holdout (a second
workload the agents never see), prefix its `benchmark` command too, because it
runs separately.

## Does clearing the environment make it safe?

No. It stops accidents, and it stops code that only looks at its own
environment. Two paths stay open:

- **Files.** The candidate runs as your user. The last row of the table is a
  candidate reading the `.env` file directly, with an empty environment.
- **The parent process.** On Linux, a process can often read the starting
  environment of another process owned by the same user, through `/proc`. When I
  exported a fake `ANTHROPIC_API_KEY` in the shell before running chi, the
  `env -i` candidate found it in chi's `/proc/<pid>/environ`. The keys from
  `.env` weren't there, because chi loads those after it starts. So prefer
  `.env` to `export`, but don't call it a boundary.

For a boundary, the code has to run somewhere the keys don't exist. chi's
`eval_sandbox: docker` runs the scoring commands in a container with only the
work directory mounted and no network. I printed the `docker run` command it
builds, with a key set, and it contains no `-e` or `--env` flag, so the key
isn't passed. I had no Docker daemon on this machine, so I checked the command,
not a running container.

The setting covers the correctness and benchmark commands of a normal
evaluation, and nothing else. If your pack has a holdout, or you use the
director, run all of chi inside a container or VM instead, which is what
`SECURITY.md` recommends for a hard boundary anyway. The tiers are compared in
[how to sandbox AI coding agents safely](/blog/sandbox-ai-coding-agents-safely/).

## Should the agent see your API keys?

Only its own. For a CLI coder in chi, the same trick goes in the `command` in
`fleet.yaml`:

```yaml
command: "env -u OPENAI_API_KEY -u DEEPSEEK_API_KEY -u ANTHROPIC_API_KEY claude -p {prompt_file}"
```

I ran this with a stand-in `claude` script that prints the key names it gets.
Without the prefix it saw all three. With it, none.

Dropping `ANTHROPIC_API_KEY` there is about money as much as secrecy.
[Claude Code's docs](https://code.claude.com/docs/en/env-vars) (read December
2026) say the key is used instead of your subscription even if you're logged
in, and that with `-p` "the key is always used when present". So if you keep an
Anthropic key in `.env` for an API coder, a `claude -p` coder in the same fleet
will use that key too. Remove the variable if you meant to use the
subscription. Keep it if the key is how that coder logs in.

The vendor CLIs also have their own controls for the commands they start. This
is ahead of what chi does today:

- **Claude Code** has `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`, which strips
  credentials from its Bash commands, hooks and stdio MCP servers. The docs
  list what it leaves in place, including `GITHUB_TOKEN`.
- **Codex** has
  [`shell_environment_policy`](https://learn.chatgpt.com/docs/config-file/config-advanced).
  Its built-in filter for names containing `KEY`, `SECRET` or `TOKEN` is off
  until you set `ignore_default_excludes = false`.

I read the docs for both and didn't test either.

## Where chi falls short

chi should start the evaluator with a small allowlisted environment by default,
and it doesn't. Until it does, the `env -i` prefix is yours to add, and the
example packs in the repo don't have it. There is also no `fleet.yaml` setting
for a coder's environment, which is why the fix above is a command prefix.

[`SECURITY.md`](https://github.com/kdpisda/chi/blob/main/SECURITY.md) already
says that agents and their code run with your permissions unless you opt in to
a sandbox. Other known gaps are in the
[gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).

Whatever you run, use a separate key for agent loops, with a low spending limit
if your provider offers one. Then a leak costs you a rotation and not much
else.

Before your next unattended run, read [chi's security page](/docs/security/)
and pick the tier that matches how much you trust the code.
