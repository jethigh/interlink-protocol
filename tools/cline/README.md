# Cline Guide (Planned)

> **Status:** Planned — this overlay is next in the roadmap.

## What Already Works Today
- **Shared rules (`base/AGENTS.md`):** Copy `base/` and `stacks/<lang>/` as documented in the root [README.md](../../README.md).
- **Bootstrap session:** Open the project in Cline's **Plan** mode and paste `prompts/bootstrap.md` followed by your 5–10 line project description.

## Planned Overlay Structure
- `.clinerules/` (or `.cline/rules/`) — language/infra rules matching `python`, `bash`, and `helm`
- `.cline/skills/` — `sync-docs` and global `bootstrap-project` skills
- `.cline/workflows/` — Plan/Act sequential workflows mirroring **Salviati** (Plan mode) → **Sagredo** (Act mode) → **Simplicio** (read-only audit via `.agents/plan.md` and `.agents/audit.md`)
