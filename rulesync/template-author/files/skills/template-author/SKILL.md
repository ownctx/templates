---
name: template-author
description: >-
  Converts an existing repository's agent context into a reusable ownctx template. Use when extracting
  rules, skills, agents, commands, hooks, or MCP config into a shareable ownctx template, or on
  "create a template", "extract ownctx template", "author a template", "turn our context into a template".
targets: ["*"]
---

# template-author

Convert an existing repository's agent context into a clean, reusable, validated `ownctx` template.

## 1. Read the version-matched docs

Consult the installed `ownctx` CLI's built-in documentation and schemas before designing or writing files so
manifest fields, Liquid values, and format conventions match the user's exact `ownctx` version:

```bash
ownctx docs authoring
ownctx docs manifest
ownctx docs formats
ownctx docs first-template
ownctx docs schema manifest
ownctx docs schema catalog
```

Pull only the topics you need (`ownctx docs` lists all available topics).

## 2. Inspect the repository's existing agent context

Inventory every agent context asset in the repository before proposing a template structure:

- **Rules and root instructions**: `AGENTS.md`, `CLAUDE.md`, `.rulesync/rules/`, `.claude/rules/`,
  `.cursor/rules/`, `.agents/rules/`, and similar harness instruction files.
- **Skills, subagents, commands, and prompts**: `.rulesync/{skills,subagents,commands}/`,
  `.claude/{skills,agents,commands}/`, `.agents/`, `.cursor/`, `.codex/`, and any custom prompt directories.
- **Hooks and MCP configs**: `.rulesync/hooks.json`, `.rulesync/mcp.json`, `.claude/settings.json`,
  `.mcp.json`, and scripts invoked by hooks.
- **Harness configs**: `rulesync.jsonc` and `rulesync.local.jsonc` (note which features and targets are used,
  without hardcoding personal local harness preferences).

Classify each discovered file as:

1. **Core reusable**: belongs in the base template for every host project.
2. **Optional module**: useful for some projects; should live behind a `modules` entry.
3. **Repository-specific**: contains stack, domain, or secret details that must be parameterized or left out.

## 3. Design the template

Confirm open design choices concisely with the developer before writing files:

- **Template id and destination**: default to `.ownctx/templates/<id>/` (or an author-chosen directory).
- **Format**: choose `format: "rulesync"` for cross-harness templates rendered under `.rulesync/`, or a
  native harness id (such as `claudecode`, `cursor`, or `codexcli`) for single-harness templates rendered
  directly at target-root paths.
- **Scope**: choose `scope: "project"`, `"user"`, or `"both"`.
- **Optional modules**: group opt-in capabilities under `modules` in `manifest.json` and bind their files via
  `files[].module` (or Liquid checks on `ownctx.modules`).
- **Setup prompts**: add optional `setup.md` (`manifest.setup`) and `setup/<module>.md`
  (`modules.<name>.setup`) for post-install agent instructions that tailor repo-specific details (build/check
  commands, stack conventions) after install.
- **Shared JSON/JSONC merging**: declare `files[].merge` (`"json"` or a 2-level shape object) on any shared
  config file (such as `.claude/settings.json` or `.mcp.json`) so installs, upgrades, and uninstalls preserve
  user and other-template entries.

## 4. Scrub project specifics and parameterize with Liquid

Never copy secrets, API keys, access tokens, credentials, private URLs, personal emails, or internal
host names into any template file.

- Replace hardcoded repository names, folder paths, prefixes, tool commands, and conventions with declared
  Liquid `variables` (for example `{% raw %}{{ prefix }}{% endraw %}`) and built-in `ownctx.*` values
  (`ownctx.project.name`, `ownctx.mode`, `ownctx.modules`, `ownctx.scope`).
- Declare every referenced variable in `manifest.json` with `type`, `question`, `default`, and `description`
  (plus `pattern`/`patternMessage`, `choices`, or `detect` where helpful).
- Remove any unused variables and gate module-only variables with `"module": "<name>"`.

## 5. Write the template

Write the template directory (default `.ownctx/templates/<id>/`):

- `manifest.json` referencing the manifest schema and declaring `id`, `version`, `format`, `scope`,
  optional `ownctx` / `rulesync` ranges, `modules`, `variables`, `setup`, and `files`.
- `files/` holding the Liquid-templated context files matching `manifest.json`'s `files[]` entries (ordered
  from specific entries to a catch-all `{ "source": "" }`, ensuring every file is matched and no entry is
  empty).
- Optional `partials/` for shared Liquid snippets and `setup.md` / `setup/<module>.md` for post-install
  setup prompts.

## 6. Validate and preview

Verify the template deterministically with zero side effects and fix every error and warning:

```bash
ownctx validate .ownctx/templates/<id> --strict
```

Optionally preview the rendered output in a scratch folder without touching project metadata:

```bash
ownctx render .ownctx/templates/<id> --out <tmp-dir>
```

Inspect the rendered files to confirm no project-specific values, broken Liquid tags, or sensitive data
leaked through.

## 7. Clean up when finished

Once the new template is written and passes `ownctx validate --strict`, remind the developer that they can
remove this helper template cleanly (without touching `.ownctx/templates/<id>/`):

```bash
ownctx uninstall template-author
```

For non-interactive removal, run `ownctx uninstall template-author --yes`.
