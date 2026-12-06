# AI Coding Templates

Reusable project initialization templates, a universal LLM bootstrap workflow, and a 3-agent orchestration plugin for controlled, spec-driven development with AI coding agents.

## Repository Structure

```text
.
├── README.md
├── prompts/
│   └── bootstrap.md                          # Universal 4-phase LLM architecture & doc-filling prompt
├── base/
│   ├── AGENTS.md                             # Core always-on project rules (tool-agnostic)
│   ├── .gitignore                            # Baseline ignores (.env*, .venv, caches, agent scratchpads)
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
    ├── vscode-copilot/                       # Planned
    ├── cline/                                # Planned
    └── opencode/                             # Planned
```

## Tool Support Matrix

| Tool | Shared Base (`AGENTS.md` + `docs/` + `sync-docs`) | Tool Overlay | Bootstrap Workflow | Status |
|---|---|---|---|---|
| **Google Antigravity** | Yes | `.agents/rules/`, `global-skills/`, `galileo-dialogo` plugin | `prompts/bootstrap.md` or `/bootstrap-project` | Ready |
| **VS Code Copilot** | Yes | Planned | `prompts/bootstrap.md` | Planned |
| **Cline** | Yes | Planned | `prompts/bootstrap.md` (Plan mode) | Planned |
| **OpenCode** | Yes | Planned | `prompts/bootstrap.md` (Plan agent) | Planned |

---

## One-Time Setup (Google Antigravity)

### 1. Install the Global Bootstrap Skill
Run once on your workstation to enable `/bootstrap-project` in any future workspace without copying prompt files into target repos:

```bash
mkdir -p ~/.gemini/config/skills/bootstrap-project
cp ~/AI_coding_templates/tools/antigravity/global-skills/bootstrap-project/SKILL.md \
   ~/.gemini/config/skills/bootstrap-project/SKILL.md
```

### 2. Validate & Install the `galileo-dialogo` Plugin
Install the 3-agent plugin (`salviati`, `sagredo`, `simplicio`) globally so it is available across all workspaces:

```bash
agy plugin validate --strict ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
agy plugin install ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
```

* **Upgrading from an older version (e.g., v1.0.0):** Uninstall the previous copy first so removed files (such as `agents/galileo.md` and `skills/galileo/`) do not remain behind:
  ```bash
  agy plugin uninstall galileo-dialogo
  agy plugin install ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
  ```
* **Verify installation:** Confirm the plugin and all 3 bundled agents are discovered cleanly:
  ```bash
  agy plugin list
  agy agents
  ```
* **Manual fallback or workspace-scoped install (without `agy` CLI):** Copy the plugin folder directly to `~/.gemini/config/plugins/galileo-dialogo/` (global) or `<project>/.agents/plugins/galileo-dialogo/` (single workspace only).

### 3. Optional — Global Language Rules (Solo Projects)
If you prefer `python.md`, `bash.md`, and `helm.md` active across all workspaces automatically, copy them once into `~/.gemini/config/rules/`:

```bash
mkdir -p ~/.gemini/config/rules
cp ~/AI_coding_templates/tools/antigravity/.agents/rules/*.md ~/.gemini/config/rules/
```

> Do **not** install the same rule file in both `~/.gemini/config/rules/` and a project's `.agents/rules/` — Antigravity loads both and wastes context tokens. Use per-project rules for shared/team repos and global rules for solo workstations.

---

## Step 1: Initialize a New Project

Assuming this repository is cloned at `~/AI_coding_templates` and your target project is `/path/to/new-project`:

1. **Create the project directory and copy the shared base:**
   ```bash
   mkdir -p /path/to/new-project/src /path/to/new-project/tests
   cp -r ~/AI_coding_templates/base/. /path/to/new-project/
   ```

2. **Apply a language stack (example: Python):**
   ```bash
   cp ~/AI_coding_templates/stacks/python/pyproject.toml /path/to/new-project/
   ```

3. **Apply per-project Antigravity rules (skip if using global rules above):**
   Copy only the rule files matching your project's stack:
   ```bash
   mkdir -p /path/to/new-project/.agents/rules
   cp ~/AI_coding_templates/tools/antigravity/.agents/rules/python.md \
      /path/to/new-project/.agents/rules/
   ```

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
* **Universal (any tool — Antigravity, Copilot, Cline, OpenCode):** Open the project in **Plan / Review** mode, paste `~/AI_coding_templates/prompts/bootstrap.md`, and append 5–10 lines describing your project idea, constraints, and non-goals.
* **Google Antigravity shortcut:** Invoke `/bootstrap-project` followed by your 5–10 line project description.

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
- [ ] **Antigravity rules valid:** `.agents/rules/` has no nested folders (unless registered in `.agents/rules.json`) and every rule starts with valid snake_case YAML frontmatter (`trigger: always_on | model_decision | glob | manual`).

---

## Day-to-Day AI Development Workflow

* **Structured feature / refactor (`galileo-dialogo`):**
  1. Select **Salviati** (`/agents` → `salviati` or `/salviati`) to research the codebase and write `.agents/plan.md`.
  2. Review the plan at the mandatory approval gate and choose **Execute all steps**, **Execute step-by-step**, **Stop (plan only)**, or **Revise**.
  3. Once approved, Salviati orchestrates **Sagredo** (implementation + `AGENTS.md` verification) and **Simplicio** (read-only QA/security audit) per step until `STATUS: APPROVED`.
* **Small ad-hoc fixes:** Select **Sagredo** directly (for changes ≤3 files that do not alter public interfaces or schemas); Sagredo implements, verifies, and runs a Simplicio audit.
* **Standalone code/security review:** Select **Simplicio** directly to audit the current working tree or `git diff` into `.agents/audit.md`.
* **After structural changes (Strict Control):** Review `git diff`, then approve running the `sync-docs` skill (`/sync-docs` or `.agents/skills/sync-docs/SKILL.md`) to update `docs/architecture.md` and draft any needed ADRs.
* **Earned gotchas only:** Add rules under `Gotchas / Non-obvious rules` in `AGENTS.md` only after an agent makes the same mistake twice.

---

## Required Antigravity Security Settings (Local IDE)

Markdown rules are soft guardrails. Configure these hard guardrails once in **Antigravity Settings → Permissions**:

1. **Terminal Execution Policy:** Set to `Request Review` (avoid `Always Proceed`).
2. **Sandbox Mode:** Enable terminal sandboxing with network access disabled by default.
3. **Secret Protection (Deny list):** Add `read_file(.env)`, `read_file(.env.local)`, and `read_file(.env.*)` to Global Deny rules (denying read also blocks write) and ensure `.env*` is in `.gitignore`.
4. **Workspace Isolation:** Set Outside-of-Folder File Access Policy to `Always Deny` or `Always Ask`.
5. **Browser Agent:** Review and trim the Browser URL allowlist before enabling browser tasks.

---

## Core Operating Principles

* **YAGNI by default:** Build the simplest solution that meets current requirements and architectural invariants; never skip type safety, validation, error handling, or edge-case tests in the name of simplicity.
* **Rules vs. Skills:** Standing invariants go in `AGENTS.md` or `.agents/rules/*.md`. Repeatable multi-step procedures go in `SKILL.md`.
* **No linter duplication:** Never repeat formatting, import order, or static-analysis rules in Markdown if linters/typecheckers already enforce them.
* **Immutable ADRs:** Never edit the body of an accepted ADR; create a new ADR and update only the old ADR's `Status:` line to `Superseded by [NNNN](...)`.
* **Deterministic enforcement:** Run the exact verification commands from `AGENTS.md` in pre-commit hooks and CI so quality does not depend solely on prompt compliance.