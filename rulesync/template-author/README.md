# template-author

Official authoring helper template for [`ownctx`](https://github.com/ownctx/cli) (hosted in
[`ownctx/templates`](https://github.com/ownctx/templates)).

## Why use `template-author`?

Turning a repository's battle-tested AI coding agent rules, skills, hooks, and MCP configs into a reusable template by
hand is tedious and error-prone — project-specific paths, hardcoded commands, or sensitive values leak in.
`template-author` installs a temporary skill that guides your AI coding agent to extract, scrub, parameterize, and
validate a clean `ownctx` template from your existing repository.

## What it extracts

The `template-author` skill inventories your repository's existing agent context and classifies every file into core
reusable files, optional modules, or repository-specific details to parameterize or omit:

- **Rules and root instructions**: `AGENTS.md`, `CLAUDE.md`, `.rulesync/rules/`, `.claude/rules/`, `.cursor/rules/`,
  `.agents/rules/`, and similar instruction files.
- **Skills, subagents, commands, and prompts**: `.rulesync/{skills,subagents,commands}/`,
  `.claude/{skills,agents,commands}/`, `.agents/`, `.cursor/`, `.codex/`, and custom prompt folders.
- **Hooks and MCP configs**: `.rulesync/hooks.json`, `.rulesync/mcp.json`, `.claude/settings.json`, `.mcp.json`, and
  hook scripts (declaring `merge` in `manifest.json` so shared JSON/JSONC configs preserve user entries).
- **Shared tool configuration**: `rulesync.jsonc` features without hardcoding personal local targets.

## Step-by-step usage

1. **Install temporarily with `--gitignored`** so `git status` and tracked team files stay untouched:

   ```sh
   npx ownctx install template-author --gitignored --yes
   ```

2. **Ask your AI coding agent to extract your template** (for example: *"Use `template-author` to extract this
   repository's agent context into a reusable `ownctx` template"*).
   - Your agent reads your installed CLI's version-matched authoring guides and JSON Schemas directly via `ownctx docs`
     (`authoring`, `manifest`, `formats`, `schema manifest`, `schema catalog`, `schema catalog-entry`).
   - It confirms open design choices with you (template ID, `rulesync` vs native format, scope, optional modules, and
     setup prompts).
   - It scrubs secrets, private URLs, and project specifics into Liquid variables and writes the new template under
     `.ownctx/templates/<id>/`.

3. **Validate and preview the extracted template**:

   ```sh
   npx ownctx validate .ownctx/templates/<id> --strict
   npx ownctx render .ownctx/templates/<id> --out ./preview
   ```

4. **Remove `template-author` cleanly when finished**:

   ```sh
   npx ownctx uninstall template-author --yes
   ```

   `uninstall` removes only `template-author` and its `.ownctx/` tracking entries while keeping
   `.ownctx/templates/<id>/` completely intact.

## Learn more

- [Templates and authoring](https://github.com/ownctx/cli/blob/main/docs/templates/README.md): full authoring,
  validation, and publishing workflow.
- [Command guide](https://github.com/ownctx/cli/blob/main/docs/commands.md): `install`, `validate`, `render`, `docs`,
  and `uninstall`.

## License

MIT — see [LICENSE](../../LICENSE).
