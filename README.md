# ownctx Templates

Official AI coding agent context templates for [`ownctx`](https://github.com/ownctx/cli), organized under
`<format>/<id>/` and indexed by [`ownctx/catalog`](https://github.com/ownctx/catalog).

## Official templates

| Template | Scope | What it gives you |
| --- | --- | --- |
| [`spec-driven`](rulesync/spec-driven/README.md) | `project` | Structured `/plan` → `/build` → `/ship` workflow that scales ceremony to task size, wires into your repository's own lint and test commands, runs a fresh diff review before shipping, and includes five opt-in modules. |
| [`template-author`](rulesync/template-author/README.md) | `both` | Authoring helper skill (install with `--gitignored` or `--scope user`) that guides your AI coding agent to extract, author from scratch, audit, validate, and publish reusable `ownctx` templates. |

## Quick install

Install any official template by ID (resolved through [`ownctx/catalog`](https://github.com/ownctx/catalog)):

```sh
npx ownctx install spec-driven
npx ownctx install template-author --gitignored --yes
```

Or install directly from this repository:

```sh
npx ownctx install gh:ownctx/templates/rulesync/spec-driven
npx ownctx install gh:ownctx/templates/rulesync/template-author --gitignored --yes
```

## Contributing and documentation

- [Contributing guide](CONTRIBUTING.md): template layout, strict validation, pull request conventions, and review rules.
- [`ownctx/cli` documentation](https://github.com/ownctx/cli/blob/main/docs/README.md) and
  [Command guide](https://github.com/ownctx/cli/blob/main/docs/commands.md): install, modes, modules, and 3-way upgrades.
- [Security policy](https://github.com/ownctx/.github/blob/main/SECURITY.md): private vulnerability reporting across all
  `ownctx` repositories.

## Repository layout

```text
<format>/<id>/                   # Official template source files (manifest.json, files/, README.md)
.github/CODEOWNERS               # Maintainer review required for all changes
.github/dependabot.yml           # Weekly grouped GitHub Actions updates
.github/workflows/ci.yml         # Validates every official template strictly and checks workflows
.github/workflows/title.yml      # Enforces Conventional Commits pull request titles
.github/workflows/actions.lock   # Locks direct and transitive workflow action commits
```

## License

MIT — see [LICENSE](LICENSE).
