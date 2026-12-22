---
name: "{{prefix}}-decisions"
description: >-
  Keeps one short record per decision that is costly to reverse, invisible in the code, and made
  against a real alternative, under `{{decisionsFolder}}/`. Use when a plan takes such a decision,
  when a task conflicts with an accepted record, or on "record this decision", "write an ADR",
  "why did we choose this?", "supersede that decision".
targets: ["*"]
---

# {{prefix}}-decisions

`{{decisionsFolder}}/` is a standalone, searchable ledger holding one short record per
decision that passes three tests, consulted by `/{{prefix}}-grill` and `/{{prefix}}-decisions` so the
reasoning outlives the change that produced it. Rules, code comments, configs, and docs state concise
inline rationale rather than citing `{{decisionsFolder}}/NNNN-*.md` filenames; records cross-reference
other records by number only.

The folder is the project's. When `{{decisionsFolder}}/` is empty or absent, create it with its first
record in the form below (MADR) and copy [templates/README.md](templates/README.md) into it as
`{{decisionsFolder}}/README.md`. When it already holds records, keep its README, its naming, and its status
format: Nygard and adr-tools keep the status in the body (a `## Status` section), MADR 4 in front
matter, log4brains enforces none. Write new records in that format, never MADR into a folder of
another format; when the folder mixes formats, ask the developer which to follow.

## The three tests

Write a record only when all three hold; a decision that fails one stays in the plan's decision log:

1. **Costly to reverse:** undoing it means a migration, a rewrite, or a broken contract.
2. **Invisible in the code:** a reader of the code would not see why it was made.
3. **A real alternative was rejected,** for a stated reason.

## In the loop

- **Grill.** Accepted records are facts. List them and read those the change touches:
  front matter: `grep -H -E '^(# |status: )' {{decisionsFolder}}/[0-9]*.md`; body status:
  `grep -H -A2 -E '^(# |## Status)' {{decisionsFolder}}/[0-9]*.md`.
- **Plan.** A design decision that passes the three tests gets its record as part of the change, so
  it lands with the code it shapes.
- **Build and review.** When a task conflicts with an accepted record, stop and ask the developer
  whether the task or the record should change. Do not work around the record, and do not override it
  silently.
- **Archive.** Promote each decision of the plan that still holds and passes the three tests into a
  record, so its reason does not stay buried in the digest.

## Form

For a new folder; an existing folder's naming and status format win.

- One file, `{{decisionsFolder}}/NNNN-<slug>.md`: the next free number, taken when the branch is last updated
  from its base so two branches do not claim the same one; the slug is the title in kebab-case.
- One paragraph: the context, the choice, why in a short sentence that names only what does not move
  (another record by its number, `the developer, <date>` for the developer's decision), the alternative
  rejected and why, and the cost accepted. A missing reason is written "Reason not recorded" rather than guessed.
- A "Reconsider when" line: the condition that would reopen the decision.

```markdown
---
status: accepted
date: <YYYY-MM-DD>
---

# <The decision, as an imperative>

<One paragraph: the context; the choice; why, in a short sentence; the alternative rejected and why; the
cost accepted.>

Reconsider when: <the condition that would reopen it>.
```

## Change and supersession

A record changes only by a moved file or its supersession; git history is its changelog. To replace
one, write a new record and record the supersession where the folder keeps its status (front matter
`supersedes: NNNN` and the old one's `status: superseded by NNNN`, or a "Superseded by …" line in
the old one's `## Status` section). Keep no index beside the files: the `grep` above that fits the
folder is the list, and an index line would conflict between branches.
