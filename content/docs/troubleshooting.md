---
title: "Troubleshooting"
weight: 7
description: "Symptoms, causes and fixes, by area."
toc: top
---

Find your symptom, read the cause, apply the fix. Exit codes are listed in [Exit codes and environment]({{< relref "docs/reference/exit-codes-and-environment" >}}).

## Install and PATH

### `xaden: command not found`

**Cause:** `~/.local/bin` is not on your `PATH`.
**Fix:** add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` or `~/.zshrc` and open a new terminal. Check with `xaden version`.

### The installer says a file named `xaden` exists and is not a link to a Xaden

**Cause:** another file or link of that name is in the folder. The installer never overwrites it.
**Fix:** remove or rename that file, then run the installer again. A link to a former Xaden is replaced without this message. To get a newer release, run `xaden core upgrade` ([Update Xaden]({{< relref "docs/admin-guide/update-xaden" >}})).

### The checks end with INCOMPLETE

**Cause:** a tool is missing: shellcheck, gitleaks or semgrep. A skipped check is never counted as passed.
**Fix:** install the tool ([Requirements and platforms]({{< relref "docs/admin-guide/requirements-and-platforms" >}})). CI and releases treat a missing tool as a failure.

### The messages show strange symbols

**Cause:** your terminal or log does not render the signs.
**Fix:** set `XADEN_PLAIN=1`.

## Creating and adopting

### A command says it must run inside a project

**Cause:** you ran a project command (for example `xaden check`, `xaden project pin` or `xaden aidd status`) outside a git repository.
**Fix:** change into the project, or start one with `xaden project create <name>`, or add Xaden to a clone with `xaden project adopt`.

### A command says this repository has not adopted Xaden

**Cause:** you are in a git repository that has no `xaden/xaden.conf`.
**Fix:** run `xaden project adopt` in it.

### `xaden project adopt` says this is not a git repository

**Cause:** the folder is not in a Git repository and none was set up: you declined the question, there is no terminal, or you used `--scan` or `--plan`. Xaden never sets up a repository in your home folder or in `/`.
**Fix:** run it inside a clone, accept the setup question in a project folder, or use `xaden project adopt --init` to set up Git without that question. Add `--yes` to apply the adoption without a terminal. `--scan` and `--plan` never set up Git; you can also run `git init` yourself.

### `xaden project adopt` stopped after the plan and did not ask

**Cause:** there is no terminal (a script, a CI job, some editors). Nothing was changed.
**Fix:** run the command it prints, `xaden project adopt --yes`, with the options you used.

### `xaden project adopt` exits with code 4

**Cause:** your hook manager or CI system is not supported.
**Fix:** the message names the manual step. Adopt without that part with `--skip-hooks` or `--skip-ci`.

### The branch or the folder already exists

**Cause:** an earlier adoption left `chore/adopt-xaden` or `<repo>-adopt-xaden`.
**Fix:** finish it, or remove it with `git worktree remove <folder>` and `git branch -D chore/adopt-xaden`.

### `xaden project create --autopilot` exits with code 2

**Cause:** the folder already holds code, a build file or history.
**Fix:** run `xaden project adopt` inside it, or choose another name.

## Checks and modes

### A gap: no `test` check is configured

**Cause:** the repository has no test command that Xaden knows. In `strict` mode a gap is an error; otherwise it is a warning.
**Fix:** add `check.test = <command>` to `xaden/xaden.conf`, or add Xaden's preset: `xaden project add-preset python` or `xaden project add-preset node`. A Python project that uses `unittest` is found by the scan from 0.6.0 on (a `tests/` or `test/` folder with a `test*.py` file that imports it, and no pytest setup); before that, name it: `check.test = python3 -m unittest discover -s tests`.

### A gap: no `audit` (or `security`) check is configured

**Cause:** the project was adopted with the dependency audit (and, for Python, Bandit) in `expect`, and no `check.audit` or `check.security` command maps them. In `strict` mode a gap is an error; otherwise it is a warning.
**Fix:** run `xaden project add-preset python` or `xaden project add-preset node`, which maps `pip-audit` and `bandit`, or `npm audit --audit-level=high`, and install the tools it prints. Or name your own command: `check.audit = <command>`. If the team decides not to audit, take `audit` out of `expect`; that loosens a gate, so it is an approval point.

### A line says `NOT COVERED: pip-audit` (or `bandit`, `npm audit`)

**Cause:** an adopted project from before the audit kinds has no command for a check that a project made by `xaden project create` runs for this stack. The line informs; nothing fails because of it.
**Fix:** map the check as the line says (`check.audit` or `check.security`, `xaden project add-preset <stack>` writes both), then add the kind to `expect` so a missing mapping becomes a gap. Leave it as it is if the team accepts that the audit does not run.

### `check: audit (needs the network)` fails

**Cause:** the audit asks a vulnerability database. Without a network (a train, a locked-down CI runner) it fails with the tool's own message; it is never reported as passed. With a network, the tool found a vulnerable dependency or exited with a status that `findings-status.audit` does not name.
**Fix:** read the tool's output above the message. Offline: run the full check again with a network. A finding names no file, so it cannot go into the baseline: update the dependency, or accept it with the team. In `advisory` mode it only warns.

### The pre-commit hook says `docs/requirements not found` in a repository where `xaden/` is not tracked

**Cause:** the Xaden files are on disk but untracked (listed in `.git/info/exclude`, for example when you work in a repository you do not own). The hook checks the staged files only and used to find no `xaden/` there.
**Fix:** update to a Xaden version that has the fix (0.6.0 or later); the hook then reads the working tree's `xaden/` folder. Until then `xaden check` by hand works, and `git commit --no-verify` is the last resort.

### `xaden check` says `xaden/RULES.md` does not match

**Cause:** the rules file was edited by hand, or another Xaden version generated it.
**Fix:** run `xaden core doctor` to see the versions. If they match, run `xaden project rules` and commit the result.

### `xaden check` fails on a finding you did not cause

**Cause:** the finding is not in the baseline and is in a file your change touches (`changed-files`), or anywhere (`strict`).
**Fix:** fix it. If it existed before Xaden was adopted, ask the team whether it belongs in the baseline; letting a baseline grow is an approval point.

### CI fails with `check settings changed`

**Cause:** the pull request changes `mode`, `hook-checks`, `expect`, a `check.*` or `findings-status.*` line, `require-signature`, the pin, a baseline (it grew) or either Xaden workflow (`xaden.yml` or `xaden-settings.yml`). No mapped command ran, so a changed command line never executed unread.
**Fix:** read the changed lines the run prints. If the change is wanted, a person other than the pull request's author (with `settings-review = solo` in `xaden/xaden.conf`: the author too) adds the label `xaden-settings-accepted` after the last push. Without `solo`, a label from the author, one added before the last push, or one that is removed again does not count.
For an older project, `xaden project pin` offers the independent settings workflow as `xaden-settings.yml-dist` in the workflow folder (`.github/workflows/`, on Forgejo `.forgejo/workflows/`).
Review it, rename it to `xaden-settings.yml`, merge it into the default branch, and make its `settings` job a required status check.
It runs from the base branch on `pull_request_target`, using the Xaden pinned there and reading the pull request only as Git data.
The separate `xaden.yml-dist` candidate updates the main CI workflow; accepting that file alone does not install the independent settings gate.

### A check fails with `failed (exit status N)` although it printed nothing new

**Cause:** the tool exited with a status Xaden does not know as "violations found", so it did not run to the end (a crash, a wrong option, a missing file). In earlier versions such a run could pass when its output was baselined.
**Fix:** read the output above the message and fix the tool. If the status is how your tool reports findings, declare it: `findings-status.<name> = N` in `xaden/xaden.conf`. For `test` this is not possible.

### A warning says `cannot tell which files this run changes`

**Cause:** in `changed-files` mode Xaden had no previous tip or target branch to compare with (a first push, rewritten history, a shallow clone, CI without the event variables). That run checked all files, as `strict` does. `xaden.conf` is unchanged.
**Fix:** let the workflow pass `EVENT_NAME`, `BASE_REF` and `BEFORE_SHA` to the check step and check out the full history (`fetch-depth: 0`). The workflow `xaden project adopt` writes does.

### A warning says baselined findings are fixed

**Cause:** findings in the baseline no longer occur, and this run could not shorten the file (CI, or the pre-commit hook).
**Fix:** run `xaden check` on your machine, not in CI, and commit the smaller baseline.

### A commit is rejected: unknown requirement, or a `feat` without `Refs:`

**Cause:** the commit cites a requirement that does not exist, or a `feat` commit has no `Refs: REQ-nnn` trailer.
**Fix:** look the requirement up with `xaden req list`, or create it with `xaden req new`. The trailer must be in the last paragraph of the message.

### CI fails on a commit message although my hook did not complain

**Cause:** the commit skipped the hook (`--no-verify`, or a clone that never ran `xaden project setup`). The workflow `xaden project adopt` writes runs `xaden verify-commits --ci` on every commit a push or pull request brings, and the log names the commit and the rule.
**Fix:** reword the commit (`git commit --amend` or an interactive rebase on your own branch) so it cites `Refs: REQ-nnn` or, for a `fix`, `Refs: none`, and push again. A project adopted before this check existed gets the step with `xaden project pin`.

### CI fails with `the checkout is shallow` or `cannot read the commit range`

**Cause:** `xaden verify-commits --ci` could not read the commits of the run, so it did not check them. The usual reason is a checkout with the default depth of 1 (`actions/checkout` without `fetch-depth: 0`), or a pull request whose target branch is not in the checkout. Exit status `2` means "could not check", and it applies under every commit convention. Older versions printed `commit messages OK` after looking at one commit.
**Fix:** check out the full history: `fetch-depth: 0` in the `actions/checkout` step. The workflow `xaden project adopt` writes sets it already; a workflow you edited or another CI system must do the same.

### A warning says `commit references: advisory only`

**Cause:** `commit-convention` in `xaden/xaden.conf` is `other`, so the `Refs:` checks only advise. `xaden project adopt` sets it when the history does not follow Conventional Commits (with fewer than 5 commits, when any subject does not).
**Fix:** to enforce the rule set `commit-convention = conventional`; it tightens a gate, so your team reviews the change.

## Versions and downloads

### A command asks `Download and install Xaden <version> now?`

**Cause:** the project pins a Xaden version that is not installed on this machine.
**Fix:** read the version, source and checksum it shows. Answer `y` to install, or press Enter to decline.

### A commit in an IDE fails with exit code 3

**Cause:** the pinned Xaden version is missing, and the IDE has no terminal to ask you in. Nothing was downloaded.
**Fix:** run the `xaden core fetch <version>` that the message shows, in a terminal.

### A download fails with exit code 5

**Cause:** the archive does not match the checksum in `xaden/xaden.conf`, or the checksum differs from the signed one. Nothing was installed.
**Fix:** do not work around it. Check the version number, and ask whoever pinned the version.

### A download fails with exit code 6

**Cause:** the signature of the release is missing (for a release from 0.3.0 on, which was published signed) or does not verify against the keys in `release-signers`. Nothing was installed.
**Fix:** treat it as an attack until proven otherwise. Compare the key in `release-signers` with the one published on this site ([Verify releases]({{< relref "docs/admin-guide/verify-releases" >}})).

### Xaden refuses to run: the project requires signed releases

**Cause:** `require-signature = true` is set, and the installed Xaden has no verified signature on record or its files differ from the signed checksum.
**Fix:** run `xaden core fetch <version>` in a terminal; after a yes it checks the installed copy against the signed checksum and records the result. If it exits with code 6, do not work around it ([Verify releases]({{< relref "docs/admin-guide/verify-releases" >}})).

### `xaden check` says this is one Xaden version and the project pins another

**Fix:** run `xaden core doctor`, then `xaden core fetch <version>` in a terminal.

## Hooks and CI

### The hooks do not run in a teammate's clone

**Cause:** hooks that live in `.git` are not shared. The same happens after `pre-commit install` rewrites the hook.
**Fix:** run `xaden project setup` once in each clone.

### A hook prints `xaden not found`

**Cause:** the command is not on the `PATH` of the program that runs git (an IDE, for example). The check is skipped.
**Fix:** make `~/.local/bin` part of that program's `PATH`, or commit from a terminal. CI re-runs the checks either way.

### The CI job fails at "Install Xaden"

**Cause:** the downloaded Xaden does not match `XADEN_CHECKSUM` in `xaden.yml` (`.github/workflows/` or `.forgejo/workflows/`), or the version tag does not exist.
**Fix:** the version and checksum in the workflow must equal `version` and `checksum` in `xaden/xaden.conf`. `xaden project pin` updates both.
