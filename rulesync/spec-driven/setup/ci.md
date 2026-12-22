# Setup CI (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/ci.md` as framing input so CI runs the project's `gate` target
(or `gate-ship` plus any CI-only steps on pull/merge requests, and `gate` on the default branch) with
hardened, repository-adapted workflows and the agent, developer, and CI run the same checks.

## Before

- Read the project rule's `## Gate` section ({% render "partials/project-rule.liquid", ownctx: ownctx %}):
  the `gate` (and optional `gate-ship`) targets, caching behavior, and known failures. Without gate targets,
  configure `gate` in the repository's runner first (see `.ownctx/setup/spec-driven/setup.md`).
- Look for an existing pipeline: `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, `azure-pipelines.yml`,
  `bitbucket-pipelines.yml`, `Jenkinsfile`, `.buildkite/`. Any one found sends you to
  [Existing pipeline: align it](#existing-pipeline-align-it).
- Find the host from `git remote -v`; when it is neither GitHub nor GitLab, or there is no remote, ask the
  developer which host runs CI. Find the default branch via `git symbolic-ref --short refs/remotes/origin/HEAD`,
  otherwise ask.
- Read each toolchain version from the project's own files (`.nvmrc`, `.python-version`, `go.mod`,
  `rust-toolchain.toml`, `.tool-versions`, `mise.toml`, or manifest engines — repeat for polyglot repos).
- Check whether the repository uses a caching task runner, whether its gate wrapper already folds failed step
  logs inline in CI and emits step counters (`passed`, `replayed`, `failed`, `skipped`), whether it tests a
  runtime/OS matrix, has a native dependency audit command, or enforces Conventional Commits PR/MR titles.
- Resolve every action's or container image's exact version from its releases (spawn `{{prefix}}-researcher`,
  or use the host CLI), never from memory.

## Rules and practices

Adapt every toolchain, install, cache, matrix, and audit step to the host repository's own files and tools.

- **Conventional naming and triggers**: use conventional names (`.github/workflows/ci.yml`, workflow `CI`,
  check job `test`/`check`/`validate`, required rollup check `ci`, optional `title.yml`/`title`; GitLab CI
  job `test`/`check`) rather than naming the workflow or CI job `gate`, while still invoking `<runner> gate`
  (or `<runner> gate-ship` plus CI-only steps) inside the check job. Run on pull/merge requests,
  default-branch pushes, and manual dispatch (`workflow_dispatch`), plus optional `merge_group`, with no path
  filter so required checks never stall.
- **Hardening, cancellation, and timeouts**:
  - GitHub Actions: set top-level `permissions: {}` with minimal per-job permissions (`contents: read`),
    `persist-credentials: false` on `actions/checkout`, workflow `concurrency` with
    `cancel-in-progress: {% raw %}${{ github.event_name == 'pull_request' }}{% endraw %}`, and explicit
    `timeout-minutes` on every job. Add a rollup `ci` required-check job (`if: always()`, `needs: [...]`,
    `permissions: {}`, `runs-on: ubuntu-slim` — hard 15-minute runner cap; fall back to `ubuntu-latest` when
    unavailable or self-hosted — failing on
    `{% raw %}contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled'){% endraw %}`).
  - GitLab CI: set `workflow:auto_cancel:on_new_commit: interruptible` with `default: interruptible: true`
    (override `interruptible: false` on default-branch/release jobs when desired), explicit job `timeout:`,
    and validate `.gitlab-ci.yml` with GitLab CI Lint (Pipeline Editor Validate tab or
    `POST /api/v4/projects/:id/ci/lint`).
- **Action pinning and workflow hardening (GitHub Actions)**:
  - Primary: pin exact tags in `uses:` and lock them in `.github/workflows/actions.lock` (update with
    `gh actions-lock`, verify in CI with `github/gh-actions-lock@verify/<version>`).
  - Alternative: pin full 40-character commit SHAs directly (`uses: owner/action@<sha> # vX.Y.Z`).
  - Note that `actions.lock` covers top-level workflows; composite actions (`action.yml`), reusable workflows,
    and Docker image references still require full commit SHA or digest pinning.
  - Pair pinning with a `zizmor` hardening job (`zizmorcore/zizmor-action`, `persona: regular`,
    `advanced-security: false`, `annotations: true`).
{%- if ownctx.mode == "rulesync" and ownctx.generated == "ignore" %}
- **Context generation**: run `<runner> context` before `<runner> gate` so gitignored rendered tool files
  exist on fresh runners for checks such as `context-budget`.
{%- endif %}
- **Incremental task-runner caching and matrices**:
  - When the repository uses a caching task runner, split `actions/cache/restore` (placed after dependency
    install when the cache lives inside installed directories, using a rolling key with
    `{% raw %}${{ github.run_id }}-${{ github.run_attempt }}{% endraw %}` and a restore prefix relying on
    GitHub Actions' native ref-scope isolation) and `actions/cache/save` gated on
    `{% raw %}(success() || (failure() && github.event_name == 'pull_request' && steps.gate.outcome == 'failure')) && steps.gate.outputs.passed != steps.gate.outputs.replayed{% endraw %}`.
    On GitLab CI, use `cache:when: always` on MR rules to preserve partial task caches after late failures.
  - Disable caching (`cache: false` on GitHub Actions; `cache: []` on GitLab CI) in any release or publish
    build job to prevent cache poisoning.
  - When testing a runtime or OS matrix, set `strategy.fail-fast: false`, optionally size PRs to the
    primary/latest target and default-branch/manual runs to the full matrix (floor + latest), and scope cache
    keys and failure artifact names (`gate-logs-<variant>`) by matrix variant.
- **Folded CI failure logs and artifact upload**:
  - Configure the gate wrapper to fold failed step logs inline in CI (`::group::<step> log` / `::endgroup::`
    when `GITHUB_ACTIONS == "true"`; `\e[0Ksection_start:<unix-ts>:<step>[collapsed=true]\r\e[0K<step> log`
    ... `\e[0Ksection_end:<unix-ts>:<step>\r\e[0K` when `GITLAB_CI == "true"`) and emit step counters
    (`passed`, `replayed`, `failed`, `skipped`) to `GITHUB_OUTPUT` when caching is used.
  - GitHub Actions: upload `{{runFolder}}/gate/` directly with `actions/upload-artifact` using
    `include-hidden-files: true` as `gate-logs` (or `gate-logs-<variant>` on matrix runs); add a fallback
    copy step only if the gate can fall back to `$TMPDIR` in CI.
  - GitLab CI: list `{{runFolder}}/gate/` under `artifacts:paths` as an explicit project-relative path (never
    prefix `$CI_PROJECT_DIR/` or `../`); add an `after_script` fallback copy only if the gate may write to
    `$TMPDIR`.
- **Optional companions (opt-in, not forced)**:
  - Conventional Commits PR/MR title check: separate `.github/workflows/title.yml` (`permissions: {}`, job
    `pull-requests: read`, `concurrency` `cancel-in-progress: true`, `timeout-minutes: 5`) so title edits do
    not rerun `CI`; on GitLab CI, an MR-only job checking `$CI_MERGE_REQUEST_TITLE` (or project MR rules).
  - Dependency audit: optional `audit` job on non-PR / default-branch runs
    (`{% raw %}if: github.event_name != 'pull_request'{% endraw %}`) using the repository's native audit
    command.
  - Automated dependency/action updates: optional `.github/dependabot.yml` (or host equivalent) with weekly
    grouped updates and `cooldown: default-days: 7` (at least 7 days to satisfy `zizmor`'s
    `dependabot-cooldown`).

## No pipeline: write one

1. Ask the developer as closed questions which optional companions to include (PR/MR title check,
   default-branch dependency audit, weekly update config with 7-day cooldown, and matrix sizing when
   applicable).
2. Adapt the GitHub Actions or GitLab CI templates under [Templates](#templates) to the repository's own
   toolchain, lockfile install, cache, matrix, and audit commands — repeating or omitting steps for polyglot
   repos or repos without a committed lockfile (`git ls-files`). On another host, apply
   [Rules and practices](#rules-and-practices) in its syntax from its current docs (spawn
   `{{prefix}}-researcher`). Update the gate wrapper if CI log folding or step-counter outputs are missing.
3. Show the developer the full files (and any gate-wrapper diff) and where they go; write them on their yes.
4. Report the files, the checks to make required (`ci`, plus `title` if enabled), and that the first run
   happens on the next push.

## Existing pipeline: align it

1. Compare each pipeline file (and the gate wrapper's CI output contract) with
   [Rules and practices](#rules-and-practices), listing each gap with its `file:line` and why it matters.
   Propose any missing optional companions as closed questions.
2. Show the developer the diff that closes the accepted gaps; write it on their yes.

## Templates

### GitHub Actions (`.github/workflows/ci.yml`)

```yaml
# .github/workflows/ci.yml — adapt every <…> to the repository's own tools from § Before.
# Required check: `ci` (plus `title` if `.github/workflows/title.yml` is enabled).
name: CI
on:
  pull_request:
  push:
    branches: [<default branch>]
  workflow_dispatch:
  # merge_group: # uncomment if the repository uses a merge queue
permissions: {}
concurrency:
  group: ci-{% raw %}${{ github.ref }}{% endraw %}
  cancel-in-progress: {% raw %}${{ github.event_name == 'pull_request' }}{% endraw %}
jobs:
  test:
    # Add `strategy: { fail-fast: false, matrix: ... }` when testing multiple runtimes or OSes.
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<exact tag>
        with:
          persist-credentials: false
      # Repeat toolchain setup/install steps for polyglot repos; omit cache/install if no lockfile is committed.
      - uses: <toolchain setup action>@<exact tag>
        with:
          <version input>: <version from the project's files>
          cache: <package manager cache keyed on committed lockfile>
      - run: <lockfile install command>
      # Optional: include restore/save steps when the repository uses a caching task runner.
      # Place restore after dependency install when the cache lives inside installed directories.
      # - name: Restore task-runner cache
      #   id: task-cache
      #   uses: actions/cache/restore@<exact tag>
      #   with:
      #     path: <task-runner cache path>
      #     key: task-v1-{% raw %}${{ runner.os }}-${{ runner.arch }}{% endraw %}-<variant>-{% raw %}${{ github.run_id }}-${{ github.run_attempt }}{% endraw %}
      #     restore-keys: task-v1-{% raw %}${{ runner.os }}-${{ runner.arch }}{% endraw %}-<variant>-
{%- if ownctx.mode == "rulesync" and ownctx.generated == "ignore" %}
      # Rendered tool files are gitignored; generate them before checks such as context-budget.
      - run: <runner> context
{%- endif %}
      - id: gate
        run: <runner> gate
      # - name: Save task-runner cache
      #   if: >-
      #     {% raw %}(success() || (failure() && github.event_name == 'pull_request' && steps.gate.outcome == 'failure')){% endraw %}
      #     {% raw %}&& steps.gate.outputs.passed != steps.gate.outputs.replayed{% endraw %}
      #   uses: actions/cache/save@<exact tag>
      #   with:
      #     path: <task-runner cache path>
      #     key: {% raw %}${{ steps.task-cache.outputs.cache-primary-key }}{% endraw %}
      # Direct hidden-folder upload (`include-hidden-files: true`); if the gate may fall back to
      # $TMPDIR in CI, copy "${TMPDIR:-/tmp}/{{prefix}}-gate" into {{runFolder}}/gate first.
      - if: failure()
        uses: actions/upload-artifact@<exact tag>
        with:
          name: gate-logs # suffix with -<variant> on matrix runs
          path: {{runFolder}}/gate/
          include-hidden-files: true
          retention-days: 7
  # Workflow hardening: exact tags locked in `.github/workflows/actions.lock` (`gh actions-lock`),
  # or use full 40-char commit SHAs in `uses:` (composite actions, reusable workflows, and Docker
  # image refs always need SHA/digest pinning).
  zizmor:
    name: zizmor
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<exact tag>
        with:
          persist-credentials: false
      - uses: github/gh-actions-lock@verify/<version>
      - uses: zizmorcore/zizmor-action@<exact tag>
        with:
          version: <zizmor version>
          persona: regular
          advanced-security: false
          annotations: true
  # Optional: include when the repository has a native dependency audit command.
  # audit:
  #   name: audit
  #   if: github.event_name != 'pull_request'
  #   runs-on: ubuntu-latest
  #   timeout-minutes: 10
  #   permissions:
  #     contents: read
  #   steps:
  #     - uses: actions/checkout@<exact tag>
  #       with:
  #         persist-credentials: false
  #     - uses: <toolchain setup action>@<exact tag>
  #       with:
  #         <version input>: <version from the project's files>
  #     - run: <lockfile install command>
  #     - run: <native audit command>
  # Required check: passes when optional jobs are skipped, fails on any failure or cancellation.
  ci:
    name: ci
    if: always()
    needs: [test, zizmor] # add `audit` if enabled
    runs-on: ubuntu-slim # 15m hard cap; fall back to ubuntu-latest if unavailable or self-hosted
    timeout-minutes: 5
    permissions: {}
    steps:
      - if: {% raw %}always() && (contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')){% endraw %}
        run: |
          echo "a required CI job failed or was cancelled"
          exit 1
```

### Optional GitHub Actions companions (`.github/workflows/title.yml`, `.github/dependabot.yml`)

```yaml
# .github/workflows/title.yml — separate workflow so PR title edits do not rerun `CI`.
name: title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
permissions: {}
concurrency:
  group: title-{% raw %}${{ github.ref }}{% endraw %}
  cancel-in-progress: true
jobs:
  title:
    name: title
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      pull-requests: read
    steps:
      - uses: amannn/action-semantic-pull-request@<exact tag>
        env:
          GITHUB_TOKEN: {% raw %}${{ secrets.GITHUB_TOKEN }}{% endraw %}
```

```yaml
# .github/dependabot.yml — weekly grouped updates with >=7-day cooldown (`zizmor` `dependabot-cooldown`).
version: 2
updates:
  - package-ecosystem: <ecosystem>
    directory: /
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
    groups:
      dependencies:
        patterns: ["*"]
        update-types: [minor, patch]
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    cooldown:
      default-days: 7
    groups:
      actions:
        patterns: ["*"]
        update-types: [minor, patch]
```

### GitLab CI (`.gitlab-ci.yml`)

```yaml
# .gitlab-ci.yml — adapt every <…> to the repository's own tools from § Before.
workflow:
  auto_cancel:
    on_new_commit: interruptible
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
    - if: $CI_PIPELINE_SOURCE == "web"
default:
  interruptible: true
test:
  # For polyglot repos, use a multi-toolchain image (or install secondary toolchains) and list each
  # lockfile/cache; omit cache/install if no lockfile is committed.
  image: <toolchain image>:<version from the project's files>
  timeout: 20m
  cache:
    key:
      files: [<committed lockfile>]
    paths: [<package manager or task-runner cache folder>]
    # Use `when: always` on MR rules when caching incremental task-runner outputs across failures;
    # set `cache: []` on any release or publish build job.
    when: on_success
  script:
    - <lockfile install command> # repeat per ecosystem if needed
{%- if ownctx.mode == "rulesync" and ownctx.generated == "ignore" %}
    # Rendered tool files are gitignored; generate them before checks such as context-budget.
    - <runner> context
{%- endif %}
    - <runner> gate
  # Optional: add an `after_script` copy only if the gate may fall back to $TMPDIR in CI:
  # after_script:
  #   - '[ -d "{{runFolder}}/gate" ] || cp -R "${TMPDIR:-/tmp}/{{prefix}}-gate" "{{runFolder}}/gate" 2> /dev/null || true'
  # `artifacts:paths` must be project-relative (never prefix `$CI_PROJECT_DIR/` or `../`).
  artifacts:
    when: on_failure
    paths: [{{runFolder}}/gate/]
    expire_in: 7 days
# Optional: MR-only Conventional Commits title check (or enforce via GitLab project MR rules).
# title:
#   image: <lightweight shell image>@sha256:<digest>
#   timeout: 5m
#   rules:
#     - if: $CI_PIPELINE_SOURCE == "merge_request_event"
#   script:
#     - printf '%s\n' "$CI_MERGE_REQUEST_TITLE" | grep -Eq '^(feat|fix|chore|docs|refactor|test|ci|build|perf|style|revert)(\([^)]+\))?!?: .+'
```

## Verify and clean up

- Verify the command the pipeline calls by running cached `gate` locally (no cache reset needed; routine
  CI-workflow-only edits afterward do not require a local `gate` run because CI validates them on a fresh
  runner), and report its summary line (else its `FAIL` lines, or, on exit 0, that none failed) and each
  `FAIL` line with its log's excerpt.
- When installed locally, run `gh actions-lock` (after any `uses:` change) and `zizmor` on GitHub Actions
  workflows, or validate `.gitlab-ci.yml` with GitLab CI Lint.
- Document CI workflows, lockfile update command (if used), and required checks briefly in
  {% render "partials/project-rule.liquid", ownctx: ownctx %} under `## Gate`.
- Delete `.ownctx/setup/spec-driven/ci.md` once CI setup (or an explicit decision to skip CI changes) is
  complete and verified.
