---
title: "Files and folders"
weight: 50
description: "What Xaden keeps in a repository and on a machine."
---

## In a repository that has Xaden

```text
xaden/
  xaden.conf            settings (see Configuration)
  RULES.md              rules for assistants; generated, do not edit
  README.md             what this folder is
  footprint.txt         the paths outside xaden/ that Xaden touched
  requirements/         requirement files in epic folders; local generated INDEX.md (open work) and INDEX-full.md (every requirement)
  personas/             user personas
  security-reviews/     recorded security reviews
  baselines/            findings that existed at adoption
  prompts/              optional: replaces a default prompt of the same name
  threat-model.md       written at kickoff (new projects start with a template)
AGENTS.md               shared project rules outside a marked block that points to xaden/RULES.md
.aidd/                  optional: the AI-Driven Dev framework, written by `xaden aidd enable`; AGENTS.md then holds a second block, marked xaden:aidd
.claude/commands/       Claude Code slash commands, for Claude users
.github/workflows/xaden.yml            the CI job, pinned to a version and checksum
.github/workflows/xaden-settings.yml   the independent settings gate, run from the base branch
```

On Forgejo (`forge = forgejo` in `xaden/xaden.conf`, or an `origin` host other than github.com) the workflows are in `.forgejo/workflows/` instead.

New projects also get a `README.md`, `.gitignore`, `VERSION`, `CHANGELOG.md` and `SECURITY.md`; those belong to the project, not to Xaden.

New and adopted projects ignore both requirement indexes in `xaden/requirements/.gitignore`. Requirement files are the source of truth;
`xaden context` and `xaden project check` regenerate the indexes when both are ignored and neither is tracked. Tracking either index keeps
legacy stale-index validation, even after adding ignore entries. Existing projects can opt in without changing their requirements; see
[Keep generated indexes out of parallel merges]({{< relref "docs/developer-guide/build-features" >}}).

The `xaden-settings.yml` workflow runs on `pull_request_target` with the base branch's pinned Xaden, reading pull-request files only as
Git data. Its `settings` job must be a required status check on the default branch; older projects get a candidate from `xaden project pin`
as `xaden-settings.yml-dist`. See [Configuration]({{< relref "docs/reference/configuration" >}}).

Shared project rules belong in `AGENTS.md` outside the Xaden markers. Link longer project-owned documents from there instead of duplicating
them. Keep no `CLAUDE.md`: while one exists in the project or a folder above it, Claude Code (2.1.277 and later) skips every `AGENTS.md`.
`xaden project adopt` and `xaden project pin` move the text of a root `CLAUDE.md` to the end of `AGENTS.md`, under `## Moved from CLAUDE.md`, and delete the file. Xaden owns only its marked block; `xaden/RULES.md` is generated from the pinned version and must not be edited.
Pinning leaves `AGENTS.md` unchanged, repeated adoption is refused without rewriting it, and removal preserves text outside the block,
even when the footprint says `created-block`. See [Add Xaden to a repository]({{< relref "docs/developer-guide/add-xaden-to-a-repository" >}}).

## What `xaden/footprint.txt` records

One line per place outside `xaden/` that Xaden changed, so `xaden project remove` can undo exactly that.

| Kind | Meaning | `xaden project remove` |
|------|---------|----------------|
| `block` | a marked block in a file that existed | removes the block |
| `created-block` | a marked block in a file Xaden created | removes the block, and the file if nothing else is left |
| `line` | the line `@AGENTS.md` in an existing `CLAUDE.md` (written by an older Xaden; `xaden project pin` drops it) | removes the line |
| `created-line` | `CLAUDE.md` created by an older Xaden | removes the line, and the file if nothing else is left |
| `hook-block` | a block in a hook file of the repository (husky) | removes the block, and the file if only a shebang is left |
| `file` | a file Xaden added, such as the workflow | deletes it |
| `preset-file` | a configuration file of a preset | deletes it |

## Markers

Xaden's blocks are delimited by `<!-- xaden:begin -->` and `<!-- xaden:end -->` in Markdown files, and by `# >>> xaden >>>` and
`# <<< xaden <<<` in hook files. Text outside the markers is never changed.

## Outside the working tree

| Where | What |
|-------|------|
| `.git/hooks/pre-commit`, `.git/hooks/commit-msg` | a block that calls `xaden hook` (plain git, pre-commit, lefthook). Not shared by git; `xaden project setup` creates it in each clone. |
| `.git/xaden/last-check` | the results of the last full `xaden check`, read by `--report` and `--verify-report`. Never committed; each worktree has its own. |
| `.git/xaden-update-check` | the cached result of `xaden core upgrade --check --if-due`. Never committed; every worktree of the clone shares it. |

## On a machine

| Path | What |
|------|------|
| `~/.local/bin/xaden` | the link to `scripts/xaden.sh` of the current version (of the clone, for a git install) |
| `~/.local/share/xaden/versions/<version>/` | every installed Xaden version, one folder each; `XADEN_HOME` moves the parent folder |
| `~/.local/share/xaden/current` | a link to the active version; `xaden core upgrade` moves it |
| `~/.xaden` | the Xaden folder of a git install, for contributors ([Contributing]({{< relref "docs/contributing" >}})) |
