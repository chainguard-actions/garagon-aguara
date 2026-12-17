<!-- markdownlint-disable -->

# Hardening Report: garagon--aguara/v0.31.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **garagon--aguara/v0.31.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unsafe-shell (severity: high)

The 'Install Aguara' step pipes a remote script straight into bash: `curl -fsSL --max-time 30 --retry 3 --retry-connrefused "https://raw.githubusercontent.com/garagon/aguara/${INSTALL_REF}/install.sh" | bash`. The ref is checked against a semver-tag or 40-char-SHA pattern, but the script still runs without first being saved to a file and checked. Download install.sh to a file, check it (for example against a pinned checksum), then run it as a separate command.

Locations:

- `action.yml:135`

### github-env-injection (severity: high)

The 'Install Aguara' step runs `echo "$INSTALL_DIR" >> "$GITHUB_PATH"`. INSTALL_DIR is not computed inside the run script. It comes from the step's env block (`${{ runner.temp }}/aguara-bin`), and no `printf '%s' ... | tr -d '\n\r'` step runs before the write. $GITHUB_PATH has no heredoc form, so the value must have its newlines stripped before it is written.

Locations:

- `action.yml:137`

## Iteration Notes

### Iteration 1

**Fixes applied:** unsafe-shell, github-env-injection

**Notes:**

Both findings are fixed in the 'Install Aguara' step of action.yml.

- unsafe-shell: install.sh is no longer piped into bash. It is saved to a mktemp file under RUNNER_TEMP. The step stops if the file is empty or has no '#!' shebang line, logs the file's sha256 hash, runs it with `bash "$file"` (same environment as before), then deletes it. This does not pin a checksum, so a changed script would still run. The hash is only logged.
- github-env-injection: INSTALL_DIR now has newlines removed with `printf '%s' | tr -d '\n\r'` before it is written to $GITHUB_PATH.
- Other change: ACTION_REF was `github.action_ref`, which on the mirror is the mirror's ref. A mirror commit SHA passes the step's SHA check, so the script would be fetched from upstream at a commit upstream doesn't have and get a 404. ACTION_REF is now the literal upstream_ref 'v0.31.0'.

Nothing was run or tested.

