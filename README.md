# git-governance

[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/licorsy/git-governance/badge)](https://securityscorecards.dev/viewer/?uri=github.com/licorsy/git-governance)

Portable branch/merge/commit governance for a solo maintainer working with
Claude Code: a subagent that guides and executes Git operations within a
fixed taxonomy and permission matrix, six slash commands that mechanize the
daily workflow, a local `pre-commit` config as the primary validation layer,
a minimal GitHub Actions workflow for the parts worth a remote check, and a
script that configures the part with real teeth — actual branch protection
on GitHub.

Naming and permission rules are guidance (the subagent + commands); "can't
push directly/force-push/delete `develop`/`staging`/`main`" is native GitHub
configuration (the script). See `agents/git-governance-advisor.md` for why
that split exists.

## Install into a repository

```bash
claude plugin marketplace add licorsy/git-governance
claude plugin install git-governance@git-governance
```

This makes the `git-governance-advisor` subagent and the 6 commands below
available in any Claude Code session opened in that repository.

## Branch and commit flow

<!-- fragment:branch-flow:start -->
```text
feat/* (also fix/, refactor/, docs/, chore/, hotfix/)  ->  develop  ->  staging  ->  main
```
<!-- fragment:branch-flow:end -->

Branch names: `<prefix>/<id>-<short-description>`, e.g. `feat/142-oauth-login`,
`fix/checkout-timezone-bug`, `docs/readme-quota-section`.

Commit messages: [Conventional Commits](https://www.conventionalcommits.org/),
e.g. `feat(auth): add refresh-token rotation`, `fix: correct timezone offset
in checkout`. Full taxonomy and permission matrix live in
`agents/git-governance-advisor.md`.

## Local validation with pre-commit (primary gate)

```bash
pre-commit install
pre-commit install --hook-type commit-msg
```

Both are required: the first installs the file-content hooks (trailing
whitespace, end-of-file, YAML/JSON syntax, merge-conflict markers), the
second installs the Conventional Commits check, which runs at a different
git hook stage and is easy to forget. The config lives in
`.pre-commit-config.yaml` at the repo root and is stack-agnostic — add
language-specific linters yourself per repo.

## Configure real protection on GitHub

Once per repository (re-runnable, idempotent). If you're in a repo that
installed this plugin (not this repo itself), ask Claude Code to run it for
you — `scripts/` isn't copied into installing repos, so this only works as a
bare path when you're standing in this repo's own clone:

```bash
./scripts/setup-branch-protection.sh <owner>/<repo> [branch ...]
```

Elsewhere, the equivalent is
`${CLAUDE_PLUGIN_ROOT}/scripts/setup-branch-protection.sh <owner>/<repo>`, run
by Claude Code inside a session (that variable doesn't resolve in a bare
terminal). With no branch arguments, it tries `develop staging main` and
silently skips any that don't exist yet. Requires the `gh` CLI, authenticated,
with admin permission on the target repo. A private repository also needs a
paid owner plan (GitHub Pro for a user, Team for an organization): on a Free
organization GitHub answers rulesets calls with HTTP 403, and the script stops
before changing anything and says so.

What the script wires up:

- Repository settings: `delete_branch_on_merge` (automatic remote cleanup),
  merge commits and squash allowed, rebase-merge off.
- One ruleset per existing protected branch: blocks direct push (requires a
  pull request, with 0 required approvals — built for a solo maintainer),
  blocks force-push, blocks deletion, and restricts merge methods per branch —
  `develop` takes merge or squash, `staging` and `main` take merge commits only.
- Removal of a legacy single `branch-protection` ruleset, if the repository
  carries one, after the per-branch rulesets are in place.

One ruleset per branch rather than one spanning all three is what makes the
per-branch merge methods expressible at all. Promotions must never be squashed:
squashing `develop -> staging` rewrites the promoted commits, so `staging`
stops sharing history with `develop` and the next promotion re-conflicts on
work already merged.

`delete_branch_on_merge` never reaches the protected branches — GitHub exempts
them, and the `deletion` rule blocks it independently. That is what keeps
`develop`, the head branch of every `develop -> staging` promotion, alive when
a promotion merges.

What the script does **not** and cannot do: distinguish "the owner clicked
merge" from "an AI agent using the owner's own credentials clicked merge."
That distinction is the subagent's job (`agents/git-governance-advisor.md`):
it asks before *merging* into `staging`/`main`; opening the PR, and everything
up to `develop`, it does on its own.
Requiring an approving review is not a substitute — GitHub forbids approving
your own pull request, so any non-zero count locks a solo maintainer out of
their own promotion branches.

## Daily solo workflow

1. `/create-feature <description>` — branches from an up-to-date `develop`.
2. Work locally with small, frequent commits; `pre-commit` runs on every
   commit automatically once installed.
3. `/prepare-merge-develop` — validates the branch, opens a PR into
   `develop`, and merges it automatically once checks pass. No pause needed
   here; errors on `develop` are cheap to revert.
4. Periodically, when you have something worth promoting, in one of two shapes:
   - `/prepare-merge-staging` — runs the checklist and opens the
     `develop -> staging` PR without asking first; merging it always needs
     your explicit confirmation once the PR exists. Then `/prepare-release-main` once
     `staging` is validated — same pattern for `staging -> main`. Opening
     never needs a confirmation; merging always does, once per hop.
   - `/promote-window` — asks **once**, by name, to authorize the whole
     `develop -> staging -> main` chain, then opens and merges both hops
     within that one authorization, each only on green checks and stopping
     at the first red. Cuts the release tag in the same execution if the
     repo is tag-consumed. One confirmation covers both merges, not just
     both opens.

   How often a window is opened is the consuming organization's call, not this
   plugin's.
5. `/git-check` anytime — audits branch name, governance files, pre-commit
   installation, and branch protection status; offers to fix gaps, never
   writes without asking first.

## Available commands

| Command | What it does |
| --- | --- |
| `/git-check` | Audits the repo's governance setup and offers to scaffold missing pieces. |
| `/create-feature <description> [id] [prefix]` | Creates a correctly named branch from `develop`. |
| `/prepare-merge-develop` | Validates and auto-merges a work branch into `develop`. |
| `/prepare-merge-staging` | Opens a `develop -> staging` PR without asking first; merging always needs a separate human confirmation. |
| `/prepare-release-main` | Opens a `staging -> main` PR without asking first; merging always needs a separate human confirmation. |
| `/promote-window` | Asks once for `develop -> staging -> main`, then runs both hops and cuts the tag within that one authorization. |

## When to use GitHub Actions

`.github/workflows/pr-checks.yml` runs on `pull_request` into `staging` or
`main`, plus manual `workflow_dispatch` — and deliberately **not** on
`develop` or on plain `push`. `develop` merges happen often and are already
covered by the same `pre-commit` checks locally; running Actions there too
would spend quota re-checking what already passed. `staging` and `main` are
infrequent, deliberate promotion points, so that's where a remote
confirmation is worth the minutes.

## Companion plugins

`git-governance` owns branch taxonomy, commit format, and merge permissions
for a repo — not every workflow trigger. A companion plugin — e.g.
[docs-governance](https://github.com/licorsy/docs-governance) for Markdown
consistency — can plug into `pr-checks.yml` as a job (already wired in,
auto-skipped outside `pull_request` runs, and also skipped unless the repo
has a `.docgov.config.js` *and* no `.github/workflows/docs-governance.yml` of
its own — that exact filename is what the guard checks for), which is the
simplest option when no per-repo
customization is needed. It may instead bring its own workflow at exactly
that path when it needs something the shared job can't give it (for example,
extra path filters), as long as that file is narrowly path-filtered to what
it actually checks **and** matches this repo's branch scope —
`pull_request: branches: [staging, main]` plus `workflow_dispatch: {}`, no
`push:` — the same convention `pr-checks.yml` follows. Never enable both for
the same check. See "Companion plugins" in
`AGENTS.md` for the full rationale, including why each self-hosted plugin
marketplace must use its own plugin name as its marketplace name
(`git-governance@git-governance`, never a name shared with another plugin's
marketplace).

## Replicate into another repository

1. Install the plugin (see above) in the target repo's Claude Code session.
2. Run `/git-check` — it detects what's missing and, with your confirmation,
   scaffolds `AGENTS.md`, `CLAUDE.md`, `.pre-commit-config.yaml`,
   `.github/workflows/pr-checks.yml`, `.github/dependabot.yml`, and
   `.claude/settings.json` via
   `scripts/init-governance.sh`. No existing file is ever overwritten, which
   matters most in two places: a repository that already declares its own
   `enabledPlugins` keeps them, and one that already has a **full** `CLAUDE.md`
   keeps that too — so it receives `AGENTS.md` and ends up stating the policy
   twice. Migrating an existing repository means replacing its `CLAUDE.md` with
   the thin `@AGENTS.md` import by hand.
3. If the target repo doesn't have `develop`/`staging` yet, create them first
   (`git checkout -b develop && git push -u origin develop`, same for `staging`)
   — `setup-branch-protection.sh` silently skips branches that don't exist.
4. `pre-commit install && pre-commit install --hook-type commit-msg`.
5. Ask Claude Code to run
   `${CLAUDE_PLUGIN_ROOT}/scripts/setup-branch-protection.sh <owner>/<repo>`
   for you (`/git-check` already offers to, once confirmed) — don't paste
   that path into a bare terminal yourself: `scripts/` isn't one of the files
   `init-governance.sh` copies (see step 2), and `${CLAUDE_PLUGIN_ROOT}` only
   resolves inside a Claude Code session in the first place.
6. Review the scaffolded pre-commit hooks and add stack-specific linters by
   hand for that repo.
7. Commit the scaffolded files on `chore/init-governance` and open a PR into
   `develop`.

This plugin is designed to be replicated this way into any repository, public
or private.

**Changes do not propagate by themselves.** The script never overwrites, so a
repository keeps the copy it received. When the `version` of this repository's
`AGENTS.md` changes, open a pull request in each scaffolded repository that
applies only the difference since its copy's `version`, keeps the sections that
describe that repository, and sets the new `version`.

## Structure

- `agents/git-governance-advisor.md` — the persona: branch taxonomy,
  permission matrix, commit format, lifecycle, and validation output format.
- `commands/` — the 6 slash commands listed above.
- `scripts/setup-branch-protection.sh` — configures real enforcement on
  GitHub.
- `scripts/init-governance.sh` — scaffolds this plugin's governance files
  into a target repo.
- `AGENTS.md` — the policy doc and the source of truth, dogfooded here and
  copied into target repos.
- `CLAUDE.md` — a thin `@AGENTS.md` import, so Claude Code loads the same
  policy every other agent reads directly. Copied alongside it.
- `.pre-commit-config.yaml` / `.github/workflows/pr-checks.yml` — dogfooded
  here and copied into target repos as the local/remote validation layers.
- `.docgov.config.js` — this repo's own docs-governance config (not
  scaffolded into target repos); it's what `pr-checks.yml`'s shared
  `docs-governance` job checks for, via its step-level guard condition.
- `.claude/settings.json` — enables this repo's own plugins for its Claude
  Code sessions and declares their marketplaces (`extraKnownMarketplaces`,
  `github: licorsy/<plugin>`), so a fresh clone, another contributor or a
  new machine can resolve them once the folder is trusted, without
  registering the marketplaces by hand first; scaffolded into target repos,
  but only as a file `init-governance.sh` won't overwrite if one already
  exists there.
- `.markdownlint.yaml` — present for editor/manual `markdownlint` use; not
  wired into `.pre-commit-config.yaml` or any workflow yet.
- `.claude-plugin/plugin.json` — this plugin's manifest and **version file**:
  `commands/promote-window.md` and `.github/workflows/release-integrity.yml`
  both read `version` from it directly.
- `.claude-plugin/marketplace.json` — the self-hosted marketplace entry
  `claude plugin marketplace add licorsy/git-governance` resolves against.
- `LICENSE` — MIT.
- `.github/workflows/scorecard.yml` — OpenSSF Scorecard analysis for this
  repo only (not scaffolded into target repos); runs on `push` to `main`, a
  weekly schedule, and `branch_protection_rule` changes — the one
  push-triggered exception to this repo's push-off, quota-conscious Actions
  convention, since Scorecard needs those triggers to produce a fresh score.
- `.github/workflows/release-integrity.yml` — a second, differently-shaped
  exception (not scaffolded into target repos): runs on a daily `schedule`,
  on `release: published` (once the tags are in place) and on
  `workflow_dispatch`, catching floating-tag drift without waiting for a
  promotion PR to surface it.
