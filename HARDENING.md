<!-- markdownlint-disable -->

# Hardening Report: fabasoad--data-format-converter-action/v1.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--data-format-converter-action/v1.0.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Install mikefarah/yq' builds yq_path from step outputs (steps.info.outputs.bin-path and steps.define-binary.outputs.name, passed in through env) and writes it to $GITHUB_OUTPUT with `echo "yq-path=${yq_path}" >> "$GITHUB_OUTPUT"`. The newline-stripping step `printf '%s' ... | tr -d '\n\r'` is not applied before the write.

Locations:

- `action.yml:96`

### script-injection (severity: high)

Rule (b): step 'Print yq version' expands a step-output env var without quotes: `run: ${STEP_INSTALL_YQ_OUTPUT_YQ_PATH} --version`. The value comes from steps.install-yq.outputs.yq-path. Because it is unquoted, the shell splits it on whitespace and expands glob characters in it. It should be written as "${STEP_INSTALL_YQ_OUTPUT_YQ_PATH}" --version.

Locations:

- `action.yml:103`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 2d28546..5b1bb47 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: Data Format Converter Action
 author: Yevhen Fabizhevskyi
 description: |
@@ -35,6 +34,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Validate inputs
       env:
         INPUT_SOURCE_PATTERN: "${{ inputs.source-pattern }}"
@@ -48,7 +64,6 @@ runs:
           "${INPUT_TO}" \
           "${INPUT_GITHUB_TOKEN}"
       shell: sh
-
     - name: Collect info
       if: ${{ inputs.from != inputs.to }}
       id: info
@@ -58,25 +73,22 @@ runs:
       run: ./collect-info.sh "${INPUT_FROM}" "${INPUT_TO}"
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Define yq binary based on OS
       if: ${{ inputs.from != inputs.to && steps.info.outputs.yq-installed == 'false' }}
       id: define-binary
       run: ./define-yq-binary.sh
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Download mikefarah/yq
       if: ${{ inputs.from != inputs.to && steps.info.outputs.yq-installed == 'false' }}
       id: download-binary
       uses: robinraju/release-downloader@28fc21f50d76778e7023361aa1f863e717d3d56f # v1.13
       with:
         repository: "mikefarah/yq"
         latest: "true"
         fileName: "${{ steps.define-binary.outputs.name }}"
         out-file-path: "${{ steps.info.outputs.bin-dir }}"
         token: "${{ inputs.github-token }}"
-
     - name: Install mikefarah/yq
       if: ${{ inputs.from != inputs.to }}
       id: install-yq
@@ -93,16 +105,16 @@ runs:
             chmod +x "${yq_path}"
           fi
         fi
-        echo "yq-path=${yq_path}" >> "$GITHUB_OUTPUT"
+        safe_yq_path="$(printf '%s' "${yq_path}" | tr -d '\n\r')"
+        echo "yq-path=${safe_yq_path}" >> "$GITHUB_OUTPUT"
       shell: sh
-
     - name: Print yq version
       if: ${{ inputs.from != inputs.to }}
       env:
         STEP_INSTALL_YQ_OUTPUT_YQ_PATH: "${{ steps.install-yq.outputs.yq-path }}"
-      run: ${STEP_INSTALL_YQ_OUTPUT_YQ_PATH} --version
+      run: |
+        "${STEP_INSTALL_YQ_OUTPUT_YQ_PATH}" --version
       shell: sh
-
     - name: Convert
       id: convert
       env:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, prior-fix

**Notes:**

In action.yml I made two changes. In the 'Install mikefarah/yq' step, yq_path now has newlines and carriage returns stripped (printf '%s' ... | tr -d '\n\r') before it is written to $GITHUB_OUTPUT. In the 'Print yq version' step, the variable holding the yq path is now in double quotes, so the shell no longer splits it on spaces or expands wildcards in it. Together these repeat the security changes from the previous harden. That patch also deleted the leading '---' and the blank lines between steps; those were only formatting, so I left them as they are. I did not run the action or its tests.

