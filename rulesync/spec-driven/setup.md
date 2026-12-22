# Setup `{{prefix}}` for this repository

Run `/{{prefix}}-plan` using this file (`.ownctx/setup/spec-driven/setup.md`) as framing input so the standard workflow
(`plan` → `build` → whole-change `review` → `ship`) configures the repository end to end and leaves a clean,
verified setup.

## Goal

Configure this repository's checks, project context, and selected modules so every future session runs on a
fast, deterministic gate and concise always-on context.

## Inspect the repository first

Resolve facts from the repository before asking questions:

- Detect language, runtime, package manager, task runner, formatter, linter, type checker, test runner,
  test layout, existing CI, git/PR/release conventions, and domain sensitivity (auth, permissions, public
  contracts, irreversible migrations, or regulated data).
- Audit any existing agent instruction files: migrate only non-discoverable, non-check-enforced rules into
  the new setup and propose retiring overlapping originals so instructions stay single-voiced.
- Check installed versions from the lockfile or package manager output rather than version ranges.
- Ask only the open decisions as a concise batch of closed questions (recommended option first).

## Foundation first, handoffs for heavy follow-ups

- Keep small, already-configured repositories in one setup change.
- When onboarding involves confirmed heavy or cross-cutting follow-ups — installing or configuring a new
  repo-wide formatter, linter, or type checker;{% if ownctx.modules contains "ci" %} adding or refactoring CI
  pipelines;{% endif %}{% if ownctx.modules contains "hooks" %} wiring `PostToolUse` hooks;{% endif %} writing
  library or area `globs:` rules that require docs lookups;{% if ownctx.modules contains "specs" %} authoring
  initial living specs in `{{specsFolder}}/`;{% endif %} or customizing rendered `{{prefix}}-*` skills or
  subagents — finish **Foundation** first:
  - wire `gate-changed`, optional `gate-ship`, and `gate` over existing atomic checks (recording pre-existing failures as known failures);
  - write the concise project rule{% if ownctx.mode == "rulesync" %} and the `context` runner target{% endif %};
  - record lightweight, config-only module conventions that touch no production code (and delete each
    completed `.ownctx/setup/spec-driven/<module>.md`);
  - leave heavy module setups untouched as standalone `.ownctx/setup/spec-driven/<module>.md` prompts so each runs
    directly in a fresh session via `/{{prefix}}-plan .ownctx/setup/spec-driven/<module>.md` without handoff copy-paste;
  - verify and delete `.ownctx/setup/spec-driven/setup.md`, then emit one focused handoff per confirmed non-module heavy
    follow-up using `/{{prefix}}-plan`'s handoff rule (`## Change or abandon` → `Park separate work (handoff)`).
- Never emit speculative or unasked handoffs: defer only follow-ups the developer explicitly confirmed.

## Wire the gate (`gate-changed`, optional `gate-ship`, and `gate`)

Add or wire the gate targets in the repository's native task runner (or propose a runner if none exists),
keeping atomic checks (formatter, linter, type checker, per-suite tests) as independent commands composed by
the gate:

- `gate-changed`: runs only the steps touched by the current change (or replays unchanged steps through the
  runner's cache/selection), stopping on the first failure.
- `gate-ship` (optional): cached pre-push target for repositories that defer heavy CI-only suites out of local
  pre-push runs.
- `gate`: runs every check step (including any steps deferred out of `gate-changed`), reusing the runner's
  cache by default and continuing past failures; where the runner caches steps, expose an opt-in cache-reset
  flag (such as `--fresh`) strictly for suspected cache staleness, untracked external state, or flaky-test
  investigation rather than wiping the cache on every `gate` run.
- Output contract: write step logs to `{{runFolder}}/gate/` (creating `{{runFolder}}/.gitignore` containing
  `*` if missing; falling back to `<OS temp>/{{prefix}}-gate/` when unwritable), print only
  `<step> FAIL (exit N) → <log>` lines for failures, and finish with a summary line
  `gate: <p> passed (<r> replayed), <f> failed, <s> skipped → <log folder>`.
{%- if ownctx.modules contains "ci" %}
  In CI, fold failed step logs inline (`::group::<step> log` / `::endgroup::` on GitHub Actions; ANSI
  collapsible sections on GitLab CI) and, when using a caching task runner, emit step counters (`passed`,
  `replayed`, `failed`, `skipped`) to `GITHUB_OUTPUT`.
{%- endif %}
- Record any pre-existing failing checks as known failures so every gate step starts green on new work.

## Write the project rule and context targets

- Write a concise project rule in {% render "partials/project-rule.liquid", ownctx: ownctx %} covering
  only non-discoverable project facts: stack, verified commands (including the targeted test command — file,
  package, class, or test filter per stack), gate targets and known failures, sources of truth, key practices
  (including test levels and file layout — default: follow the repository's test layout (colocated or
  mirrored test tree), grouping tests by owning module rather than creating one-off test files per change or
  scenario), and architecture boundaries.
- Keep total always-on context within `{{contextBudget}}` lines (add a `context-budget` gate step to enforce
  it when helpful).
{%- if ownctx.mode == "rulesync" %}
- Add a `context` runner target that runs `rulesync` (`rulesync generate`
  {%- if ownctx.generated == "ignore" %} and `rulesync gitignore`{% endif %}) to regenerate tool files from
  `.rulesync/`.
{%- else %}
- This repository edits its tool files directly ({{ ownctx.layout.contextEntries | join: ", " }}): no
  `context` generation target is needed.
{%- endif %}

## Propose missing checks and scoped rules

- Propose high-value missing checks (formatter, linter, type check, test layout) or directory-scoped rules
  (area or library pitfall rules under `globs:`) as closed questions; include only what the developer confirms.
- Keep lightweight additions in Foundation; defer confirmed heavy work (installing repo-wide tools or writing
  library/area rules requiring docs lookups) as focused handoffs per the Foundation rule above.
{%- if ownctx.modules contains "hooks" or ownctx.modules contains "ci" or
    ownctx.modules contains "decisions" or ownctx.modules contains "specs" or
    ownctx.modules contains "worktree" %}

## Configure selected modules

- Each enabled module ships its own prompt under `.ownctx/setup/spec-driven/<module>.md`. Absorb lightweight conventions
  into Foundation (deleting their `.ownctx/setup/spec-driven/<module>.md` once done) and keep heavy module prompts
  standalone for fresh-session `/{{prefix}}-plan .ownctx/setup/spec-driven/<module>.md` runs:
{%- if ownctx.modules contains "hooks" %}
  - **Hooks** (`.ownctx/setup/spec-driven/hooks.md`): silent after-edit `PostToolUse` formatter and linter safe-fix hook
    (keep standalone for a fresh session when keeping Foundation lean; delete once done or explicitly skipped).
{%- endif %}
{%- if ownctx.modules contains "ci" %}
  - **CI** (`.ownctx/setup/spec-driven/ci.md`): add a hardened pipeline (`ci.yml` / `.gitlab-ci.yml`) running `gate` (or `gate-ship` plus CI-only steps) with optional companion checks, or align an existing pipeline with it
    (keep standalone for a fresh session when keeping Foundation lean; delete once done or explicitly skipped).
{%- endif %}
{%- if ownctx.modules contains "decisions" %}
  - **Decisions** (`.ownctx/setup/spec-driven/decisions.md`): confirm conventions for `{{decisionsFolder}}/` (lightweight;
    absorb into Foundation or keep standalone for later).
{%- endif %}
{%- if ownctx.modules contains "specs" %}
  - **Specs** (`.ownctx/setup/spec-driven/specs.md`): confirm conventions for `{{specsFolder}}/` in Foundation, or keep
    standalone for authoring initial living specs in a fresh session.
{%- endif %}
{%- if ownctx.modules contains "worktree" %}
  - **Worktree** (`.ownctx/setup/spec-driven/worktree.md`): confirm `{{worktreesFolder}}/` and document worktree bootstrap
    commands under `## Commands` in the project rule (lightweight; absorb into Foundation or keep standalone).
{%- endif %}
{%- endif %}

## Tailor rendered files (layered & contradiction-free)

1. **Prefer project-owned layers first** (zero upgrade conflicts): deterministic checks and hooks, the project
   rule in {% render "partials/project-rule.liquid", ownctx: ownctx %}, and directory-scoped `globs:` or
   `lib-*` rules.
2. **Customize rendered `{{prefix}}-*` skills or subagents only by exception** for genuine procedural workflow
   deviations that project-owned layers cannot express. Ask each proposed customization as a closed question,
   defaulting to keeping the template untouched.
3. **Edit or delete in place — never append a bottom override section**: when modifying, narrowing, or
   removing template behavior, edit or delete the lines directly where the rule lives so the file stays
   single-voiced and contradiction-free (never leave dead or contradicted prose above a bottom
   `## Repo overrides` section; if a later `ownctx upgrade` edits those same lines, resolve the staged
   conflict in `.ownctx/conflicts/` deliberately). Place strictly orthogonal, non-contradicting additions in
   their natural section (or a clearly named `## Repo additions` section *before* any `## Report` or
   output-format block). Keep YAML `description` untouched unless trigger routing requires a change.
   {%- if ownctx.mode == "rulesync" %} Edit source files under `.rulesync/` only and run the `context` target
   to regenerate tool files.{%- endif %}
4. **Inventory writes cleanly in `plan.md`**: list project-owned writes separately from intentional template
   customizations, with a one-line rationale for each customization.

## Verify and clean up

- {%- if ownctx.mode == "rulesync" %} Run the `context` target to regenerate tool files, then run{% else %} Run{% endif %} `gate-changed` (and `context-budget` when configured) and confirm every step passes cleanly.
- Delete `.ownctx/setup/spec-driven/setup.md` (and any `.ownctx/setup/spec-driven/<module>.md` completed or skipped during Foundation) once
  Foundation setup is complete and verified, then ship the setup change and pick up any remaining
  `.ownctx/setup/spec-driven/<module>.md` prompts or confirmed follow-up handoffs one per fresh session via
  `/{{prefix}}-plan`.
