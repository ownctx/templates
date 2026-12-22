---
name: "{{prefix}}-specs"
description: >-
  Keeps living specs under `{{specsFolder}}/<capability>/spec.md`, the system's current behavior per
  capability, with WHEN/THEN scenarios; syncs change deltas before final review, updates touched specs on
  bug fixes that change documented behavior, and audits/prunes `{{specsFolder}}/` on demand with read-only
  {{prefix}}-reviewer. Use during /{{prefix}}-grill, /{{prefix}}-plan's Spec step, /{{prefix}}-build before
  final review, bug fixes changing documented behavior, or on "what does the system do now?", "update the
  spec", "audit specs", "list the capabilities".
targets: ["*"]
---

# {{prefix}}-specs

`{{specsFolder}}/<capability>/spec.md` says what the system does now, one file per
capability. A change writes its `spec.md` as a delta against them, synced into `{{specsFolder}}/` at the end
of `/{{prefix}}-build` before final review so `{{prefix}}-reviewer` and the PR verify the canonical spec
diff.

The folder is the project's: when creating `{{specsFolder}}/` for its first spec, copy
[templates/README.md](templates/README.md) into it as `{{specsFolder}}/README.md`.

## A living spec

```markdown
# <capability>

<One or two sentences: what the capability is for.>

## Non-goals

- <Optional: explicit out-of-scope boundary.>

## Requirements

### Requirement: <name>
The system SHALL <behavior>.

#### Scenario: <name>
- WHEN <condition>
- THEN <outcome>
```

- A requirement describes behavior seen from outside: it names no class, file, or library.
- A capability is a noun in kebab-case (`checkout`, `user-auth`); its requirement names are unique
  within it.

## During `/{{prefix}}-grill`

The living specs are facts, not questions for the developer. Find the capabilities the change touches
and read them:

```sh
ls {{specsFolder}}/
grep -rn "^### Requirement:" {{specsFolder}}/<capability>/
```

## At `/{{prefix}}-plan`'s Spec step

The change's `spec.md` keeps the Problem, Non-goals, and Checks of `/{{prefix}}-plan`'s spec template, in
that order, and its deltas replace the template's `## Requirements` section, placed after Checks: each
`# Delta for <capability>` runs to the next one or to the end of the file, so the merge takes nothing
else. One delta per capability the change touches, with only the sections it needs:

```markdown
# Delta for <capability>

## ADDED Requirements

### Requirement: <new name>
<The full requirement, with its scenarios.>

## MODIFIED Requirements

### Requirement: <exact existing name>
<The whole new text, with all its scenarios, not a diff.>

## REMOVED Requirements

### Requirement: <exact existing name>
Reason: <why>. Replaced by: <the requirement that takes over, or none>.
```

- A capability with no living spec yet gets a first delta of ADDED requirements only, which may add
  the behavior already in place, so its living spec starts whole.
- MODIFIED and REMOVED name an existing requirement exactly; a rename is a REMOVED plus an ADDED.
- The delta's scenarios are the source of the tests and the reviewer's checklist.

## Sync before final review

At the end of `/{{prefix}}-build` once all tasks are `done` and **before** spawning `{{prefix}}-reviewer`
(and at `/{{prefix}}-ship` archive only as a fallback if unsynced), sync the change's deltas into
`{{specsFolder}}/` on the change's branch:

1. Check the base branch first, since the change's branch may not be up to date: fetch when there is a
   remote, then run `git diff --stat HEAD...<base ref> -- {{specsFolder}}/<capability>/` for each capability
   the delta touches, where `<base ref>` is `<remote>/<base>` (or local `<base>` with no remote) from
   `plan.md`'s `Base:` branch, falling back to `<remote>/<main>` (or local `<main>`) when `<base>` is `<main>`
   or has already been merged and deleted. When it lists a file, another change updated that living spec on
   the base branch since this branch began: stop, show both texts, and ask the developer to bring that base
   branch into the change's branch before continuing.
2. For each capability, apply the delta to `{{specsFolder}}/<capability>/spec.md`:
   - ADDED: append the requirement under `## Requirements`; a new capability gets its file in the shape above
     (and `{{specsFolder}}/README.md` if missing).
   - MODIFIED: replace the requirement's block whole, heading to the next `### Requirement:`.
   - REMOVED: delete the requirement's block. When `REMOVED` leaves a capability with zero requirements,
     delete `{{specsFolder}}/<capability>/spec.md` and its empty `<capability>/` folder instead of keeping an
     empty stub.
3. Stop and ask the developer when the living spec disagrees with the delta: a MODIFIED or REMOVED name
   is missing, or an ADDED name already exists. Show both texts and ask which holds.
4. Show the diff of `{{specsFolder}}/`, run `gate-changed` if needed, and commit it on the change's branch
   before spawning `{{prefix}}-reviewer`. At `/{{prefix}}-ship`, add the capabilities touched to `digest.md`'s
   `topics:`, so a `grep` on the archive finds them.

An abandoned change merges nothing.

## On `bug` fixes

When a `bug` fix changes documented behavior in `{{specsFolder}}/` (not merely restoring code to match an
already-accurate scenario), update the touched `{{specsFolder}}/<capability>/spec.md` directly on the
`fix/<slug>` branch before review and `/{{prefix}}-ship` so living specs stay current.

## Audit and prune (on demand)

Run a spec audit when the developer asks to audit or prune `{{specsFolder}}/` (or after a major refactor).
Dispatch a fresh read-only `{{prefix}}-reviewer` explicitly by name (`stronger · medium`,
[templates.md](../{{prefix}}-plan/templates.md#models-and-effort)) to cross-check `{{specsFolder}}/` against
current code and report contradicted requirements, orphaned or empty capability folders, stale terminology,
or redundant capabilities. Apply proven fixes and deletions in-branch and ask a closed question before
deleting any capability whose obsolescence is ambiguous.
