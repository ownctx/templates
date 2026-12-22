# Setup after-edit hooks (`{{prefix}}`)

Run `/{{prefix}}-plan .ownctx/setup/spec-driven/hooks.md` as framing input (or follow these steps during initial setup)
to configure a project-owned, silent (`exit 0`, fail-open) `PostToolUse` hook that formats each edited file
and applies safe mechanical linter fixes immediately after an agent edit, so routine formatting never spends
turns or context.

The after-edit hook is a convenience, not the gate: a company policy can turn project hooks off (see
[Harnesses](#harnesses)), while the core rule (done is the gate's output){% if ownctx.modules contains "ci" %},{% else %} and{% endif %} `/{{prefix}}-gate`{% if ownctx.modules contains "ci" %} and CI{% endif %} still hold.

## When to enable

- **Recommend on** when the repository has a fast single-file formatter and safe-fix linter (such as
  `prettier`, `oxfmt`/`oxlint --fix`, `gofmt`, `rustfmt`, or `ruff format`).
- **Recommend off** (or formatter-only) when formatting or linting relies on slow JVM or whole-project
  compiler linters that lag synchronous `PostToolUse` turns.
- **Avoid destructive auto-fixes**: do not enable rules that strip intermediate edits while the agent is still
  writing (for example `ruff check --fix` strips `F401` unused imports written before their use; prefer
  formatter-only or exclude unused-import rules, and never pass unsafe fix flags such as
  `oxlint --fix-suggestions`).

## Configure

1. **Ask** the developer whether to add the silent after-edit hook, recommending on when the project has a
   fast formatter.
2. **Write a project-owned script** in the repository's own language
   {%- if ownctx.mode == "rulesync" %} outside `.rulesync/`{%- endif %} so regenerating or removing managed
   context keeps the script intact:
   - Read the edited file path from the hook's stdin JSON per [Harnesses](#harnesses) and exit `0` immediately
     when the input is missing, unreadable, or matches no editable path.
   - Path-filter strictly: skip files outside the formatter's covered types and skip generated or rendered
     context files.
   - Run the formatter and safe linter fixes on that single file, discard stdout and stderr, and always exit
     `0` (fail-open so tool failures never block edits or flood session context with intermediate findings).
3. **Wire the `PostToolUse` entry** in
   {%- if ownctx.layout.hooksPath != "" %} `{{ ownctx.layout.hooksPath }}`
   {%- else %} the target tool's hooks configuration file (if supported; see [Harnesses](#harnesses))
   {%- endif %}, matched strictly to the tool's file-edit tools per [Harnesses](#harnesses).
   {%- if ownctx.mode == "rulesync" %} Run the project's `context` target to regenerate tool files.{%- endif %}
   Tell the developer any trust step the tool requires before hooks run (from [Harnesses](#harnesses)).
4. **Document** the hook path and script briefly in {% render "partials/project-rule.liquid", ownctx: ownctx %}
   under `## Gate`.

## Harnesses

Verified `PostToolUse` after-edit hook contracts per selected agent tool.
{%- if ownctx.mode == "rulesync" %} In `.rulesync/hooks.jsonc`, the canonical event name is `postToolUse` with
a tool matcher, and `rulesync generate` maps it to each target's native hooks file.
{%- elsif ownctx.layout.hooksPath != "" %} Add the project-owned entry to `{{ ownctx.layout.hooksPath }}` using
the event, matcher, and payload fields below.
{%- else %} Check whether this target exposes a project hooks file and add the entry using the contract below.
{%- endif %}
{%- for harness in ownctx.harnesses %}
{%- case harness.id %}
{%- when "claudecode" %}

### Claude Code

- Docs: <https://code.claude.com/docs/en/hooks>
- Event and matcher: `PostToolUse`, matcher `Edit|Write` (supports optional `if` glob filtering)
- Edited path on stdin JSON: `tool_input.file_path`
- Working directory / script path: resolve the script under `${CLAUDE_PROJECT_DIR}`
- Policy and trust: `allowManagedHooksOnly` can disable project hooks; no manual trust prompt required
{%- when "codexcli" %}

### Codex CLI

- Docs: <https://learn.chatgpt.com/docs/hooks>
- Event and matcher: `PostToolUse`, matcher `Edit|Write` (maps to `apply_patch`); supports optional
  `async: true`
- Edited path on stdin JSON: patch text arrives in `tool_input.command` (not `file_path`); parse edited paths
  from the patch headers or exit `0` when absent
- Working directory / script path: resolve under `$(git rev-parse --show-toplevel)` (or relative to the project
  root on Windows via `commandWindows`)
- Policy and trust: `requirements.toml` can restrict hooks; trust each new or changed project hook with
  `/hooks` in Codex
{%- when "antigravity-cli" %}

### Antigravity CLI

- Docs: <https://antigravity.google/docs/hooks.md>
- Event and matcher: `PostToolUse`, matcher `edit_file|write_file`
- Edited path on stdin JSON: `toolCall.args.Path`
- Working directory / script path: hooks run with cwd `.agents/` (the folder holding `hooks.json`), so invoke
  project scripts via `../<script>`
- Policy and trust: check workspace or enterprise hook settings if hooks do not fire
{%- else %}

### `{{ harness.id }}`

- Docs: check the tool's hooks documentation
- Event and matcher: `PostToolUse` (or equivalent after-edit event), matched strictly to file-edit tools
- Edited path on stdin JSON: check the tool's stdin payload field for the edited file path
- Working directory / script path: verify the hook's working directory and resolve the script from the project
  root
- Policy and trust: check whether project hooks require manual trust or can be disabled by policy
{%- endcase %}
{%- endfor %}

## Turning it off

Remove the after-edit entry from
{%- if ownctx.layout.hooksPath != "" %} `{{ ownctx.layout.hooksPath }}`
{%- else %} the target tool's hooks configuration file
{%- endif %}
{%- if ownctx.mode == "rulesync" %} (then run the project's `context` target){%- endif %} and delete the
project's after-edit script when you no longer want it.

## Verify and clean up

- Verify on each target tool by editing a file with a minor formatting fault and checking it comes back
  formatted with nothing added to the session.
- Run `gate-changed` and confirm every step passes cleanly.
- Delete `.ownctx/setup/spec-driven/hooks.md` once hook setup (or an explicit decision to skip hooks) is complete and
  verified.
