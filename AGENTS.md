# my-skills

Central repository for agent skills (Claude Code, Cursor Agent Skills, CommandCode, and other CLIs). All skills are developed and edited here, then synced via `/skills-sync` to modern global skill folders that already exist: `~/.commandcode/skills/`, `~/.cursor/skills/`, `~/.claude/skills/`, `~/.codex/skills/`, `~/.config/opencode/skills/`, `~/.gemini/config/skills/`, and `~/.qwen/skills/`. The sync script **never creates** destinations — it only syncs into folders that are already present.

## Rules

- **Conversations are always in Portuguese** — use Portuguese to discuss ideas, plan changes, and explain actions.
- **Never add a `## Changelog` section** to skill files — it wastes tokens.
- **All SKILL.md files must be written entirely in English.** These files only become real skills after being synced to the destination directories via `/skills-sync`. Until then, they are source files — write them as if they are already deployed.
- **Skill content must be agent- and version-agnostic.** In `*/SKILL.md`, avoid mentioning specific runtimes or destinations (for example “Cursor”, “Claude”, `~/.cursor/skills/`, `~/.claude/skills/`). If you need to refer to syncing, say “all destinations” and rely on `/skills-sync`.
- **Public skills collaborate via `## Related Skills`.** Cross-links must name other **public** skills only (never project-local `skills-audit` / `skills-sync` / `skills-sync-check`). Shared conventions (Make help, install paths, Conventional Commits types) live in one owner skill and are referenced, not forked.
- **Edit skills ONLY in this repository** (project-local trees: root `*/SKILL.md`, `.agents/skills/`). Never create, edit, delete, or “fix drift” under any **global** install path (`~/.commandcode/skills/`, `~/.cursor/skills/`, `~/.claude/skills/`, etc.).
- **Global paths are untouched unless `/skills-sync` is running.** The only allowed write to destinations is the `skills-sync` script itself, and only when the user explicitly invokes that skill. Do not run `/skills-sync` automatically; do not manually `cp`/`rm` into global folders as a shortcut.
- The `skills-sync` skill (in `.agents/skills/`) is exclusive to this project and is not copied to global directories as part of public sync.
- **Cursor:** do not author skills under `~/.cursor/skills-cursor/` — that directory is reserved for Cursor-built-in skills.

## Skill Inventory

**Project detection and which skeleton to run:** defined only in **[skeleton-scaffold/SKILL.md](skeleton-scaffold/SKILL.md)** — update that table when adding stacks; do not duplicate the matrix here.

Public skills (synced to all destinations via `/skills-sync`):

| Skill | Category | Mode | Shared |
|-------|----------|------|--------|
| git-commit-execute | git | manual | ✓ |
| git-commit-suggest | git | manual | ✓ |
| github-repo-editor | github | manual | ✓ |
| skeleton-cpp | project | agent | ✓ |
| skeleton-deb | tooling | agent | ✓ |
| skeleton-gitignore | git | agent | ✓ |
| skeleton-go | go | agent | ✓ |
| skeleton-ins | tooling | agent | ✓ |
| skeleton-makefile | tooling | agent | ✓ |
| skeleton-monorepo | project | agent | ✓ |
| skeleton-pascal | project | agent | ✓ |
| skeleton-platformio | project | agent | ✓ |
| skeleton-python | python | agent | ✓ |
| skeleton-readme | documentation | agent | ✓ |
| skeleton-rust | project | agent | ✓ |
| skeleton-scaffold | project | agent | ✓ |
| spec-audit | documentation | manual | ✓ |
| spec-implement-all | documentation | manual | ✓ |
| spec-implement-next | documentation | manual | ✓ |
| spec-rewrite | documentation | manual | ✓ |
| spec-write | documentation | manual | ✓ |

Internal skills (`.agents/skills/` — not synced globally):

| Skill | Purpose |
|-------|---------|
| skills-audit | Audit SKILL.md files in this repo for structural compliance |
| skills-sync | Copy public skills to all destination directories |
| skills-sync-check | Compare source skills against all destinations and report drift |

## Frontmatter Reference

Valid values for SKILL.md frontmatter:

- `mode`: `agent` (LLM runs the skill) or `manual` (explicitly invoked)
- `category`: `git` · `go` · `python` · `tooling` · `documentation` · `project` · `github` · `meta`
- `shared`: `true` (synced to global dirs) or `false` (project-only)
- **`disable-model-invocation`** (Cursor): set `true` when `mode: manual`; **omit** when `mode: agent` so Cursor can auto-load the skill from context
- `description`: must be **≤ 1024 characters** (Cursor limit)
