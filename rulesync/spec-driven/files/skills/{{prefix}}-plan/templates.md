# Change folder templates

Skeletons for `{{changesFolder}}/<YYYY-MM-DD>-<slug>/` and optional handoffs. Delete sections that do not
apply and keep each file reflecting the current state.

- [`spec.md`](#specmd) · [`plan.md`](#planmd) · [Models and effort](#models-and-effort) ·
  [`handoff.md`](#handoffmd)

| File | Holds | Written by |
| --- | --- | --- |
| `spec.md` | what and why: requirements with WHEN/THEN scenarios | `/{{prefix}}-plan` |
| `plan.md` | status, § Resume, tasks, and decision log | `/{{prefix}}-plan`, `/{{prefix}}-build` |
| `research/` | exploration maps and docs/web research notes | `/{{prefix}}-grill` |
| `digest.md` | concise PR description and archive entry | `/{{prefix}}-ship` |
| `handoff.md` | optional framing when planned from a handoff | `/{{prefix}}-plan` |

## spec.md

The spec names observable behavior; the plan names files.

````markdown
# <slug> — spec

## Problem
<what is wrong or missing, for whom, in two to four sentences>

## Requirements

### <requirement in one sentence>
- Scenario: <name>
  - WHEN <trigger and starting state>
  - THEN <observable outcome>

## Non-goals
- <what this change leaves out, and why>

## Checks
| Scenario | Test, command, or read |
| --- | --- |
| <name> | `<targeted test command at lowest proving level>` |
| <text/doc scenario> | read of `<target file>` |
````

## plan.md

Keep the header and § Resume current so a resumed session or post-compaction turn picks up cleanly.

````markdown
# <slug> — plan

Status: <planned | confirmed YYYY-MM-DD | in progress | built | shipped | abandoned> · Lane: change
Base: `<base branch>` @ <sha> · Branch: `<type>/<slug>`
{%- if ownctx.modules contains "worktree" %}
Worktree: `{{worktreesFolder}}/<name>` (omit when planned on the main checkout)
{%- endif %}
Models: stronger = <per tool>; faster = <per tool> · Approvals: <commit, push, PR | commit, push | commit>
Language: <language of the developer's messages>

## Resume
- Read first: `spec.md`, then this file's tasks and decision log.
- Done: <completed tasks>.
- Next: <next task or final review>.
- Step: <current step>.

## Tasks
| # | Task | Status | Owned files | Depends on | Check | Implementer |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | <subject> | pending | `<paths, including corresponding test file or inline test module to extend>` | — | `<targeted test command or read>` | faster · medium |

### #1 <subject>
- **Scenarios**: <spec scenarios covered>
- **Anchors**: <owned `file:line` or new path + canonical exemplar; reusable helpers; covering test file + fixture; applicable rule paths>
- **Deliverables**: <what to build, decisions applied, and why a new test file is justified if not extending an existing one>

## Decision log
| Question | Answer | Reason | Evidence |
| --- | --- | --- | --- |
| <decision> | <answer> | <why> | <research file, path, "the developer, YYYY-MM-DD", or "the lead · <source>"> |
````

Task statuses: `pending`, `in progress`, `done`, `dropped`. Each task with behavioral scenarios names the
corresponding test file or inline test module per the repository's test layout (colocated or mirrored test
tree) it extends, or justifies a new test file explicitly; pick the lowest proving level without forcing
mock-heavy unit tests when a clean boundary test proves the behavior directly. Plan review Pass 1 and final
whole-change review run on `stronger · high`; Plan review Pass 2 delta, curation,{% if ownctx.modules contains "specs" %} and `{{specsFolder}}/` audits{% else %} and on-demand audits{% endif %} run on `stronger · medium`.

## Models and effort

| Work | Tier · effort |
| --- | --- |
| planning, plan review Pass 1 (`{{prefix}}-plan-reviewer`), final whole-change review (`{{prefix}}-reviewer`) | stronger · `high` |
| complex implementation (cross-module design, migrations, open-ended bugs, subtle state/concurrency) | stronger · `high` |
| plan review Pass 2 delta (`{{prefix}}-plan-reviewer`), curation (`/{{prefix}}-learn`){% if ownctx.modules contains "specs" %}, `{{specsFolder}}/` audit (`/{{prefix}}-specs`){% endif %}, logic- or API-heavy implementation (multi-file refactors, tricky edge cases, external APIs, unfamiliar domains where factual accuracy matters) | stronger · `medium` |
| well-specified procedural / tool-heavy implementation (localized features/fixes following an existing pattern, tests, scripts/CLI iteration once `spec.md` and `plan.md` settle the design) | faster · `high` |
| simple / mechanical implementation (single-pattern edits, docs/config, renames/re-renders), code exploration (`{{prefix}}-explorer`), docs research (`{{prefix}}-researcher`) | faster · `medium` |

`medium` is the floor: no task uses `low`, and routine tasks avoid `xhigh`. Reserve `stronger · high` for
planning, Pass-1 plan review, whole-change review, and complex work. In the mid tier, prefer `stronger · medium` when multi-file design,
subtle logic, or API/factual accuracy dominates (fewer turns and higher factual recall at comparable or lower
real cost than `faster · high`); prefer `faster · high` when the spec and plan already settle the design
and execution is procedural or tool/test-heavy. Restrict `faster · medium` to mechanical edits or read-only
lookups grounded in files or cited docs.

Pass the task's model and effort where the tool supports them{% render "partials/spawn-models.liquid", ownctx: ownctx, indent: "" %}

## handoff.md

Create `{% if ownctx.modules contains "worktree" %}<main>/{% endif %}{{runFolder}}/handoff/<YYYY-MM-DD>-<slug>/handoff.md` (with `{% if ownctx.modules contains "worktree" %}<main>/{% endif %}{{runFolder}}/.gitignore` holding `*`
if missing) only on explicit developer request or for truly separate major future work.{% if ownctx.modules contains "worktree" %} Resolve `<main>`
via `git worktree list --porcelain` (first `worktree <path>`) so handoffs survive linked worktree removal.{% endif %} Reply in chat with a
concise 5–8 line summary (saved path, top verified facts, open questions, and exact `/{{prefix}}-plan` start
command); never dump `handoff.md` verbatim.

````markdown
# <slug> — handoff

Written from: `<branch>` @ <sha>, <change folder or none>
Language: <language of the developer's messages>

## Goal
<what the future work should achieve>

## Facts
- <fact> — <source: `file:line`, URL, or command output>

## Open questions
- <question for `/{{prefix}}-grill`>

## Start
```text
/{{prefix}}-plan {{runFolder}}/handoff/<YYYY-MM-DD>-<slug>
```
````
