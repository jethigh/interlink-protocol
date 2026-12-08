# OpenCode V2 Guide

Setup, daily usage, and security hardening for working with `AI_coding_templates` in **OpenCode V2** (`v2.x` native ordered `permissions` schema and background subagents).

## What Is Included in This Overlay

```text
tools/opencode/
├── README.md                                 # This guide (do not copy into target projects)
├── .opencode/
│   ├── agents/                               # V2 agents (`description`, `mode`, `permissions`)
│   │   ├── salviati.md                       # mode: primary (plan/audit + approved docs/templates, shell: deny)
│   │   ├── sagredo.md                        # mode: all (edit blocked on plan/audit, shell inherited)
│   │   └── simplicio.md                      # mode: all (edit: deny, subagent: deny, shell inherited)
│   └── skills/                               # On-demand language/infra skills (`opencode/slash: false`)
│       ├── python-guidelines/SKILL.md
│       ├── bash-guidelines/SKILL.md
│       └── helm-guidelines/SKILL.md
└── global-skills/
    └── bootstrap-project/
        └── SKILL.md                          # Global /bootstrap-project (`autoinvoke: false`, `slash: true`)
```

### Key OpenCode V2 Design Choices
* **No project `opencode.jsonc`:** Shipping a project-level `opencode.jsonc` risks shadowing personal global `shell`/`providers` settings or silently merging with an existing `opencode.json`. Instead, `.env*` read denials live directly inside each agent's `permissions` array, and `sagredo` / `simplicio` inherit your global `shell` policy (or OpenCode's default `allow`).
* **Language guidelines as skills (not `instructions`):** OpenCode V2's config `instructions` field is accepted by the schema but **not loaded yet**. Placing Python, Bash, and Helm rules in `.opencode/skills/*-guidelines/SKILL.md` with `metadata: opencode/slash: false` keeps the `/` command menu uncluttered while allowing models to load them on demand via the `skill` tool.
* **Zero duplication for `sync-docs`:** OpenCode V2 natively discovers `.agents/skills/` in the project root, so it loads `base/.agents/skills/sync-docs/SKILL.md` automatically.

---

## One-Time Workstation Setup

### 1. Install the Global Bootstrap Skill
```bash
mkdir -p ~/.config/opencode/skills/bootstrap-project
cp ~/AI_coding_templates/tools/opencode/global-skills/bootstrap-project/SKILL.md \
   ~/.config/opencode/skills/bootstrap-project/SKILL.md
```

### 2. Install the 3 Custom Agents Globally (Recommended for Solo Workstations)
```bash
mkdir -p ~/.config/opencode/agents
cp ~/AI_coding_templates/tools/opencode/.opencode/agents/*.md ~/.config/opencode/agents/
```

### 3. Optional — Install Language Skills Globally (Solo Projects)
```bash
mkdir -p ~/.config/opencode/skills
cp -r ~/AI_coding_templates/tools/opencode/.opencode/skills/* ~/.config/opencode/skills/
```

### 4. Verify Discovery
Start `opencode` in a project directory:
- Press **`Tab`** or run **`/agents`** — confirm `salviati`, `sagredo`, and `simplicio` appear.
- Type **`/`** — confirm `/bootstrap-project` and `/sync-docs` appear (and that `*-guidelines` skills stay hidden from the `/` menu).

---

## Per-Project Setup

After copying `base/` and `stacks/<lang>/` (see root [README.md](../../README.md)):

- **If you completed the global setup above:** no extra OpenCode files need to be copied into the project. OpenCode V2 reads `AGENTS.md` and `.agents/skills/sync-docs/SKILL.md` natively.
- **For shared team repositories (per-project install):** copy only the language skills matching your stack plus the 3 agents:
  ```bash
  mkdir -p /path/to/new-project/.opencode/skills \
           /path/to/new-project/.opencode/agents

  cp -r ~/AI_coding_templates/tools/opencode/.opencode/skills/python-guidelines \
     /path/to/new-project/.opencode/skills/
  cp ~/AI_coding_templates/tools/opencode/.opencode/agents/*.md \
     /path/to/new-project/.opencode/agents/
  ```

---

## How to Use Agents & Skills in OpenCode V2

### Quick Reference

| Task | How to Trigger | Behavior |
|---|---|---|
| **Bootstrap a new project** | Run on **`salviati`** via `/bootstrap-project` (or `Ctrl+P` → Skills) + 5–10 lines | Manual-only (`opencode/autoinvoke: false`, `opencode/slash: true`). Salviati runs the 4-phase interview and directly populates approved docs/templates without writing app code. |
| **Multi-step feature / refactor** | Switch primary agent to **`salviati`** (`Tab` or `/agents`) | Writes `.agents/plan.md` and stops its turn for approval, then dispatches background `sagredo` and `simplicio` subagents per step. |
| **Small fix (≤3 files)** | Switch to **`sagredo`** (`Tab` or `/agents`) | Implements code + tests, loads matching `*-guidelines` skills, runs `AGENTS.md` checks, and invokes `simplicio`. |
| **Standalone audit / review** | Switch to **`simplicio`** (`Tab` or `/agents`) | Strictly read-only (`edit: deny`, `subagent: deny`). Runs verification commands and returns `STATUS: APPROVED` or `STATUS: REJECTED`. |
| **Sync architecture & ADRs** | Run on **`salviati`** via `/sync-docs` (after reviewing `git diff`) | Loaded natively from `.agents/skills/sync-docs/SKILL.md`. Salviati updates `docs/architecture.md` and creates ADRs only for structural changes or real trade-offs. |
| **Python / Bash / Helm rules** | Automatic via `skill` tool (or say *"load skill python-guidelines"*) | Hidden from `/` menu (`opencode/slash: false`), loaded on demand when editing matching files. |

### How the `salviati` Loop Works in OpenCode V2
1. **Plan & Turn-Stop Gate:** `salviati` writes `.agents/plan.md` and ends its turn, asking you to choose **Execute all steps**, **Execute step-by-step**, **Stop here (plan only)**, or **Revise plan**.
2. **Hand-Edit Friendly:** Edit `.agents/plan.md` on disk if needed before replying — `salviati` re-reads it before launching any subagent.
3. **Background Subagents (`v2.3.0+`):** `salviati` launches `sagredo` and `simplicio` in isolated background child sessions using each agent's own `permissions` array, waits for their final idle reports, writes Simplicio's verdict to `.agents/audit.md`, and checks off `- [x]` in `.agents/plan.md` once `STATUS: APPROVED`. On `STATUS: REJECTED`, it re-launches `sagredo` with the exact audit findings (max 2 cycles before escalating to you).

---

## Sample End-to-End Session

1. **Bootstrap (new session):**
   Run `opencode` → invoke `/bootstrap-project` + your 5–10 line project idea → approve the blueprint → verify `git diff` → `uv sync` → `git commit` → **start a fresh session**.
2. **Implement a feature:**
   Press `Tab` (or `/agents`) to switch to **`salviati`** → describe the task → review `.agents/plan.md` → reply `Execute step-by-step` or `Execute all steps`.
3. **Review & Sync Docs:**
   Inspect `git diff`. If `salviati` flags structural changes, run `/sync-docs`, review the updated docs/ADRs, and commit.

---

## Security & Permission Architecture (OpenCode V2)

1. **Never mix V1 and V2 schemas:** All agents here use V2's ordered `permissions` array (`action`, `resource`, `effect` — last matching rule wins) with V2 action names (`edit`, `shell`, `subagent`, `read`, `skill`). Do not copy legacy V1 `permission` objects (`bash`, `task`) into V2 configs.
2. **Hard-denied secrets & read-only boundaries:**
   - All three agents (`salviati`, `sagredo`, `simplicio`) deny `read` on `**/.env` and `**/.env.*` (allowing only `**/.env.example`) — `effect: deny` survives even `--auto` mode.
   - `salviati` denies `shell` (`*`) and denies `edit` on all application code/tests; `edit` is allowed only on `.agents/plan.md`, `.agents/audit.md`, `AGENTS.md`, `docs/architecture.md`, and `docs/adr/*.md` (with `docs/adr/0000-template.md` explicitly denied and `pyproject.toml` gated by `ask`).
   - `simplicio` denies all `edit` (`*`) and all `subagent` (`*`).
3. **Shell inheritance:** `sagredo` and `simplicio` intentionally omit a `shell` rule so they inherit OpenCode's default (`allow`) or whatever `shell` rules you set in your personal `~/.config/opencode/opencode.json(c)`. If you work on untrusted repositories, add `{ "action": "shell", "resource": "*", "effect": "ask" }` to your global config.
4. **Verify after OpenCode upgrades:** Confirm `simplicio` is blocked from editing files and `.env` reads are denied whenever you upgrade OpenCode.
