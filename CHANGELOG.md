# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · Versioning: [SemVer](https://semver.org/).

## [Unreleased]

## [0.11.0] - 2026-12-10

### Changed
- Reference: Xaden writes no `CLAUDE.md` any more; Claude Code reads `AGENTS.md` itself, and adopt and pin move a root `CLAUDE.md` into `AGENTS.md` (Xaden REQ-193). This repository's rule file is now `AGENTS.md`.

## [0.10.2] - 2026-12-10

### Changed
- Reference, configuration: the Forgejo path ran end to end on a self-hosted instance; the note that it had not yet run on one is gone.
- Guides of Xaden 0.10.2: "Work on Xaden" says pull requests run CI on Linux only and macOS runs after the merge (REQ-192); "Add Xaden to a repository" and "What Xaden checks" record the finished Forgejo run (REQ-189).

## [0.10.1] - 2026-12-09

### Changed
- Guides of Xaden 0.10.1: "Add Xaden to a repository", section "On Forgejo", after the first run on a self-hosted instance (actionlint runner labels, branch protection after the adopt pull request, tea token scopes, LC_ALL=C).

## [0.10.0] - 2026-12-08

### Changed
- Reference: `xaden project adopt --workflow` and the `workflow` setting (replacing `--worktrees` and `--no-worktrees`), `xaden project adopt --settings-review`, `xaden project add-preset --only` and its handling of existing tool configuration, `xaden check --report` and `--verify-report`, the `delegate.<kind>` setting, `.git/xaden/last-check`, and the settings workflow on Forgejo Actions (Xaden REQ-178, REQ-181, REQ-182, REQ-183, REQ-184, REQ-185).
- Reference, Security and Troubleshooting: the `forge` setting, the `.forgejo/workflows/` folder and `tea` on Forgejo; `xaden.yml` now runs on Forgejo Actions too (Xaden REQ-186 to REQ-189, code PR 173).
- Reference, Security and Troubleshooting: the label `xaden-settings-accepted` counts from the author too; `settings-review` and `--settings-review` are gone (Xaden REQ-190, code PR 174).

### Fixed
- Guide pages no longer show a requirement range such as "(REQ-186 to REQ-188)": the reader rewrite also drops ranges and "and" lists.
- The release guide renders again: the rewrite of its assistant commands keeps the sentence on where to save the security review report.
- The site scripts and the commit-msg hook read grep input from a here-string instead of a pipe, so shellcheck 0.12 (SC2337) passes and `grep -q` cannot fail a pipefail check by a race.

## [0.9.1] - 2026-11-14

### Changed
- Security, "Before a release: a security review": says that `xaden project release` refuses a version without a report of that version in `xaden/security-reviews/` and how the file is named (REQ-176, code PR 159).
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- The three guide pages marked `unreleased` in `scripts/sync-docs.sh` (What Xaden checks, Use the AIDD framework, Xaden and the AIDD manifesto) lose the marker: the pinned release holds them.

## [0.9.0] - 2026-11-11

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- Reference, Security and Troubleshooting say that the label `xaden-settings-accepted` counts only when someone other than the author adds it after the last push (Xaden REQ-160).
- The Reference and Troubleshooting describe `xaden project adopt` in a folder without a Git repository: the question, `--init`, and what Xaden does and does not set up (Xaden REQ-163).
- The Reference says that `xaden project req new` numbers above the requirements on every branch of `origin` and what it does when the remote cannot be reached (Xaden REQ-169).

### Fixed
- The guide sync renders the changelog fragment example without a requirement ID, so the Developer Guide passes the check for internal references (Xaden REQ-171).
- Reference, Security and Troubleshooting follow Xaden main: the independent base-branch settings gate and migration, local generated requirement indexes, project-rule ownership, optional changelog fragments, and Bash completion (site REQ-002; Xaden REQ-160, REQ-171, REQ-172, REQ-173).
- The Reference says where `xaden project pin` and `xaden aidd pin` create their worktree: in the project's `worktrees/` folder, or next to the project when there is none (Xaden REQ-168).

## [0.8.0] - 2026-11-07

### Fixed
- `scripts/sync-docs.sh` renders the kickoff guide of Xaden `main` again: the assistant-picker rule accepts the new wording "In any of them, tell it:" next to the old one, so the render of 0.6.0 is unchanged.

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- Reference and Quick start: `xaden project release` takes `--pre <id>` and the parts `pre` and `final`, and `xaden check` takes `--release` (code REQ-166, REQ-167).
- Reference, `xaden project req show`: short IDs (`15`, `REQ-15`, `req-015`) and the error for an unknown ID (code REQ-164).

## [0.6.0] - 2026-10-22

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- Reference, `xaden project create`: the `--remote <url>` option and the question for the remote Git URL (code REQ-161).
- Reference, `xaden project create`: a project name may contain dots (`mywebsite.com`), not at the end and not twice in a row (code REQ-155).
- Reference follows Xaden `main` after REQ-153 and REQ-154: the settings `missing-tools`, `aidd-integrity` and `aidd-commit`, the pin check in every `xaden aidd` form, and `--strict` next to `missing-tools = fail`.
- Reference, Troubleshooting and Security follow Xaden `main` after REQ-136 and REQ-137: exit code 6 also covers a missing signature of a signed-era release, `require-signature` is on for new projects, the download address variables are confirmed first, and CI stops on changed check settings until the label `xaden-settings-accepted` is added (`SETTINGS_ACCEPTED`).
- Home page: the headlines of level 2 and 3 and the buttons of the hero are set in Cinzel again; the headlines of level 4 and below, and every `h2` and `h3` on the other pages, stay in Inter.
- Reference, Troubleshooting and Configuration follow Xaden `main` after the REQ-131 iteration: `xaden core fetch`, `xaden core doctor` and `xaden core ignore-list` (they act on Xaden), `xaden project add-preset` (was `preset`), and a `help` command in every namespace (`xaden core help`, `xaden project help`, `xaden aidd help`); `xaden help` takes no namespace. The "0.5 and earlier" entries name the new spellings.
- The large scales behind the hero logo run in rows that wave like a serpent instead of a straight grid, each scale turned to stand across its row; the scale itself is unchanged. `scripts/make-scales.py` draws `scales-serpentine.svg`; the new name keeps a cached copy of the old tile from showing as a single scale (REQ-019).
- Credits and licenses opens with the section "The people behind the assistant", a thank-you to everyone whose knowledge the AI assistant behind Xaden learned from (REQ-024); the existing introduction follows under "What Xaden builds on".
- Headlines from level 2 down in the main content (`h2` to `h6`) are set in Inter instead of Cinzel; the page title (`h1`) and everything outside the main content keep Cinzel.
- Security, "Before a release: a security review": the block holds only the command of the chosen assistant (`/xaden-security`, `$xaden-security` or `xaden prompt security-review`), so the copy button copies something that runs. The `prompt` shortcode prints just the command when label and text are empty.
- A docs page with `toc: top` in its front matter shows "On this page" only as the box above the text, on every screen width, without the right column; Troubleshooting uses it because its long list of entries fits the column badly.
- "On this page" highlights the entry of the section in view while you scroll (an optional script, `toc.js`; without JavaScript the entries are plain links; REQ-014).
- Project commands: `xaden project check` and `xaden project req` have their own entries there (moved from Work commands, which lose `check` and `req`); each names the shortcut `xaden check` or `xaden req`. The combined pointer entry is gone; `xaden check` and `xaden req` keep a one-line entry each, because `xaden help` lists them.
- The docs pages show "On this page" in its own column right of the text from the `xl` breakpoint (sticky), and as an open box above the text on narrower screens; the sidebar lists only the pages. Project commands now holds every `xaden project` command (`setup`, `doctor`, `fetch`, `pin`, `rules`, `ignore-list`, `persona`, `release`, `preset` moved there from Team and Work commands), with a short entry for `project check` and `project req`.
- Reference and Troubleshooting follow Xaden `main` after REQ-132: `xaden project check` and `xaden project req` are the commands and `xaden check`, `xaden req` and `xaden version` aliases, `aidd` is a namespace of its own with `xaden help aidd`, and the two messages for a missing project have Troubleshooting entries. The headings of `xaden check` and `xaden req` stay because the check against the pinned release (0.5) lists them.
- `inbox/` is git-ignored, as the site's `CLAUDE.md` already said: drafts and assets dropped there are never committed.
- Docs pages without headings no longer show an empty "On this page" block (for example Contributing).
- The "Docs" entry of the main menu opens Quick start instead of the Documentation overview; the submenu is unchanged and the overview stays at `/docs/`.
- The cards on the Documentation page no longer list the pages of their section; the card text and the Open button remain.
- Reference describes two changes of Xaden `main` (REQ-128, REQ-129): `xaden aidd enable` and `project pin` run the framework's CLI only after your yes, and `xaden project pin` writes the generated CI workflow beside an older one as `xaden.yml-dist`.
- Reference and pages follow Xaden `main` after the command namespaces (REQ-131): `xaden core upgrade` and `xaden core version`, `xaden project create|adopt|remove|pin|fetch|doctor|rules|preset|setup|release|persona|ignore-list`; the old top-level spellings are gone. Project commands explains the two namespaces and the limit for a project pinned to an older Xaden; Quick start, Troubleshooting, Security and Credits name the new spellings. Short entries for the old spellings stay at the end of Project commands, because the check against the pinned release (0.5) still lists those commands; delete them when the site pins a release with the namespaces.
- Reference follows Xaden `main` after the classic project was dropped (REQ-001, REQ-100): `xaden create --classic` and `xaden update` are no longer entries, Project commands lists `create` instead of the old `new`, and Security, Configuration and Check commands no longer compare with a classic project.
- Reference follows Xaden `main` after REQ-130 dropped its compatibility shims: `xaden update-check` and `xaden new` are no longer commands (the Reference keeps a one-line `update-check` entry until the site pins a release without it, because the release check lists every command of the pinned release), `xaden upgrade <version>` installs on the machine also inside a project (the project moves with `xaden pin`), and the sentence about the old meaning of `upgrade` is gone.
- Reference describes `xaden upgrade --check [--if-due]` of Xaden `main` (REQ-130): it also lists a project's outdated npm and pip dependencies, marks a major jump `(major)`, and `xaden update-check` is shown as deprecated. Configuration and Files and folders name the new command.
- Reference describes the lookup commands and the smaller index of Xaden `main` (REQ-126, REQ-127): `xaden req list --epic/--status`, `show --brief`, `for <path>...` with the optional `paths:` line of a requirement, `find <word>...`, the short `INDEX.md` and the full `INDEX-full.md`, the warning of `xaden check` about a `paths:` entry that matches nothing, and `xaden doc rules-<topic>` for the rule sections that moved out of the always-loaded rules file; Files and folders lists `INDEX-full.md`.
- `scripts/sync-docs.sh --main` always renders: a guide file of Xaden's `main` that `PAGES` does not list yet gets an entry derived from its path, a command in `xaden help` without a Reference entry and a link to an unknown page only warn, and a listed page whose source `main` removed is skipped. A release or CI build still fails on each (REQ-006).
- Reference describes `xaden aidd` (`enable`, `status`, `disable`, `pin`) and its three settings `aidd-cli`, `aidd-release` and `aidd-assistants`, and Files and folders lists `.aidd/`. The new Developer Guide page "Use the AIDD framework" has an entry in `scripts/sync-docs.sh` marked `unreleased`, which fixes `scripts/sync-docs.sh --main` failing on it (REQ-006); readers' pages drop a trailing "(REQ-nnn)" of the guides (REQ-002).
- The Contributing section lists "Xaden and the AI-Driven Development Manifesto", the page Xaden's `main` added to map the manifesto to its rules. Its entry in `scripts/sync-docs.sh` is marked `unreleased`, so `scripts/sync-docs.sh --main` renders again; it sits in Contributing because the page names rule IDs and repository paths, which the other guides must not (REQ-002, REQ-006).
- Reference and Troubleshooting describe the audit kinds of Xaden `main`: `audit` and `security` in `expect` and the check kinds table, the `NOT COVERED:` line, the presets that map `pip-audit`, `bandit` and `npm audit`, the scan finding `unittest` and Makefile or npm `audit` commands, and four Troubleshooting entries (REQ-105, REQ-106 of Xaden, plus the hook fix for an untracked `xaden/` folder).
- `scripts/sync-docs.sh --main` renders even when Xaden's `main` has a guide page that the pinned release lacks: a `PAGES` entry marked `unreleased` renders when its source exists and is skipped with a warning otherwise (REQ-006). `scripts/dev.sh` also finds the Xaden checkout from a worktree of the site.
- Reference and Troubleshooting describe the commit check fix on Xaden `main`: exit status `2` and the shallow-checkout failure of `xaden verify-commits --ci`, and that an adopted project's check starts after the adoption (REQ-109 of Xaden).
- Reference, Troubleshooting and Security describe the commit check in the adopted CI: the new `xaden verify-commits` entry, the `--commit-convention` option of `xaden adopt`, how the scan chooses `commit-convention`, and two Troubleshooting entries (REQ-107, REQ-108 of Xaden).
- Reference: `findings-status.<name>` is recorded by `xaden adopt` only for status 1, and `require-signature` refuses an empty value and git checkouts of Xaden.
- `scripts/dev.sh` renders the guides from the main of the Xaden checkout next to the site (`scripts/sync-docs.sh --main`), so the local preview shows what Xaden's `main` holds, including pages newer than the pinned release. Without that checkout it renders the pinned release as before.

### Added
- A "Credits and licenses" page under About (`/about/credits/`, linked from About and the footer) names the tools Xaden runs, the standards and works it builds on (OWASP, Conventional Commits, Keep a Changelog, Semantic Versioning, the AI-Driven Development manifesto) and what the site is built with, each with a link and its license; the OFL texts of Cinzel and Inter are served next to the fonts; `scripts/check-site.sh` fails on an entry without link or license, on a missing footer or About link and on a font without a license file (REQ-024).
- A **Contributing** section next to the guides, below Reference: Install with git, Architecture, Work on Xaden, Release and sign Xaden, and Threat model and requirements. Its pages are generated from the Xaden release like the guides (`docs/guide/contributing/`); a release that does not carry them yet leaves the section empty. Contributing is exempt from the checks that keep repository paths and rule IDs out of the guides (REQ-005).

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- Reference and Troubleshooting describe the new settings and messages of the gate fixes on Xaden `main`: `findings-status.<name>`, `require-signature`, the change scope in CI (`EVENT_NAME`, `BASE_REF`, `BEFORE_SHA`), and exit code 6 under the policy.
- Quick start installs Xaden with one command (`curl -fsSL https://xaden.dev/install | bash`). The reference describes `xaden upgrade` (updates Xaden itself) and `xaden pin` (moves a project), the `-dist` files, and the changed troubleshooting entries. This describes the next Xaden release; the generated guide pages follow with it.

## [0.5.0] - 2026-10-18

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- Quick start installs Xaden from the signed release zip (download, check the signature against the key on the About page, extract, `install.sh`); cloning stays described on the Install Xaden page for contributors. The docs describe Xaden v0.5.0.
- **Release cycle (REQ-023):** the site is published only from a version tag, no longer from every push to `main`. The site has the version of the Xaden release it describes (`VERSION`, replacing `XADEN_DOCS_VERSION`); `scripts/release-site.sh <X.Y.Z>` prepares the release commit, and `scripts/release-site.sh republish` a re-publish under the same Xaden release (`vX.Y.Z-0001`, `-0002`). CI publishes a tag only when it is the newest one, equals `VERSION` and is on `main`. The daily `bump-docs` workflow and the `DOCS_BUMP_TOKEN` secret are gone.
- The generated guide pages no longer end in a "Next" section; the previous and next buttons below the page already link there.
- Docs describe Xaden v0.4.0: the generated slash commands and skills carry the `xaden-` prefix (`/xaden-feature`, `$xaden-feature`, ...); the assistant picker shows them, and `scripts/sync-docs.sh` keeps turning the guides into picker blocks (REQ-022).

### Added
- Assistant picker (REQ-022): a list under the title of each docs page lets readers choose Claude Code, ChatGPT Codex, GitHub Copilot, Mistral Vibe or Other, and the commands on the page change to that tool's. Default and no-JavaScript view: Claude Code; Other shows the `xaden prompt` commands. The choice lives in `localStorage` and in a `#assistant=<name>` link. Quick start and the generated guides use it (`scripts/sync-docs.sh` rewrites the guide wording; it fails when that wording changes); the site check verifies every assistant has its commands.
- Prepare the site before a Xaden release is published: `XADEN_SOURCE=<checkout> scripts/sync-docs.sh` renders the tag named in `VERSION` from the checkout's git (REQ-006); the docs describe v0.3.0, with the new Check for updates page and the `xaden update-check` Reference entry.
- Reference: commands in three groups (project, work, team), the settings of `xaden/xaden.conf`, files and folders, exit codes and environment. The build fails when a command in `xaden help` has no entry.
- Troubleshooting: one page, grouped by area, symptom with cause and fix.
- Docs sidebar tree, previous and next links, and a stamp on every docs page with the Xaden release it describes (or "preview").
- Site check: every internal link and `#anchor` resolves.
- Requirement REQ-021: the site speaks plainly, with a light touch of the Empyrean world.
- `scripts/sync-docs.sh` renders Getting started, Security, Optional tools and Local LLM into the Admins, Developers and Security pages from the Xaden release in `VERSION` (pinned, v0.2.2); each page shows the version and release date; CI runs it before the build.
- Site content: Home (What, So what, Now what with real output of `new-project.sh`), docs landing page by task, About, imprint, privacy notice, a 404 page with links, and a footer with imprint, privacy and contact.
- Redesign: short home page (hero with a copyable one-line install, four benefit blocks, three steps), docs as one page each for Admins (prerequisites, install, optional tools, update), Developers and Security with a table of contents (`scripts/sync-docs.sh` splits Getting started into their sections), copy buttons on every code block, the logo in the header, favicon and hero, colors taken from the SVG logo, dark fantasy artwork with large overlapping dragon scales in the hero, on the logo side only, so text always sits on a plain background. `scripts/build-css.sh` builds the stylesheet.
- Docs menu with Quick start, Admins, Developers and Security; an install section for Admins (git clone or zip, per operating system); a hand-written Quick start page that uses the `xaden` command and explains every command below its code block; code blocks hold commands only (comments from the Xaden docs move into a list under the block); the "Edit on GitHub" links are gone; rule IDs, section references and repository paths are removed from the docs, and the site check fails if one comes back; the docs use the `xaden` command (new, update, setup, check, req, pack, release) instead of the `scripts/*.sh` paths, with the site check failing on a leftover script path.
- Developers page: "Bring an existing project" (merge its git history into a new Xaden project; steps run end to end). Security page rewritten as a high-level tour of how Xaden helps at five points of the workflow, with links to OWASP, gitleaks, semgrep and shellcheck instead of the full checklist.
- Deploy to GitHub Pages: after CI passes on a push to `main`, the site checked in that run is published by a separate job that alone holds the Pages permissions; `static/CNAME` names `xaden.dev`.
- Fix: the deploy dropped `/.well-known/security.txt` because the Pages upload action skips dot folders; hidden files are now included, and the deploy job fails if security.txt is not served afterwards.
- Security policy (`SECURITY.md`) and threat model (`docs/threat-model.md`) written for the launch, including the response headers GitHub Pages cannot set.
- Admins page: how to update Xaden itself (clone or zip). Xaden v0.2.3's new "Get Xaden" section is covered by the site's own Install section.
- Removed the unfilled user and admin guides (decision 0001); the README now describes how to build, check and publish the site.
- Project created from the Xaden scaffold.
- Hugo site skeleton with its own theme `themes/xaden` (dark, self-hosted fonts, one optional script for copy buttons), pages Home, Docs and About, a 404 page and `security.txt`; `scripts/check-site.sh` builds it and fails on other origins, inline script, a missing Content-Security-Policy or a `security.txt` that expires within 60 days; CI installs pinned, checksum-verified Hugo and Tailwind CSS CLI.

### Changed
- Documents `settings-review = solo` (REQ-174, code issue 146) in the configuration reference, security, troubleshooting and environment pages.
- The documentation is restructured by kind of use. Docs menu: Quick start, Developer Guide, Admin Guide, Reference, Security, Troubleshooting. The two guides have one page per task (Developer Guide: create a project, add Xaden to a repository, check modes and baselines, kick off, build features, release, join a project, other assistants and local models; Admin Guide: requirements and platforms, install, update, pin one version per project, verify releases, optional tools and plugins, update a classic project, uninstall). Every page starts with the shortest path and ends with the special cases; headings say what the reader does.
- The guide pages are generated from one source file each in the Xaden release (`docs/guide/` and the shipped guides), not cut out of Getting started with patterns. `scripts/sync-docs.sh` lists the pages, resolves links between them, and fails on a guide file without a page. Releases before v0.2.4 have no `docs/guide/`, so `VERSION` must move to the release that has them before CI can render the site.
- Home page copy: a headline about AI code crossing the parapet and what Xaden checks on every step, benefit cards that state the means, four paths into the docs. `xaden create` replaces `xaden new` everywhere.
- Security, Quick start and the guide overviews are written on the site (`content/docs/`); `docs-parts/` is gone.

### Removed
- The install command and its note in the home page hero; the hero button "Quick start" leads to the install steps. REQ-018 is dropped, its remaining criteria moved to REQ-002.
- The Xaden scaffold: prompts, presets, personas, stack checks, requirements tooling, the pre-commit hook, the release script and the configuration of other AI tools. `scripts/check.sh` now runs shellcheck and gitleaks; `CLAUDE.md` holds the few rules that remain. The requirements and the threat model stay as plain files.
