# Writing context

How `/{{prefix}}-learn` and skills write scoped rules, skills, and subagent briefs so context stays concise
and high-signal.

- [The funnel](#the-funnel) · [Wording](#wording) · [Rule files](#rule-files) ·
  [Skills and briefs](#skills-and-briefs)

## The funnel

Choose the first level that enforces the lesson (checks and hooks guarantee compliance; rule lines only guide):

- **Check option** (linter, type, or compiler flag; new script/test asked first): zero context cost, enforced
  by the gate.
{%- if ownctx.modules contains "hooks" %}
- **Project-owned `PostToolUse` hook**: zero context cost, runs on every edit tool call before commit.
{%- endif %}
- **Directory-scoped rule (`globs:`)**: loads only with matching files.
- **Section of an existing skill**: loads only when that skill triggers.

## Wording

- State concrete actions with object and scope ("Read versions from the lockfile"), not vague cautions.
- Prefer affirmative criteria with a concise *why* ("what to do" and why it matters) over stacked or
  conflicting negative constraint lists; place a bright line directly beside its replacement.
- Name exact commands instead of steering phrases ("run `gate-changed`", not "be thorough").
- Include a concise inline rationale when "why" is non-obvious so rules, code comments, configs, CI
  workflows, and docs stay self-contained; never cite
  {%- if ownctx.modules contains "decisions" %} `{{decisionsFolder}}/NNNN-*.md` filenames,{% endif %}
  `{{changesFolder}}/` paths, or ephemeral spec/task IDs (`R<digits>`, `Task #N`) from them (keep
  structural progressive disclosure to scoped rules{% if ownctx.modules contains "decisions" %}, skills,
  and the `{{decisionsFolder}}/` folder{% else %} and skills{% endif %}).
- Describe current state, not history; keep each fact in one source of truth; omit what the agent can read
  directly from the repository.
- Write in plain English.

## Rule files

Place each rule in {% render "partials/area-rule.liquid", ownctx: ownctx %} or
{% render "partials/library-rule.liquid", ownctx: ownctx %} (never nested in subdirectories).
{%- if ownctx.mode == "native" %}

Open with the tool's scoped front matter (if supported):

````markdown
{%- for harness in ownctx.harnesses %}
{%- case harness.id %}
{%- when "claudecode" %}
---
paths:
  - <directory>/**
---
{%- when "antigravity-cli" %}
---
trigger: glob
globs: '**/<directory>/**'
---
{%- else %}
<!-- {{ harness.id }}: check the tool's scoped-rule front matter (if supported) -->
{%- endcase %}
{%- endfor %}
# <area>

- <action with object and scope> — <one-clause reason>.
  <!-- evidence: <short incident or developer directive, date>; remove when: <condition> -->
````

{%- else %}

Open `.rulesync/rules/<name>.md` with rulesync front matter:

````markdown
---
targets: ["*"]
description: "<area>: <what the rules cover>"
globs: ["<directory>/**"]
---

# <area>

- <action with object and scope> — <one-clause reason>.
  <!-- evidence: <short incident or developer directive, date>; remove when: <condition> -->
````

{%- endif %}

Prefer directory globs (`src/orders/**`) over broad repo-wide patterns so tools load rules on demand rather
than folding them into always-on context.

## Skills and briefs

- Keep skill `description` under 1,024 characters (what it does and when to trigger it).
- Keep skill bodies concise (well under 500 lines), putting core steps first.
- Inline short single-mode skills (`<200` lines); split only substantive (`≥50`-line) mutually exclusive
  branches or dedicated personas into 2–3 focused modules max (over-splitting adds round-trips and
  silent-skip risk).
- Cap reference links at 1 hop from the skill entry file (`SKILL.md` → module), avoiding module → module
  chains.
- Write imperative state-gated load triggers naming *when* to read a file ("Before X, load
  [file.md](file.md)") instead of passive "See X" hints.
- Keep role rubrics and rules inside the subagent definition with zero multi-line brief↔subagent duplication;
  pin at most 3 ultra-terse recency invariants (~35–50 tokens) at the bottom of a brief where smaller or
  faster models benefit.
- Write standalone briefs: subagents do not see prior conversation. Include:
  - one-sentence objective and what the answer is for;
  - all terms resolved without conversation back-references;
  - established facts with sources and ruled-out options;
  - explicit scope, owned files (for writers), and read-only / no-git-write bounds;
  - exact commands to run, tool-call budget, and expected report shape.
