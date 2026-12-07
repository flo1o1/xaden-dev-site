---
title: "Configuration"
weight: 40
description: "Every setting in xaden/xaden.conf."
---

`xaden/xaden.conf` holds the settings of a project that has Xaden. It is read by Xaden, never executed, and changed by pull request like
code.

## Format

One setting per line, `key = value`. Lines that start with `#` are comments. Spaces around `=` do not matter. A key that is not listed
below is ignored.

```text
# Xaden settings of this repository.
version = 0.2.3
checksum = 59638a11f21ce827444dad0618533324ae206e191c59814de26049de13b6ea9c
mode = changed-files
commit-convention = conventional
assistants = claude
hook-checks = lint
expect = test,lint,audit
update-check = 1d
check.test = npm test
check.lint = make lint
check.audit = npm audit --audit-level=high
findings-status.audit = 1
```

## Settings

| Key | Values | Meaning |
|-----|--------|---------|
| `version` | `MAJOR.MINOR.PATCH` | The Xaden version the project pins. The tooling that runs is this version; `xaden core doctor` compares it with the installed one. |
| `checksum` | 64 hexadecimal characters | SHA-256 of the paths and contents of the pinned release. A download is installed only if it matches. |
| `mode` | `advisory`, `changed-files`, `strict` | What a new finding does. See below. Default when missing: `strict`. |
| `workflow` | `worktrees`, `branches` | How changes are worked on. `worktrees` (default): one worktree per change, in the `worktrees/` folder. `branches`: one branch at a time in the main checkout, for a project whose running system sees only that folder (a container with a bind mount, fixed ports, a local database, a device); the rules in `xaden/RULES.md` then never ask for a worktree, and a second change waits until the first is pushed. Any other value fails `xaden check`. After a change, run `xaden project rules`. |
| `commit-convention` | `conventional`, `other` | `conventional` enforces Conventional Commits and the `Refs:` trailer, in the commit hook and in CI; `other` lets the `Refs:` checks only advise. `xaden project adopt` reads it from the history: `conventional` with no history, with at least 60 percent of the last 30 subjects (from 5 commits on) or with every subject (fewer than 5 commits) following Conventional Commits; otherwise `other`. A full `xaden check` prints a `TIP:` while it is `other`. |
| `forge` | `github`, `forgejo` | Where the project is hosted. Without the line, Xaden takes it from the host of the `origin` remote: `github.com` means `github`, any other host `forgejo`. On `forgejo`, the workflows go to `.forgejo/workflows/`, the CODEOWNERS proposal to `.forgejo/CODEOWNERS-dist`, and `xaden check` and `xaden project adopt` call `tea` instead of `gh`. Any other value stops the command that reads it. |
| `assistants` | comma-separated names, or `none` | The assistants the team uses. `claude` means `CLAUDE.md` exists with the line `@AGENTS.md`. |
| `missing-tools` | `skip`, `fail` | What a check does when its tool is not installed. `skip` (default): the check is skipped and the run ends INCOMPLETE with exit status 0. `fail`: a missing tool fails the run, locally and in the pre-commit, as `--strict` and CI already do. Any other value stops the run. Changing it in a pull request needs the `xaden-settings-accepted` label. |
| `hook-checks` | comma-separated check names | The checks the pre-commit hook runs. Default: `lint`. The full run and CI run all checks. The audits (`audit`, `security`) stay out of the hook: they need the network or are slow. |
| `expect` | comma-separated kinds: `test`, `lint`, `typecheck`, `audit`, `security` | The kinds of checks the repository should have. A kind without a `check.<kind>` command is a gap. A new adoption of a Python or Node repository lists `audit` too, and `security` for Python; an adoption from before keeps its line, and no update adds to it. When the line is missing, Xaden looks at the files (`package.json`, `pyproject.toml`). |
| `findings-status.<name>` | a comma-separated list of exit statuses, 1 to 255 | The statuses with which the check `<name>` (`check.<name>` or a built-in one such as `shellcheck`) reports that it found violations. Only these go through the baseline and the mode. Any other non-zero status means the tool did not run to the end, and the check fails. Not allowed for `test`. `xaden project adopt` records `= 1` for a mapped check that exits with status 1 while the baseline is recorded, and `xaden project add-preset` sets `= 1` for the checks it maps (`audit`, `security` included); any other status is not recorded, you add it yourself. Loosening it is an approval point. |
| `require-signature` | `true`, `false` | `true`: only releases the maintainer signed are installed or run for this project. A project created or adopted by a Xaden that knows a signing key gets `true`; without the line the default is `false`. Any other value, an empty one included, stops every `xaden` command. A git checkout of Xaden is never accepted. Setting it back is an approval point. |
| `settings-review` | `team`, `solo` | Who may accept changed check settings with the label `xaden-settings-accepted`. `team` (default, and any other value): a person other than the pull request's author. `solo`: the author too, for a project with one maintainer; the label still counts only after the last push. The workflow reads the value from the base branch, so a pull request cannot switch it on for itself. |
| `update-check` | `off`, or a whole number of hours or days of at least `1h`: `12h`, `1d`, `7d` | How often `xaden core upgrade --check --if-due` may look for a newer Xaden and outdated dependencies. It only reports. Default: `off`. The `XADEN_UPDATE_CHECK` environment variable overrides it on one machine. |
| `aidd-cli` | a version, for example `5.5.0` | The exact version of the framework's installer that `xaden aidd` runs. Written by `xaden aidd enable` and `xaden aidd pin`, removed by `xaden aidd disable`. Absent: the framework is not switched on. |
| `aidd-release` | a release tag, for example `v5.12.0` | The release of the framework's plugins that the project holds. Written and removed with `aidd-cli`. |
| `aidd-assistants` | comma-separated names | The assistants the framework was installed for. Written and removed with `aidd-cli`. |
| `aidd-integrity` | `sha512-...` | The integrity npm must answer for `aidd-cli`. Before the framework's installer runs, Xaden asks npm again; a different answer, or none, stops the command. Written and removed with `aidd-cli`. |
| `aidd-commit` | a commit hash | The commit the release tag `aidd-release` must point at. Checked together with `aidd-integrity`. Written and removed with `aidd-cli`. |
| `delegate.<kind>` | `ci:<job-id>` | The check `<kind>` runs only in a job of your own CI, for example `delegate.e2e = ci:integration`. `xaden check` prints `DELEGATED: <kind> (CI job <job-id>: <state>)` and never counts it as passed; it closes the gap of `expect`. The job must exist in a workflow under `.github/workflows/` or `.forgejo/workflows/`: a missing one fails in `strict` mode, with `--strict` and in CI, and warns otherwise. The state: with `gh` (on Forgejo: `tea`) the job's result for the current commit (`passed`, `failed`, `pending`, `not run for this commit`), without that tool `not verified`, in CI `runs in this CI`. Only a required status check on the job guards the merge. |
| `check.<name>` | a shell command | A check Xaden runs from the repository root, for example `check.test = npm test`. The name is lowercase letters, digits and hyphens. The kinds Xaden knows are listed under Check kinds below. |

## Modes

| Mode | A new finding | A gap (an expected kind without a command) |
|------|---------------|--------------------------------------------|
| `advisory` | warns, the check passes | warning |
| `changed-files` | fails if it is in a file the change touches | warning |
| `strict` | fails in any file | error |

A finding that is in the baseline never fails a check. A failure that names no file (a failing test) cannot be baselined: `advisory` warns,
the other modes fail. Changing `mode` is an approval point.

In a pull request run, CI compares `mode`, `workflow`, `missing-tools`, `hook-checks`, `expect`, `check.*`, `findings-status.*`, `delegate.*`, `require-signature`, `settings-review`, `version`, `checksum`, the baselines
and both `xaden.yml` and `xaden-settings.yml` (under `.github/workflows/`, on Forgejo `.forgejo/workflows/`) with the merge base. A difference fails the run (`check settings changed`)
before any mapped command runs, until someone other than the author (with `settings-review = solo`: the author too) adds the label `xaden-settings-accepted` to the pull request after its last push. A baseline that grew counts as a change.

The separate `xaden-settings.yml` workflow runs on `pull_request_target` from the base branch, using the Xaden version pinned there.
It reads the pull request as Git data; it does not check out or execute its files. The `settings` job must be a required status check
on the default branch for this independent gate to block a merge. Older projects need the workflow offered by `xaden project pin` as
`xaden-settings.yml-dist`; see [Troubleshooting]({{< relref "docs/troubleshooting#ci-fails-with-check-settings-changed" >}}).

On Forgejo Actions both workflows work unchanged from `.forgejo/workflows/`: Forgejo also runs `pull_request_target` from the default branch, and `xaden-settings.yml` reads the pull request's timeline from the Forgejo API with `curl` instead of `gh`. Set the runner label in `runs-on`; `xaden project pin` keeps it. The Forgejo path is tested against the API's format, not yet on a Forgejo instance. Setup: [Add Xaden to a repository]({{< relref "docs/developer-guide/add-xaden-to-a-repository" >}}).

In the pre-commit hook a `check.*` line that differs from the last commit runs only after a yes.

A check that exits with a status it does not declare as "violations found" (`findings-status.<name>`) failed to run to the end: it fails in
`changed-files` and `strict` and warns in `advisory`, even when everything it printed was in the baseline.

In `changed-files` mode the change is the staged files (pre-commit), the files since the previous tip of a push (`BEFORE_SHA`) or since the
merge base with the target branch of a pull request (`BASE_REF`) in CI, and otherwise the files that differ from the default branch. When
Xaden cannot tell, that run checks all files as `strict` does and says so; `xaden.conf` is not changed.

## Check commands

A check command runs with the repository as the working directory. Xaden judges its output line by line: a line of the form
`path:line:column: message` (or a GitHub annotation `::warning file=path,line=N::message`) is one finding; Xaden records it without the numbers,
so moving code does not make a finding new. If the first word of a command is not installed, the check is skipped and reported, or fails with
`--strict`.

## Check kinds

Any name works for `check.<name>`; these five are the kinds Xaden knows. `expect` may name them, and `xaden project adopt` and `xaden project add-preset` fill them.

| Kind | What it runs | Preset command (Python / Node) | Notes |
|------|--------------|--------------------------------|-------|
| `test` | the tests | `pytest -q` / `node --test` | A failing test names no file and is never baselined. |
| `lint` | the linters | `ruff check .` / `npx eslint .` | The only kind the pre-commit hook runs by default. |
| `typecheck` | the type checker | `mypy .` / `npx tsc --noEmit` | |
| `audit` | the dependency audit, every stack | `pip-audit` / `npm audit --audit-level=high` | Needs the network, so the check is labelled `check: audit (needs the network)` and fails with the tool's own message when offline; it is never reported as passed. |
| `security` | Bandit, Python only | `bandit -q -r . -x ./.venv,./node_modules,./tests` | |

The scan finds an existing command by a Makefile target named `audit` or `security`, or an npm script named `audit`. A tool it only sees
configured (a Bandit section in `pyproject.toml`) is listed as found without a command; nothing is guessed. The findings of `audit` and
`security` name no file, so they cannot be baselined: they fail in `changed-files` and `strict` and only warn in `advisory`. The preset
sets `findings-status` to `1` for both. The workflow `xaden project adopt` writes installs the pinned `bandit` and `pip-audit` for a Python project
before it runs the checks.

## What a full run says about unmapped checks

A project runs `bandit`, `pip-audit` (Python) and `npm audit` (Node) only when `check.audit` or `check.security` maps them. When a full
run finds a stack for which Xaden knows one of them and nothing maps it, it prints one line for each:

```text
NOT COVERED: pip-audit; a project made by xaden project create runs it. Map it with check.audit in xaden/xaden.conf (see "What Xaden checks")
TIP: name them in 'expect' once they are mapped (xaden project add-preset <stack> maps the commands) so a missing mapping is a gap
```

The line only informs. When `expect` names the kind, the missing mapping is a gap instead (see Modes) and the line does not appear, so an
adoption from before never turns red by an update. A project made by `xaden project create` never prints it. The Developer Guide page "What Xaden
checks" lists, per layout and stack, every check, whether a missing tool skips or fails it, which ones need the network and which run in the
pre-commit hook.

## Baselines

`xaden/baselines/<check>.txt` lists the findings that existed when Xaden was adopted, one per line as `path: message`. Names: `shellcheck`,
`semgrep`, `actionlint`, `zizmor` and one per `check.<name>`. A full run on a developer machine removes fixed findings from the file. In CI
it only warns. A finding is never added.

Guide: [Check modes and baselines]({{< relref "docs/developer-guide/check-modes-and-baselines" >}}).
