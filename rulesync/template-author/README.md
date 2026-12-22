# template-author

Official authoring helper template for [`ownctx`](https://github.com/ownctx/cli) (hosted in
[`ownctx/templates`](https://github.com/ownctx/templates)).

## Why use `template-author`?

Turning a repository's battle-tested AI coding agent rules, skills, hooks, and MCP configs into a reusable template —
or authoring, auditing, and preparing a template for `ownctx 1.0` and catalog publishing — is easy to get subtly wrong.
`template-author` installs a concise skill grounded in your installed CLI's `ownctx docs` and JSON Schemas so your AI
coding agent handles extraction, from-scratch authoring, auditing, strict validation, and publishing cleanly.

## Supported workflows

1. **Extract from an existing repository**: inventories your repository's agent context and classifies every file into
   core reusable files, optional modules, or repository-specific details to parameterize or omit:
   - **Rules and root instructions**: `AGENTS.md`, `CLAUDE.md`, `.rulesync/rules/`, `.claude/rules/`, `.agents/rules/`,
     `.cursor/rules/`, and similar instruction files.
   - **Skills, subagents, commands, checks, and workflows**:
     `.rulesync/{skills,subagents,commands,checks,workflows}/`, `.claude/{skills,agents,commands}/`,
     `.agents/skills/`, `.cursor/`, `.codex/`, and custom prompt folders.
   - **Rulesync and native harness configs**: `.rulesync/{hooks,mcp,permissions,models}.jsonc`, `rulesync.jsonc`,
     `.claude/settings.json`, `.agents/hooks.json`, `.codex/hooks.json`, `.codex/config.toml`, `.mcp.json`, and hook
     scripts (using `files[].merge` and `${NAME}` env placeholders so shared JSON/JSONC configs preserve user entries
     and never leak secrets).
2. **Author a new template from scratch**: designs the manifest, `rulesync` vs standalone native format, scope,
   modules (`module` + `when`), `files[].path` remapping, variables (`default`/`detect`/computed `value`), `partials/`
   and `layouts/`, setup prompts, and 3-way `upgrade` ergonomics.
3. **Audit, refactor, test, and publish**: runs `ownctx validate --strict`, multi-scope `ownctx render`, scratch
   `install --dry-run` and `upgrade --diff` checks, and prepares npm, Git, or
   [`ownctx/catalog`](https://github.com/ownctx/catalog) submissions (`templates/<namespace>/<format>/<id>.json` +
   local `OWNCTX_CATALOGS` preview).

## Step-by-step usage

1. **Install `template-author`** — either temporarily in a project with `--gitignored` (keeping `git status` and team
   files untouched) or globally at user scope for reuse across repositories:

   ```sh
   # Temporary project install (default output: .ownctx/templates/<id>/)
   npx ownctx install template-author --gitignored --yes

   # Reusable user-scope install (author-chosen output directory)
   npx ownctx install template-author --scope user --yes
   ```

2. **Ask your AI coding agent to run the workflow you need** (for example: *"Use `template-author` to extract this
   repository's agent context into a reusable `ownctx` template"*, *"Author a new `ownctx` template from scratch"*, or
   *"Audit this template and prepare it for `ownctx/catalog`"*).
   - Your agent reads your installed CLI's version-matched guides and schemas directly via `ownctx docs` (`authoring`,
     `manifest`, `formats`, `first-template`, `catalog`, `test-and-publish`, `schema manifest`, `schema catalog`,
     `schema catalog-entry`).
   - It confirms open design choices, scrubs secrets and project specifics into Liquid variables, and designs files for
     clean 3-way `ownctx upgrade` merges.

3. **Validate, render, and test**:

   ```sh
   npx ownctx validate <template-dir> --strict
   npx ownctx render <template-dir> --out ./preview --scope project
   ```

   For full end-to-end verification, run `npx ownctx install <template-dir> --dry-run` and `npx ownctx upgrade --diff`
   in a scratch Git repository.

4. **Clean up when finished** (optional for user-scope installs):

   ```sh
   # Project install (keeps .ownctx/templates/<id>/ intact)
   npx ownctx uninstall template-author --yes

   # User-scope install
   npx ownctx uninstall template-author --scope user --yes
   ```

## Learn more

- [Templates and authoring](https://github.com/ownctx/cli/blob/main/docs/templates/README.md): full authoring,
  validation, and publishing workflow.
- [Command guide](https://github.com/ownctx/cli/blob/main/docs/commands.md): `install`, `validate`, `render`,
  `upgrade`, `docs`, and `uninstall`.

## License

MIT — see [LICENSE](../../LICENSE).
