<!-- markdownlint-disable -->

# Hardening Report: fabasoad--data-format-converter-action/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--data-format-converter-action/v1.0.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has a composite step pinned to a mutable tag instead of a full commit SHA: 'uses: robinraju/release-downloader@v1'.

Locations:

- `action.yml:72`

### script-injection (severity: high)

Rule (a): the 'Install mikefarah/yq' step puts expressions straight into the run script: 'if [ "${{ steps.info.outputs.yq-installed }}" = "true" ]' and 'yq_path="${{ steps.info.outputs.bin-path }}/${{ steps.define-binary.outputs.name }}"'.

Locations:

- `action.yml:84`
- `action.yml:87`

### script-injection (severity: high)

Rule (a): the 'Print yq version' step puts an expression straight into the run command: 'run: ${{ steps.install-yq.outputs.yq-path }} --version'.

Locations:

- `action.yml:97`

### script-injection (severity: high)

Rule (a): the 'Convert' step puts an expression straight into the run script: '"${{ steps.install-yq.outputs.yq-path }}" \'.

Locations:

- `action.yml:108`

### github-env-injection (severity: high)

The 'Install mikefarah/yq' step writes yq_path to $GITHUB_OUTPUT without the printf '%s' | tr -d '\n\r' sanitization step: 'echo "yq-path=${yq_path}" >> "$GITHUB_OUTPUT"'. yq_path is built from steps.info.outputs.bin-path and steps.define-binary.outputs.name, which are step outputs and count as untrusted.

Locations:

- `action.yml:92`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4f654ac..cdaa3e9 100644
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
@@ -58,54 +73,58 @@ runs:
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
       uses: robinraju/release-downloader@v1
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
+      env:
+        YQ_INSTALLED: "${{ steps.info.outputs.yq-installed }}"
+        BIN_PATH: "${{ steps.info.outputs.bin-path }}"
+        BINARY_NAME: "${{ steps.define-binary.outputs.name }}"
       run: |
-        if [ "${{ steps.info.outputs.yq-installed }}" = "true" ]; then
+        if [ "$YQ_INSTALLED" = "true" ]; then
           yq_path="$(which yq)"
         else
-          yq_path="${{ steps.info.outputs.bin-path }}/${{ steps.define-binary.outputs.name }}"
+          yq_path="${BIN_PATH}/${BINARY_NAME}"
           if [ "$RUNNER_OS" != "Windows" ]; then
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
-      run: ${{ steps.install-yq.outputs.yq-path }} --version
+      env:
+        YQ_PATH: "${{ steps.install-yq.outputs.yq-path }}"
+      run: |
+        "$YQ_PATH" --version
       shell: sh
-
     - name: Convert
       id: convert
       env:
         INPUT_FROM: "${{ inputs.from }}"
         INPUT_TO: "${{ inputs.to }}"
         INPUT_SOURCE_PATTERN: "${{ inputs.source-pattern }}"
+        YQ_PATH: "${{ steps.install-yq.outputs.yq-path }}"
       run: |
         ${GITHUB_ACTION_PATH}/src/convert.sh \
-          "${{ steps.install-yq.outputs.yq-path }}" \
+          "${YQ_PATH}" \
           "${INPUT_FROM:-all}" \
           "${INPUT_TO}" \
           "${INPUT_SOURCE_PATTERN}"

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed src/collect-info.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/src/collect-info.sh b/src/collect-info.sh
index b3676c6..7e4dfca 100755
--- a/src/collect-info.sh
+++ b/src/collect-info.sh
@@ -30,7 +30,8 @@ main() {
   fi
 
   bin_path="${workspace}/${bin_dir}"
-  echo "bin-path=${bin_path}" >> "$GITHUB_OUTPUT"
+  safe_bin_path="$(printf '%s' "${bin_path}" | tr -d '\n\r')"
+  echo "bin-path=${safe_bin_path}" >> "$GITHUB_OUTPUT"
 }
 
 main "$@"

```

Locations:

- `src/collect-info.sh`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed src/convert.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/src/convert.sh b/src/convert.sh
index 5a32383..b10e7a3 100755
--- a/src/convert.sh
+++ b/src/convert.sh
@@ -23,7 +23,8 @@ main() {
     result_path="$(cygpath -u "${result_path}")"
   fi
   mkdir -p "${result_path}"
-  echo "result-path=${result_path}" >> "$GITHUB_OUTPUT"
+  safe_result_path="$(printf '%s' "${result_path}" | tr -d '\n\r')"
+  echo "result-path=${safe_result_path}" >> "$GITHUB_OUTPUT"
   log_info "Converting files into target directory: ${result_path}"
 
   for source_file in "${source_files[@]}"; do

```

Locations:

- `src/convert.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

Pinned robinraju/release-downloader to 28fc21f50d76778e7023361aa1f863e717d3d56f (v1). Moved step-output expressions in Install yq, Print yq version, and Convert steps into env vars (YQ_INSTALLED, BIN_PATH, BINARY_NAME, YQ_PATH). Sanitized yq-path, bin-path (collect-info.sh) and result-path (convert.sh) GITHUB_OUTPUT writes with printf | tr -d '\n\r', re-applying the prior harden.

