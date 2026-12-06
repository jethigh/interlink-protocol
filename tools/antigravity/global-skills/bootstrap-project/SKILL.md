---
name: bootstrap-project
description: Run a structured 4-phase architecture interview and populate project template files (AGENTS.md, docs/architecture.md, stack configs, and initial ADRs) before writing application code. Use when initializing a new project or onboarding an existing repository to the template structure.
---

# Bootstrap Project & Architecture Session

Initialize the current workspace's project documentation, rules, and stack configuration through a concise, approval-gated interview. Do NOT edit any files or write application code until Phase 4.

## Phase 1: Inspect Templates & Seed Input
1. Read `AGENTS.md`, `docs/architecture.md`, `docs/adr/0000-template.md`, and any stack config files in the repository root (such as `pyproject.toml`).
2. If the repository already contains source code, inspect its top-level structure and dependencies before asking questions.
3. Analyze the user's project description (or ask for a 5–10 line summary covering purpose, constraints, and non-goals if not yet provided).

## Phase 2: Focused Architecture Interview (Max 3 Rounds)
Identify missing requirements, silent assumptions, and architectural trade-offs.
- Ask at most 5 questions per round. Prefer structured choices (`ask_question` if available, otherwise numbered batches) with 2–3 concrete options and a clear recommendation per question.
- Cover:
  - Runtime model & entry points (CLI, web API, worker, library, scheduled job)
  - Core module boundaries and data/state ownership
  - Storage, external integrations, and failure behavior
  - Key invariants, security boundaries, and explicit non-goals
  - Exact install/dev/build/lint/typecheck/test commands and Git workflow
- Stop interviewing as soon as critical decisions are settled.

## Phase 3: Blueprint Approval Gate
Before modifying any files, present a concise blueprint containing:
1. System overview & explicit non-goals (3–5 lines)
2. Module boundary table (path, responsibility, state, allowed dependencies)
3. Core data flows & key invariants
4. Stack & dependency updates
5. Proposed initial ADRs (only for real architectural trade-offs — skip trivial choices)

Wait for explicit user approval or revisions before moving to Phase 4.

## Phase 4: Populate Project Files (Only After Approval)
Once approved:
1. Fill in `AGENTS.md`: replace all `[...]` placeholders, keep it concise, do not duplicate linter/formatter rules, and do not invent speculative "Gotchas".
2. Fill in `docs/architecture.md` with concrete module boundaries, flows, integrations, and invariants (keep under 150 lines).
3. Update stack config files (e.g., `pyproject.toml` project name, Python version, dependencies, Pyright mode).
4. Create `docs/adr/0001-*.md` (and additional approved ADRs) using `docs/adr/0000-template.md`. Never modify `0000-template.md`.
5. Do NOT write application source code unless explicitly requested.
6. Report the exact files modified or created and list remaining manual steps (`git diff`, `uv sync`, `git commit`, and starting a fresh chat session for implementation).
