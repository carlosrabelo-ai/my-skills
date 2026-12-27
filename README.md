# my-skills

Reusable agent skills for project layout, specs, and git workflows.

## Highlights

- Install public skills only into skill folders that already exist
- Detect a stack and apply one layout for Go, C++, Rust, Pascal, Python, or PlatformIO
- Keep Makefile, gitignore, and README conventions in one shared skill each
- Write a specs suite, review it, then implement the next task or the whole queue
- Suggest one Conventional Commits command (`git commit`) from the current diff
- Audit skill files and compare installed copies before syncing

## Table of Contents

- [Overview](#overview)
- [Skills](#skills)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Layout](#project-layout)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Overview

Skills in this repository are the source of truth. Edit them here, then install the public ones into destinations that already exist. Each skill is a guide the agent follows so the same layout, specs, and git habits show up in every project.

Names share a family prefix so related skills sort together: `git-*`, `skeleton-*`, `spec-*`, and the internal `skills-*`.

## Skills

`manual` skills run when you invoke them. `agent` skills load when the task matches.

### Git

| Skill | Mode | Description |
|-------|------|-------------|
| `git-commit-execute` | manual | Delegate diff analysis to `git-commit-suggest` and immediately execute the resulting `git add` + `git commit` commands (without pushing) |
| `git-commit-suggest` | manual | Analyze repository changes and produce `git add` + `git commit` commands using Conventional Commits |
| `github-repo-editor` | manual | Generate `gh repo edit` commands with auto-derived description and topics for a repository |

### Skeleton

| Skill | Mode | Description |
|-------|------|-------------|
| `skeleton-cpp` | agent | Standard C++ layout: root orchestrator + `projectname/` (`src/`, `tests/`, `lib/`), Makefile + `.make/` scripts, g++, Catch2. Creates from scratch or reorganizes existing projects. |
| `skeleton-deb` | agent | Standard Debian `.deb` packaging for compiled CLI binaries (`make deb`, binary in `/usr/bin`). |
| `skeleton-gitignore` | agent | Standard `.gitignore` structure: secrets, project-type (Go/C++/Rust/Pascal/Python/Node/PlatformIO/Ansible), editors, OS. Creates from scratch or updates existing files. |
| `skeleton-go` | agent | Standard Go layout: `go.mod` + Makefile + `.make/` at root; source in `projectname/` (`cmd/`, `internal/`, `pkg/`). Creates from scratch or reorganizes existing projects. |
| `skeleton-ins` | agent | Standard Windows NSIS installer for compiled CLI binaries (`make ins`, setup `.exe` in `dist/`). Cross-builds with `makensis` on Linux. |
| `skeleton-makefile` | agent | Standard Makefile structure: opening lines, self-documenting help, standard targets, `.make/` script delegation. Creates from scratch or updates existing files. |
| `skeleton-monorepo` | agent | Standard multi-language monorepo layout: component-level roots, root orchestrator Makefile, consistent naming. |
| `skeleton-pascal` | agent | Standard Pascal layout: root orchestrator + `projectname/` (`src/`, `tests/`), Makefile + `.make/` scripts, fpc, ptop. Creates from scratch or reorganizes existing projects. |
| `skeleton-platformio` | agent | Standard PlatformIO layout for ESP32/ESP8266: PlatformIO, `src/`, `.make/` scripts. |
| `skeleton-python` | agent | Standard Python project layout: flat root, `pyproject.toml`, `.venv`, single Makefile, `.make/` scripts. Creates from scratch or reorganizes existing projects. |
| `skeleton-readme` | agent | Standard README structure and bilingual sync: section order, Highlights format, Development section, README-PT.md translation. Creates from scratch or updates existing files. |
| `skeleton-rust` | agent | Standard Rust layout: root orchestrator + `projectname/` (`Cargo.toml`, `src/`, `tests/`), Makefile + `.make/` scripts, cargo, rustfmt, clippy. Creates from scratch or reorganizes existing projects. |
| `skeleton-scaffold` | agent | Central orchestrator (Apply Mode + read-only Contract Mode for `spec-*`): detects stack, chains language/platform layout, makefile, deb / ins (Go/C++/Rust/Pascal CLIs), gitignore, and readme; always adapts the directory structure and `.skeleton.yaml` where it is running. Detection matrix: [skeleton-scaffold/SKILL.md](skeleton-scaffold/SKILL.md) only (single source of truth). |

### Spec

| Skill | Mode | Description |
|-------|------|-------------|
| `spec-audit` | manual | Audit and fix a `specs/` suite in numeric order, enforcing **skeleton-scaffold** chain compliance, docs-last ordering, human checkpoints, atomic tasks, and INDEX/DAG parity. |
| `spec-implement-all` | manual | Repeat `spec-implement-next` using a deterministic queue scanner until every open task is drained (non-doc first, then docs), one commit per task. |
| `spec-implement-next` | manual | Implement the next unchecked spec task with full-context reading, task/spec completion gates, and one `git commit`. |
| `spec-rewrite` | manual | Rewrite an existing `specs/` suite from scratch around current code and tests (zero-delta, state-only), verify rebuild completeness, and run **spec-audit** automatically. |
| `spec-write` | manual | Generate or update a self-contained `specs/` suite (`INDEX.md`, `TEMPLATE.md`, `000-constitution.md`, and `001..NNN`) loading **skeleton-scaffold** (Contract Mode) and its stack chain from `TODO.md`, codebase, and tests. |

### Internal

These stay in `.agents/skills/` and are not copied to global destinations.

| Skill | Mode | Description |
|-------|------|-------------|
| `skills-audit` | manual | Audit SKILL.md files in this repo for structural compliance |
| `skills-sync` | manual | Copy all public skills from this repository to every configured global skills directory (see [Installation](#installation)) |
| `skills-sync-check` | manual | Compare source skills against existing destinations and report drift, including obsolete names still installed |

## Prerequisites

- At least one target skills directory (the sync script **never creates** missing destinations — create the folder first if needed):
  - CommandCode: `~/.commandcode/skills/`
  - Cursor: `~/.cursor/skills/` (for global [Agent Skills](https://cursor.com/docs/skills))
  - [Claude Code](https://docs.anthropic.com/en/docs/claude-code): `~/.claude/skills/`
  - Codex: `~/.codex/skills/`
  - OpenCode: `~/.config/opencode/skills/`
  - Gemini / Antigravity / Qwen: `~/.gemini/config/skills/`, `~/.qwen/skills/`
- **Note (Cursor):** do not install personal skills under `~/.cursor/skills-cursor/` — that path is reserved for Cursor-built-in skills.

## Installation

Clone the repository and run the sync skill to install all public skills:

```bash
git clone https://github.com/carlosrabelo-ai/my-skills
cd my-skills
```

Then run **skills-sync** from this repo (for example `/skills-sync`, or execute the bash block in `.agents/skills/skills-sync/SKILL.md`).

That copies every public skill (a root-level directory with `SKILL.md`) into each existing destination. It deletes obsolete names first, then replaces the current directories. Missing destinations are skipped.

To copy one skill by hand:

```bash
cp -r git-commit-suggest ~/.claude/skills/
cp -r git-commit-suggest ~/.cursor/skills/
```

## Usage

In Claude Code, invoke a manual skill with a slash command (for example `/git-commit-suggest`). In Cursor, invoke it from the Agent Skills UI or by naming it in the task.

Agent skills load when the task matches. **skeleton-scaffold** detects the stack. A specific **skeleton-\\*** applies when the task is already scoped to one layout. **spec-write**, **spec-rewrite**, **spec-audit**, **spec-implement-next**, and **spec-implement-all** run only when invoked.

## Project Layout

```
my-skills/
├── .agents/skills/          ← skills-audit, skills-sync, skills-sync-check
├── git-commit-execute/
├── git-commit-suggest/
├── github-repo-editor/
├── skeleton-cpp/
├── skeleton-deb/
├── skeleton-gitignore/
├── skeleton-go/
├── skeleton-makefile/
├── skeleton-monorepo/
├── skeleton-pascal/
├── skeleton-platformio/
├── skeleton-python/
├── skeleton-readme/
├── skeleton-rust/
├── skeleton-scaffold/
├── spec-audit/
├── spec-implement-all/
├── spec-implement-next/
├── spec-rewrite/
├── spec-write/
├── AGENTS.md
├── README.md
└── README-PT.md
```

Each public skill is one root directory. Its entry point is `SKILL.md`.

## Development

Edit skills only in this repository. Do not edit the copies under the global skill folders.

1. Add or change a skill directory. The directory name is the `name` in the frontmatter. Use a family prefix (`git-`, `skeleton-`, `spec-`, `skills-`).
2. For a new language or platform layout, add a detection row in `skeleton-scaffold/SKILL.md` and a row in [AGENTS.md](AGENTS.md).
3. Run **skills-audit**, then **skills-sync-check**.
4. Run **skills-sync** when the public skills should replace what is installed. That command also removes previous directory names listed as obsolete.

A manual skill needs `disable-model-invocation: true`. `description` stays within 1024 characters. Public `SKILL.md` files are English and do not name a specific agent runtime.

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/new-skill-name`
3. Add or update the skill following [Development](#development)
4. Commit using Conventional Commits: `git commit -m "feat: add new-skill-name skill"`
5. Push and open a Pull Request

## License

MIT
