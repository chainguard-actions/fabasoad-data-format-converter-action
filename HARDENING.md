<!-- markdownlint-disable -->

# Hardening Report: fabasoad--data-format-converter-action/v0.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--data-format-converter-action/v0.3.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): step 'Check same from and to' interpolates an expression directly in run: `cp "${INPUT_INPUT}" "${{ steps.info.outputs.yq-temp-file-path }}"`.

Locations:

- `action.yml:63`

### script-injection (severity: high)

Rule (a): step 'Install mikefarah/yq' interpolates expressions directly in run: `"${{ steps.binary.outputs.name }}"`, `"${{ steps.info.outputs.bin-path }}"`, `"${{ steps.download-binary.outputs.tag_name }}"`.

Locations:

- `action.yml:79`

### script-injection (severity: high)

Rule (a): step 'Convert' interpolates an expression directly in run: `> "${{ steps.info.outputs.yq-temp-file-path }}"`.

Locations:

- `action.yml:103`

### unpinned-uses (severity: high)

Composite steps use refs that are not pinned to a commit SHA: `uses: robinraju/release-downloader@v1` and `uses: actions/github-script@v7`.

Locations:

- `action.yml:69`
- `action.yml:108`

### github-env-injection (severity: high)

Step 'Install mikefarah/yq' passes the step output steps.info.outputs.bin-path to src/install-yq.sh as an argument. The script writes it to $GITHUB_PATH with `echo "${bin_path}" >> "$GITHUB_PATH"` and never strips newlines with printf '%s' | tr -d '\n\r'.

Locations:

- `src/install-yq.sh:17`
- `action.yml:79`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 965ebf8..1f4a286 100644
--- a/action.yml
+++ b/action.yml
@@ -1,4 +1,3 @@
----
 name: "Data Format Converter Action"
 author: Yevhen Fabizhevskyi
 description: "GitHub action that converts YAML / JSON / XML / PROPS data formats interchangeably"
@@ -26,6 +25,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     - name: Validate inputs
       env:
         INPUT_INPUT: "${{ inputs.input }}"
@@ -39,7 +55,6 @@ runs:
           "${INPUT_TO}" \
           "${INPUT_TOKEN}"
       shell: sh
-
     - name: Collect info
       id: info
       env:
@@ -48,66 +63,68 @@ runs:
       run: ./collect-info.sh "${INPUT_FROM}" "${INPUT_TO}"
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Detect yq binary based on OS
       if: ${{ inputs.from != inputs.to && steps.info.outputs.yq-installed == 'false' }}
       id: binary
       run: ./detect-yq-binary.sh
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Check same from and to
       if: ${{ inputs.from == inputs.to }}
       env:
         INPUT_INPUT: "${{ inputs.input }}"
-      run: cp "${INPUT_INPUT}" "${{ steps.info.outputs.yq-temp-file-path }}"
+        YQ_TEMP_FILE_PATH: "${{ steps.info.outputs.yq-temp-file-path }}"
+      run: cp "${INPUT_INPUT}" "${YQ_TEMP_FILE_PATH}"
       shell: sh
-
     - name: Download mikefarah/yq
       if: ${{ inputs.from != inputs.to && steps.info.outputs.yq-installed == 'false' }}
       id: download-binary
       uses: robinraju/release-downloader@v1
       with:
         repository: "mikefarah/yq"
         latest: "true"
         fileName: "${{ steps.binary.outputs.name }}"
         out-file-path: "${{ steps.info.outputs.bin-dir }}"
         token: "${{ inputs.token }}"
-
     - name: Install mikefarah/yq
       if: ${{ inputs.from != inputs.to && steps.info.outputs.yq-installed == 'false' }}
+      env:
+        BINARY_NAME: "${{ steps.binary.outputs.name }}"
+        BIN_PATH: "${{ steps.info.outputs.bin-path }}"
+        TAG_NAME: "${{ steps.download-binary.outputs.tag_name }}"
       run: |
         ./install-yq.sh \
-          "${{ steps.binary.outputs.name }}" \
-          "${{ steps.info.outputs.bin-path }}" \
-          "${{ steps.download-binary.outputs.tag_name }}"
+          "${BINARY_NAME}" \
+          "${BIN_PATH}" \
+          "${TAG_NAME}"
       shell: sh
       working-directory: ${{ github.action_path }}/src
-
     - name: Print yq version
       if: ${{ inputs.from != inputs.to }}
       run: yq --version
       shell: sh
-
     - name: Convert
       if: ${{ inputs.from != inputs.to }}
       env:
         INPUTS_INPUT: "${{ inputs.input }}"
         INPUTS_FROM: "${{ inputs.from }}"
         INPUTS_TO: "${{ inputs.to }}"
+        YQ_TEMP_FILE_PATH: "${{ steps.info.outputs.yq-temp-file-path }}"
       run: |
         yq \
           -P "${INPUTS_INPUT}" \
           -p "${INPUTS_FROM}" \
           -o "${INPUTS_TO}" \
-          > "${{ steps.info.outputs.yq-temp-file-path }}"
+          > "${YQ_TEMP_FILE_PATH}"
       shell: sh
-
     - name: Save output
       id: result
       uses: actions/github-script@v7
+      env:
+        YQ_TEMP_FILE_PATH: "${{ steps.info.outputs.yq-temp-file-path }}"
       with:
         script: |
           const fs = require('fs');
-          core.setOutput('data', fs.readFileSync('${{ steps.info.outputs.yq-temp-file-path }}', 'utf-8').replace(/\s+$/gm, ''));
-          fs.unlinkSync('${{ steps.info.outputs.yq-temp-file-path }}');
+          const filePath = process.env.YQ_TEMP_FILE_PATH;
+          core.setOutput('data', fs.readFileSync(filePath, 'utf-8').replace(/\s+$/gm, ''));
+          fs.unlinkSync(filePath);

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses, github-env-injection, prior-fix

**Notes:**

I moved every step-output ${{ }} expression out of the run: and script: blocks and into env: (YQ_TEMP_FILE_PATH, BINARY_NAME, BIN_PATH, TAG_NAME). The github-script step now reads the temp file path from process.env. I pinned robinraju/release-downloader to 28fc21f50d76778e7023361aa1f863e717d3d56f (v1) and actions/github-script to f28e40c7f34bde8b3046d885e986cb6290c5673b (v7), both resolved by lookup. src/install-yq.sh now strips newline and carriage-return characters from bin_path before writing it to $GITHUB_PATH. This re-applies the security changes from the previous harden; I left out its whitespace-only edits. Nothing was run or tested after the edits.

