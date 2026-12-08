# Google Antigravity Guide

Setup, daily usage, and security hardening for working with `AI_coding_templates` in **Google Antigravity**.

## What Is Included in This Overlay

```text
tools/antigravity/
├── README.md                                 # This guide (do not copy into target projects)
├── .agents/
│   └── rules/                                # Glob-scoped language/infra rules
│       ├── python.md                         # *.py, **/*.py, pyproject.toml
│       ├── bash.md                           # *.sh, **/*.sh, *.bash, **/*.bash
│       └── helm.md                           # Chart.yaml, values*.yaml, templates/**
├── global-skills/
│   └── bootstrap-project/
│       └── SKILL.md                          # Global /bootstrap-project skill
└── plugins/
    └── galileo-dialogo/                      # 3-agent plugin v2.1.0 (Salviati, Sagredo, Simplicio)
        ├── plugin.json
        ├── agents/{salviati,sagredo,simplicio}.md
        └── skills/{salviati,sagredo,simplicio}/SKILL.md
```

> Antigravity natively discovers root `AGENTS.md` and `base/.agents/skills/sync-docs/SKILL.md` from `base/`, so no duplicate copy of `sync-docs` is needed here.

---

## One-Time Workstation Setup

Run these steps once on your machine so `/bootstrap-project` and the 3-agent `galileo-dialogo` plugin work in every workspace without copying them into target repositories.

### 1. Install the Global Bootstrap Skill
```bash
mkdir -p ~/.gemini/config/skills/bootstrap-project
cp ~/AI_coding_templates/tools/antigravity/global-skills/bootstrap-project/SKILL.md \
   ~/.gemini/config/skills/bootstrap-project/SKILL.md
```

### 2. Validate & Install the `galileo-dialogo` Plugin
```bash
agy plugin validate --strict ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
agy plugin install ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
```

**Upgrading from an earlier version (e.g., v1.0.0 that included `galileo.md`):**
```bash
agy plugin uninstall galileo-dialogo
agy plugin install ~/AI_coding_templates/tools/antigravity/plugins/galileo-dialogo
```

**Verify installation:**
```bash
agy plugin list
agy agents
```

*Manual / workspace-scoped fallback (without `agy` CLI):* copy `plugins/galileo-dialogo` directly to `~/.gemini/config/plugins/galileo-dialogo/` (global) or `<project>/.agents/plugins/galileo-dialogo/` (single workspace only).

### 3. Optional — Install Language Rules Globally (Solo Projects)
If you want `python.md`, `bash.md`, and `helm.md` available across all your local projects automatically:
```bash
mkdir -p ~/.gemini/config/rules
cp ~/AI_coding_templates/tools/antigravity/.agents/rules/*.md ~/.gemini/config/rules/
```
> **Avoid double-loading:** Do **not** install the same rule file in both `~/.gemini/config/rules/` and a project's `.agents/rules/`. Antigravity loads both copies and wastes your 20,000-token always-on/global rule budget. Use global rules for solo workstations and per-project rules for shared team repos.

---

## Per-Project Setup

After copying `base/` and `stacks/<lang>/` (see root [README.md](../../README.md)), copy **only** the rule files matching your project's stack (skip this if you installed them globally above):

```bash
mkdir -p /path/to/new-project/.agents/rules
cp ~/AI_coding_templates/tools/antigravity/.agents/rules/python.md \
   /path/to/new-project/.agents/rules/
```

**Antigravity rule loader constraints to remember:**
- `.agents/rules/` is scanned **flatly** — nested subdirectories are silently ignored unless registered in `.agents/rules.json`.
- Every `.md` file in `.agents/rules/` must begin with valid snake_case YAML frontmatter (`trigger: always_on | model_decision | glob | manual`); invalid frontmatter causes silent discard.
- Never use `@[label](path)` inside `AGENTS.md` to reference skills or docs — it splices the entire file into every turn and burns the always-on token budget. Keep plain Markdown links.

---

## How to Use Agents & Skills in Antigravity

### Quick Reference

| Task | How to Trigger | Behavior |
|---|---|---|
| **Bootstrap a new project** | `/bootstrap-project` + 5–10 lines about your idea | Runs the 4-phase interview, populates `AGENTS.md`, `docs/architecture.md`, stack configs, and initial ADRs without writing app code. |
| **Multi-step feature / refactor** | `/agents` → select `salviati`, `agy --agent salviati`, or `/salviati <task>` | Writes `.agents/plan.md`, pauses at `ask_question` gate, authors approved bootstrap/architecture docs directly, and orchestrates `sagredo` + `simplicio` for code steps. |
| **Small fix (≤3 files)** | `/agents` → select `sagredo`, `agy --agent sagredo`, or `/sagredo <task>` | Implements code + tests, runs `AGENTS.md` verification commands, and runs `simplicio` audit loop. |
| **Standalone audit / review** | `/agents` → select `simplicio`, `agy --agent simplicio`, or `/simplicio <scope>` | Strictly read-only on source code; runs checks independently and writes verdict to `.agents/audit.md`. |
| **Sync architecture & ADRs** | `/sync-docs` (after reviewing `git diff`) | Runs Skip Gate; updates `docs/architecture.md` and creates `docs/adr/NNNN-*.md` only for structural changes or real trade-offs. |
| **Python / Bash / Helm rules** | Automatic (`trigger: glob`) | Loaded automatically when editing matching file types; no manual command needed. |

> **Why direct agent selection is preferred:** All three agents set `mainAgent: true`, so selecting them via `/agents` or `agy --agent <name>` enforces their exact `tools:` allowlist and `commandExecutionPolicy: sandbox` directly. The thin `/salviati`, `/sagredo`, and `/simplicio` skills are delegation-only wrappers (`invoke_subagent`) so they never bypass subagent permissions.

### Controlling `salviati` During Multi-Step Execution
1. **Plan & Approval Gate (`ask_question`):** Salviati writes `.agents/plan.md` and pauses with four interactive choices:
   - **Execute all steps** — runs `sagredo` → `simplicio` automatically across all steps.
   - **Execute step-by-step** — pauses via `ask_question` after each audited step.
   - **Stop here (plan only)** — leaves `.agents/plan.md` on disk for manual review.
   - **Revise plan** — updates `.agents/plan.md` with your feedback and re-presents the gate.
2. **Permission bubbling:** With `Request Review` enabled, shell commands requested by `sagredo` or `simplicio` bubble up to your prompt bar — press **`Ctrl+K`** for quick approval or **`Alt+J`** to jump into that subagent's view.
3. **Live inspection & steering:** Open **`/agents`** at any time to inspect active subagents, terminate a stuck subagent, or address one directly via `@<subagent-name>`.
4. **Context hygiene between steps:** On `STATUS: APPROVED`, Salviati checks off `- [x]` in `.agents/plan.md` and cleans up finished idle subagents via `manage_subagents` so each step starts clean. On `STATUS: REJECTED`, it wakes the idle `sagredo` subagent via `send_message` (max 2 cycles before escalating to you).

---

## Sample End-to-End Session

1. **Bootstrap (new chat):**
   ```text
   /bootstrap-project
   Build a local CLI tool in Python 3.12 that converts bank CSV exports into normalized Parquet files.
   Constraints: offline-only, runs on Linux, single SQLite state file for deduplication.
   Non-goals: web UI, cloud sync, multi-user auth.
   ```
   Approve the blueprint → verify `git diff` → `uv sync` → `git commit` → **close the chat**.
2. **Implement a feature (fresh chat with `salviati`):**
   Select `salviati` via `/agents`, describe the feature, review `.agents/plan.md`, choose **Execute step-by-step** or **Execute all steps**, and approve sandboxed commands as needed.
3. **Review & Sync Docs:**
   Inspect `git diff`. If Salviati flags structural or architectural changes, run `/sync-docs`, review the doc/ADR diff, and commit.

---

## Required Antigravity Security Settings (`Settings → Permissions`)

Markdown rules are soft guardrails. Configure these hard guardrails once in Antigravity:

1. **Terminal Execution Policy:** Set to `Request Review` (avoid `Always Proceed`).
2. **Sandbox Mode:** Enable terminal sandboxing with network access disabled by default.
3. **Secret Protection (Deny list):** Add `read_file(.env)`, `read_file(.env.local)`, and `read_file(.env.*)` to Global Deny rules (denying read also blocks write) and confirm `.env*` is in `.gitignore`.
4. **Workspace Isolation:** Set Outside-of-Folder File Access Policy to `Always Deny` or `Always Ask`.
5. **Browser Agent:** Review and trim the Browser URL allowlist before enabling browser tasks.
