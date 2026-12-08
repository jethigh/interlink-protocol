# VS Code Copilot Chat Guide (Copilot Harness)

Setup, daily usage, and security hardening for working with `AI_coding_templates` in **VS Code Copilot Chat** using the **Copilot harness** (the legacy Local harness is deprecated for removal in February 2027).

## What Is Included in This Overlay

```text
tools/vscode-copilot/
├── README.md                                 # This guide (do not copy into target projects)
├── .github/
│   ├── instructions/                         # File-scoped instructions (applyTo globs)
│   │   ├── python.instructions.md            # **/*.py,pyproject.toml
│   │   ├── bash.instructions.md              # **/*.sh,**/*.bash
│   │   └── helm.instructions.md              # Chart.yaml, values*.yaml, templates/**
│   ├── agents/                               # 3-agent workflow (global ~/.copilot/agents/ or per-repo)
│   │   ├── salviati.agent.md                 # Gated orchestrator (no `execute` tool)
│   │   ├── sagredo.agent.md                  # Engineer (read, search, edit, execute, agent)
│   │   └── simplicio.agent.md                # Strictly read-only auditor (no `edit`, no `agent`)
│   └── skills/
│       └── sync-docs/
│           └── SKILL.md                      # Native Copilot harness skill path
└── global-skills/
    └── bootstrap-project/
        └── SKILL.md                          # Global /bootstrap-project skill (disable-model-invocation: true)
```

> **No `.github/copilot-instructions.md` required:** The Copilot harness natively loads root `AGENTS.md` (with `chat.useAgentsMdFile` enabled), keeping `base/AGENTS.md` as the single source of truth.

---

## One-Time Workstation Setup

### 1. Install the Global Bootstrap Skill
```bash
mkdir -p ~/.copilot/skills/bootstrap-project
cp ~/AI_coding_templates/tools/vscode-copilot/global-skills/bootstrap-project/SKILL.md \
   ~/.copilot/skills/bootstrap-project/SKILL.md
```

### 2. Install the 3 Custom Agents Globally (Recommended for Solo Workstations)
```bash
mkdir -p ~/.copilot/agents
cp ~/AI_coding_templates/tools/vscode-copilot/.github/agents/*.agent.md ~/.copilot/agents/
```
> **Important:** Copy real files rather than symlinks into `~/.copilot/agents/` (Copilot CLI/harness can ignore symlinked agent files). If you commit `.github/agents/*.agent.md` inside a shared team repository, skip keeping the same files in `~/.copilot/agents/` to avoid duplicate entries in the agent picker.

### 3. Verify Discovery in VS Code
Open the Command Palette (`Ctrl+Shift+P`) → **Chat: Open Customizations** (ensure the **Copilot** harness is selected) and confirm:
- **Agents:** `salviati`, `sagredo`, `simplicio` load with zero errors.
- **Skills:** `bootstrap-project` appears cleanly.

---

## Per-Project Setup

After copying `base/` and `stacks/<lang>/` (see root [README.md](../../README.md)), copy only the instruction files matching your project's stack plus the Copilot-native `sync-docs` skill:

```bash
mkdir -p /path/to/new-project/.github/instructions \
         /path/to/new-project/.github/skills/sync-docs

cp ~/AI_coding_templates/tools/vscode-copilot/.github/instructions/python.instructions.md \
   /path/to/new-project/.github/instructions/
cp ~/AI_coding_templates/tools/vscode-copilot/.github/skills/sync-docs/SKILL.md \
   /path/to/new-project/.github/skills/sync-docs/SKILL.md
```

*(Optional — only for shared team repositories where teammates do not use `~/.copilot/agents/`):*
```bash
mkdir -p /path/to/new-project/.github/agents
cp ~/AI_coding_templates/tools/vscode-copilot/.github/agents/*.agent.md \
   /path/to/new-project/.github/agents/
```

---

## How to Use Agents & Skills in VS Code Copilot Chat

### Quick Reference

| Task | How to Trigger | Behavior |
|---|---|---|
| **Bootstrap a new project** | Type `/bootstrap-project` + 5–10 lines about your project | Manual-only (`disable-model-invocation: true`). Runs the 4-phase interview and populates docs/configs without writing app code. |
| **Multi-step feature / refactor** | Select **`salviati`** in the Chat Agent dropdown | Writes `.agents/plan.md`, ends its turn for approval, authors approved bootstrap/architecture docs directly, and orchestrates `sagredo` + `simplicio` for code steps. |
| **Small fix (≤3 files)** | Select **`sagredo`** in the Chat Agent dropdown | Implements code + tests, runs `AGENTS.md` checks, invokes `simplicio`, and writes `.agents/audit.md`. |
| **Standalone audit / review** | Select **`simplicio`** in the Chat Agent dropdown | Strictly read-only (`tools: ['read', 'search', 'execute', 'web']`, no `edit`). Returns `STATUS: APPROVED` or `STATUS: REJECTED`. |
| **Sync architecture & ADRs** | Type `/sync-docs` (after reviewing `git diff`) | Inspects `git diff`; skips routine edits, otherwise updates `docs/architecture.md` and creates a new ADR in `docs/adr/`. |
| **Python / Bash / Helm rules** | Automatic (`applyTo` globs) | Attached automatically when matching files are in context; no manual command needed. |

### How the `salviati` Loop Works in Copilot Harness
1. **Plan & Turn-Stop Gate:** `salviati` writes `.agents/plan.md` and stops its turn, asking you to pick **Execute all steps**, **Execute step-by-step**, **Stop here (plan only)**, or **Revise plan**.
2. **Hand-Edit Friendly:** Before replying, you can open `.agents/plan.md` directly in VS Code and edit steps or contracts — `salviati` always re-reads `.agents/plan.md` before invoking `sagredo`.
3. **Subagent Isolation & Read-Only Enforcement:**
   - `salviati` has no `execute` tool and is restricted via `agents: ['sagredo', 'simplicio']`.
   - `simplicio` has no `edit` tool and `agents: []` — it returns its formatted verdict directly, and `salviati` saves it verbatim to `.agents/audit.md`.
   - On `STATUS: REJECTED`, `salviati` re-invokes `sagredo` with `.agents/audit.md` findings (max 2 cycles before escalating to you).
   - Because `sagredo` skips self-audit when orchestrated by `salviati`, nested subagents are never needed.

---

## Sample End-to-End Session

1. **Bootstrap (new chat):**
   Invoke `/bootstrap-project` + your 5–10 line seed description → approve the blueprint → review `git diff` → `uv sync` → `git commit` → **open a new chat**.
2. **Implement a feature:**
   Switch the Agent dropdown to **`salviati`** → describe the task → review (and optionally tweak) `.agents/plan.md` → reply `Execute step-by-step` or `Execute all steps`.
3. **Review & Sync Docs:**
   Inspect `git diff`. If `salviati` flags structural changes, run `/sync-docs`, review the updated docs/ADRs, and commit.

---

## Verification & Required VS Code Security Settings

### Post-Init Verification
Open **Chat: Open Customizations** (Copilot harness) and verify that `AGENTS.md`, `.github/instructions/*.instructions.md`, `sync-docs`, and `salviati`/`sagredo`/`simplicio` appear with zero validation errors.

### Recommended VS Code Settings
1. **Use the Copilot harness** (avoid the deprecated Local harness).
2. **Enable `AGENTS.md` discovery:** Confirm `chat.useAgentsMdFile` is set to `true`.
3. **Keep terminal approval enabled:** Do not enable unrestricted terminal auto-approval (`chat.tools.terminal.enableAutoApprove`); approve destructive or network commands manually.
4. **Keep nested subagents disabled:** Leave `chat.subagents.allowInvocationsFromSubagents` set to `false`.
5. **Protect secrets:** Keep `.env*` in `.gitignore` and excluded from workspace indexing/context.
