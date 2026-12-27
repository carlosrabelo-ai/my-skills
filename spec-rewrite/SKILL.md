---
name: spec-rewrite
description: >-
  Rewrite an existing specs/ suite from scratch using the current codebase and
  tests as the single source of truth (zero-delta, state-only): drops removed
  features and evolutionary migration history so rebuilding from zero produces
  the evolved product, verifies full code coverage, and runs spec-audit
  automatically at the end.
disable-model-invocation: true
mode: manual
category: documentation
shared: true
---

# Rewrite Specs from Current State

Replace an existing `specs/` suite with a clean, self-contained, **state-only** specification suite derived from the repository as it exists today. Use **spec-rewrite** when a project has evolved through additions, refactors, and removals so the old suite reads like a delta log or drifted away from the code. Use **spec-write** for brand-new suites or incremental `NNN+1` updates that preserve existing IDs.

Canonical suite layout (`INDEX.md`, `TEMPLATE.md`, `000`..`NNN`), the six required sections, `non-doc` vs `documentation` classification, vertical slices, and atomic task rules are owned by **spec-write**. Layout and tooling contracts come from **skeleton-scaffold** (`Contract Mode`) and its applicable stack chain. Final structural and contract verification is executed automatically via **spec-audit**.

## Core Principles

1. **Current code and tests are the single source of truth**: Every behavioral rule (packages/modules, public types, signatures, constants, limits, formats, commands/flags, environment variables, exact error/output strings, tests, and demos) comes from the current repository tree.
2. **Zero-Delta / State-Only (no evolutionary history)**: Never describe git history, migrations, removed features, or intermediate deltas (no "previously...", "replace X with Y", "migrate from...", or "remove legacy..."). Describe directly the cleanest path to build the evolved product from zero.
3. **Old `specs/` is secondary reference only**: Read the existing suite only to (a) preserve intentional architectural invariants in `000-constitution.md` that still match the code, and (b) list unimplemented future work (`draft`, `specified`, or unchecked `[ ]` tasks) for user confirmation. Never carry forward obsolete behavior or dead features.
4. **Specs-only writes**: Never create, edit, or delete source code, tests, `Makefile`, `.make/`, `.gitignore`, `.skeleton.yaml`, `LICENSE`, `README*.md`, or `docs/` during a rewrite — modify files only inside the target `specs/` directory.
5. **Rebuildable completeness**: Deleting the source tree and running **spec-implement-all** against the rewritten suite must reproduce the entire current product — no active source file, command, flag, error path, test, or public doc may be left orphaned without spec coverage.
6. **Automatic `spec-audit` at the end**: Always conclude by running **spec-audit** in full on the rewritten `specs/` directory until the structural check exits 0 and the audit report table is clean.

## Interactive Decisions (Ask Before Overwriting)

Before deleting or replacing any file under `specs/`, inspect the repository briefly and confirm with the user:

1. **Status & checkbox mode**:
   - **Current-state baseline (`done` + `[x]`)**: Specs covering code already implemented and tested are marked `done` with `- [x]`, keeping the suite ready for future `NNN+1` specs.
   - **Clean-room rebuild (`specified` + `[ ]`)**: Every numbered spec (`001`..`NNN`) starts as `specified` with `- [ ]`, ready for a from-zero rebuild via **spec-implement-all**.
2. **Unimplemented future specs in the old suite** (ask only when the old suite contains `draft`, `specified`, or unchecked `[ ]` tasks for work not yet in the code):
   - **Carry forward**: Preserve them as open specs (`specified` or `draft`, `- [ ]`) placed after the current-state specs and **before** the final `- Kind: documentation` block, renumbered with updated `Depends on` IDs.
   - **Drop**: Describe strictly what exists in the repository today.
3. **Target directory** (ask only in monorepos with multiple `**/specs/` suites): Confirm which `specs/` directory to rewrite.

## Workflow

### 1. Inventory Current Product (Read-Only)

1. **Load `skeleton-scaffold` (`Contract Mode`) and its applicable chain**:
   - Detect the stack and read `.skeleton.yaml` (all five keys when present) and `AGENTS.md`. Specs materialize those keys even when they match the defaults.
   - Load the matching language/platform skeleton plus **skeleton-makefile**, **skeleton-deb** (only for compiled Go/C++/Rust/Pascal CLIs with `deb: true`), **skeleton-ins** (only when `ins: true`), **skeleton-gitignore**, and **skeleton-readme**.
2. **Map the live repository**:
   - Source tree, packages/modules/crates, entry points, and public APIs/signatures.
   - Constants, limits, defaults, wire/file formats, and configuration schemas.
   - CLI verbs, flags, environment variables, interactive prompts, and exact error/output strings.
   - Unit/integration test files, test names (`Test*`, `#[test]`, etc.), and demos.
   - Root/component tooling (`Makefile`, `.make/*.sh`, `.gitignore`, `.skeleton.yaml`), `LICENSE`, `README*.md`, and `docs/`.
3. **Scan the existing `specs/` suite (secondary reference only)**:
   - Extract constitutional invariants that still hold in the current code.
   - Record any open/unimplemented specs or tasks to confirm with the user (Carry forward vs Drop).
   - Record the previous spec count and IDs for the final report.
4. **Check persistent project memory (optional)**: If a persistent project memory tool is available in the session, consult it to understand durable decisions and dead ends behind the current design (never overriding live code and tests as the single source of truth).

### 2. Design the Clean State-Only Sequence (`000`..`NNN`)

Follow the exact shape, fixed filenames (`000-constitution.md`, `001-foundation.md`, `002-test-infrastructure.md`), canonical `non-doc` vs `documentation` classification, vertical-slice ordering, and atomic task rules from **spec-write**:

- **`000-constitution.md`**: Current workspace layout, toolchain, `.skeleton.yaml` overrides, domain invariants, vocabulary, and test strategy — materializing the **skeleton-scaffold** chain concretely (no vague pointers). `## Tasks` is `None. This constitution is inherited by all subsequent specifications.`
- **`001-foundation.md`**: Thin runnable bootstrap slice using the current canonical layout, `.gitignore`, build profiles (`target/debug/`, `target/release/`), and early root `LICENSE` + `README.md` stub (plus `README-PT.md` stub when bilingual).
- **`002-test-infrastructure.md`**: Current `Makefile`(s), `.make/*.sh`, test harness, `quality` gate (including tests), optional `install`/`install-system`/`deb`/`ins`/`build-windows` matching `.skeleton.yaml`, with no target aliases. Depends only on `001`.
- **`003`..`MMM` (current capabilities)**: Vertical slices covering every active feature, service, parser, driver, CLI surface, and test in the current codebase with a strict backward DAG — written purely in the present tense as what to build, never as deltas from older versions.
- **Carried-forward open specs (optional)**: Only when the user chose **Carry forward**, place them immediately after current-state specs and **before** the final documentation block, renumbered cleanly with updated `Depends on` references.
- **Final documentation block (`- Kind: documentation`)**: Highest consecutive IDs covering full `README.md` / `README-PT.md` depth and `docs/**` currently present (or planned when carried forward).

### 3. Replace `specs/` Cleanly

1. Remove obsolete numbered `NNN-*.md` files from the old suite that are not part of the new sequence so no stale files or duplicate IDs remain.
2. Write `INDEX.md`, `TEMPLATE.md`, `000-constitution.md`, and `001`..`NNN` completely in English, matching `TEMPLATE.md` and the status/checkbox mode confirmed by the user.

### 4. Rebuild Completeness Check

Before auditing, verify:

1. **Zero orphans**: Every active package/module, entry point, command/flag, exact error message, test file, and public doc from Step 1 is mapped to a spec in `000`..`NNN`.
2. **Zero evolutionary prose**: No spec describes removed features, migration steps from old designs, or git-history deltas.
3. **Specs-only diff**: Run `git status --short` and confirm nothing outside the target `specs/` directory was modified.

### 5. Run `spec-audit` Automatically

Execute **spec-audit** in full against the rewritten `SPECS_DIR` without stopping between specs:

1. Run **spec-audit**'s deterministic structural check.
2. Perform the semantic audit pass across `000`..`NNN` (fixing any structural, skeleton-contract, checkpoint, docs-last, weak-acceptance, or fat-task finding immediately).
3. Re-run the deterministic structural check until it exits 0.

### 6. Report

Provide a concise summary:
- Old vs new spec count (and which obsolete files were removed)
- Status/checkbox mode applied (`done` + `[x]` baseline vs `specified` + `[ ]` rebuild)
- Unimplemented old specs disposition (`none`, `carried forward` with new IDs, or `dropped`)
- Rebuild completeness check result (confirming zero orphaned active modules/tests/docs)
- Final **spec-audit** verification table and exit status.
- If a persistent project memory tool is available in the session, supersede or retract stale memory entries referencing removed features/specs and record a concise baseline note.

## Validation Checklist

- [ ] Codebase and tests (not old `specs/` or `git log`) were used as the single source of truth.
- [ ] Zero evolutionary history, removed features, or migration deltas appear in the rewritten specs.
- [ ] Every active module, command/flag, error string, test, and public doc is covered (rebuildable from zero via **spec-implement-all**).
- [ ] Obsolete `NNN-*.md` files from the previous suite were removed.
- [ ] **skeleton-scaffold** (`Contract Mode`) and its applicable chain were materialized concretely, honoring `.skeleton.yaml`.
- [ ] Status/checkbox mode and carried-forward open specs match the user's confirmation.
- [ ] No file outside the target `specs/` directory was modified.
- [ ] **spec-audit** ran automatically at the end and exited 0 with a clean report table.
- [ ] If a persistent project memory tool is available in the session, stale entries referencing removed features/specs were superseded or retracted.

## Related Skills

- **spec-write** — Canonical suite layout, status lifecycle, `non-doc` vs `documentation` classification, vertical slices, and atomic task rules used by the rewrite
- **spec-audit** — Structural, cross-spec, and `skeleton-scaffold` contract audit run automatically at the end of every rewrite
- **spec-implement-next** — Implements one unchecked task at a time from the rewritten suite
- **spec-implement-all** — Drains all open tasks in clean-room rebuild mode (`non-doc` first, then `documentation`)
- **skeleton-scaffold** — Read-only Contract Mode and `Chain → Spec Suite Mapping` consumed during rewrite
- **skeleton-makefile** — Standard `Makefile`, `.make/` scripts, build profiles, `install` / `install-system`, and `quality` rules materialized in `000`/`002`
- **skeleton-deb** — Standard Debian `.deb` packaging target (`deb`, `/usr/bin`, manual `dpkg` install) for compiled CLIs
- **skeleton-ins** — Windows NSIS installer target (`ins`, setup `.exe` in `dist/`) for compiled CLIs when `ins: true`
- **skeleton-gitignore** — Canonical `.gitignore` sections materialized in `000`/`001`
- **skeleton-readme** — Bootstrap `README*` stub (`001`) vs full bilingual README parity (final documentation specs)
- **git-commit-suggest** — Suggests Conventional Commits commands when committing the rewritten `specs/` (if tracked)
