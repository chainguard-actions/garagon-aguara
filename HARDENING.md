<!-- markdownlint-disable -->

# Hardening Report: garagon--aguara/v0.29.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **garagon--aguara/v0.29.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

The 'Install Aguara' step downloads install.sh and pipes it straight into bash: `curl -fsSL --max-time 30 --retry 3 --retry-connrefused "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash`. The script runs without being saved to a file first, so nothing checks it before it executes. Download it to a file, verify its checksum, then run it as a separate command.

Locations:

- `action.yml:123`

### unpinned-uses (severity: high)

A composite step references an action by a mutable tag instead of a full commit SHA: `uses: github/codeql-action/upload-sarif@v4`. Pin it to a 40-character commit SHA.

Locations:

- `action.yml:195`

### github-env-injection (severity: high)

The install step writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR comes from the step's env: block (`${{ runner.temp }}/aguara-bin`), not from a literal computed inside the run: block, and no `printf '%s' ... | tr -d '\n\r'` sanitization is applied before the write. Strip newlines from the value before appending it to GITHUB_PATH.

Locations:

- `action.yml:126`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8aca71d..2d5715d 100644
--- a/action.yml
+++ b/action.yml
@@ -73,12 +73,12 @@ outputs:
 runs:
   using: 'composite'
   steps:
     - name: Install Aguara
       shell: bash
       env:
         VERSION: ${{ inputs.version }}
         INSTALL_SCRIPT_REF: ${{ inputs.install-script-ref }}
-        ACTION_REF: ${{ github.action_ref }}
+        ACTION_REF: 'v0.29.0'
         ACTION_PATH: ${{ github.action_path }}
         INSTALL_DIR: ${{ runner.temp }}/aguara-bin
         GITHUB_TOKEN: ${{ github.token }}
@@ -120,10 +120,15 @@ runs:
             -ldflags "-s -w -X github.com/garagon/aguara/cmd/aguara/commands.Version=self-test -X github.com/garagon/aguara/cmd/aguara/commands.Commit=${SOURCE_REF}" \
             -o "$INSTALL_DIR/aguara" ./cmd/aguara
         else
+          INSTALL_SCRIPT="$(mktemp "${RUNNER_TEMP:-/tmp}/aguara-install.XXXXXX.sh")"
           curl -fsSL --max-time 30 --retry 3 --retry-connrefused \
-            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash
+            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" \
+            -o "$INSTALL_SCRIPT"
+          bash "$INSTALL_SCRIPT"
+          rm -f "$INSTALL_SCRIPT"
         fi
-        echo "$INSTALL_DIR" >> "$GITHUB_PATH"
+        safe_install_dir=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+        printf '%s\n' "$safe_install_dir" >> "$GITHUB_PATH"
 
     - name: Run Aguara scan
       id: scan

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, unpinned-uses, github-env-injection, prior-fix

**Notes:**

I fixed all four findings in action.yml. One gap: the unsafe-shell finding asked for a checksum check on install.sh, and I didn't add one. There's no published hash to check it against.

- **unsafe-shell:** install.sh is now saved to a mktemp file first, then run with `bash "$file"` and deleted. The download URL only ever points at a semver tag or a 40-character SHA, which the step's existing validation enforces.
- **unpinned-uses:** `github/codeql-action/upload-sarif` is pinned to `819595899d1cfe1cc8699600736abce75d59edb3 # v4`.
- **github-env-injection:** newlines are stripped from INSTALL_DIR with `printf | tr -d '\n\r'` before it is written to GITHUB_PATH.
- **prior-fix:** I re-applied the previous harden. ACTION_REF is set to the literal 'v0.29.0' instead of github.action_ref. Otherwise the mirror's own commit or tag would be used to fetch install.sh from upstream garagon/aguara, where it doesn't exist.

