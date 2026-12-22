# Setup linked Git worktrees (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/worktree.md` as framing input (or fold into `.ownctx/setup/spec-driven/setup.md`):

- Confirm `{{worktreesFolder}}/` as the linked worktrees root (self-ignored via
  `{{worktreesFolder}}/.gitignore` holding `*` on first worktree creation) per `/{{prefix}}-worktree`.
- Detect what a fresh linked worktree needs to run checks cleanly: dependency install command, ignored local
  files to copy from the main checkout (such as `.env*` or `.worktreeinclude`){% if ownctx.mode == "rulesync" and ownctx.generated == "ignore" %}, and running the `context` target to regenerate ignored tool files{% endif %}.
- Document the worktree bootstrap command and any ignored local files under `## Commands` in
  {% render "partials/project-rule.liquid", ownctx: ownctx %}.
- Run `gate-changed` if files were written, then delete `.ownctx/setup/spec-driven/worktree.md` once setup is complete
  and verified.
