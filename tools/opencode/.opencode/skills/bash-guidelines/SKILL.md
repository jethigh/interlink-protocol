---
name: bash-guidelines
description: Safe Bash scripting conventions, runtime safety (set -euo pipefail, mktemp traps), and verification commands (bash -n, ShellCheck, shfmt). Load before creating or editing .sh or .bash scripts.
metadata:
  opencode/slash: false
---

# Bash Guidelines

Assume ShellCheck enforces quoting, `local` return masking, and syntax lints. Follow these runtime safety and design rules:

## Verification Commands
Unless root `AGENTS.md` defines different project-specific commands, run after editing any shell script:
- Syntax check: `bash -n path/to/script.sh`
- Lint: `shellcheck path/to/script.sh` (report explicitly if `shellcheck` is not installed; do not silently skip)
- Format edited script (if `shfmt` is installed): `shfmt -w -i 2 -ci path/to/script.sh`

## Runtime Safety & Structure
- Start every script with `#!/usr/bin/env bash` and `set -euo pipefail`.
- Handle expected non-zero exits explicitly (`if cmd; then` or `cmd || true`). Avoid `((i++))` under `set -e`; use `i=$((i + 1))`.
- For temporary files/directories, initialize the variable before registering the trap so `set -u` never crashes cleanup:
  `tmp_dir=""; trap '[[ -n "${tmp_dir:-}" ]] && rm -rf "$tmp_dir"' EXIT; tmp_dir="$(mktemp -d)"` — never hardcode `/tmp/` paths.
- Send logs and errors to `stderr` (`>&2`), keeping `stdout` clean for pipeable data.
- Validate required external tools up front (`command -v tool >/dev/null 2>&1`) and fail with a clear message.
- Keep Bash for glue and orchestration; if a script grows beyond ~100 lines or requires complex JSON/data manipulation, propose rewriting it in Python instead.
