---
root: true
targets: ["*"]
description: "{{prefix}} core: lanes, working principles, delegation, and skill index"
---

# {{prefix}} — working rules

The project rule ({% render "partials/project-rule.liquid",
ownctx: ownctx %}) adds the stack, commands, gate (`gate-changed`, optional `gate-ship`, and `gate`), and known failures, and
wins where the two differ. When `.ownctx/setup/<id>/setup.md` or `.ownctx/setup/<id>/<module>.md` is present, run `/{{prefix}}-plan` on it first.

## Lanes

Frame each request (goal, constraints, done-when), then take a lane:

- **trivial** (no behavior change): `chore/<slug>` branch, edit (sweep refs on renames), `/{{prefix}}-gate`, `/{{prefix}}-ship`.
- **bug**: write a failing test reproducing it, fix it, update affected public docs{% if ownctx.modules contains "specs" %} and `{{specsFolder}}/`{% endif %} on behavior
  changes, run `/{{prefix}}-gate`, light review if non-trivial, then `/{{prefix}}-ship`.
- **change** (new behavior or multi-task work): `/{{prefix}}-plan`, `/{{prefix}}-build` after the developer's
  yes (including a fresh whole-change review before ship), then `/{{prefix}}-ship` in
  `{{changesFolder}}/<date>-<slug>/`.

One change maps to one branch and one pull or merge request; stack dependent follow-up work on the parent
change's branch instead of combining multiple changes into one PR.

## Working

- Done is the gate's output: run `/{{prefix}}-gate` and report its summary line and each `FAIL` excerpt.
- Lead runs `gate-changed` once per code state; implementers run their task's tests and no full gate.
- Deliver complete, minimal in-scope changes: finish genuine loose ends in-branch and skip speculative
  hardening or unasked guards.
- Verify premises at their source (read the code, run the command, or check installed library docs) before
  claiming or planning.
- Reuse existing helpers, types, and patterns; abstract only when a second real caller shares the behavior.
- Keep each fact in one authoritative source (single source of truth) and point to it instead of duplicating it.
- Ask before running destructive git commands (`reset`, force-push, discarding others' work) or weakening checks.
- Stop after two failed attempts on the same failure and report your hypothesis and evidence.
- Reply in the language of the user's latest message; write code, docs, and change files in English.
- Resolve facts from code and docs before asking; ask open decisions as closed questions with context and
  the recommended option first.
- Delegate with complete briefs and check findings before acting: `{{prefix}}-explorer` for multi-file maps,
  `{{prefix}}-researcher` for docs/web lookups, `{{prefix}}-implementer` for planned tasks over a few edits,
  `{{prefix}}-plan-reviewer` for pre-build plan reviews, and `{{prefix}}-reviewer` for diffs/audits.

## Skills

- `/{{prefix}}-plan`: frame, grill, spec, and plan a change (or run `.ownctx/setup/<id>/setup.md` / `.ownctx/setup/<id>/<module>.md`).
- `/{{prefix}}-grill`: resolve facts and ask open decisions before writing a spec.
- `/{{prefix}}-build`: execute or resume a confirmed plan through its final whole-change review.
- `/{{prefix}}-gate`: run `gate-changed`, optional `gate-ship`, or `gate` and diagnose failures.
- `/{{prefix}}-ship`: commit, write the PR digest, push, open the pull/merge request, and archive.
- `/{{prefix}}-learn`: on demand, turn a proven lesson into a check, hook, scoped rule, or skill update, or
  curate context.
{%- for module in ownctx.modules %}
{%- case module %}
{%- when "specs" %}
- `/{{prefix}}-specs`: maintain living capability specs in `{{specsFolder}}/`, synced before review and audited on demand.
{%- when "decisions" %}
- `/{{prefix}}-decisions`: record or supersede costly, invisible decisions in `{{decisionsFolder}}/`.
{%- when "worktree" %}
- `/{{prefix}}-worktree`: create, bootstrap, inspect, and safely remove linked worktrees in `{{worktreesFolder}}/`.
{%- endcase %}
{%- endfor %}
