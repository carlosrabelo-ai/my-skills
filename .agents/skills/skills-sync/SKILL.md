---
name: skills-sync
description: Copies all skills from the current project to modern global skill directories (~/.agents/skills/, ~/.cursor/skills/, ~/.claude/skills/, ~/.codex/skills/, ~/.config/opencode/skills/, ~/.gemini/config/skills/, ~/.qwen/skills/), excluding itself. Syncs only into destinations that already exist — never creates them. Run this whenever skills are added or updated in the project.
disable-model-invocation: true
mode: manual
category: meta
shared: false
---

# Sync Skills

Execute the bash block in `## Execute` immediately. Do not ask for confirmation, do not summarize the plan — just run it and report the results.

Copy all public skills from this project to every **existing** global destination listed below. Destinations that do not already exist are skipped. **Never create** destination directories — sync only where the tool’s skills folder is already present.

## What Gets Synced

Only **public skills** — every root-level directory that contains a `SKILL.md` (discovered dynamically by the script; do not maintain a hardcoded list). As of the last inventory refresh:

```
git-commit-execute/      git-commit-suggest/      github-repo-editor/
skeleton-cpp/            skeleton-deb/            skeleton-gitignore/
skeleton-go/             skeleton-makefile/       skeleton-monorepo/
skeleton-pascal/         skeleton-platformio/     skeleton-python/
skeleton-readme/         skeleton-rust/           skeleton-scaffold/
spec-audit/              spec-implement-all/      spec-implement-next/
spec-rewrite/            spec-write/
```

## What Is NOT Synced

| Path | Reason |
|------|--------|
| `.agents/skills/skills-audit` | Internal — only useful inside this repo |
| `.agents/skills/skills-sync-check` | Internal — only useful inside this repo |
| `.agents/skills/skills-sync` | This skill itself — project-local |
| `.claude/skills/*` (if present) | Internal mirrors — not copied by this script |
| `.claude/agents/` | Project-local infrastructure |
| `.claude/commands/` | Project-local infrastructure |

## Destinations

Modern global skill folders. Sync runs **only if the directory already exists**:

| Destination | Tool |
|-------------|------|
| `~/.agents/skills/` | Agent Skills standard (Cursor, Gemini, OpenCode, …) |
| `~/.cursor/skills/` | Cursor |
| `~/.claude/skills/` | Claude Code |
| `~/.codex/skills/` | Codex |
| `~/.config/opencode/skills/` | OpenCode |
| `~/.gemini/config/skills/` | Gemini CLI / Antigravity |
| `~/.qwen/skills/` | Qwen |

## Obsolete Skills

Renamed and retired public skills are deleted from every existing destination **before** the current skills are copied. The only removal list is the `OBSOLETE` array in `## Execute`. Whenever a public skill is renamed, add the previous directory name there.

The copy step then deletes and replaces each current public skill directory, so the new name is what remains. Directories that are not in `OBSOLETE` and are not a current public skill are left untouched.

## Steps

1. Determine the project root: `git rev-parse --show-toplevel` from this skill’s directory or the current working directory.
2. Determine the destinations listed above.
3. For each destination, check if the directory already exists — skip it if not. Do **not** create any destination.
4. Remove every `OBSOLETE` directory from existing destinations. This is what drops the previous name after a rename.
5. For each root-level directory that contains a `SKILL.md` (excluding `skills-sync`), delete that same name at the destination and copy the current tree.
6. Report which skills were copied and which destinations were skipped.

## Execute

```bash
PROJECT_ROOT="$(git -C "$(dirname "$0")" rev-parse --show-toplevel 2>/dev/null)"
[ -z "$PROJECT_ROOT" ] && PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)"
if [ -z "$PROJECT_ROOT" ]; then
  echo "error: not inside a git repository (cannot resolve project root)" >&2
  exit 1
fi

ALL_DESTS=(
  "$HOME/.agents/skills"
  "$HOME/.cursor/skills"
  "$HOME/.claude/skills"
  "$HOME/.codex/skills"
  "$HOME/.config/opencode/skills"
  "$HOME/.gemini/config/skills"
  "$HOME/.qwen/skills"
)

ACTIVE_DESTS=()
for dest in "${ALL_DESTS[@]}"; do
  if [ -d "$dest" ]; then
    ACTIVE_DESTS+=("$dest")
    echo "+ active: $dest"
  else
    echo "- skipped (not found): $dest"
  fi
done

if [ ${#ACTIVE_DESTS[@]} -eq 0 ]; then
  echo "No destinations found. Nothing to sync."
  exit 0
fi

OBSOLETE=(
  go-project go-project-create go-project-migrate
  python-project python-project-create python-project-migrate
  readme-create readme-migrate readme-bilingual
  makefile-create makefile-migrate
  gitignore-create gitignore-migrate
  monorepo-project-create monorepo-project-migrate
  esp32-skeleton
  rewrite-commit-history check-sync
  cpp-skeleton go-skeleton python-skeleton rust-skeleton
  platformio-skeleton monorepo-skeleton gitignore-skeleton
  makefile-skeleton readme-skeleton
  project-specs rebuild-from-zero
  next-spec-task all-spec-tasks specs-reviewer
  spec-project spec-reviewer spec-task-next spec-task-all spec-review
  git-gfc-history git-rebuild-from-zero
)

for name in "${OBSOLETE[@]}"; do
  for dest in "${ACTIVE_DESTS[@]}"; do
    if [ -d "$dest/$name" ]; then
      rm -rf "$dest/$name"
      echo "✗ removed obsolete: $name (from $dest)"
    fi
  done
done

for skill in "$PROJECT_ROOT"/*/; do
  name=$(basename "$skill")
  if [ "$name" != "skills-sync" ] && [ -f "$skill/SKILL.md" ]; then
    for dest in "${ACTIVE_DESTS[@]}"; do
      rm -rf "$dest/$name"
      cp -r "$skill" "$dest/$name"
    done
    echo "✓ $name"
  fi
done
```

## Notes

- Safe to run multiple times — overwrites with the latest version each time.
- Destinations that do not exist are skipped — the script **never** creates them. Create the skills folder yourself (or let the tool create it) before syncing.
- Does **not** copy project-local `.agents/skills/` (or `.claude/` / `.cursor/`) infrastructure.
- Does **not** delete unrelated skills already present in the destinations. A renamed skill disappears only when its old directory name is listed in `OBSOLETE`.

## Related Skills

- **skills-audit** — Run before syncing to ensure all SKILL.md files are structurally correct.
- **skills-sync-check** — Compare source skills against active destinations and report drift.
