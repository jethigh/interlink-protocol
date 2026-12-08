![Interlink Protocol](assets/logo.svg)

# Interlink Protocol

Reusable project initialization templates, a universal 4-phase LLM bootstrap workflow, and a 3-agent development loop (**Salviati → Sagredo → Simplicio**) for controlled, spec-driven development with AI coding tools.

All tools live in **this single repository on `main`** using modular overlays (`base/` + `stacks/` + `tools/<tool>/`) rather than separate branches per tool — shared rules, ADRs, and stack configs have one source of truth, and you can combine multiple tool overlays in the same project.

---

## Repository Structure

```text
.
├── README.md                                 # Overview, shared workflow, and principles (this file)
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
    ├── antigravity/                          # See tools/antigravity/README.md
    ├── vscode-copilot/                       # See tools/vscode-copilot/README.md
    ├── opencode/                             # See tools/opencode/README.md
    └── cline/                                # See tools/cline/README.md (Planned)
```

---

## Supported Tools & Guides

Each environment has its own dedicated handbook covering one-time setup, per-project overlay files, how to invoke agents and skills, verification, and security settings:

| Tool | Shared Base (`AGENTS.md` + `docs/`) | 3-Agent Workflow | Bootstrap Shortcut | Status | Guide |
|---|---|---|---|---|---|
| **Google Antigravity** | Native (`AGENTS.md`, `.agents/skills/sync-docs`) | `galileo-dialogo` plugin (`Salviati` → `Sagredo` + `Simplicio`) | `/bootstrap-project` | Ready | [tools/antigravity/README.md](tools/antigravity/README.md) |
| **VS Code Copilot Chat** | Native (`AGENTS.md`) + `.github/skills/sync-docs` | Copilot harness subagents (`Salviati` → `Sagredo` + `Simplicio`) | `/bootstrap-project` | Ready | [tools/vscode-copilot/README.md](tools/vscode-copilot/README.md) |
| **OpenCode (V2)** | Native (`AGENTS.md`, `.agents/skills/sync-docs`) | V2 agents & background subagents (`salviati` → `sagredo` + `simplicio`) | `/bootstrap-project` | Ready | [tools/opencode/README.md](tools/opencode/README.md) |
| **Cline** | Native (`AGENTS.md`) | Planned | `prompts/bootstrap.md` (Plan mode) | Planned | [tools/cline/README.md](tools/cline/README.md) |

---

## Quick Start: Initialize a New Project

Assuming this repository is cloned at `~/AI_coding_templates` and your target project is `/path/to/new-project`:

1. **Copy the shared base:**
   ```bash
   mkdir -p /path/to/new-project/src /path/to/new-project/tests
   cp -r ~/AI_coding_templates/base/. /path/to/new-project/
   ```

2. **Apply a language stack (example: Python):**
   ```bash
   cp ~/AI_coding_templates/stacks/python/pyproject.toml /path/to/new-project/
   ```

3. **Apply your tool overlay:**
   Follow the per-project copy instructions in your tool's guide ([Antigravity](tools/antigravity/README.md), [VS Code Copilot](tools/vscode-copilot/README.md), or [OpenCode](tools/opencode/README.md)). Do **not** blindly run `cp -r tools/<tool>/.` — that would copy the tool's `README.md` and `global-skills/` into your project.

4. **Initialize Git:**
   ```bash
   cd /path/to/new-project
   git init
   ```

> **Adding to an existing project:** Copy selectively (`cp -i`) so you do not overwrite an existing `pyproject.toml`, `.gitignore`, or `AGENTS.md`. Tell the LLM to inspect the existing codebase before starting the bootstrap interview below.

---

## Universal Bootstrap Session (10–20 min)

Do not fill placeholders manually from scratch, and do not jump straight into application code. Run one focused planning session first:

* **Any tool:** Open the project in Plan / Review mode, paste `~/AI_coding_templates/prompts/bootstrap.md`, and append 5–10 lines describing your project idea, constraints, and explicit non-goals.
* **Antigravity, VS Code Copilot, or OpenCode V2:** Invoke `/bootstrap-project` (after completing the one-time setup in your tool's README) followed by your 5–10 line project description.

### 4-Phase Flow
1. **Seed Dump:** Describe what the project does, who/what uses it, hard constraints (OS, runtime, budget, integrations), and explicit non-goals.
2. **Structured Interview (max 3 rounds):** Answer numbered questions (up to 5 per round). Cut unnecessary abstractions and dependencies early.
3. **Blueprint Approval Gate:** Review proposed module boundaries, data flows, dependencies, and initial ADRs before permitting any file edits.
4. **Populate Docs (No App Code Yet):** Let the agent populate `AGENTS.md`, `docs/architecture.md`, stack configs (`pyproject.toml`), and approved `docs/adr/0001-*.md` files.

### Verify, Commit & Reset Context
```bash
git diff
uv sync
git add .
git commit -m "chore: initialize project architecture and agent rules"
```
**Close the planning chat and open a fresh session** before writing application code so bootstrap chatter does not pollute implementation context.

### Post-Bootstrap Checklist
- [ ] **No leftover placeholders:** `grep -rn "\[e\.g\.\|\[module\]\|\[1-2" AGENTS.md docs/` returns zero matches.
- [ ] **`AGENTS.md` stays lean:** Exact commands, stack, structure, boundaries, and Git workflow — no duplicated Ruff/Pyright rules and no speculative gotchas.
- [ ] **Toolchain works:** `uv sync`, `uv run ruff format --check .`, `uv run ruff check .`, `uv run pyright`, and `uv run pytest` run cleanly.
- [ ] **ADRs scoped properly:** Only significant trade-offs recorded in `docs/adr/0001-*.md`; `docs/adr/0000-template.md` remains untouched.

---

## Shared Agents & Skills Model

All supported environments share the same roles, scratchpad contracts (`.agents/plan.md`, `.agents/audit.md` — both gitignored), and skills:

| Situation | Role / Skill | What It Does |
|---|---|---|
| **Initialize a new project** | `bootstrap-project` skill | Runs the 4-phase architecture interview and populates `AGENTS.md`, `docs/architecture.md`, stack configs, and initial ADRs without writing app code. |
| **Multi-step feature, refactor, >3 files, or contract change** | `salviati` agent | Reads `AGENTS.md` and `docs/`, writes a YAGNI plan to `.agents/plan.md`, **stops for your approval**, authors approved bootstrap/architecture docs directly, and orchestrates `sagredo` + `simplicio` for code steps. |
| **Small fix / ad-hoc task (≤3 files, no public contract change)** | `sagredo` agent | Implements typed code and unit/regression tests, runs `AGENTS.md` verification commands, and runs a `simplicio` audit loop (max 2 cycles). |
| **Standalone code or security audit** | `simplicio` agent | Strictly read-only. Verifies code/diff against `.agents/plan.md`, `AGENTS.md`, `docs/architecture.md`, and ADRs; returns `STATUS: APPROVED` or `STATUS: REJECTED`. |
| **After approving a diff with structural / ADR changes** | `sync-docs` skill | Inspects `git diff`; skips routine changes (Skip Gate), otherwise updates `docs/architecture.md` (<150 lines) and drafts a new ADR in `docs/adr/`. |
| **Editing Python, Bash, or Helm files** | Language rules / skills | Loaded automatically by each tool (glob rules in Antigravity/Copilot, on-demand skills in OpenCode V2). |

For exact invocation commands, shortcuts, and security configuration, open your environment's guide:
- [Google Antigravity Guide](tools/antigravity/README.md)
- [VS Code Copilot Chat Guide](tools/vscode-copilot/README.md)
- [OpenCode V2 Guide](tools/opencode/README.md)
- [Cline Guide (Planned)](tools/cline/README.md)

---

## Core Operating Principles

* **Rules vs. Skills:** Standing invariants go in `AGENTS.md` and language rules/instructions. Repeatable multi-step procedures go in `SKILL.md`.
* **YAGNI across planning, coding, and audit:** Build only what current requirements demand without speculative abstractions, while never compromising type safety, validation, error handling, or edge-case tests.
* **No linter duplication:** Never repeat formatting, import order, or static-analysis rules in Markdown if Ruff, Pyright, ShellCheck, or `helm lint` already enforce them.
* **Earned gotchas only:** Add rules under `Gotchas / Non-obvious rules` in `AGENTS.md` only after an agent repeats the same mistake twice.
* **Immutable ADRs:** Never edit the body of an accepted ADR; create a new ADR and update only the old ADR's `Status:` line to `Superseded by [NNNN](...)`.
* **Strict control over docs:** Agents flag structural drift after coding and offer to run `sync-docs` only after you inspect `git diff`.
* **Deterministic enforcement:** Run the exact verification commands from `AGENTS.md` in pre-commit hooks and CI so compliance does not rely solely on prompt adherence.
