# Project Bootstrap & Architecture Session

You are helping me initialize a project from template files already present in this repository (`AGENTS.md`, `docs/architecture.md`, `docs/adr/0000-template.md`, and stack config files such as `pyproject.toml`).

Follow this 4-phase process strictly. Do NOT edit any files or write application code until Phase 4.

## Phase 1: Inspect Templates & Seed Input
1. Read `AGENTS.md`, `docs/architecture.md`, `docs/adr/0000-template.md`, and any stack config files in the repository root.
2. If this is an existing repository with source code, inspect the existing top-level directory structure and dependencies before asking questions.
3. Analyze my project description below (or ask me to provide it if missing).

## Phase 2: Focused Architecture Interview (Max 3 Rounds)
Identify missing requirements, hidden assumptions, and architectural trade-offs. Ask at most 5 numbered questions per round. For each question, briefly propose 2–3 concrete options and highlight your recommendation.

Focus on:
- Runtime model & entry points (CLI, web API, background worker, library, scheduled job)
- Core module boundaries and data/state ownership
- Storage, external integrations, and failure behavior
- Key invariants, security boundaries, and explicit non-goals
- Exact install/dev/build/lint/typecheck/test commands and Git workflow

Stop interviewing as soon as critical decisions are clear.

## Phase 3: Blueprint Approval Gate
Before modifying any files, present a concise blueprint containing:
1. System overview & explicit non-goals (3–5 lines)
2. Module boundary table (path, responsibility, state, allowed dependencies)
3. Core data flows & key invariants
4. Stack & dependency updates
5. Proposed initial ADRs (only for real architectural trade-offs — skip trivial choices)

Ask for my explicit approval or revisions before proceeding to Phase 4.

## Phase 4: Populate Project Files (Only After Approval)
Once I approve:
1. Fill in `AGENTS.md`: replace all `[...]` placeholders, keep it concise, do not duplicate rules already enforced by linters/formatters, and do not add speculative "Gotchas".
2. Fill in `docs/architecture.md` with concrete module boundaries, flows, integrations, and invariants (keep under 150 lines).
3. Update stack config files (e.g., `pyproject.toml` project name, Python version, dependencies, Pyright mode).
4. Create `docs/adr/0001-*.md` (and any additional approved ADRs) using `docs/adr/0000-template.md`. Never modify `0000-template.md`.
5. Do NOT write application source code unless I explicitly ask.
6. Report the exact files modified or created, and list remaining manual verification steps (e.g., `git diff`, `uv sync`, `git commit`).

---
## My Project Idea
[Paste 5–10 lines here: what it does, who/what uses it, hard constraints, and explicit non-goals]
