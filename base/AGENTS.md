# Project Rules

## Commands
Run these exact commands from the repository root to verify work:
- Install: `uv sync`
- Dev: `[e.g., uv run ...]`
- Build: `[e.g., ...]`
- Format & Lint: `uv run ruff format --check . && uv run ruff check .`
- Typecheck: `uv run pyright`
- Test (all): `uv run pytest`
- Test (single file): `uv run pytest tests/path/to/test_file.py`

## Project & Stack
- **Purpose:** [1-2 sentences: what the project does]
- **Stack (with versions):** [e.g., Python 3.12, uv, pytest, ruff, pyright]
- **Structure:**
  - `src/[module]/` — [responsibility]
  - `tests/` — [mirrors `src/`]
  - `docs/architecture.md` — Module boundaries, data flow, external integrations
  - `docs/adr/` — Architectural Decision Records (immutable)

## Testing & Code Style
- **Test convention:** [e.g., pytest; mirror `src/` paths as `test_*.py`; shared fixtures in `tests/conftest.py`]
- **Canonical examples (follow these instead of inventing new patterns):**
  - [e.g., Core service & error handling: `src/app/services/example.py`]
  - [e.g., CLI / entry point: `src/app/cli.py`]
- **Gotchas / Non-obvious rules:**
  - [Add rules here ONLY after an agent makes the same mistake twice]

## Project Context & ADRs
Links below are not auto-loaded — read them explicitly when relevant:
- Read [docs/architecture.md](docs/architecture.md) before adding a new module, integration, or changing data flow.
- Check filenames in `docs/adr/` before altering core architecture, auth, storage, or dependencies; read matching ADRs.
- After a structural change, new integration, or significant trade-off, flag whether docs/ADRs may be out of date and offer to run the `sync-docs` skill ([.agents/skills/sync-docs/SKILL.md](.agents/skills/sync-docs/SKILL.md)) once the code diff is approved. Never edit past ADRs; supersede them instead.
- Do not document file trees, line-by-line summaries, or rules already enforced by linters/formatters.

## Git Workflow
- Branches: `[e.g., feat/<slug>, fix/<slug>, chore/<slug>]`
- Commits: `[e.g., Conventional Commits: feat(scope): short summary]`

## Boundaries & Verification
- **Plan first:** Before editing more than 3 files, changing public interfaces, or altering data models, present a concise plan and wait for approval.
- **Always do:** Run format check, lint, typecheck, and targeted tests after edits; keep diffs focused on the requested task; report the exact commands run and their actual outcomes.
- **Ask first:** Adding or upgrading dependencies, modifying DB migrations/schema, changing CI/CD workflows, running destructive shell commands, or contradicting an accepted ADR.
- **Never do:** Read, print, or commit secrets or `.env*` files; edit generated directories (`[e.g., src/generated/]`); skip, disable, or weaken failing tests or linter rules (`# noqa`, `# type: ignore`) without explicit approval.
