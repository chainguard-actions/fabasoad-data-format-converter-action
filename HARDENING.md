<!-- markdownlint-disable -->

# Hardening Report: fabasoad--data-format-converter-action/v1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--data-format-converter-action/v1.1.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Install mikefarah/yq' step builds yq_path from step outputs (STEP_INFO_OUTPUT_BIN_PATH and STEP_DEFINE_BINARY_OUTPUT_NAME, which come from steps.info.outputs.bin-path and steps.define-binary.outputs.name), or from `which yq`. It then writes the value to $GITHUB_OUTPUT with `echo "yq-path=${yq_path}" >> "$GITHUB_OUTPUT"`. Nothing strips newlines first, so a newline in the value would add extra output entries. Fix: run `safe=$(printf '%s' "$yq_path" | tr -d '\n\r')` and write `$safe` instead.

Locations:

- `action.yml:113`

### script-injection (severity: high)

Rule (b), unquoted expansion. The 'Print yq version' step expands an env var holding step-output data without quotes: `run: ${STEP_INSTALL_YQ_OUTPUT_YQ_PATH} --version`. The value comes from steps.install-yq.outputs.yq-path. Unquoted, it is subject to word splitting and glob expansion. Fix: quote it as `"${STEP_INSTALL_YQ_OUTPUT_YQ_PATH}" --version`.

Locations:

- `action.yml:118`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

I fixed both findings in hardened/action/action.yml. I haven't run the action or any tests since the edits.

- **github-env-injection** ('Install mikefarah/yq' step): the step now strips newlines and carriage returns from yq_path with `safe=$(printf '%s' "$yq_path" | tr -d '\n\r')` and writes `yq-path=${safe}` to $GITHUB_OUTPUT. The `$(which yq)` line is unchanged, so it still stops the step if no yq is found.
- **script-injection** ('Print yq version' step): the path variable is now double-quoted, `"${STEP_INSTALL_YQ_OUTPUT_YQ_PATH}" --version`. The whole run: value is wrapped in single quotes so YAML keeps the double quotes as part of the command.

