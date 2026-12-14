<!-- markdownlint-disable -->

# Hardening Report: garagon--aguara/v0.30.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **garagon--aguara/v0.30.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

The 'Install Aguara' step downloads install.sh and pipes it straight into bash: `curl -fsSL ... "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash`. Remote content runs without first being saved to a file and checked. The ref is limited to a semver tag or a 40-character SHA, but a tag can be moved. Download the script to a file, verify it, then run it as a separate command.

Locations:

- `action.yml:127`
- `action.yml:128`

### github-env-injection (severity: high)

The 'Install Aguara' step writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` with no sanitization step. INSTALL_DIR comes from the step's env block (`${{ runner.temp }}/aguara-bin`), not from a literal set inside the run script, so the check requires `printf '%s' "$INSTALL_DIR" | tr -d '\n\r'` before writing to $GITHUB_PATH. $GITHUB_PATH has no heredoc form, so every line written to it becomes a PATH entry.

Locations:

- `action.yml:130`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 2b4f077..44b8bed 100644
--- a/action.yml
+++ b/action.yml
@@ -77,12 +77,12 @@ outputs:
 runs:
   using: 'composite'
   steps:
     - name: Install Aguara
       shell: bash
       env:
         VERSION: ${{ inputs.version }}
         INSTALL_SCRIPT_REF: ${{ inputs.install-script-ref }}
-        ACTION_REF: ${{ github.action_ref }}
+        ACTION_REF: 'v0.30.0'
         ACTION_PATH: ${{ github.action_path }}
         INSTALL_DIR: ${{ runner.temp }}/aguara-bin
         GITHUB_TOKEN: ${{ github.token }}
@@ -124,10 +124,31 @@ runs:
             -ldflags "-s -w -X github.com/garagon/aguara/cmd/aguara/commands.Version=self-test -X github.com/garagon/aguara/cmd/aguara/commands.Commit=${SOURCE_REF}" \
             -o "$INSTALL_DIR/aguara" ./cmd/aguara
         else
+          INSTALL_SCRIPT="$(mktemp)"
+          trap 'rm -f "$INSTALL_SCRIPT"' EXIT
           curl -fsSL --max-time 30 --retry 3 --retry-connrefused \
-            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash
+            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" \
+            -o "$INSTALL_SCRIPT"
+          if command -v sha256sum >/dev/null 2>&1; then
+            sha_cmd=(sha256sum)
+          else
+            sha_cmd=(shasum -a 256)
+          fi
+          DOWNLOADED_SHA="$("${sha_cmd[@]}" "$INSTALL_SCRIPT" | awk '{print $1}')"
+          echo "install.sh (${INSTALL_REF}) sha256: ${DOWNLOADED_SHA}"
+          # The action bundles install.sh from the same upstream release
+          # (DEFAULT_REF); verify the downloaded copy against it.
+          if [ "$INSTALL_REF" = "$DEFAULT_REF" ] && [ -f "$ACTION_PATH/install.sh" ]; then
+            EXPECTED_SHA="$("${sha_cmd[@]}" "$ACTION_PATH/install.sh" | awk '{print $1}')"
+            if [ "$DOWNLOADED_SHA" != "$EXPECTED_SHA" ]; then
+              echo "::error::install.sh checksum mismatch: expected $EXPECTED_SHA, got $DOWNLOADED_SHA"
+              exit 1
+            fi
+          fi
+          bash "$INSTALL_SCRIPT"
         fi
-        echo "$INSTALL_DIR" >> "$GITHUB_PATH"
+        safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+        echo "$safe_install_dir" >> "$GITHUB_PATH"
 
     - name: Run Aguara scan
       id: scan

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection, prior-fix

**Notes:**

I fixed all three findings in action.yml by re-applying the previous harden's changes.

- unsafe-shell: install.sh is no longer piped into bash. It's saved to a temporary file (deleted when the step exits) and its sha256 is printed. When the ref is the default v0.30.0, the downloaded copy has to match the install.sh shipped with the action, or the step stops with an error. The script is then run with `bash "$INSTALL_SCRIPT"`. Upstream's pipe passed no arguments, so the run passes none either.
- github-env-injection: newlines and carriage returns are now removed from INSTALL_DIR (`printf '%s' | tr -d '\n\r'`) before it's written to $GITHUB_PATH.
- prior-fix: ACTION_REF is set to the literal 'v0.30.0' instead of `github.action_ref`. On the mirror, that ref would name a mirror commit and the install.sh download from garagon/aguara would point at the wrong place.

I haven't run the edited step. The checksum check only covers the default ref: if a caller passes a different tag through install-script-ref, the hash is printed but not compared against anything.

