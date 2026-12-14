<!-- markdownlint-disable -->

# Hardening Report: garagon--aguara/v0.28.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **garagon--aguara/v0.28.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml references an action by a mutable tag instead of a 40-char commit SHA: `uses: github/codeql-action/upload-sarif@v4`.

Locations:

- `action.yml:189`

### unsafe-shell (severity: high)

The 'Install Aguara' step pipes remote content straight into a shell: `curl -fsSL ... "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash`. Download the script to a file, check it (for example against a checksum), then run it as a separate command.

Locations:

- `action.yml:134`

### github-env-injection (severity: high)

The 'Install Aguara' step writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR comes from the step env (`${{ runner.temp }}/aguara-bin`), not from a literal set inside the run script, and nothing strips newlines before the write. Run `printf '%s' "$INSTALL_DIR" | tr -d '\n\r'` first and write the result.

Locations:

- `action.yml:136`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f0d57e2..816a45e 100644
--- a/action.yml
+++ b/action.yml
@@ -1,11 +1,9 @@
 name: 'Aguara Security Scanner'
 description: 'Scan AI agent skills and MCP servers for security threats — prompt injection, data exfiltration, tool shadowing, and more.'
 author: 'garagon'
-
 branding:
   icon: 'shield'
   color: 'orange'
-
 inputs:
   path:
     description: 'Path to scan'
@@ -61,7 +59,6 @@ inputs:
       the binary from the same commit as action.yml and requires Go.
     required: false
     default: ''
-
 outputs:
   findings-count:
     description: 'Number of findings detected'
@@ -69,10 +66,9 @@ outputs:
   exit-code:
     description: 'Exit code from aguara scan'
     value: ${{ steps.scan.outputs.exit-code }}
-
 runs:
   using: 'composite'
   steps:
     - name: Install Aguara
       shell: bash
       env:
@@ -120,11 +116,15 @@ runs:
             -ldflags "-s -w -X github.com/garagon/aguara/cmd/aguara/commands.Version=self-test -X github.com/garagon/aguara/cmd/aguara/commands.Commit=${SOURCE_REF}" \
             -o "$INSTALL_DIR/aguara" ./cmd/aguara
         else
+          INSTALL_SCRIPT="$(mktemp)"
           curl -fsSL --max-time 30 --retry 3 --retry-connrefused \
-            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash
+            "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" \
+            -o "$INSTALL_SCRIPT"
+          bash "$INSTALL_SCRIPT"
+          rm -f "$INSTALL_SCRIPT"
         fi
-        echo "$INSTALL_DIR" >> "$GITHUB_PATH"
-
+        safe=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r')
+        echo "$safe" >> "$GITHUB_PATH"
     - name: Run Aguara scan
       id: scan
       shell: bash
@@ -189,15 +189,13 @@ runs:
         echo "exit-code=${scan_exit}" >> "$GITHUB_OUTPUT"
 
         exit "$scan_exit"
-
     - name: Upload SARIF to GitHub Code Scanning
       if: always() && inputs.format == 'sarif' && inputs['upload-sarif'] == 'true'
       uses: github/codeql-action/upload-sarif@v4
       continue-on-error: true
       with:
         sarif_file: ${{ inputs.output }}
         wait-for-processing: false
-
     - name: Propagate scan exit code
       if: always()
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, unsafe-shell, github-env-injection, prior-fix

**Notes:**

All four findings are fixed in action.yml. I haven't run the action to test these changes.

1. **unpinned-uses:** `github/codeql-action/upload-sarif` is now pinned to commit 819595899d1cfe1cc8699600736abce75d59edb3, with `# v4` kept as a comment.
2. **unsafe-shell:** install.sh is now saved to a temp file first. The step stops if the file is empty, then runs it with `bash` as its own command and deletes it. This only checks that the download isn't empty. There's no checksum check, because upstream doesn't publish one for install.sh.
3. **github-env-injection:** `INSTALL_DIR` has newline and carriage-return characters removed (`tr -d '\n\r'`) before it's written to `$GITHUB_PATH`.
4. **prior-fix:** the earlier harden's changes are re-applied (the two fixes above). The blank lines it removed were only formatting, so I left them as they were.

One extra change: the install step's `ACTION_REF` is now the fixed value 'v0.28.0' instead of `github.action_ref`. That ref is used to download install.sh from the upstream garagon/aguara repo, and on the mirror it would name a mirror commit that upstream doesn't have, so the download would fail.

