---
name: "{{prefix}}-build"
description: >-
  Builds a confirmed plan from its change folder task by task using deterministic checks (`gate-changed`
  plus task tests), runs one fresh whole-change review (`base..HEAD`) before shipping, and continues to
  `/{{prefix}}-ship` in the same session. Use after `/{{prefix}}-plan`'s yes or to resume a change:
  "build the plan", "continue the change", "resume", "next task".
targets: ["*"]
---

# {{prefix}}-build

Execute or resume a confirmed plan from its change folder and git state alone. One session runs the change
through `/{{prefix}}-ship`.

**After a compaction**, re-read `plan.md` (§ Resume, current task, decision log), continue from § Resume's
Step, and reply in the header's `Language:` (files stay in English).

Agents: `{{prefix}}-implementer` (planned tasks over a few edits), `{{prefix}}-reviewer` (final whole-change
review over `base..HEAD`), `{{prefix}}-explorer` (`faster · medium`, when a brief needs a missing code fact).

Load [briefs.md](briefs.md) before every subagent spawn. Load [sweep.md](sweep.md) before any task that
removes, renames, or moves a name, file, or behavior.

## 1. Resume from the folder

Take the change folder argument; without one, match `plan.md`'s `Branch:` header against the current git
branch among `confirmed`/`in progress` folders under `{{changesFolder}}/` so an unmerged parent change folder
on a stacked branch is not treated as active (fall back to the only `confirmed`/`in progress` folder only when
no branch match applies and there is no ambiguity).

Read:

1. `spec.md`: requirements, scenarios, and non-goals;
2. `plan.md`: header (base, branch,{% if ownctx.modules contains "worktree" %} worktree,{% endif %} models,
   approvals, language), § Resume, tasks, and decision log;
3. `git status --porcelain` and `git log --oneline <base sha>..HEAD`.
{%- if ownctx.modules contains "worktree" %}

**Worktree check**: if `plan.md` specifies `Worktree:` (for example `{{worktreesFolder}}/<name>`) or
`git worktree list --porcelain` shows the plan's branch checked out in a linked worktree while this session's
working directory is elsewhere, stop cleanly without editing files and direct the developer to open a session
rooted in that worktree:

```text
cd <worktree path>
/{{prefix}}-build {{changesFolder}}/<YYYY-MM-DD>-<slug>
```

{%- endif %}

Verify the current branch matches the plan's; otherwise stop and ask. A dirty tree indicates an interrupted
task: ask one closed question — continue from the working tree checked with `gate-changed` (recommended when
inside owned files), or discard and restart the task. A `planned` status hands back to `/{{prefix}}-plan`.

If the header's `Approvals:` is missing or incomplete, ask the single 3-preset closed question per
[{{prefix}}-plan § 6. Confirm](../{{prefix}}-plan/SKILL.md#6-confirm) and record the chosen preset in
`plan.md`: `commit, push, PR` (recommended), `commit, push`, or `commit`.

Write to the developer in `Language:`; update `Language:` if the developer switches language mid-change.

## 2. Each task, in order

Chain tasks automatically without routine pauses between tasks (stopping only on `§ 4` exceptions or the
two-attempt cap), keeping § Resume current at each task.

**Budget-Checkpoint & escalation recovery**:

- On `BUDGET_HIT` or a **recoverable** `ESCALATED` return (missing codebase context/contract the lead can
  fetch, or out-of-owned/parallel file coordination), resolve autonomously up to the 2-attempt cap per
  blocker (via targeted read, `{{prefix}}-explorer`, or a narrower follow-up/resume using the
  `Budget-Checkpoint` as established context) without pausing to ask the developer.
- On a **terminal** `ESCALATED` return (`2 failed attempts` on the same failure, or a `§ 4` condition:
  spec ambiguity/conflict, out-of-scope change, or standing-rule conflict), stop and report to the
  developer per `§ 4` and `{{prefix}}-core` rules.

1. **Start.** Mark the task `in progress` in `plan.md` (and the plan's status on task #1).
2. **Implement.** Spawn `{{prefix}}-implementer` for tasks beyond 1–2 quick edits, passing
   [briefs.md](briefs.md#implementer) (including the task's `Anchors:` from `plan.md` and shared contract
   signatures when parallel) and the task's model and effort where the tool supports them{% render "partials/spawn-models.liquid", ownctx: ownctx, indent: "   " %}

   The implementer builds the minimal clean code and proves behavioral scenarios with spec-traceable,
   falsifiable tests in the corresponding test file or inline test module per the repository's test layout
   (strict fail-first reproduction on the `bug` lane), running only the task's targeted tests.
3. **Check scope and run the deterministic gate.** Check `git status --porcelain`: accept edits outside owned
   files when a scenario or task directly requires them without widening scope or weakening checks (log them
   in the decision log); send unrelated edits back. Run `/{{prefix}}-gate` (`gate-changed`) once for this
   state of the code. Send any gate failure (line and log excerpt) back to the implementer to fix; stop after
   two failed attempts on the same failure.
4. **Record and commit.** Mark the task `done` in `plan.md`, update § Resume, log any lead decision in the
   decision log, and auto-commit the task's files plus `plan.md` once green via
   [{{prefix}}-ship § Commit](../{{prefix}}-ship/SKILL.md#commit).

Run tasks sequentially by default. Run 2–3 implementers in parallel only when their owned files are disjoint
and none reads what another writes; keep shared files in the lead and run `gate-changed` once after they
finish.

## 3. Final whole-change review (`base..HEAD`)

Once every task is `done` (before marking the change `built` or running `/{{prefix}}-ship`):

Before spawning `{{prefix}}-reviewer`:
{%- if ownctx.modules contains "specs" %} sync the change's spec deltas into `{{specsFolder}}/` per
[{{prefix}}-specs](../{{prefix}}-specs/SKILL.md#sync-before-final-review) (deleting any capability folder
left with zero requirements), and{%- endif %} strictly when public behavior or interfaces changed, run any
documented doc-generation command and verify affected public docs (e.g. `README.md`, `docs/`, API docs) match
— do not touch {% render "partials/project-rule.liquid", ownctx: ownctx %} or always-on project rules on
routine features. Only if that sync edited files, run `gate-changed` and commit those updates so the review
covers the canonical diff (skip `gate-changed` when nothing changed).

1. Note `git status --porcelain` and spawn one fresh `{{prefix}}-reviewer` (`stronger · high`) with
   [briefs.md](briefs.md#reviewer) covering `git diff <base sha>...HEAD`.
2. Re-check `git status --porcelain` after the review; revert and report any edit the reviewer made.
3. Verify each reported finding against the code or a check. Fix all confirmed actionable findings in-branch
   (via `{{prefix}}-implementer` or directly for small fixes); when confirmed fixes alter observable behavior,
   re-sync affected {% if ownctx.modules contains "specs" %}`{{specsFolder}}/` or {% endif %}public docs first.
   Run `gate-changed` once after fixes until green, and commit the review fixes. Drop non-actionable nits
   instead of parking them.

## 4. Sources and stops

Settle from sources in order: standing rules{%- if ownctx.modules contains "decisions" %} and accepted
records in `{{decisionsFolder}}/`{%- endif %} → goal, `spec.md` scenarios, and non-goals → `plan.md` tasks →
decision log. When a task or decision row falls short of a scenario, follow the scenario, amend the task, and
log `the lead · spec over plan` quoting the replaced text. Never edit a scenario or non-goal to fit the plan.

Ask as a batch of closed questions (recommended option first) before:

- changing a scenario or non-goal, or widening scope into unasked behavior;
- resolving conflicting or ambiguous scenarios, or a conflict with a standing rule
  {%- if ownctx.modules contains "decisions" %} or accepted record{%- endif %};
- a destructive or irreversible action, a weaker check, or an unapproved remote side effect.

**Mid-build replan pause**: if the developer requests a plan revision, spec or scenario change, scope
expansion, or new research mid-build, finish any already-running unaffected task (never launch further tasks
while specs or plans are in flux), set `plan.md` back to `Status: planned` (preserving completed tasks as
`done` and updating § Resume), and hand back to
[{{prefix}}-plan](../{{prefix}}-plan/SKILL.md#change-or-abandon).

Settle routine implementation choices from the sources or existing patterns and log material decisions as
`the lead · <source>`. Create a handoff only on explicit developer request or truly separate major future work
([{{prefix}}-plan](../{{prefix}}-plan/SKILL.md#change-or-abandon)).

## 5. Done

When all tasks are `done` (or `dropped`) and the final whole-change review and `gate-changed` are green, set
`plan.md`'s status to `built` and continue directly to `/{{prefix}}-ship` in the same session. Wait to print
the single unified end-of-session report ([report.md](../{{prefix}}-ship/report.md#build-and-ship)) until `/{{prefix}}-ship`
completes; if `/{{prefix}}-ship` is not run in this session, print that report here with status `built`.

To resume an interrupted change in a new session, run:

```text
/{{prefix}}-build {{changesFolder}}/<YYYY-MM-DD>-<slug>
```
