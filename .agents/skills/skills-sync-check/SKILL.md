---
name: skills-sync-check
description: Compare public skills in the source repo against existing sync destinations and report drift. Shows OK, DRIFT, or MISSING per skill per active destination. Skips destinations whose directory does not exist.
disable-model-invocation: true
mode: manual
category: meta
shared: false
---

# Check Skill Sync

Execute the bash block in `## Execute` immediately. Do not ask for confirmation, do not summarize the plan — just run it and report the results.

Compare each public skill in the source repo against every **existing** sync destination and report their sync status. Destinations that do not already exist are skipped (same rule as `skills-sync`).

## Status Codes

| Code | Meaning |
|------|---------|
| `OK` | Destination copy is identical to source |
| `DRIFT` | Destination copy exists but content differs |
| `MISSING` | Skill does not exist at an active destination |
| `STALE` | An `OBSOLETE` name from `skills-sync` is still installed at a destination |

## Scope

- **Source**: root-level directories containing a `SKILL.md` (excludes `.agents/`, `.claude/`, and `.cursor/`)
- **Destinations**: same modern targets as `skills-sync` — only directories that already exist

## Execute

```bash
PROJECT_ROOT="$(git -C "$(dirname "$0")" rev-parse --show-toplevel 2>/dev/null)"
[ -z "$PROJECT_ROOT" ] && PROJECT_ROOT="$(git rev-parse --show-toplevel 2>/dev/null)"
if [ -z "$PROJECT_ROOT" ]; then
  echo "error: not inside a git repository (cannot resolve project root)" >&2
  exit 1
fi

ALL_DEST_PAIRS=(
  "commandcode:$HOME/.commandcode/skills"
  "cursor:$HOME/.cursor/skills"
  "claude:$HOME/.claude/skills"
  "codex:$HOME/.codex/skills"
  "opencode:$HOME/.config/opencode/skills"
  "gemini:$HOME/.gemini/config/skills"
  "qwen:$HOME/.qwen/skills"
)

ACTIVE_DEST_PAIRS=()
for dest_pair in "${ALL_DEST_PAIRS[@]}"; do
  dest_name="${dest_pair%%:*}"
  dest_path="${dest_pair#*:}"
  if [ -d "$dest_path" ]; then
    ACTIVE_DEST_PAIRS+=("$dest_pair")
    echo "+ active: $dest_path"
  else
    echo "- skipped (not found): $dest_path"
  fi
done

if [ ${#ACTIVE_DEST_PAIRS[@]} -eq 0 ]; then
  echo "No destinations found. Nothing to check."
  exit 0
fi

issues=()
total=0

echo ""
echo "SYNC STATUS REPORT"
echo "=================="

for skill in "$PROJECT_ROOT"/*/; do
  name=$(basename "$skill")
  [[ "$name" == .* ]] && continue
  [ ! -f "$skill/SKILL.md" ] && continue

  total=$((total + 1))
  statuses=()
  skill_issues=()

  for dest_pair in "${ACTIVE_DEST_PAIRS[@]}"; do
    dest_name="${dest_pair%%:*}"
    dest_path="${dest_pair#*:}"

    if [ ! -d "$dest_path/$name" ]; then
      statuses+=("${dest_name}=MISSING")
      skill_issues+=("MISSING: ${dest_name}/${name}")
    elif ! diff -rq "$skill" "$dest_path/$name" > /dev/null 2>&1; then
      statuses+=("${dest_name}=DRIFT")
      skill_issues+=("DRIFT:   ${dest_name}/${name}")
    else
      statuses+=("${dest_name}=OK")
    fi
  done

  issues+=("${skill_issues[@]}")
  printf "  %-26s  %s\n" "$name" "${statuses[*]}"
done

echo ""
echo "STALE NAMES"
echo "==========="
stale=0
obsolete_file="$PROJECT_ROOT/.agents/skills/skills-sync/SKILL.md"
if [ ! -f "$obsolete_file" ]; then
  echo "error: cannot read obsolete list: $obsolete_file" >&2
  exit 1
fi
mapfile -t OBSOLETE < <(awk '
  /OBSOLETE=\(/ { grab=1; next }
  grab && /^\)/ { exit }
  grab { for (i = 1; i <= NF; i++) print $i }
' "$obsolete_file")
for name in "${OBSOLETE[@]}"; do
  for dest_pair in "${ACTIVE_DEST_PAIRS[@]}"; do
    dest_name="${dest_pair%%:*}"
    dest_path="${dest_pair#*:}"
    if [ -d "$dest_path/$name" ]; then
      echo "  STALE: ${dest_name}/${name}"
      issues+=("STALE:   ${dest_name}/${name}")
      stale=$((stale + 1))
    fi
  done
done
if [ "$stale" -eq 0 ]; then
  echo "  none"
fi

echo ""
if [ ${#issues[@]} -eq 0 ]; then
  echo "SUMMARY: ${total} skills | all in sync"
else
  echo "SUMMARY: ${total} skills | ${#issues[@]} issue(s) found | ${stale} stale name(s)"
  echo ""
  for issue in "${issues[@]}"; do
    echo "  $issue"
  done
  echo ""
  echo "Run /skills-sync to fix. It deletes every STALE name, then copies the current skills."
fi
```

## Notes

- Safe to run multiple times — read-only, makes no changes.
- Does not check skills inside `.agents/skills/`, `.claude/skills/`, or `.cursor/skills/` (internal skills are not synced).
- Destinations that do not exist are skipped — no false MISSING for tools you have not installed.
- DRIFT is detected via `diff -rq` (recursive content comparison).
- STALE names come from the `OBSOLETE` array in `skills-sync`. The check only reports them; `/skills-sync` deletes them.

## Related Skills

- **skills-sync** — Run to delete STALE names and copy current skills, resolving MISSING or DRIFT.
- **skills-audit** — Run before syncing to catch structural issues in the source first.
