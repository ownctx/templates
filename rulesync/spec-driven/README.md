# spec-driven

Official template for [ownctx](https://github.com/ownctx/cli) (hosted in
[ownctx/templates](https://github.com/ownctx/templates)): a spec-driven multi-agent workflow
(rules, skills, and five subagents that plan a change, build it with spec-traceable tests, verify it through your check
gate, and ship it).

This template uses `"format": "rulesync"` (`rulesync >=45.0.0`) so one source generates files for Claude Code
(`claudecode`), Codex CLI (`codexcli`), Antigravity CLI (`antigravity-cli`), or any other Rulesync target in either
mode `rulesync` or mode `native`
([Modes and Rulesync](https://github.com/ownctx/cli/blob/main/docs/modes.md),
[Template formats](https://github.com/ownctx/cli/blob/main/docs/templates/formats.md)).

## Quick start

At your repository root (Node `24.15.0` or later):

```sh
npx ownctx install spec-driven
```

Or render non-interactively with explicit options (using `oc` as prefix and enabling `specs` and `hooks`):

```sh
npx ownctx install spec-driven --yes --harness claudecode --mode rulesync --rulesync-install repo --modules specs,hooks --var prefix=oc
```

1. Confirm the preview to write the context files, `.ownctx/record.json`, `.ownctx/bases/spec-driven.json`, `.ownctx/setup/spec-driven/setup.md`,
   and any per-module setup prompts under `.ownctx/setup/spec-driven/<module>.md`.
2. Open your AI coding agent and run `.ownctx/setup/spec-driven/setup.md` (and any standalone `.ownctx/setup/spec-driven/<module>.md` prompts) so the
   agent writes your project rule, wires your check gate targets, and configures selected modules, then deletes each
   setup prompt once verified.

For install flags, importing existing files, toggling modules, 3-way upgrades, or leaving `ownctx`, see
[Getting started](https://github.com/ownctx/cli/blob/main/docs/getting-started.md),
[Optional modules](https://github.com/ownctx/cli/blob/main/docs/modules.md), and
[Upgrade and leave](https://github.com/ownctx/cli/blob/main/docs/upgrade.md).

## End-to-end workflow example

Below, `<p>` is your chosen `prefix` (for example `oc`), `<changes>` is `changesFolder` (default `changes`), and
`<run>` is `runFolder` (default `.tmp`).

```text
You:   /oc-plan Add rate limiting to /api/login
Agent: maps code (oc-explorer) → checks library docs (oc-researcher) → grills open decisions
       → writes changes/2026-06-15-login-rate-limit/{spec.md,plan.md}
       → prints concise Plan report and asks in plain prose whether plan and specs are complete
You:   Yes
Agent: runs fresh plan & spec review on multi-task/sensitive plans (oc-plan-reviewer, adaptive Pass-2 delta
       when structural) → asks one 3-preset shipping approval (commit, push, PR | commit, push | commit)
       → commits docs(plan): plan <slug> → prints exact /oc-build command in plain prose

You:   /oc-build changes/2026-06-15-login-rate-limit
Agent: chains tasks automatically (oc-implementer + gate-changed + auto-commit per task)
       → syncs living specs (when specs is on) and affected public docs
       → fresh review of base..HEAD (oc-reviewer) → applies fixes (re-syncing if behavior changed)
       → continues to /oc-ship

Agent: runs branch gate if needed (gate-ship, cached gate, or gate-changed) → writes digest.md
       → honors chosen shipping preset (opening a draft PR/MR until archived)
       → prints one unified Build & Ship chat report
You:   Looks good, archive it
Agent: moves folder into changes/archive/ → commits → pushes (per preset/upstream) → marks draft PR/MR ready
```

### Delivery lanes

Every request starts with its goal, constraints, and done criteria, then takes one lane:

| Lane      | When                            | Workflow                                                                                                  |
| --------- | ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `trivial` | No behavior change              | `chore/<slug>` branch, edit (sweep refs on renames), check gate, `/<p>-ship`; no change folder            |
| `bug`     | Existing behavior is wrong      | Failing reproducing test, fix, update affected public docs (and `<specsFolder>/`), check gate, ship       |
| `change`  | New behavior or multi-task work | `/<p>-plan` → `/<p>-build` → `/<p>-ship` in `<changes>/<YYYY-MM-DD>-<slug>/`                              |

One change maps to one branch and one pull or merge request. `/<p>-plan` uses two-stage confirmation (Stage 1
concise Plan report and plain-prose completeness check, post-Stage-1 fresh plan & spec review on multi-task or
sensitive plans via `<p>-plan-reviewer` with a double-locked adaptive Pass-2 delta when fixes are structural, then Stage 2 single 3-preset shipping approval: `commit, push, PR`, `commit, push`, or
`commit`), `/<p>-build` chains tasks automatically and syncs living specs and affected public docs before
whole-change review, and `/<p>-ship` honors the chosen preset (opening `change`-lane PRs/MRs as draft until
archived, then pushing and marking them ready on archive) and prints one concise Build & Ship chat report.
`plan.md` records your reply language so replies stay in your language across sessions while code, docs, and
change files stay in English.

### Stacked changes and handoffs

- **Stacked changes**: when a change depends on an open parent branch, `/<p>-plan` branches from that parent and
  records `Base: <parent> @ <sha>` in `plan.md`. `/<p>-ship` targets the parent branch in the PR or MR; merge bottom-up
  and merge forward instead of rebasing or force-pushing.
- **Handoffs**: when you pause work mid-session or park separate future work, `/<p>-plan` writes a handoff under
  `<run>/handoff/<YYYY-MM-DD>-<slug>/` (self-ignored by `<run>/.gitignore`). Run `/<p>-plan <run>/handoff/<folder>`
  later to convert it into a tracked change folder.

## Rule layers and context budget

| Layer                   | Loaded | Purpose                                                                                                |
| ----------------------- | ------ | ------------------------------------------------------------------------------------------------------ |
| Project rule            | Always | Stack, commands, check gate, and architecture map; written during `.ownctx/setup/spec-driven/setup.md` |
| `<p>-core`              | Always | Lanes, working rules, delegation rules, and skill index                                                |
| Stack and library rules | Scoped | Version-stamped pitfalls or vendor doc pointers scoped by `globs:`, written via `/<p>-learn`           |

Procedures live in skills rather than always-on rules. The `context-budget` check enforces an always-on line cap
(`contextBudget`, default `150` lines). In mode `rulesync`, it runs after `rulesync generate` and ends
with `rulesync doctor --strict`; in mode `native`, it counts the harness's committed always-on files directly.

## Subagents

`spec-driven` caps always-on subagent definitions at five focused roles:

| Subagent            | Role                                                                                                                               | Model                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `<p>-explorer`      | Maps the files and symbols a question or change touches; read-only                                                                 | Light tier / `faster · medium` at spawn                   |
| `<p>-researcher`    | Verifies library and external docs for installed versions with citations; read-only                                                | Light tier / `faster · medium` at spawn                   |
| `<p>-implementer`   | Implements one planned task with spec-traceable tests and targeted checks in a fresh context                                       | Set by `plan.md`                                          |
| `<p>-plan-reviewer` | Pre-build plan & spec review (completeness, blockers, `Anchors`, DAG, sensitive pre-mortem, adaptive Pass-2 delta); read-only      | `stronger · high` (Pass 1) / `stronger · medium` (Pass 2) |
| `<p>-reviewer`      | Post-build `base..HEAD` review (including `specs` diffs and public-doc parity) and brief-driven curation or spec audits; read-only | `stronger · high` (diff) / `stronger · medium` (audits)   |

Target-specific YAML front-matter blocks (`claudecode`, `codexcli`, `antigravity-cli`) are rendered directly in Liquid
via `partials/subagent-front-matter.liquid`; `antigravity-cli` omits `model:` so spawn-time `Model` routing applies
across all five subagents (`partials/spawn-models.liquid`), and other Rulesync targets use their default model and
tools.

## Learning and curation (`/<p>-learn`)

Run `/<p>-learn` on demand (or accept `/<p>-ship`'s evidence-gated offer) to turn a proven lesson into the cheapest
enforcement layer: a check option, a hook, a directory-scoped rule (`globs:`), or a skill section—never an always-on
catch-all rule. `/<p>-learn` also writes version-stamped library rules and spawns a fresh read-only `<p>-reviewer`
(`stronger · medium`) to prune expired rules, broken globs, or duplicates when `context-budget` fails or on request.

## Gate contract

`spec-driven` ships no gate runtime; `.ownctx/setup/spec-driven/setup.md` wires targets in your repository's existing runner so
developers, agents, and CI run identical commands while atomic checks (formatter, linter, type checker, per-suite tests)
remain independent commands composed by the gate:

- **`gate-changed`**: runs or replays only steps affected by the change and stops on the first failure. The lead runs
  it once per task or review fix (implementers run targeted task tests only); workflow metadata edits under
  `<changes>/` do not void a green gate report.
- **`gate-ship`** (optional): cached pre-push target for repositories that still defer heavy CI-only suites out of
  local pre-push runs.
- **`gate`**: runs every step (including deferred suites), reusing the runner's cache by default and reporting all
  failures. Used in CI and locally on full-scope triggers (dependency/toolchain or runner/build config changes,
  shallow clones, or deferred steps before pushing when no `gate-ship` is defined); an explicit cache-reset flag
  (such as `--fresh`) is reserved strictly for untracked external state, doubted replays, or flaky-test debugging.
- **Quiet output and logs**: passing, replayed, and skipped steps print nothing; each failure prints
  `<step> FAIL (exit N) → <log>` followed by one summary line:

  ```text
  lint FAIL (exit 1) → .tmp/gate/lint.log
  gate: 2 passed (1 replayed), 1 failed, 3 skipped → .tmp/gate/
  ```

- **Known baselines**: pre-existing failures recorded during setup are configured as baselines so the gate fails only on
  new regressions.

## Optional modules

In `ownctx`, modules are format-agnostic and can bundle any file kind, shared config entry, or ephemeral setup prompt
across `rulesync` and native formats ([Optional modules](https://github.com/ownctx/cli/blob/main/docs/modules.md)).
In `spec-driven`, every module ships an ephemeral setup prompt written to `.ownctx/setup/spec-driven/<module>.md` on `install` or
`ownctx module add <module>` (deleted once setup is complete). Recurring modules (`specs`, `decisions`, `worktree`) also
install a permanent skill, while setup-only modules (`hooks`, `ci`) add zero permanent runtime skills. Core rules,
skills, and subagents reference a module only while it is enabled:

| Module      | Kind        | What it adds                                                                                                                   | Writes when used                                                                                      |
| ----------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `specs`     | Skill+setup | Living capability specs under `specsFolder` (default `specs/`), synced before review, verified on diff, and audited on demand  | `<specsFolder>/<capability>/spec.md` and `<specsFolder>/README.md`                                    |
| `decisions` | Skill+setup | Append-only architecture decision records (MADR) for costly, invisible choices made against real alternatives                  | `<decisionsFolder>/NNNN-<slug>.md` (detected ADR folder, else `docs/decisions/`)                      |
| `hooks`     | Setup-only  | Silent `PostToolUse` after-edit formatter and linter safe-fix hook in the repository's own language                            | Project hooks/settings file and after-edit script configured via `.ownctx/setup/spec-driven/hooks.md` |
| `ci`        | Setup-only  | CI workflow running `gate` (or `gate-ship` + CI steps) on pull requests and the main branch                                    | `.github/workflows/` or `.gitlab-ci.yml` configured via `.ownctx/setup/spec-driven/ci.md`             |
| `worktree`  | Skill+setup | Linked Git worktree lifecycle (create, bootstrap, inspect, and remove) for parallel changes across harnesses                   | `<worktreesFolder>/` (default `.worktrees/`), self-ignored by its own `.gitignore`                    |

### Choosing `specs` vs `decisions`

Both modules are optional and can be enabled independently or together:

- **Choose `specs`** when you want current, verifiable system behavior in one place per capability. During
  `/<p>-build`, change deltas sync into `<specsFolder>/` **before** final review (deleting empty `<capability>/`
  folders when `REMOVED` leaves zero requirements, with archive merge kept only as a fallback). `<p>-reviewer` verifies
  the spec diff against code in the same pull request, `bug` fixes changing documented behavior update touched specs
  directly, and `/<p>-specs` audits or prunes stale specs on demand using read-only `<p>-reviewer` (`stronger · medium`).
- **Choose `decisions`** when your team needs a formal, append-only historical ledger of architectural choices and
  rejected alternatives that remain invisible in code.

Toggle any module later with `npx ownctx module add <module>` (writes `.ownctx/setup/spec-driven/<module>.md`) or
`npx ownctx module remove <module>` (removes managed skill files and any unexecuted setup prompt while leaving project files
intact).

## Template layout

- `manifest.json`: declares `"format": "rulesync"`, `"rulesync": ">=45.0.0"`, `setup.md`, five optional modules
  (`hooks`, `ci`, `specs`, `decisions`, and `worktree`, each with its own `setup/<module>.md` prompt), seven variables
  (`prefix`, `changesFolder`, `runFolder`, `contextBudget`, `decisionsFolder`, `specsFolder`, and `worktreesFolder`),
  and file entries.
- `setup.md`: one-time Foundation setup prompt written to `.ownctx/setup/spec-driven/setup.md` on first `install`.
- `setup/`: per-module ephemeral setup prompts (`hooks.md`, `ci.md`, `specs.md`, `decisions.md`, `worktree.md`), written
  to `.ownctx/setup/spec-driven/<module>.md` when a module is enabled.
- `files/`: rules, skills, and subagents.
- `partials/`: shared Liquid fragments.

This `README.md` documents the official `spec-driven` template in [ownctx/templates](https://github.com/ownctx/templates)
and is not rendered into target repositories.

## License

MIT — see [LICENSE](LICENSE).
