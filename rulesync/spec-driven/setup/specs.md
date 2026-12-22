# Setup living specs (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/specs.md` as framing input (or fold lightweight convention confirmation
into `.ownctx/setup/spec-driven/setup.md`):

- Confirm `{{specsFolder}}/` conventions per `/{{prefix}}-specs`: kebab-case capability folders
  (`{{specsFolder}}/<capability>/spec.md`), `{{specsFolder}}/README.md`, syncing change deltas before final
  review, and updating touched specs on behavior-changing `bug` fixes.
- Ask as a closed question whether to initialize `{{specsFolder}}/` lazily on the first `change` (recommended
  for initial setup) or author baseline living specs for existing capabilities now (best run in its own
  dedicated session if the repository has multiple capabilities).
- Note `{{specsFolder}}/` briefly in {% render "partials/project-rule.liquid", ownctx: ownctx %} if the layout
  is not already obvious.
- Run `gate-changed` if files were written, then delete `.ownctx/setup/spec-driven/specs.md` once setup is complete and
  verified.
