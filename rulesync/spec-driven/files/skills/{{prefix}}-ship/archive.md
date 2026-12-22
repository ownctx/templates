# Archive

An approved or abandoned change folder moves whole to `{{changesFolder}}/archive/<YYYY-MM-DD>-<type>-<slug>/`
(keeping `digest.md`, `spec.md`, `plan.md`, and `research/`).

- [When](#when) · [Archive an approved change](#archive-an-approved-change) · [Abandon](#abandon) ·
  [Search](#search)

## When

- **Approved**: when the developer asks to archive the change after human review, on the change's own branch
  before merge.
- **Unarchived fallback**: at `/{{prefix}}-plan`'s Frame step, if a non-archive folder sits under
  `{{changesFolder}}/` on the main branch, offer a closed question to archive it on `chore/archive-<slug>`.
  This fallback applies only on the main branch; an unarchived parent change folder inherited on a stacked
  branch is expected until the parent change archives on its own PR (do not archive it on the child branch).
- **Abandoned**: on the developer's word, see [Abandon](#abandon).

## Archive an approved change

On the change's branch (or `chore/archive-<slug>`):

- **Update digest**: set `status: approved` in `digest.md` and add any key decision made during human review.
{%- if ownctx.modules contains "specs" or ownctx.modules contains "decisions" %}
- **Merge and promote**: {% if ownctx.modules contains "specs" %}verify the change's spec delta is already
  synced into `{{specsFolder}}/` (merge it now per `/{{prefix}}-specs` only as a fallback if unsynced) and
  list touched capabilities in `digest.md`'s `topics:`.{% if ownctx.modules contains "decisions" %} {% endif %}{%
  endif %}{% if ownctx.modules contains "decisions" %}promote any durable decision passing
  `/{{prefix}}-decisions`'s three tests into `{{decisionsFolder}}/` if not already recorded.{% endif %} Run
  `/{{prefix}}-gate` (`gate-changed`) only if this fallback sync edited files outside `{{changesFolder}}/`
  (never for `digest.md` updates or `{{changesFolder}}/archive/` moves).
{%- endif %}
- **Move**: `mkdir -p {{changesFolder}}/archive` (PowerShell:
  `New-Item -ItemType Directory -Force {{changesFolder}}/archive`), then
  `git mv <folder> {{changesFolder}}/archive/<YYYY-MM-DD>-<type>-<slug>`.
- **Commit**: `chore(archive): archive <slug>` via [SKILL.md § Commit](SKILL.md#commit).
- **Push** (honoring `Approvals:` boundaries; if `git remote` lists no remote, skip pushing cleanly):
  - **On the change's own branch with `push` approved or an upstream**: when `plan.md`'s `Approvals:` includes
    `push` (`commit, push` or `commit, push, PR`) or the branch already has a tracked upstream, push
    automatically (`git push`, or `git push -u <remote> <branch>` when `git remote` lists one remote; ask a
    closed question naming branch and remote only when multiple remotes exist).
  - **On the change's own branch with `Approvals: commit` and no upstream**: keep the archive commit local
    without pushing.
  - **On `chore/archive-<slug>` (or absent `Approvals:` with no upstream)**: ask a closed question naming
    branch and remote before pushing (matching [SKILL.md](SKILL.md#ship-a-built-change)).
- **Mark PR/MR ready**: right after pushing, if an open draft PR/MR exists on the branch, mark it ready for
  review (`gh pr ready` or `glab mr update --ready`; without the host CLI, remind the developer in plain prose
  to mark it ready on the host). If no open draft PR/MR exists, skip silently without opening a new PR/MR.
{%- if ownctx.modules contains "worktree" %}
- **Worktree cleanup**: if the change used a linked worktree under `{{worktreesFolder}}/`, never delete it
  silently. Offer safe cleanup via `/{{prefix}}-worktree` once merged; if this session is running inside that
  worktree, print the exact main-checkout removal command (`cd "<main>" && git worktree remove "<path>"`)
  instead of deleting the active working directory.
{%- endif %}

## Abandon

On the developer's word, archive from the unmerged branch onto the next change's branch:

1. Fetch the folder: `git checkout <branch> -- <folder>` (or from `<remote>/<branch>`, or PR head commit).
2. Move it to `{{changesFolder}}/archive/<YYYY-MM-DD>-<type>-<slug>`.
3. Write `digest.md` inside it with `status: abandoned` (what was tried and why it stopped) and stage it.
4. Commit `chore(archive): archive <slug>` via [SKILL.md § Commit](SKILL.md#commit).
{%- if ownctx.modules contains "worktree" %}
5. If the abandoned branch still has a linked worktree under `{{worktreesFolder}}/`, offer safe removal via
   `/{{prefix}}-worktree` (never silent deletion; if running inside that worktree, print the exact
   main-checkout `cd "<main>" && git worktree remove "<path>"` command instead).
{%- endif %}

## Search

When prior decisions or attempts matter (or when picking `topics:` in `/{{prefix}}-ship`), search archived
digests with `grep`:
{%- if ownctx.modules contains "decisions" and ownctx.modules contains "specs" %}

Check accepted records in `{{decisionsFolder}}/` and living specs in `{{specsFolder}}/` first; use the archive
for why or what was tried earlier.
{%- elsif ownctx.modules contains "decisions" %}

Check accepted records in `{{decisionsFolder}}/` first; use the archive for why or what was tried earlier.
{%- elsif ownctx.modules contains "specs" %}

Check living specs in `{{specsFolder}}/` first; use the archive for why or what was tried earlier.
{%- endif %}

```sh
grep -il '^topics:.*<term>' {{changesFolder}}/archive/*/digest.md
grep -il '^paths:.*<path>' {{changesFolder}}/archive/*/digest.md
grep -h '^topics:' {{changesFolder}}/archive/*/digest.md
```

When front matter has no match, run `grep -ril '<term>' {{changesFolder}}/archive/`. Summarize at most the
top matches (`grep -H '^summary:' <matches> | sort -r | head -n 10`) and read Approach sections only for the
closest hits.
