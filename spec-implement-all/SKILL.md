---
name: spec-implement-all
description: >-
  Repeats spec-implement-next until a deterministic queue scanner confirms zero
  open tasks across suites: drains all non-doc code/test work first (root suite,
  then nested */specs/ in path order), then documentation tasks. Never pauses
  between tasks; commits one task per commit and enforces a final Global
  Completion Gate.
disable-model-invocation: true
mode: manual
category: documentation
shared: true
---

# Implement Every Open Spec Task

Drain every open spec task in the repository, one task and one commit at a time, delegating each iteration completely to **spec-implement-next** (full-context read, task implementation, quality/test gate, spec completion gate, `git-commit-suggest`, and commit execution). Do not batch multiple tasks into one commit and do not re-implement **spec-implement-next** here.

Product rules stay in the project's `AGENTS.md` and each suite's `000-constitution.md`. Do not push unless the user explicitly asks.

Human order: **bootstrap `README*` + `LICENSE` and product code/tests before deep public docs**. Never create a full `docs/` tree while component or feature code tasks are still open. Initial `README*` + `LICENSE` are `non-doc` foundation work (see **spec-write** `Canonical Classification`).

## Deterministic Queue Scanner

Run this read-only scanner from `<git-root>` (1) before starting, (2) whenever switching suites or passes, and (3) during the **Global Completion Gate**. If the user scoped the run to one specific `specs/` directory, set `ONLY_SUITE` to that path (for example `ONLY_SUITE="api/specs"`).

```bash
ONLY_SUITE="${ONLY_SUITE:-}"
SUITES=()
if [ -n "$ONLY_SUITE" ]; then
  SUITES+=("${ONLY_SUITE%/}/INDEX.md")
else
  [ -f "specs/INDEX.md" ] && SUITES+=("specs/INDEX.md")
  while IFS= read -r p; do
    SUITES+=("${p#./}")
  done < <(find . -path '*/specs/INDEX.md' -not -path './.git/*' -not -path './specs/INDEX.md' | LC_ALL=C sort)
fi

open_nondoc=0
open_doc=0
parity_errors=0

for idx in "${SUITES[@]}"; do
  [ -f "$idx" ] || { echo "ERROR: missing $idx"; parity_errors=$((parity_errors + 1)); continue; }
  sdir="$(dirname "$idx")"
  echo "=== SUITE: $sdir ==="
  for f in $(ls "$sdir"/[0-9][0-9][0-9]-*.md 2>/dev/null | LC_ALL=C sort); do
    base="$(basename "$f")"
    id="${base:0:3}"
    [ "$id" = "000" ] && continue
    st=$(grep -m1 '^- Status:' "$f" | sed -E 's/^- Status:[[:space:]]*//; s/`//g; s/[[:space:]]+$//' || true)
    idx_st=$(awk -v target="$base" '
      function trim(s) { gsub(/^[[:space:]]+|[[:space:]]+$/, "", s); return s }
      /^\|/ && index($0, "(" target ")") > 0 {
        split($0, cols, "|"); s=trim(cols[3]); gsub(/`/, "", s); print s; exit
      }
    ' "$idx")
    kind="non-doc"
    if grep -qE '^- Kind:[[:space:]]*`?documentation`?[[:space:]]*$' "$f" || [[ "$base" == *documentation*.md ]]; then
      kind="doc"
    fi
    open_cnt=$(grep -cE "^- \[ \] ${id}\.[0-9]+ " "$f" || true)
    done_cnt=$(grep -cE "^- \[x\] ${id}\.[0-9]+ " "$f" || true)
    parity="OK"
    if [ "$st" != "$idx_st" ]; then
      parity="MISMATCH(index=${idx_st:-missing})"
      parity_errors=$((parity_errors + 1))
    fi
    if [ "$st" != "done" ] || [ "$open_cnt" -gt 0 ]; then
      if [ "$kind" = "doc" ]; then
        open_doc=$((open_doc + 1))
      else
        open_nondoc=$((open_nondoc + 1))
      fi
    fi
    printf "  %-30s status=%-12s kind=%-7s open=%-2s done=%-2s parity=%s\n" \
      "$base" "$st" "$kind" "$open_cnt" "$done_cnt" "$parity"
  done
done
echo "OPEN_NONDOC=$open_nondoc OPEN_DOC=$open_doc PARITY_ERRORS=$parity_errors"
```

Never conclude a pass or suite is empty from memory when the scanner reports open specs or `PARITY_ERRORS > 0`.

## Passes

Process the repository in two passes. Finish pass 1 everywhere before pass 2.

1. **`non-doc`** — foundation (including bootstrap `README*` + `LICENSE`), harness, feature, surface, and other code/test work. Skip `documentation` specs.
2. **`documentation`** — only `documentation` specs (`- Kind: documentation`, `*documentation*.md`, or deep README/`docs/**` per **spec-write**). Run this pass only after the Deterministic Queue Scanner reports `OPEN_NONDOC=0`.

When invoking **spec-implement-next**, pass the current suite directory (`SPECS_DIR`) **and** the current pass (`non-doc` or `documentation`) explicitly.

## Suite Order (Within Each Pass)

1. If the user named one `specs/` directory, process **only** that suite (`non-doc` first, then `documentation`).
2. Otherwise discover every `specs/INDEX.md` under the git root via the Deterministic Queue Scanner:
   - **Root first**: `<git-root>/specs/` if it exists.
   - **Then nested suites**: every `**/specs/` sorted by path with `LC_ALL=C`.
3. Drain the active suite's current-pass queue before moving to the next suite.
4. Skip any suite whose current-pass queue is already empty.
5. Only after every suite has zero open `non-doc` specs (`OPEN_NONDOC=0`), start the **`documentation`** pass in the same suite order.

## Loop Invariants (Anti-Early-Stop Rules)

- **Single source of promotion:** All status transitions (`draft` → `specified` → `implementing` → `done`) are performed inside **spec-implement-next**; do not duplicate promotion logic here.
- **Never pause between tasks or between specs** to ask the user whether to continue.
- **Never batch multiple tasks** into one commit.
- **Never declare done while tasks remain open.** Stop only when:
  1. The **Global Completion Gate** passes with `OPEN_NONDOC=0`, `OPEN_DOC=0`, and `PARITY_ERRORS=0`, or
  2. An unrecoverable failure occurs (`blocked-dependency`, broken quality/test gate after fixing attempts, parity mismatch that cannot be safely reconciled, or commit failure).

## Loop

For the active suite and current pass:

1. Run **spec-implement-next** explicitly targeting `SPECS_DIR` and the current pass (`non-doc` or `documentation`).
2. Inspect the outcome:
   - **Committed task (`hash subject`)**: record `(pass, suite, task id, commit tool, hash, subject, summary)` and immediately return to step 1 for the same suite and pass.
   - **`queue-empty`**: run the Deterministic Queue Scanner to verify the suite's current-pass count is zero, then advance to the next suite (or switch to `documentation` once `OPEN_NONDOC=0`, or run the **Global Completion Gate** when `OPEN_DOC=0`).
   - **`deferred-docs`**: allowed only during `non-doc`; treat remaining work in this suite as documentation-only and advance to the next suite's `non-doc` work. If `OPEN_NONDOC=0` globally, advance to the `documentation` pass.
   - **`blocked-dependency`** or **failure** (Phase 1 gate failed or Phase 3 commit failed): stop immediately and go to **Final report** (failure). Do not advance to the next suite or pass.

## Global Completion Gate

Before emitting a success **Final report**, run the **Deterministic Queue Scanner** and verify all four conditions hold:

1. `OPEN_NONDOC=0` and `OPEN_DOC=0` (every spec `001`..`NNN` in every scoped suite is `done` with zero `- [ ]` tasks remaining).
2. `PARITY_ERRORS=0` (`INDEX.md` matches every spec header).
3. Final quality/test gate passes at the final tip (or was already green on the final commit with no subsequent edits).
4. `git status` is clean aside from ignored/locally excluded `specs/`.

If the scanner shows any remaining `- [ ]` task or non-`done` spec, **do not finish** — resume the loop immediately on the remaining work!

## Final Report

Report:
- Pass order used (`non-doc` then `documentation`) and suite order within each pass
- Total tasks completed, grouped by pass and suite
- Every commit hash and subject in chronological order
- **Global Completion Gate** verification output (`OPEN_NONDOC=0 OPEN_DOC=0 PARITY_ERRORS=0`)
- Failure location (`pass + suite + task + reason`) if aborted early.
- If a persistent project memory tool is available in the session, update project memory once at the end of the run: record durable cross-cutting decisions or dead ends encountered, clear completed work-in-progress entries, or record a concrete `WIP`/`NEXT` entry if the run aborted early.

## Related Skills

- **spec-implement-next** — Implements one task, enforces task/spec gates, drafts via `git-commit-suggest`, and executes one commit
- **spec-rewrite** — Rewrite an existing `specs/` suite from scratch around current code/tests (zero-delta) before a clean-room rebuild drain
- **spec-audit** — Tighten and validate all suites structurally before running a full implementation drain
- **spec-write** — Canonical spec layout, status lifecycle, and `non-doc` vs `documentation` classification
- **git-commit-suggest** — Conventional Commits `git add` and `git commit` formatting
