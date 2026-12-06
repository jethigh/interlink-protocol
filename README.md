![Interlink Protocol](assets/logo.svg)

# Interlink Protocol

Reusable project initialization templates and a universal LLM bootstrap workflow for controlled, spec-driven development with AI coding agents.

Keep all tools in **this single repository on `main`** using modular overlays (`base/` + `stacks/` + `tools/<tool>/`) rather than separate branches per tool — shared project rules, ADRs, and stack configs stay single-source-of-truth and you can combine multiple tool overlays in the same project.

## Repository Structure

```text
.
├── README.md
├── prompts/
│   └── bootstrap.md                          # Universal 4-phase LLM architecture & doc-filling prompt
├── base/
│   ├── AGENTS.md                             # Core always-on project rules (tool-agnostic)
│   ├── .gitignore                            # Baseline ignores (.env*, .agents/plan.md, .venv, caches)
│   ├── .agents/
│   │   └── skills/
│   │       └── sync-docs/
│   │           └── SKILL.md                  # Post-change architecture & ADR sync skill
│   └── docs/
│       ├── architecture.md                   # System boundaries, data flows, invariants
│       └── adr/
│           └── 0000-template.md              # Immutable ADR template
├── stacks/
│   └── python/
│       └── pyproject.toml                    # uv, Ruff, Pyright, pytest baseline
└── tools/
    ├── antigravity/
    │   ├── .agents/
    │   │   └── rules/                        # Glob-scoped language/infra rules
    │   │       ├── python.md
    │   │       ├── bash.md
    │   │       └── helm.md
    │   ├── global-skills/
    │   │   └── bootstrap-project/
    │   │       └── SKILL.md                  # One-time global skill for /bootstrap-project
    │   └── plugins/
    │       └── galileo-dialogo/              # 3-agent plugin (Salviati, Sagredo, Simplicio)
    │           ├── plugin.json
    │           ├── agents/
    │           │   ├── salviati.md
    │           │   ├── sagredo.md
    │           │   └── simplicio.md
    │           └── skills/
    │               ├── salviati/SKILL.md
    │               ├── sagredo/SKILL.md
    │               └── simplicio/SKILL.md
    ├── vscode-copilot/
    │   ├── .github/
    │   │   ├── instructions/                 # File-scoped instructions (applyTo globs)
    │   │   │   ├── python.instructions.md
    │   │   │   ├── bash.instructions.md
    │   │   │   └── helm.instructions.md
    │   │   ├── agents/                       # 3-agent workflow (workspace or ~/.copilot/agents/)
    │   │   │   ├── salviati.agent.md
    │   │   │   ├── sagredo.agent.md
    │   │   │   └── simplicio.agent.md
    │   │   └── skills/
    │   │       └── sync-docs/
    │   │           └── SKILL.md              # Native Copilot harness skill path
    │   └── global-skills/
    │       └── bootstrap-project/
    │           └── SKILL.md                  # One-time global skill (~/.copilot/skills/)
    ├── cline/                                # Planned
    └── opencode/                             # Planned
```

## Tool Support Matrix

| Tool | Shared Base (`AGENTS.md` + `docs/`) | Tool Overlay | 3-Agent Workflow | Bootstrap Workflow | Status |
|---|---|---|---|---|---|
| **Google Antigravity** | Yes (`AGENTS.md`, `docs/`, `.agents/skills/sync-docs`) | `.agents/rules/`, `global-skills/`, `plugins/galileo-dialogo/` | Native plugin (`Salviati` → `Sagredo` + `Simplicio`) | `prompts/bootstrap.md` or `/bootstrap-project` | Ready |
| **VS Code Copilot** | Yes (`AGENTS.md` native, `docs/`) | `.github/instructions/`, `.github/agents/`, `.github/skills/` | Native Copilot harness subagents (`Salviati` → `Sagredo` + `Simplicio`) | `prompts/bootstrap.md` or `/bootstrap-project` | Ready |
| **Cline** | Yes | Planned | Planned | `prompts/bootstrap.md` (Plan mode) | Planned |
| **OpenCode** | Yes | Planned | Planned | `prompts/bootstrap.md` (Plan agent) | Planned |

---

## One-Time Workstation Setup

### Option A: Google Antigravity

1. **Install the global bootstrap skill:**
   ```bash
   mkdir -p ~/.gemini/config/skills/bootstrap-project
   cp ~/interlink-protocol/tools/antigravity/global-skills/bootstrap-project/SKILL.md \
      ~/.gemini/config/skills/bootstrap-project/SKILL.md
   ```

2. **Validate & install the `galileo-dialogo` plugin:**
   ```bash
   agy plugin validate --strict ~/interlink-protocol/tools/antigravity/plugins/galileo-dialogo
   agy plugin install ~/interlink-protocol/tools/antigravity/plugins/galileo-dialogo
   ```

   *Upgrading from an earlier version (e.g., v1.0.0 with `galileo.md`):*
   ```bash
   agy plugin uninstall galileo-dialogo
   agy plugin install ~/interlink-protocol/tools/antigravity/plugins/galileo-dialogo
   ```

   *Verify installation:*
   ```bash
   agy plugin list
   agy agents
   ```

   *Manual / workspace-scoped fallback (without `agy` CLI):* copy `plugins/galileo-dialogo` directly to `~/.gemini/config/plugins/galileo-dialogo/` (global) or `<project>/.agents/plugins/galileo-dialogo/` (workspace only).

3. **Optional — Global language rules (solo projects):**
   ```bash
   mkdir -p ~/.gemini/config/rules
   cp ~/interlink-protocol/tools/antigravity/.agents/rules/*.md ~/.gemini/config/rules/
   ```
   > Do **not** install the same rule file in both `~/.gemini/config/rules/` and a project's `.agents/rules/` — Antigravity loads both and wastes context tokens.

---

### Option B: VS Code Copilot Chat (Copilot Harness)

Targets the **Copilot** harness (VS Code's legacy Local harness is deprecated for removal in February 2027).

1. **Install the global bootstrap skill:**
   ```bash
   mkdir -p ~/.copilot/skills/bootstrap-project
   cp ~/interlink-protocol/tools/vscode-copilot/global-skills/bootstrap-project/SKILL.md \
      ~/.copilot/skills/bootstrap-project/SKILL.md
   ```

2. **Install the 3 custom agents globally (recommended for solo workstations):**
   ```bash
   mkdir -p ~/.copilot/agents
   cp ~/interlink-protocol/tools/vscode-copilot/.github/agents/*.agent.md ~/.copilot/agents/
   ```
   > Copy real files rather than symlinks into `~/.copilot/agents/` (Copilot CLI/harness can ignore symlinked agent files). If you prefer committing `.github/agents/` into a shared team repo, skip copying the same agents to `~/.copilot/agents/` to avoid duplicate entries in the agent dropdown.

3. **Verify discovery in VS Code:**
   Open the Command Palette (`Ctrl+Shift+P`) → **Chat: Open Customizations** (select the **Copilot** harness) and confirm `salviati`, `sagredo`, `simplicio` appear under **Agents** and `bootstrap-project` appears under **Skills** without errors.

---

## Step 1: Initialize a New Project

Assuming this repository is cloned at `~/interlink-protocol` and your target project is `/path/to/new-project`:

1. **Create the project directory and copy the shared base:**
   ```bash
   mkdir -p /path/to/new-project/src /path/to/new-project/tests
   cp -r ~/interlink-protocol/base/. /path/to/new-project/
   ```

2. **Apply a language stack (example: Python):**
   ```bash
   cp ~/interlink-protocol/stacks/python/pyproject.toml /path/to/new-project/
   ```

3. **Apply your AI tool overlay(s):**

   * **For Google Antigravity** (skip rules copy if installed globally above):
     ```bash
     mkdir -p /path/to/new-project/.agents/rules
     cp ~/interlink-protocol/tools/antigravity/.agents/rules/python.md \
        /path/to/new-project/.agents/rules/
     ```

   * **For VS Code Copilot Chat** (copy only instructions matching your stack + native `sync-docs` skill):
     ```bash
     mkdir -p /path/to/new-project/.github/instructions /path/to/new-project/.github/skills/sync-docs
     cp ~/interlink-protocol/tools/vscode-copilot/.github/instructions/python.instructions.md \
        /path/to/new-project/.github/instructions/
     cp ~/interlink-protocol/tools/vscode-copilot/.github/skills/sync-docs/SKILL.md \
        /path/to/new-project/.github/skills/sync-docs/SKILL.md
     ```
     *(Optional — only for shared team repos not using `~/.copilot/agents/`):*
     ```bash
     mkdir -p /path/to/new-project/.github/agents
     cp ~/interlink-protocol/tools/vscode-copilot/.github/agents/*.agent.md \
        /path/to/new-project/.github/agents/
     ```
     *(No `.github/copilot-instructions.md` needed — Copilot natively reads root `AGENTS.md`.)*

4. **Initialize Git:**
   ```bash
   cd /path/to/new-project
   git init
   ```

> **Adding to an existing project:** Copy selectively (`cp -i`) so you do not overwrite an existing `pyproject.toml`, `.gitignore`, or `AGENTS.md`. Tell the LLM to inspect the existing codebase before starting the interview in Step 2.

---

## Step 2: Run the LLM Architecture & Bootstrap Session

Do not fill template placeholders manually from scratch, and do not jump straight into application code. Run one focused 10–20 minute session to lock down architecture and populate the docs cleanly.

### How to Start
* **Universal (any tool — Antigravity, Copilot, Cline, OpenCode):** Open the project in **Plan / Review** mode, paste `~/interlink-protocol/prompts/bootstrap.md`, and append 5–10 lines describing your project idea, constraints, and non-goals.
* **Antigravity or VS Code Copilot shortcut:** Invoke `/bootstrap-project` followed by your 5–10 line project description.

### Session Flow
1. **Seed Dump:** State what the project does, who/what uses it, hard constraints (OS, runtime, budget, integrations), and explicit non-goals.
2. **Structured Interview (max 3 rounds):** Answer numbered questions (4–5 per round). Cut unnecessary abstractions and dependencies early.
3. **Blueprint Approval Gate:** Review proposed module boundaries, data flows, dependencies, and initial ADRs before permitting any file edits.
4. **Populate Docs (No App Code Yet):** Let the agent populate `AGENTS.md`, `docs/architecture.md`, stack configs (`pyproject.toml`), and approved `docs/adr/0001-*.md` files.
5. **Verify, Commit & Reset Context:**
   ```bash
   git diff
   uv sync
   git add .
   git commit -m "chore: initialize project architecture and agent rules"
   ```
   **Close the planning chat and open a fresh session** before writing application code so bootstrap chatter does not pollute coding context.

---

## Step 3: Post-Bootstrap Verification Checklist

Confirm before writing application code:

- [ ] **No leftover placeholders:** Run `grep -rn "\[e\.g\.\|\[module\]\|\[1-2" AGENTS.md docs/` and verify zero matches.
- [ ] **`AGENTS.md` stays lean:** Contains exact commands, stack, structure, boundaries, and Git workflow — no duplicated Ruff/Pyright rules and no speculative gotchas.
- [ ] **Toolchain works:** `uv sync`, `uv run ruff format --check .`, `uv run ruff check .`, `uv run pyright`, and `uv run pytest` run cleanly.
- [ ] **ADRs scoped properly:** Only significant trade-offs recorded in `docs/adr/0001-*.md`; `docs/adr/0000-template.md` remains untouched.
- [ ] **Antigravity rules valid (if used):** `.agents/rules/` has no nested folders (unless registered in `.agents/rules.json`) and every rule starts with valid snake_case YAML frontmatter (`trigger: always_on | model_decision | glob | manual`).
- [ ] **Copilot customizations discovered (if used):** In **Chat: Open Customizations** (Copilot harness), confirm `AGENTS.md`, `.github/instructions/*.instructions.md`, `sync-docs`, and `salviati`/`sagredo`/`simplicio` load with zero errors.

---

## Day-to-Day AI Development Workflow

### Multi-Step Features (3-Agent Loop: Salviati → Sagredo → Simplicio)
Select **Salviati** (via `/agents` or `agy --agent salviati` in Antigravity, or the Agent dropdown in VS Code Copilot Chat) for non-trivial features, refactors, or multi-file changes:
1. **Plan:** Salviati reads `AGENTS.md`, `docs/architecture.md`, and `docs/adr/`, then writes a YAGNI-scoped plan to `.agents/plan.md`.
2. **Approve:** Salviati stops at a mandatory approval gate — choose **Execute all steps**, **Execute step-by-step**, **Stop (plan only)**, or **Revise**.
3. **Implement & Audit Loop:** For each step, Salviati dispatches `sagredo` (coding + tests + `AGENTS.md` checks) and `simplicio` (strictly read-only QA & security audit), remediating rejections automatically (max 2 cycles before escalating to you).
4. **Review & Sync Docs:** Inspect `git diff`. If Salviati flags structural or architectural changes, explicitly approve running `/sync-docs`.

### Small Tasks & Standalone Audits
* **Ad-hoc fixes (≤3 files, no public contract change):** Select `sagredo` directly — it implements, verifies against `AGENTS.md`, and runs a `simplicio` audit pass.
* **Standalone code/diff review:** Select `simplicio` directly — strictly read-only inspection against `AGENTS.md`, `docs/architecture.md`, and accepted ADRs.
* **Earned gotchas only:** Add rules under `Gotchas / Non-obvious rules` in `AGENTS.md` only after an agent makes the same mistake twice.

---

## Required Security Settings (Local IDE)

Markdown rules are soft guardrails. Configure hard guardrails once in your IDE:

### Google Antigravity (`Settings → Permissions`)
1. **Terminal Execution Policy:** Set to `Request Review` (avoid `Always Proceed`).
2. **Sandbox Mode:** Enable terminal sandboxing with network access disabled by default.
3. **Secret Protection (Deny list):** Add `read_file(.env)`, `read_file(.env.local)`, and `read_file(.env.*)` to Global Deny rules (denying read also blocks write) and ensure `.env*` is in `.gitignore`.
4. **Workspace Isolation:** Set Outside-of-Folder File Access Policy to `Always Deny` or `Always Ask`.
5. **Browser Agent:** Review and trim the Browser URL allowlist before enabling browser tasks.

### VS Code Copilot Chat (`Settings`)
1. **Use the Copilot harness** (avoid the deprecated Local harness).
2. **Confirm `AGENTS.md` loading:** Ensure `chat.useAgentsMdFile` is enabled.
3. **Keep terminal approval on:** Do not enable unrestricted terminal auto-approval (`chat.tools.terminal.enableAutoApprove`); approve destructive or network commands manually.
4. **Keep nested subagents off:** Leave `chat.subagents.allowInvocationsFromSubagents` disabled (not needed — `sagredo` skips self-audit when orchestrated by `salviati`).
5. **Protect secrets:** Ensure `.env*` is in `.gitignore` and excluded from workspace indexing/context where possible.

---

## Core Operating Principles

* **Rules vs. Skills:** Standing invariants go in `AGENTS.md`, `.agents/rules/*.md`, or `.github/instructions/*.instructions.md`. Repeatable multi-step procedures go in `SKILL.md`.
* **YAGNI across planning, coding, and audit:** Build only what current requirements demand without speculative abstractions, while never compromising type safety, validation, error handling, or edge-case tests.
* **No linter duplication:** Never repeat formatting, import order, or static-analysis rules in Markdown if linters/typecheckers already enforce them.
* **Immutable ADRs:** Never edit the body of an accepted ADR; create a new ADR and update only the old ADR's `Status:` line to `Superseded by [NNNN](...)`.
* **Deterministic enforcement:** Run the exact verification commands from `AGENTS.md` in pre-commit hooks and CI so quality does not depend solely on prompt compliance.
