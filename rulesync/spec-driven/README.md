# spec-driven

Official workflow template for [`ownctx`](https://github.com/ownctx/cli) (hosted in
[`ownctx/templates`](https://github.com/ownctx/templates)).

## Why use `spec-driven`?

AI coding agents often improvise large changes, skip open design questions, break existing tests, or leave docs out of
sync. `spec-driven` gives your repository a repeatable `/plan` → `/build` → `/ship` workflow that stays lightweight for
small fixes and thorough for multi-step features:

- **Right-sized ceremony**: routes work into three lanes (`trivial`, `bug`, and `change`) so a typo fix never gets a
  spec document while a new feature gets clear acceptance scenarios and a task plan before code is written.
- **Decisions before code**: maps the codebase and checks library docs first, then asks only open design questions as
  concise choices with a recommended default.
- **Your own tests as the gate**: wires directly into your repository's existing lint, typecheck, and test runner so
  developers, agents, and CI run the exact same checks.
- **Fresh diff review before shipping**: reviews `base..HEAD` in a clean context before opening a pull request.
- **Five opt-in modules**: turn living capability specs (`specs`), architecture decision records (`decisions`),
  after-edit format/lint hooks (`hooks`), CI workflows (`ci`), and parallel Git worktrees (`worktree`) on or off
  anytime.

`spec-driven` uses `"format": "rulesync"` (`rulesync >=45.0.0`), so one source works across Claude Code (`claudecode`),
Codex CLI (`codexcli`), Antigravity CLI (`antigravity-cli`), Cursor, Copilot, and any other Rulesync target in either
`rulesync` mode or standalone `native` mode
([Modes and Rulesync](https://github.com/ownctx/cli/blob/main/docs/modes.md)).

## Quick start

At your repository root (Node `24.15.0` or later):

```sh
npx ownctx install spec-driven
```

Or install non-interactively with explicit options (using `oc` as command prefix and enabling `specs` and `hooks`):

```sh
npx ownctx install spec-driven --yes --harness claudecode --mode rulesync --rulesync-install repo --modules specs,hooks --var prefix=oc
```

1. Confirm the preview to write your rendered context files, `.ownctx/record.json`, `.ownctx/bases/spec-driven.json`,
   and `.ownctx/setup/spec-driven/setup.md` (plus `.ownctx/setup/spec-driven/<module>.md` for any enabled modules).
2. Open your AI coding agent and ask it to read and follow `.ownctx/setup/spec-driven/setup.md`. Because `spec-driven`
   stays stack-agnostic, this one-time prompt lets your agent inspect your repository, write your project rule, wire
   your real lint/typecheck/test gate commands, and delete each setup prompt once verified.

See [Getting started](https://github.com/ownctx/cli/blob/main/docs/getting-started.md),
[Command guide](https://github.com/ownctx/cli/blob/main/docs/commands.md),
[Optional modules](https://github.com/ownctx/cli/blob/main/docs/modules.md), and
[Upgrade, uninstall, and detach](https://github.com/ownctx/cli/blob/main/docs/upgrade.md) for daily `ownctx` commands.

## End-to-end workflow example

Below, `<p>` is your chosen `prefix` (for example `oc`), `<changes>` is `changesFolder` (default `changes`), and
`<run>` is `runFolder` (default `.tmp`).

```text
You:   /oc-plan Add rate limiting to /api/login
Agent: maps code (oc-explorer) → checks library docs (oc-researcher) → asks open design decisions
       → writes changes/2026-06-15-login-rate-limit/{spec.md,plan.md}
       → prints concise Plan report and asks whether plan and specs are complete
You:   Yes
Agent: runs fresh plan & spec review on multi-task/sensitive plans (oc-plan-reviewer)
       → asks one 3-preset shipping approval (commit, push, PR | commit, push | commit)
       → commits docs(plan): plan <slug> → prints exact /oc-build command

You:   /oc-build changes/2026-06-15-login-rate-limit
Agent: chains tasks automatically (oc-implementer + gate-changed + commit per task)
       → syncs living specs (when specs is on) and affected public docs
       → runs fresh review of base..HEAD (oc-reviewer) → applies fixes
       → continues to /oc-ship

Agent: runs branch gate if needed (gate-ship, cached gate, or gate-changed) → writes digest.md
       → honors chosen shipping preset (opening a draft PR/MR until archived)
       → prints one unified Build & Ship report
You:   Looks good, archive it
Agent: moves folder into changes/archive/ → commits → pushes → marks draft PR/MR ready
```

### Delivery lanes

Every request starts with its goal, constraints, and done criteria, then takes one lane:

| Lane | When | Workflow |
| --- | --- | --- |
| `trivial` | No behavior change | `chore/<slug>` branch, edit (sweep refs on renames), check gate, `/<p>-ship`; no change folder |
| `bug` | Existing behavior is wrong | Failing reproducing test, fix, update affected public docs (and `<specsFolder>/`), check gate, ship |
| `change` | New behavior or multi-task work | `/<p>-plan` → `/<p>-build` → `/<p>-ship` in `<changes>/<YYYY-MM-DD>-<slug>/` |

One change maps to one branch and one pull or merge request. `plan.md` records your reply language so chat replies stay
in your language across sessions while code, docs, and change files stay in English.

### Stacked changes and handoffs

- **Stacked changes**: when a change depends on an open parent branch, `/<p>-plan` branches from that parent and
  records `Base: <parent> @ <sha>` in `plan.md`. `/<p>-ship` targets the parent branch in the pull or merge request.
- **Handoffs**: when you pause work mid-session or park separate future work, `/<p>-plan` writes a handoff under
  `<run>/handoff/<YYYY-MM-DD>-<slug>/` (self-ignored by `<run>/.gitignore`). Run `/<p>-plan <run>/handoff/<folder>`
  later to convert it into a tracked change folder.

## Rule layers and context budget

| Layer | Loaded | Purpose |
| --- | --- | --- |
| Project rule | Always | Stack, commands, check gate, and architecture map; written during `.ownctx/setup/spec-driven/setup.md` |
| `<p>-core` | Always | Lanes, working rules, delegation rules, and skill index |
| Stack and library rules | Scoped | Version-stamped pitfalls or vendor doc pointers scoped by `globs:`, written via `/<p>-learn` |

Procedures live in skills rather than always-on rules. The `context-budget` check enforces an always-on line cap
(`contextBudget`, default `150` lines) so prompt bloat stays under control.

## Subagents

`spec-driven` defines five focused subagents:

| Subagent | Role |
| --- | --- |
| `<p>-explorer` | Maps the files and symbols a question or change touches (read-only) |
| `<p>-researcher` | Verifies library and external docs for installed versions with citations (read-only) |
| `<p>-implementer` | Implements one planned task with spec-traceable tests and targeted checks in a fresh context |
| `<p>-plan-reviewer` | Reviews multi-task or sensitive plans and specs for completeness and blockers before build (read-only) |
| `<p>-reviewer` | Reviews `base..HEAD` diffs after build (including spec and doc parity) and runs curation or spec audits (read-only) |

Target-specific YAML front matter (`claudecode`, `codexcli`, `antigravity-cli`) renders automatically via Liquid
partials, while other Rulesync targets use their default model and tool settings.

## Learning and curation (`/<p>-learn`)

Run `/<p>-learn` on demand (or accept `/<p>-ship`'s offer after a build) to turn a proven lesson into the cheapest
enforcement layer: a check option, a hook, a directory-scoped rule (`globs:`), or a skill section — never an always-on
catch-all rule. `/<p>-learn` also writes version-stamped library rules and uses read-only `<p>-reviewer` to prune
expired rules, broken globs, or duplicates.

## Gate contract

`spec-driven` ships no gate runtime; `.ownctx/setup/spec-driven/setup.md` wires targets in your repository's existing
runner so developers, agents, and CI run identical commands:

- **`gate-changed`**: runs or replays only steps affected by the change and stops on the first failure. The lead runs
  it once per task or review fix while implementers run targeted task tests only.
- **`gate-ship`** (optional): cached pre-push target for repositories that defer heavy CI-only suites out of local
  pre-push runs.
- **`gate`**: runs every step (including deferred suites), reusing the runner's cache by default and reporting all
  failures.
- **Quiet output and logs**: passing, replayed, and skipped steps print nothing; each failure prints
  `<step> FAIL (exit N) → <log>` followed by one summary line:

  ```text
  lint FAIL (exit 1) → .tmp/gate/lint.log
  gate: 2 passed (1 replayed), 1 failed, 3 skipped → .tmp/gate/
  ```

- **Known baselines**: pre-existing failures recorded during setup are configured as baselines so the gate fails only on
  new regressions.

## Optional modules

Every module in `spec-driven` ships a one-time setup prompt written to `.ownctx/setup/spec-driven/<module>.md` when
enabled (and deleted once setup finishes). Recurring modules (`specs`, `decisions`, `worktree`) also install a permanent
skill, while setup-only modules (`hooks`, `ci`) add zero permanent runtime skills:

| Module | Kind | What it adds | Writes when used |
| --- | --- | --- | --- |
| `specs` | Skill + setup | Living capability specs under `specsFolder` (default `specs/`), synced before review, verified on diff, and audited on demand | `<specsFolder>/<capability>/spec.md` and `<specsFolder>/README.md` |
| `decisions` | Skill + setup | Append-only architecture decision records (MADR) for costly, invisible choices made against real alternatives | `<decisionsFolder>/NNNN-<slug>.md` (detected ADR folder, else `docs/decisions/`) |
| `hooks` | Setup-only | Silent `PostToolUse` after-edit formatter and linter safe-fix hook in the repository's own language | Project hooks/settings file and after-edit script configured via `.ownctx/setup/spec-driven/hooks.md` |
| `ci` | Setup-only | Hardened CI workflows running `gate` (or `gate-ship` + CI steps) with optional companion checks (`title.yml`, `audit`, `dependabot.yml`) | `.github/workflows/ci.yml` (and optional companions) or `.gitlab-ci.yml` configured via `.ownctx/setup/spec-driven/ci.md` |
| `worktree` | Skill + setup | Linked Git worktree lifecycle (create, bootstrap, inspect, and remove) for parallel changes across tools | `<worktreesFolder>/` (default `.worktrees/`), self-ignored by its own `.gitignore` |

Toggle any module later with `npx ownctx module add <module>` or `npx ownctx module remove <module>`
([Optional modules](https://github.com/ownctx/cli/blob/main/docs/modules.md)).

### Choosing `specs` vs `decisions`

- **Choose `specs`** when you want current, verifiable system behavior in one place per capability. During
  `/<p>-build`, change deltas sync into `<specsFolder>/` before final review so `<p>-reviewer` checks spec diffs
  alongside code, and `/<p>-specs` audits or prunes stale specs on demand.
- **Choose `decisions`** when your team needs a formal, append-only historical ledger of architectural choices and
  rejected alternatives that are invisible in code.

## Template layout

- `manifest.json`: declares `"format": "rulesync"`, `"rulesync": ">=45.0.0"`, `setup.md`, five optional modules
  (`hooks`, `ci`, `specs`, `decisions`, and `worktree`), seven variables (`prefix`, `changesFolder`, `runFolder`,
  `contextBudget`, `decisionsFolder`, `specsFolder`, and `worktreesFolder`), and file entries.
- `setup.md` and `setup/`: one-time Foundation and per-module setup prompts written to `.ownctx/setup/spec-driven/`.
- `files/`: rules, skills, and subagents.
- `partials/`: shared Liquid fragments.

This `README.md` documents the official `spec-driven` template in
[`ownctx/templates`](https://github.com/ownctx/templates) and is not rendered into target repositories.

## License

MIT — see [LICENSE](LICENSE).
