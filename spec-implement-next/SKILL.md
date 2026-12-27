---
name: spec-implement-next
description: >-
  Implements exactly one next unchecked task from the active implementing spec
  under specs/ after full-context reading, task and spec-completion gates, and
  tests/quality verification, then delegates to git-commit-suggest and executes
  one git commit. Defers documentation while non-doc work remains open.
disable-model-invocation: true
mode: manual
category: documentation
shared: true
---

# Implement the Next Spec Task

Run the pre-flight check and three phases **in order**. Do not start another task after the commit. Product rules (module boundaries, forbidden edits, dependency policy) live in the project's `AGENTS.md` and in `specs/000-constitution.md` — follow those; do not invent stack-specific rules here. Spec shape and canonical `non-doc` vs `documentation` classification are owned by **spec-write**.

## Pre-flight & Locate the Suite

1. Use the `specs/` directory the caller named (user, or **spec-implement-all** for the suite currently being drained).
2. Otherwise, if `<git-root>/specs/INDEX.md` exists, use that root suite (do not ask).
3. Otherwise, if exactly one nested `**/specs/INDEX.md` exists under the git root, use it.
4. Otherwise, if several nested suites exist and none is at the git root, ask which suite to use.
5. Run a quick pre-flight check from `<git-root>` against the chosen `SPECS_DIR` (and across all `**/specs/INDEX.md` suites) so decisions rely on disk state rather than memory:

```bash
SPECS_DIR="${SPECS_DIR:-specs}"
for f in "$SPECS_DIR"/[0-9][0-9][0-9]-*.md; do
  [ -e "$f" ] || continue
  base="$(basename "$f")"
  id="${base:0:3}"
  [ "$id" = "000" ] && continue
  st=$(grep -m1 '^- Status:' "$f" | sed -E 's/^- Status:[[:space:]]*//; s/`//g; s/[[:space:]]+$//' || true)
  dp=$(grep -m1 '^- Depends on:' "$f" | sed -E 's/^- Depends on:[[:space:]]*//; s/`//g; s/[[:space:]]+//g' || true)
  kind="non-doc"
  if grep -qE '^- Kind:[[:space:]]*`?documentation`?[[:space:]]*$' "$f" || [[ "$base" == *documentation*.md ]]; then
    kind="doc"
  fi
  open_cnt=$(grep -cE "^- \[ \] ${id}\.[0-9]+ " "$f" || true)
  printf "%-30s status=%-12s kind=%-7s deps=%-10s open=%s\n" "$base" "$st" "$kind" "$dp" "$open_cnt"
done
```

**Reconciliation rule:** If `INDEX.md` disagrees with a spec's `- Status:`, or a spec marked `implementing` already has `open=0` from an interrupted earlier run, reconcile or report the inconsistency before selecting a task — do not guess.

## Documentation vs Code/Test

Use the **Canonical Classification** in **spec-write**:
- **`documentation`**: has `- Kind: documentation`, OR filename `*documentation*.md`, OR Goal/Tasks primarily publish `docs/**` or expand README beyond the bootstrap stub.
- **`non-doc`**: everything else, including `001-foundation.md` (with bootstrap `README*` stub + `LICENSE`), `002-test-infrastructure.md`, feature/surface specs, and test-only specs.

**Open `non-doc` work** exists in the git root when any `**/specs/` suite has a `non-doc` spec that is `implementing` with `[ ]`, `specified`, or `draft`.

Do **not** create a public `docs/` tree as a side effect of foundation or harness tasks. **Do** ensure root `LICENSE` and a `README.md` stub (`README-PT.md` when bilingual) land in the first commit / earliest foundation tasks (following **skeleton-readme** `Bootstrap Stub Mode`). Fleshing out deep bilingual README content and `docs/` belongs only to documentation tasks.

## Phase 1 — Only the Next Task

1. **Select or promote the active spec** (within the allowed pass when **spec-implement-all** passed `non-doc` or `documentation`):
   - If a spec already has status `implementing`, use it. (If a `pass` was named and the `implementing` spec does not match that pass — for instance, it is `documentation` during `non-doc` — handle per step 2 below.)
   - Else choose the lowest-id `specified` spec (matching `pass` if named) whose `Depends on` specs are **all `done`** and promote it to `implementing` in both `INDEX.md` and the spec file.
   - Else choose the lowest-id `draft` spec (matching `pass` if named) whose `Depends on` specs are **all `done`** and promote it `draft` → `specified` → `implementing` in both `INDEX.md` and the spec file.
   - If matching `specified`/`draft` specs still exist in this suite/pass, **none** has all `Depends on` specs `done`, and no spec is `implementing`, stop and report **`blocked-dependency`** with the unsatisfied dependency IDs (never report `queue-empty` while blocked specs remain).
   - If no eligible matching spec exists, stop and report **`queue-empty`** (for this suite / pass).
2. **Defer documentation while code remains:** If the selected spec (or first unchecked task about to run) is `documentation`, and any `**/specs/` suite under the git root still has open `non-doc` work, do **not** implement it.
   - When **spec-implement-all** is driving: stop and return **`deferred-docs`**.
   - When invoked standalone: stop and report which suites still have open `non-doc` work.
3. **Mandatory full-context read before writing code:**
   - Read the project's `AGENTS.md` (if present).
   - Read `.skeleton.yaml` to verify capability flags (`install`, `deb`, `install_system`, `windows`, `ins`). When the task creates or changes layout or tooling, **skeleton-scaffold** Apply Mode always keeps that file current with all five keys.
   - Read `<suite>/000-constitution.md`.
   - Read the **entire** active spec (`## Goal`, `## Invariants`, `## Behavior`, `## Acceptance`, `## Out of scope`, `## Tasks`) — never implement from the one-line task bullet alone.
   - When `NNN.M` creates or modifies directory layout, `Makefile`/`.make/` scripts, `.deb` packaging, Windows installer packaging, `.gitignore`, or `README*.md`, also consult **skeleton-scaffold** (`Contract Mode`) and the matching `skeleton-*` skill(s) so generated infrastructure stays faithful to the canonical templates.
   - If a persistent project memory tool is available in the session, consult active project state and relevant dead ends before editing (disk state in `specs/` always remains the source of truth for task selection and status).
4. **Implement `NNN.M` completely:**
   - Implement every code, config, and test artifact required for the **first unchecked task** (`- [ ] NNN.M ...`). Do not leave half-done stubs or skip tests that belong to `NNN.M`. Stop after `NNN.M` (do not start `NNN.M+1`).
   - Run the specific test function, CLI check, or command named for `NNN.M` and verify it passes.
5. **Quality + Test Gate (never silently skip tests):**
   - If `AGENTS.md` names a quality/test command, run it (and also run `make test` if that command does not execute tests).
   - Otherwise, if a `Makefile` target `quality` exists, run `make quality`; if `quality` does not execute tests, run `make test` immediately afterward.
   - Otherwise, run `make build` (when target exists) and `make test` (when target exists).
   - If no `Makefile` gate exists yet (early bootstrap before `002`), run the stack's native build/test check if source exists, or explicitly report `"no gate exists yet (bootstrap)"` before proceeding.
   - If any gate or test fails, fix the failure before leaving Phase 1.
6. **Check off task:** Mark **only** `- [ ] NNN.M` → `- [x] NNN.M` in the spec file.
7. **Spec Completion Gate (when `NNN.M` was the final unchecked task in spec `NNN`):**
   - Re-read `## Behavior` and `## Acceptance` of spec `NNN`.
   - Verify that every test file, test function, and human checkpoint (CLI/binary/demo/command) listed in `## Acceptance` exists and passes now.
   - Confirm zero `- [ ]` lines remain in the spec file.
   - Only after all checks pass, update `- Status:` to `` `done` `` in both the spec file and `INDEX.md`. Do **not** promote or open the next spec in this run.

Commit text describes the product change. Do not put `specs/` paths, spec numbers, or task ids in commit messages, source comments, public docs, or demos.

## Phase 2 — Draft Commit (`git-commit-suggest`, delegated mode)

1. Read and follow **git-commit-suggest** in **delegated mode**.
2. That skill outputs a brief summary plus one `git add` command and one `git commit` command.
3. Do not execute the commit inside Phase 2.
4. If `specs/` is ignored or locally excluded (`.git/info/exclude`), do **not** stage it. If `specs/` is tracked in git, include the checkbox and status edits for this task. Never add `Co-authored-by`.

## Phase 3 — Execute the Commit

1. Run the exact `git add` and `git commit` command produced in Phase 2 (HEREDOC for multi-line messages is fine).
2. Do not push unless the user explicitly asks.
3. Run `git status`. Locally excluded/ignored `specs/` edits may remain dirty.

## Done

Report:
- Task completed (`NNN.M` and one-line summary, plus whether the spec reached `done`)
- Quality/test gate command run and result
- Commit hash and subject
- Or `deferred-docs` / `blocked-dependency` / `queue-empty` when Phase 1 stopped before implementation.
- If a persistent project memory tool is available in the session, record any durable implementation decision or dead end discovered during the task (and record blocked or remaining work if Phase 1 stopped on `blocked-dependency` or failure); skip recording routine task completions with no lasting insight.

## Related Skills

- **spec-write** — Spec suite shape, status lifecycle, canonical `non-doc` vs `documentation` classification, and atomic task rules
- **spec-rewrite** — Rewrite an existing `specs/` suite from scratch around current code/tests (zero-delta) and run **spec-audit**
- **spec-audit** — Audit and tighten a `specs/` suite before running implementation tasks
- **spec-implement-all** — Drains non-doc work across suites, then documentation tasks
- **git-commit-suggest** — Drafts Conventional Commits `git add` and `git commit` commands in Phase 2
- **skeleton-scaffold** — Consulted when a task creates or modifies repository layout, Makefiles, `.deb` packaging, `.gitignore`, or READMEs
- **skeleton-makefile** — Standard `Makefile` targets (`quality`, `build`, `test`) used in Phase 1 gates
