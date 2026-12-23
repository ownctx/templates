---
name: template-author
description: >-
  Guides AI coding agents through authoring, extracting, auditing, validating, and publishing reusable
  ownctx templates. Use when extracting an existing repository's agent context into a template, authoring a
  new ownctx template from scratch, auditing or refactoring an existing template for ownctx 1.0, or
  preparing a template for npm, Git, or catalog publishing (e.g. "create a template", "extract ownctx
  template", "author a template from scratch", "audit our template", "publish to ownctx catalog").
targets: ["*"]
---

# template-author

Author, extract, audit, validate, and publish clean, reusable `ownctx` templates grounded in the installed
CLI's built-in docs and schemas.

## 1. Read the version-matched docs

Use the installed `ownctx` CLI as the single source of truth so manifest fields, Liquid values, format
rules, and catalog conventions match the user's exact version (use `npx ownctx ...` if not installed
globally; `ownctx docs` and `ownctx docs schema` list all topics):

```bash
ownctx docs authoring
ownctx docs manifest
ownctx docs formats
ownctx docs first-template
ownctx docs catalog
ownctx docs test-and-publish
ownctx docs schema manifest
ownctx docs schema catalog
ownctx docs schema catalog-entry
```

Pull only the topics relevant to the current task.

## 2. Choose the workflow

Route into one of three workflows based on the developer's request:

### A. Extract from an existing repository

Inventory every agent context asset before proposing a template structure:

- **Rules and root instructions**: `AGENTS.md`, `CLAUDE.md`, `.rulesync/rules/`, `.claude/rules/`,
  `.agents/rules/`, `.cursor/rules/`, and similar harness instruction files.
- **Skills, subagents, commands, checks, and workflows**: `.rulesync/{skills,subagents,commands,checks,workflows}/`,
  `.claude/{skills,agents,commands}/`, `.agents/skills/`, `.cursor/`, `.codex/`, and custom prompt folders.
- **Rulesync configs**: `.rulesync/{hooks,mcp,permissions,models}.jsonc`, `rulesync.jsonc`, and
  `rulesync.local.jsonc` (note features without hardcoding personal local targets).
- **Native harness configs and hook scripts**: `.claude/settings.json`, `.agents/hooks.json`,
  `.codex/hooks.json`, `.codex/config.toml`, `.mcp.json`, and scripts invoked by hooks.

Classify each discovered file as **core reusable**, **optional module**, or **repository-specific**
(parameterize, move to a post-install setup prompt, or omit).

### B. Author a new template from scratch

Clarify the template's goal, target harness(es), minimal core file set, optional modules, and any
post-install setup prompts needed for repo-specific wiring, then proceed to § 3.

### C. Audit, refactor, or prepare for publishing

Read the existing `manifest.json`, `files/`, `partials/`, `layouts/`, `setup*`, and `README.md`, and run
`ownctx validate <dir> --strict` first. Check against §§ 3–6 (`1.0.0` semver & `ownctx` range, `files[]`
coverage/remapping, `merge` rules, Liquid purity, 3-way `upgrade` ergonomics, `--trust` footprint, and
catalog readiness), then refactor cleanly in place.

## 3. Design and confirm

Confirm open design choices concisely with the developer before writing files:

{% if ownctx.scope == "user" -%}
- **Template ID and destination**: ask for the template ID and target directory (for example `./<id>/` or a
  dedicated template repository).
{% else -%}
- **Template ID and destination**: default to `.ownctx/templates/<id>/` (or an author-chosen directory).
{% endif -%}
- **Format**: choose `format: "rulesync"` for cross-harness templates rendered under `.rulesync/` (use pure
  Liquid for per-target front matter when harness behavior differs — see `ownctx docs formats`), or a
  standalone native harness ID (`claudecode`, `cursor`, `codexcli`, etc.) rendered at target-root paths
  without Rulesync.
- **Scope**: choose `"project"` (default), `"user"`, or `"both"`.
- **Modules and `files[]` mapping**: declare opt-in bundles under `modules` (`description` + optional
  `setup/<name>.md`), bind files via `files[].module` and/or `files[].when` (combined as logical AND), use
  `files[].path` to remap destinations (for example relocating folders between `project` and `user` scopes
  or avoiding a live root `CLAUDE.md`), and order specific entries before a catch-all `{ "source": "" }`.
- **Shared JSON/JSONC merging**: declare `files[].merge` (`"json"` or a 2-level shape object mapping keys
  or `"*"` to `"keyed"` / `"items"`) on individual shared config files (never folder entries) so installs,
  upgrades, and uninstalls preserve user entries and comments; reference secrets via `${NAME}` env vars.
- **Setup prompts**: add optional `setup.md` (`manifest.setup`, first install only) and `setup/<module>.md`
  (`modules.<name>.setup`, rendered when the module first turns on) for repo-specific tailoring.

## 4. Scrub, parameterize, and design for 3-way `upgrade`

Never copy secrets, API keys, tokens, credentials, private URLs, personal emails, or internal hostnames.

- **Variables**: declare every referenced variable in `manifest.json` (`string`, `folder`, `number`,
  `boolean`, or `list`) with `description`, `question`, `default` (may read only `ownctx.project.name`),
  `pattern`/`patternMessage`, `choices`, `detect` (`paths`/`names` for `folder`), computed `value`, and
  `module` gating where needed; remove unused variables.
- **Built-in `ownctx.*` values**: use `ownctx.format`, `ownctx.scope`, `ownctx.mode`, `ownctx.generated`,
  `ownctx.rulesync.channel`, `ownctx.modules`, `ownctx.harnesses`, and `ownctx.layout.*` (`rulesync` format
  only — static validation refuses `ownctx.layout.*` in native templates).
- **Liquid, partials, and layouts**: share reusable snippets via `partials/`
  (`{% raw %}{% render "partials/note.liquid", ownctx: ownctx %}{% endraw %}`) and `layouts/`
  (`{% raw %}{% layout "layouts/base.liquid" %}{% endraw %}`). Use `{% raw %}{%-{% endraw %}` on tag lines
  for whitespace control (avoid `{% raw %}-%}{% endraw %}`, which strips next-line indentation), test
  emptiness explicitly (`x != ""`, `x.size > 0`), and keep variable syntax valid
  (e.g. `{% raw %}{{ prefix }}{% endraw %}`).
- **3-way `upgrade` and `1.0.0` hygiene**: set `"version": "1.0.0"` (semver: patch fixes, minor additive
  files/modules/variables with defaults, major breaking changes) and `"ownctx": ">=1.0.0 <2.0.0"`. Keep
  renders deterministic and sections modular so `.ownctx/bases/<id>.json` 3-way merges stay clean. Keep
  non-official `--trust` preview entries (non-Markdown files, scripts, hooks, permissions, MCP, commands,
  checks, workflows, models) minimal and clear.

## 5. Validate and test

Run deterministic validation and fix every error and warning:

```bash
ownctx validate <template-dir> --strict
```

Preview rendered output across scopes, modules, and variable combinations in a scratch directory (no Git
repo or Rulesync required) and inspect for leaked specifics, broken Liquid tags, or stray paths:

```bash
ownctx render <template-dir> --out <tmp-dir> --scope project --var prefix=demo
ownctx render <template-dir> --out <tmp-dir-user> --scope user --var prefix=demo
```

For full end-to-end verification, test in a scratch Git repository:

```bash
ownctx install <template-dir> --dry-run --yes --modules none
ownctx install <template-dir> --dry-run --yes --harness claudecode --mode rulesync
```

To verify 3-way upgrades, commit v1 of the template in Git, install into a scratch repo, edit a rendered
file, bump `version` and commit the template update, then run `ownctx upgrade --diff` from the scratch repo.

## 6. Ship and list in a catalog

Share the template as a committed Git repo/folder (`gh:<org>/<repo>[/<path>]`), an npm package
(`@<scope>/<name>` or `npm:<package>` with `package.json` `version` matching `manifest.json`), or a
repo-local `.ownctx/templates/<id>/`.

To list it in `ownctx/catalog` (or an organization catalog):

- Open a pull request adding `templates/<namespace>/<format>/<id>.json` touching a single namespace, with a
  Conventional Commits title (e.g. `feat: add <namespace>/<id>`).
- Use a versionless `source` (`gh:<org>/<repo>[/<path>]`, `@<scope>/<name>`, or `npm:<package>`), valid
  `categories` from `catalog.json`, optional `scope` and `tags`, and an SPDX `license`.
- Commit the new entry on your branch first, then preview locally:

```bash
OWNCTX_CATALOGS="file://$PWD#$(git branch --show-current)" npx ownctx templates --refresh
```

## 7. Wrap up

{% if ownctx.scope == "user" -%}
Once the template passes `ownctx validate --strict`, remind the developer they can keep `template-author`
installed at user scope for future templates, or remove it cleanly at any time:

```bash
ownctx uninstall template-author --scope user
```
{% else -%}
Once the template passes `ownctx validate --strict`, remind the developer they can remove this temporary
helper cleanly without touching `.ownctx/templates/<id>/`:

```bash
ownctx uninstall template-author
```

For non-interactive removal, run `ownctx uninstall template-author --yes`.
{% endif -%}
