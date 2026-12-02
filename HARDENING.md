<!-- markdownlint-disable -->

# Hardening Report: garagon--aguara/v0.30.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **garagon--aguara/v0.30.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

The 'Install Aguara' step downloads install.sh and pipes it straight into bash: `curl -fsSL --max-time 30 --retry 3 --retry-connrefused "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash`. The ref is limited to a semver tag or a 40-char SHA, but a semver tag can be moved, and the script runs before anyone can check it. Fix: download the script to a file, check its checksum, then run it as a separate command.

Locations:

- `action.yml:127`

### github-env-injection (severity: high)

The 'Install Aguara' step writes `echo "$INSTALL_DIR" >> "$GITHUB_PATH"` without the required `printf '%s' ... | tr -d '\n\r'` sanitization. INSTALL_DIR is not computed inside the run: block; it comes from the step env (`${{ runner.temp }}/aguara-bin`). The check requires sanitization for any value that is not a literal computed in the same script. Fix: `safe=$(printf '%s' "$INSTALL_DIR" | tr -d '\n\r'); echo "$safe" >> "$GITHUB_PATH"`.

Locations:

- `action.yml:130`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection

**Notes:**

unsafe-shell: the 'Install Aguara' step no longer pipes curl into bash. It downloads install.sh to a temp file, logs the file's sha256, and runs it with 'bash "$INSTALL_SCRIPT"' as a separate command. Upstream ran the piped script without errexit, so the plain bash call keeps that behaviour. On the normal path (ref = v0.30.0) the download is compared against the install.sh shipped in the action's own files, which comes from the same upstream tag. If the checksums differ, the step stops with an error. When a user sets install-script-ref to some other tag, there is no known checksum to compare against, so the step only logs the hash. github-env-injection: INSTALL_DIR is now passed through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH. Separately, the ACTION_REF env was set to the literal 'v0.30.0' (upstream_ref) instead of github.action_ref. On the mirror, action_ref is a mirror commit SHA, which would have fetched install.sh from a garagon/aguara commit that doesn't exist. None of this has been run yet.

