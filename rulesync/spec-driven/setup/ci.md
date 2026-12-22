# Setup CI (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/ci.md` as framing input so CI calls the project's `gate` target
(or `gate-ship` plus any CI-only steps on pull/merge requests, and `gate` on the default branch) and the
agent, developer, and CI run the same checks: run on every pull/merge request and default branch with
no path filter, install from the committed lockfile first, upload `{{runFolder}}/gate/` logs on failure, and
keep token permissions read-only.

## Before

- Read the project rule's `## Gate` section ({% render "partials/project-rule.liquid", ownctx: ownctx %}):
  the `gate` (and optional `gate-ship`) targets and known failures. Without gate targets, configure `gate` in
  the repository's runner first (see `.ownctx/setup/spec-driven/setup.md`).
- Look for an existing pipeline: `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, `azure-pipelines.yml`,
  `bitbucket-pipelines.yml`, `Jenkinsfile`, `.buildkite/`. Any one found sends you to
  [Existing pipeline: point it at the targets](#existing-pipeline-point-it-at-the-targets).
- Find the host from `git remote -v`; when it is neither GitHub nor GitLab, or there is no remote, ask the
  developer which host runs CI. Find the default branch: `git symbolic-ref --short refs/remotes/origin/HEAD`,
  otherwise ask.
- Take each toolchain version from the project's own files (`.nvmrc`, `.python-version`, `go.mod`,
  `rust-toolchain.toml`, `.tool-versions`, `mise.toml`, or manifest engines — repeat for polyglot repos), and
  each action's or image's current major from its releases (spawn `{{prefix}}-researcher`, or use the host
  CLI), not from memory.

## No pipeline: write one

1. Fill the GitHub Actions or GitLab CI template under [Templates](#templates), repeating or omitting
   toolchain, cache, and install steps as needed for polyglot repos or repos without a committed lockfile
   (`git ls-files`); on another host, apply the rules in its syntax from its current docs (spawn
   `{{prefix}}-researcher`).
2. Show the developer the whole file and where it goes; write it on their yes.
3. Report the file, the job to make required (`gate`), and that the first run happens on the next push.

## Existing pipeline: point it at the targets

1. Compare each pipeline file with the rules, and list each gap with its `file:line` and why it matters.
2. Show the developer the diff that closes them; write it on their yes.

## Templates

### GitHub Actions (`.github/workflows/gate.yml`)

```yaml
# .github/workflows/gate.yml — fill each <…> from § Before.
name: gate
on:
  pull_request:
  push:
    branches: [<default branch>]
  merge_group:
permissions:
  contents: read
jobs:
  gate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<major>
      # Repeat toolchain setup/install steps for polyglot repos; omit cache/install if no lockfile is committed.
      - uses: <the toolchain's setup action>@<major>
        with:
          <version input>: <version from the project's files>
          cache: <the package manager, keyed on its committed lockfile>
      - run: <lockfile install command>
      - run: <runner> gate
      # The logs leave {{runFolder}}/gate/ (or the temp folder) first, so the upload needs no hidden-file option.
      - if: failure()
        run: cp -R {{runFolder}}/gate gate-logs 2> /dev/null || cp -R "${TMPDIR:-/tmp}/{{prefix}}-gate" gate-logs || true
      - if: failure()
        uses: actions/upload-artifact@<major>
        with:
          name: gate-logs
          path: gate-logs/
          retention-days: 7
```

### GitLab CI (`.gitlab-ci.yml`)

```yaml
# .gitlab-ci.yml — fill each <…> from § Before.
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
gate:
  # For polyglot repos, use a multi-toolchain image (or install secondary toolchains) and list each lockfile/cache; omit cache/install if no lockfile is committed.
  image: <the toolchain's image>:<version from the project's files>
  cache:
    key:
      files: [<the committed lockfile>]
    paths: [<the package manager's cache folder>]
  script:
    - <lockfile install command> # repeat per ecosystem if needed
    - <runner> gate
  # The logs leave {{runFolder}}/gate/ (or the temp folder) first: artifacts:paths takes project paths only.
  after_script:
    - cp -R {{runFolder}}/gate gate-logs 2> /dev/null || cp -R "${TMPDIR:-/tmp}/{{prefix}}-gate" gate-logs || true
  artifacts:
    when: on_failure
    paths: [gate-logs/]
    expire_in: 7 days
```

## Verify and clean up

- Verify the command the pipeline calls by running cached `gate` locally (no cache reset needed; routine
  CI-workflow-only edits afterward do not require a local `gate` run because CI validates them on a fresh
  runner), and report its summary line (else its `FAIL` lines, or, on exit 0, that none failed) and each
  `FAIL` line with its log's excerpt.
- Document CI workflows and required checks briefly in {% render "partials/project-rule.liquid", ownctx: ownctx %}
  under `## Gate`.
- Delete `.ownctx/setup/spec-driven/ci.md` once CI setup (or an explicit decision to skip CI changes) is complete and
  verified.
