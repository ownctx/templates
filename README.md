# ownctx Templates

Official templates for [ownctx](https://github.com/ownctx/cli), organized under `<format>/<id>/` and
indexed by [ownctx/catalog](https://github.com/ownctx/catalog).

## Official templates

| Template | Format | Scope | Source | Description |
| --- | --- | --- | --- | --- |
| [`rulesync/spec-driven`](rulesync/spec-driven/) | `rulesync` | `project` | `gh:ownctx/templates/rulesync/spec-driven` | Spec-driven multi-agent workflow with rules, skills, five subagents, and optional modules (`specs`, `decisions`, `hooks`, `ci`, `worktree`). |
| [`rulesync/template-author`](rulesync/template-author/) | `rulesync` | `both` | `gh:ownctx/templates/rulesync/template-author` | Skill that extracts an existing repository's agent context into a validated, reusable `ownctx` template. |

## Install

Install any official template by its ID (resolved through [ownctx/catalog](https://github.com/ownctx/catalog)):

```sh
npx ownctx install spec-driven
npx ownctx install template-author
```

Or install directly from this repository:

```sh
npx ownctx install gh:ownctx/templates/rulesync/spec-driven
```

## Validate locally

Validate a template directory strictly before opening a pull request:

```sh
npx ownctx validate rulesync/spec-driven --strict
npx ownctx validate rulesync/template-author --strict
```

## Repository layout

```text
<format>/<id>/                   # Official template source files (manifest.json, files/, etc.)
.github/CODEOWNERS               # Requires maintainer review for all changes
.github/dependabot.yml           # Weekly grouped GitHub Actions updates with a 7-day cooldown
.github/workflows/ci.yml         # Validates official templates and workflow hardening
.github/workflows/title.yml      # Enforces Conventional Commits pull request titles
.github/workflows/actions.lock   # Locks direct and transitive workflow action commits
MAINTAINERS.md                   # Project maintainers and contact details
```

## Maintainers

Active maintainers are listed in [MAINTAINERS.md](MAINTAINERS.md).

## License

MIT — see [LICENSE](LICENSE).
