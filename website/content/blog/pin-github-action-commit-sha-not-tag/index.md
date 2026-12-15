---
title: "Pin GitHub Actions to a Commit SHA, Not the Tag Object's SHA"
description: "Pinned a GitHub Action by SHA and got 'docker: manifest unknown'? You likely pinned an annotated tag object. How to find the commit SHA and check every pin."
date: 2026-12-15T02:33:54Z
draft: false
category: "Case study"
tags: ["github actions", "supply chain", "ci", "postmortem", "release"]
toc: true
newsletter:
  subject: "My first PyPI release failed on a SHA that was real"
  preheader: "40 hex characters, the right tag, a version comment, and a 404 from the registry."
  body: |
    The first time I tried to publish getchi to PyPI, the publish job died in about five seconds with `docker: manifest unknown`. The action was pinned to a full 40-character SHA with a `# v1.14.2` comment. The SHA was real. It was just the wrong kind of object.

    If you pin third-party actions by SHA, which you should, this one is easy to hit: an annotated tag has its own SHA, and the common lookups hand it to you before the commit's.

    The post has the timeline, why a Docker action fails where others might not, and a 20-line script that checks every pin in your workflows. [Read the post](https://getchi.dev/blog/pin-github-action-commit-sha-not-tag/).
---

You pinned every GitHub Action in your workflow to a full commit SHA, the way
the hardening guides say. Then a job fails with `docker: manifest unknown`, on
a SHA you copied from the tag you meant. The likely cause: that 40-character
hash belongs to an annotated tag object, not to the commit the tag points at.
To pin a GitHub Action to a commit SHA, dereference the tag first
(`git rev-parse v1.14.2^{commit}`, or the `^{}` line in `git ls-remote`). This
is how that broke the first PyPI release of chi, and how I check for it now.

## What happened to the first getchi release?

chi is my autoresearch harness, published on PyPI as `getchi`. Its release
workflow builds the wheel and uploads it with
[`pypa/gh-action-pypi-publish`](https://github.com/pypa/gh-action-pypi-publish)
over Trusted Publishing, so no PyPI token is stored anywhere. Every action in
the repo is pinned by SHA. The commit that added the workflow (`07ef3ee`,
written in a coding-agent session) says so in its message: "All actions
SHA-pinned (matches ci.yml posture)".

Here is the timeline from git and the GitHub Actions API, all on July 31, 2026
(UTC):

| Time | Event |
|---|---|
| 18:43 | `07ef3ee` adds `publish.yml` with `pypa/gh-action-pypi-publish@a892a5a…  # v1.14.2` |
| 19:25 | First release run. The publish job fails after 5 seconds |
| 19:31 | Second release run. The publish job fails after 8 seconds |
| 19:33 | `fc700cc` changes the pin to `@dc37677…` and the next release run starts |
| 19:34 | `getchi 0.1.0` appears on PyPI (upload time from the PyPI JSON API) |

The run logs have since expired (the API returns HTTP 410 for them), so the
error text comes from the fix commit's message: "The publish job failed with
'docker: manifest unknown' — pypa/gh-action-pypi-publish is a Docker action,
and it was pinned to the annotated-tag OBJECT sha (a892a5a) instead of the
commit that tag points to." The whole fix is one line of
[`.github/workflows/publish.yml`](https://github.com/kdpisda/chi/blob/main/.github/workflows/publish.yml):

```diff
-      - uses: pypa/gh-action-pypi-publish@a892a5a61159132606e93a2fa6f4358831b04d26  # v1.14.2
+      - uses: pypa/gh-action-pypi-publish@dc37677b2e1c63e2034f94d8a5b11f265b73ba33  # v1.14.2
```

Both lines look equally correct in review. Same length, same comment, both
SHAs real objects in the upstream repo.

## Why does an annotated tag have its own SHA?

Git has two kinds of tags. A lightweight tag is just a name for a commit. An
annotated tag is a separate object in the repository, with its own tagger,
date and message, and that object has its own SHA. The tag object then points
at the commit.

The two lookups I reach for first both answer "what is v1.14.2?" with the
tag object. I checked
against the upstream repo today (December 15, 2026):

```console
$ git ls-remote https://github.com/pypa/gh-action-pypi-publish 'refs/tags/v1.14.2*'
a892a5a61159132606e93a2fa6f4358831b04d26	refs/tags/v1.14.2
dc37677b2e1c63e2034f94d8a5b11f265b73ba33	refs/tags/v1.14.2^{}

$ git rev-parse v1.14.2 v1.14.2^{commit}      # in a clone
a892a5a61159132606e93a2fa6f4358831b04d26
dc37677b2e1c63e2034f94d8a5b11f265b73ba33

$ git cat-file -t a892a5a; git cat-file -t dc37677
tag
commit
```

The `^{}` suffix means "peel": the
[git docs](https://git-scm.com/docs/gitrevisions) describe it as dereferencing
"the tag recursively until a non-tag object is found." `ls-remote` prints the
peeled line second, and only for annotated tags. If you take the first line,
you get the tag object. GitHub's own
[security guidance](https://docs.github.com/en/actions/reference/security/secure-use)
says to pin actions to a "full-length commit SHA", and the word that matters
there is commit.

## Why did only the Docker action break?

Because this action turns its own ref into a container image tag.
`pypa/gh-action-pypi-publish` is a composite action. One of its steps runs
[`create-docker-action.py`](https://github.com/pypa/gh-action-pypi-publish/blob/dc37677b2e1c63e2034f94d8a5b11f265b73ba33/create-docker-action.py),
which reads `github.action_ref` (the ref you wrote after the `@`) and builds
the image name from it:

```python
docker_ref = ref.replace('/', '-')
return f'docker://ghcr.io/{repo}:{docker_ref}'
```

So pinning `@a892a5a…` asks GHCR for an image tagged with the tag object's SHA.
The registry has images for the version and for the commit, but none for
the tag object. I asked the registry directly today, with an anonymous pull token:

| Image tag on `ghcr.io/pypa/gh-action-pypi-publish` | HTTP status |
|---|---|
| `a892a5a…` (tag object) | 404 |
| `dc37677…` (commit) | 200 |
| `v1.14.2` | 200 |

Docker reports a missing manifest as `manifest unknown`. So, as far as I can
reconstruct without the logs, the action's code was fetched and started fine,
and the job died at the image pull.

I haven't tested whether a JavaScript action pinned to a tag object would run.
It doesn't matter much: a tag-object pin is not what the hardening guidance
asks for, so I treat one as a bug whether or not it breaks today.

## How do I check every pin in my workflows?

This is the script I keep next to the repo. For each `uses: owner/repo@<sha>`,
it lists the upstream tags and says what kind of object the SHA is:

```bash
#!/usr/bin/env bash
# For every `uses: owner/repo@<40-hex>` pin, report whether the SHA is a
# commit a tag points to, an annotated tag object, or neither.
grep -rhoE 'uses: [^ @]+@[0-9a-f]{40}' .github/workflows | sort -u |
while read -r _ ref; do
  action=${ref%@*}; sha=${ref#*@}; repo=$(cut -d/ -f1,2 <<<"$action")
  refs=$(git ls-remote --tags "https://github.com/$repo")
  if   grep -q "^$sha.*\^{}$" <<<"$refs"; then kind="commit (peeled tag)"
  elif grep -q "^$sha" <<<"$refs";         then
       tag=$(grep "^$sha" <<<"$refs" | head -1 | cut -f2)
       if grep -q "${tag}^{}" <<<"$refs"; then kind="TAG OBJECT: use $(grep "${tag}^{}" <<<"$refs" | cut -c1-7)"
       else kind="commit (lightweight tag)"; fi
  else kind="no tag points here"; fi
  printf '%-32s %s  %s\n' "$action" "${sha:0:7}" "$kind"
done
```

Run against the original `publish.yml` from `07ef3ee`, it flags the bad pin
and names the fix:

```text
actions/checkout                 11d5960  commit (lightweight tag)
actions/download-artifact        d3f86a1  commit (lightweight tag)
actions/upload-artifact          ea165f8  commit (lightweight tag)
astral-sh/setup-uv               d4b2f3b  commit (peeled tag)
pypa/gh-action-pypi-publish      a892a5a  TAG OBJECT: use dc37677
```

Run against chi's workflows on `main` today, all seven pins come back as
commits. Notice the mix: the `actions/*` tags are lightweight, so the first
`ls-remote` line happens to be the commit, while `setup-uv` and
`pypi-publish` use annotated tags. That's how the habit "copy the first line"
works for months and then doesn't.

"No tag points here" isn't always wrong (you may have pinned a commit on a
branch on purpose), but it's worth a look.

## What does this have to do with agent loops?

The bad pin came out of a coding-agent session, and it passed every check a
reader applies by eye: 40 hex characters, a version comment, a real object
upstream. Plausible output is the failure mode I built chi around. In chi, an
agent's claim that a candidate is faster or correct counts for nothing until
chi's own evaluator measures it. I wrote that up in
[how I stop a coding agent from looping](/blog/stop-coding-agent-looping/) and
[how I check an agent's speedup is real](/blog/verify-coding-agent-speedup-is-real/).
The release pipeline needed the same treatment: a mechanical check, not a
careful look.

## Where this falls short

- **The script only knows tags.** It can't tell you whether a pinned commit is
  the one you meant, only what kind of object it is. Keep the version comment
  and update both together.
- **It doesn't follow nested actions.** A composite action can call other
  actions with its own refs. `pypi-publish` pins `actions/setup-python` by SHA
  inside its `action.yml`, but the script only reads your workflow files.
- **It is not a CI gate yet.** I ran it by hand for this post. chi's CI does not
  run it, and the repo's open work is tracked in the
  [gap analysis](https://github.com/kdpisda/chi/blob/main/docs/autoresearch-gap-analysis.md).
- **The registry results are a snapshot** from December 15, 2026. Image tags
  upstream can change.

This workflow has shipped every getchi release since, including the 0.2.0
that `uv tool install getchi` installs today. If you want to see what chi does at $0, with no API key, start with
[your first autoresearch loop with no API key](/blog/first-autoresearch-loop-no-api-key/).
