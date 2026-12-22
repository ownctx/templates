# Contributing to ownctx Templates

Thank you for helping improve the official [`ownctx`](https://github.com/ownctx/cli) templates.

## Repository layout

Every official template lives at `<format>/<id>/` (for example `rulesync/spec-driven/` or `rulesync/template-author/`):

```text
<format>/<id>/
├── manifest.json     # Template metadata, variables, modules, and file rules
├── files/            # Liquid-templated context files
├── partials/         # Optional shared Liquid fragments
├── setup.md          # Optional one-time post-install setup prompt
├── setup/            # Optional per-module setup prompts (<module>.md)
└── README.md         # Human-facing overview (not rendered into target repos)
```

Consult your installed CLI's built-in docs before editing manifests or Liquid files:

```sh
npx ownctx docs authoring
npx ownctx docs manifest
npx ownctx docs formats
npx ownctx docs schema manifest
```

## Validate before opening a pull request

Run strict validation against every modified template directory (Node `24.15.0` or later):

```sh
npx ownctx validate <format>/<id> --strict
```

To inspect the exact rendered files without touching project metadata, preview into an empty scratch folder:

```sh
npx ownctx render <format>/<id> --out ./preview
```

Never commit secrets, tokens, private URLs, personal emails, or repository-specific paths into template files.

## Pull request workflow

- **Title format**: use a Conventional Commits pull request title (for example `feat(spec-driven): add worktree module`
  or `docs(template-author): add template README`). The `title` workflow enforces this on every pull request.
- **Required checks**: CI runs `npx --yes ownctx validate <dir> --strict` across every `*/*/manifest.json` and verifies
  workflow hardening (`zizmor` and `.github/workflows/actions.lock`) behind the `ci` rollup check. If you change a
  `uses:` line in `.github/workflows/`, refresh `.github/workflows/actions.lock` with `gh actions-lock`.
- **Review**: all changes require maintainer review via `.github/CODEOWNERS` (`@ownctx/maintainers`).
- **Catalog indexing**: new official templates are indexed separately in
  [`ownctx/catalog`](https://github.com/ownctx/catalog) under `templates/ownctx/<format>/<id>.json`.

## Security

Report vulnerabilities privately through the
[Security policy](https://github.com/ownctx/.github/blob/main/SECURITY.md) rather than opening a public issue or pull
request.
