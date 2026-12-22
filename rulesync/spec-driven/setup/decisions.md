# Setup decision records (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/decisions.md` as framing input (or fold into `.ownctx/setup/spec-driven/setup.md`):

- Inspect `{{decisionsFolder}}/`: if records already exist, detect the folder's naming and status format
  (MADR front matter, Nygard/adr-tools `## Status` section, or other) and preserve it; if formats are mixed,
  ask the developer which to follow.
- Confirm `{{decisionsFolder}}/` conventions and the three tests in `/{{prefix}}-decisions` (creating
  `{{decisionsFolder}}/README.md` on the first record, or now if requested).
- Ask as a closed question whether to start recording lazily on the next qualifying change (recommended) or
  capture an initial set of existing architectural decisions now.
- Note `{{decisionsFolder}}/` briefly in {% render "partials/project-rule.liquid", ownctx: ownctx %} if the
  layout is not already obvious.
- Run `gate-changed` if files were written, then delete `.ownctx/setup/spec-driven/decisions.md` once setup is complete
  and verified.
