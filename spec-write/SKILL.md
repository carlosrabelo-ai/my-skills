---
name: spec-write
description: >-
  Generate or update a self-contained specs/ suite (INDEX.md, TEMPLATE.md,
  000-constitution.md, 001-foundation.md, 002-test-infrastructure.md, and
  numbered 003..NNN) loading skeleton-scaffold (Contract Mode) and the stack's
  full skeleton chain, with vertical slices, code/tests before public docs,
  early human checkpoints, and atomic tasks. Prefer spec-audit next.
disable-model-invocation: true
mode: manual
category: documentation
shared: true
---

# Write Specs

Create or update a complete, self-contained `specs/` directory that defines a project (or monorepo component) from constitution to verification. The specification suite is built from `TODO.md` / `TODO-*.md` (when present) combined with a thorough analysis of what the project does, its architecture, types, commands, error messages, and tests.

## Core Principles

1. **Specs are the definition**: Behavior is whatever the spec text says. A spec never points to an external repository, another source tree, or vague "existing code". All package/module boundaries, public types, function signatures, binary formats, mathematical formulas, limits, grammars, and exact error messages live directly inside `specs/`.
2. **Rebuildable from zero**: After the spec set is stable, a contributor who deletes the source tree and implements each task in numeric order from `INDEX.md` — keeping `make quality` (or `make build && make test`) green after every task — recreates the entire product.
3. **Single source of tasks**: Once `specs/` exists, there is no separate checklist beside it. Task checkboxes (`- [ ] NNN.M ...`) live exclusively inside each numbered spec file under `## Tasks`, never in `INDEX.md` or an external `TODO.md`.
4. **English only**: Every file inside `specs/` (`INDEX.md`, `TEMPLATE.md`, `000-constitution.md`, `NNN-*.md`) is written entirely in English. Bilingual project documentation (`README-PT.md`, `docs/*-PT.md`) is governed by `000-constitution.md` and **skeleton-readme**, never duplicated as `*-PT.md` inside `specs/`.
5. **Strict status lifecycle**:
   - `draft` — Text is in the tree and still being refined. No source or test is added while `draft`.
   - `specified` — Text is accepted. Do not implement until it moves to `implementing`.
   - `implementing` — The single open spec. Only its first unchecked task is worked on at a time.
   - `done` — Every task in that file is checked (`[x]`) and its tests / `make quality` pass.
6. **Early human feedback (vertical slices)**: Prefer thin, end-to-end capabilities a human can run or see over long horizontal layers. Each numbered feature/foundation/harness spec ends with an observable checkpoint — a binary, CLI command, minimal REPL, demo script, or a named integration test/output — not types and packages alone, and **not** “files under `docs/` exist”. Use horizontal layering only when a vertical slice is impossible without that prerequisite.
7. **Code and tests before public docs**: Emulate a human rebuild — implement and validate product capabilities first; publish full bilingual guides and deep README content only after that code and its tests exist. **Exception — bootstrap files are mandatory from commit one:** every project must already have a root `README.md` (and `README-PT.md` when bilingual) plus `LICENSE` in the **first commit** / earliest foundation tasks. Those stubs are **not** documentation-last work. Full README depth and the `docs/` tree belong in **documentation specs that are the last numbered ids** in the suite (a final consecutive block). Never place a Documentation-only feature spec as `003` (or before feature specs) merely because the constitution’s workspace table lists `docs/` or `README*`.
8. **Atomic tasks**: One task is one commit-sized, testable unit. Do not bundle independent deliverables with "and". Split when a bullet touches multiple unrelated files, tests, or behaviors. Typical range is 2–7 tasks per spec; split further whenever a bullet is still multi-deliverable. Aggregate only when Behavior/Acceptance show one indivisible commit (for example a new symbol plus its test that cannot compile halfway).

---

## Interactive Decisions (Ask Before Generating)

Before writing files, inspect the repository briefly and ask the user to confirm:

1. **Status and task checkbox mode** (when the repository already has code):
   - **Audit / current-state mode**: Specs and tasks already implemented and tested in the repository are marked `done` with `- [x]`; unfinished specs/tasks are marked `specified` (or `implementing` / `draft`) with `- [ ]`.
   - **Syllabus / rebuild mode**: All numbered specs (`001`..`NNN`) start as `specified` (or `draft`) with all task checkboxes unchecked (`- [ ]`), ready to guide a fresh implementation or pedagogical rebuild.
2. **`TODO.md` removal** (when `TODO.md` or `TODO-*.md` exists):
   - Confirm removing `TODO.md` after all phases and checklist items have been migrated into `specs/`, since `INDEX.md` establishes that no separate checklist exists beside `specs/`.
3. **Target directory** (in multi-component / monorepo repositories):
   - Whether `specs/` belongs at the git root (`specs/`) or inside specific component directories (`<component>/specs/`).

---

## Discovery & Analysis Workflow

### 1. Inspect the Project and Existing `TODO.md`

1. **Locate roadmaps**: Check for `TODO.md`, `TODO-*.md`, or roadmap docs at the target root.
2. **Load `skeleton-scaffold` and its full stack chain (Contract Mode)**:
   - Read **skeleton-scaffold** (`## Detection`, `## Project Configuration (.skeleton.yaml)`, and `## Spec Integration (Contract Mode)`), detect the stack from existing files (or from `TODO.md`, `AGENTS.md`, or the user's request on greenfield repos; ask if ambiguous), and read `.skeleton.yaml` (or user-stated capability overrides). Specs materialize the five current keys (`install`, `deb`, `install_system`, `windows`, `ins`) even when they match the defaults.
   - Read the matching stack skeleton (**skeleton-go**, **skeleton-rust**, **skeleton-cpp**, **skeleton-pascal**, **skeleton-python**, **skeleton-platformio**, or **skeleton-monorepo**), plus **skeleton-makefile**, **skeleton-deb** (only when Go/C++/Rust/Pascal compiled CLI **and** `deb: true`), **skeleton-ins** (only when the same compiled CLI stacks have `ins: true`), **skeleton-gitignore**, and **skeleton-readme**.
   - Operate strictly in **Contract Mode**: do **not** create or edit code/Makefile/`.gitignore`/README files during **spec-write**. Instead, materialize every concrete path, `.skeleton.yaml` (all five keys), Makefile target, `.make/*.sh` rule, `.gitignore` rule, optional `.deb` packaging target, and README contract directly inside the specs per **skeleton-scaffold**'s `Chain → Spec Suite Mapping` (never leave vague references like *"follow skeleton-*"*).
3. **Extract domain truth from code and tests**:
   - Domain entities, structs, enums, interfaces/traits, and public function signatures.
   - Constants, numerical limits, bit widths, memory maps, wire/file formats, and configuration defaults.
   - Command verbs, CLI flags, environment variables, REPL prompts, and exact error/output strings.
   - Unit test files, test function names (`Test*`, `#[test]`, etc.), and integration/demo scripts (`demos/`).
4. **Check persistent project memory (optional)**: If a persistent project memory tool is available in the session, consult active project state and history so the suite avoids reviving recorded dead ends or contradicting prior architectural decisions (`specs/` remains the self-contained source of truth).

### 2. Design the Spec Sequence (`000` .. `NNN`)

Order specifications so every spec depends only on earlier specs (no forward dependencies). Prefer a **walking skeleton**: the earliest numbered specs already leave something a human can run or see; later specs deepen that path instead of stacking full horizontal layers before any demo.

Every suite starts with these three files. The filenames are fixed. Do not give `001` or `002` another slug.

- **`000-constitution.md`**: Architectural rules, language rule, workspace table, toolchain/target environment, core data representations/limits/invariants, command/feature vocabulary, "Specs are the definition", test strategy, and work order — materializing the full **skeleton-scaffold** chain (`skeleton-<lang>`, `skeleton-makefile`, `skeleton-deb` for compiled CLIs when `deb: true`, `skeleton-ins` when `ins: true`, `skeleton-gitignore`, `skeleton-readme`). No implementation tasks.
- **`001-foundation.md`**: The first buildable slice. Title is Foundation. Bootstrap plus a **thin executable skeleton** (binary that starts, command that prints, or minimal host I/O) — not types-only. Depends on `000`. Materializes the stack's canonical root/component tree (`projectname/` or `project_name/`), build output in gitignored `target/` for compiled stacks (`make build` → `target/debug/`, `make build-linux` → `target/release/`; `build-windows` when `windows: true` or `ins: true` or `AGENTS.md` names Windows), canonical bannered `.gitignore` from **skeleton-gitignore**, and earliest tasks (first rebuild commit) landing root `README.md` stub (**skeleton-readme** `Bootstrap Stub Mode`) + `LICENSE` (plus `README-PT.md` stub when bilingual).
- **`002-test-infrastructure.md`**: The build and test harness (`Makefile`(s), executable `.make/*.sh`, test layout, `quality` gate, `install`/`uninstall`, no target aliases, `deb` per **skeleton-deb** when compiled CLI and `deb: true`, and `ins` per **skeleton-ins** when `ins: true`, or deferred to a pre-doc packaging spec) that later specs add tests to. Title is Test infrastructure. Depends only on `001`. Ship it early so human checkpoints are testable; ensure `make quality` includes formatting, lint/typecheck, **and running the test suite** so automated loops never skip tests. It does not wait for feature specs, and it is not the last file in the suite.

- **When `TODO.md` exists**:
  - Use `TODO.md` as the pedagogical syllabus.
  - Put the foundation phase in `001-foundation.md` and the harness phase in `002-test-infrastructure.md`. Map every other phase to `003-<slug>.md`, `004-<slug>.md`, and so on.
  - Split phases that are only horizontal layers ("all parsing", then "all evaluation") into vertical, user-visible capabilities when possible. Keep commands or functions that share one format in one spec.
  - Map every checklist item in `TODO.md` to numbered **atomic** tasks (`NNN.1`, `NNN.2`, ...) under `## Tasks`. Do not drop any item; split crowded checklist bullets into multiple tasks.
  - Enrich terse `TODO.md` bullets with the exact types, signatures, algorithms, edge cases, and test names discovered in the codebase.
  - If `TODO.md` lists documentation early, **still** schedule full public-doc phases as the **last** numbered ids after all code/test phases.
- **When no `TODO.md` exists**:
  - Deconstruct the rest of the project into `003`..`NNN` (typically 8–15 specs for a focused tool or interpreter, up to 30–40 for a large system/emulator/database), ordered by **observable capability**, not by complete subsystem:
    1. Walking-skeleton features — the thinnest path a user can exercise (e.g. read a file and echo tokens, load config and print it, run one opcode and show state).
    2. Capability deepenings — richer parsing/evaluation, drivers, domain services, control flow, built-ins, each ending with a runnable or named integration checkpoint (CLI/binary/test — not docs).
    3. Surfaces — transport adapters, interactive REPL / TUI, CLI orchestration, when not already unlocked by earlier slices.
    4. **Documentation last** — bilingual full `README.md` / `README-PT.md` and `docs/` as the highest ids in the suite (e.g. `NNN-documentation.md`, or a final consecutive block of doc-only specs). Feature specs add their tests to the harness from `002`. Do not invent an early Documentation spec because `000` mentions `docs/` in the workspace table.
- **Monorepo / multi-suite**: A root suite must not exhaust public documentation before component suites that own product code. If the root suite has a documentation spec, it is still the last id **in that suite**; **spec-implement-all** further defers documentation tasks until non-doc work across suites is drained. Prefer putting rich product docs in a final root documentation spec (or last ids) that depends on the features already specified in component suites — not as the first work after `001`/`002` when nested suites still define the product.

### Bootstrap files vs documentation-last

| First commit / foundation (required, non-doc) | Last ids only (documentation specs) |
| --- | --- |
| Root `LICENSE` (project license text) | Expanding README into full product narrative, API surface tables, long Highlights |
| Root `README.md` stub (name, one-line purpose, build/run pointers) via **skeleton-readme** (`Bootstrap Stub Mode`) | Full bilingual README depth beyond the stub |
| Root `README-PT.md` stub when the project is bilingual (same sections as the English stub) | `docs/**` guides (API, ABI, formats, emulator notes, …) |
| Constitution workspace rows naming `LICENSE` / `README*` / `docs/` as layout | Tasks that create or flesh out `docs/` and deep README content |

#### Canonical Classification (`non-doc` vs `documentation`)

This skill owns the canonical classification rule referenced by **spec-rewrite**, **spec-audit**, **spec-implement-next**, and **spec-implement-all**:

- A numbered spec (`001`..`NNN`) is **`documentation`** if **any** of the following holds:
  1. Its metadata header sets `- Kind: documentation`.
  2. Its filename slug matches `*documentation*.md`.
  3. Its `## Goal` and `## Tasks` are primarily publishing or expanding public guides under `docs/**` or turning the README stub into full product documentation.
- Every other numbered spec — including `001-foundation.md` (with bootstrap `README*` stub + `LICENSE`), `002-test-infrastructure.md`, feature/surface specs, and test-only specs — is **`non-doc`**.

Always set `- Kind: documentation` on documentation specs and omit `- Kind:` on `non-doc` specs so automated tools and loop scanners can classify specs unambiguously without guessing from prose.

---

## Directory Layout

All files live under `specs/` (using three-digit zero-padded IDs and kebab-case slugs):

```text
specs/
├── INDEX.md
├── TEMPLATE.md
├── 000-constitution.md
├── 001-foundation.md
├── 002-test-infrastructure.md
├── 003-<slug>.md
└── NNN-<slug>.md
```

---

## Canonical File Structures

### 1. `specs/INDEX.md`

`INDEX.md` is the entry point, state machine definition, dependency gate list, and catalog table.

```markdown
# Spec index

<Project Name> (<short one-line stack and purpose summary>) is defined by the specs in this directory. There is no checklist beside them.

Specs start as `draft`. Refine the text until it is stable. No source or test is added while a spec is `draft`.

When implementation opens, follow numeric order. One spec is `implementing` at a time. Inside it, implement the first unchecked task and stop. The next task starts only when work on it is opened. Prefer one git commit per task.

Task boxes live in the spec file, not here.

| Status | Meaning |
| --- | --- |
| `draft` | Text is in the tree and still being refined. Do not implement. |
| `specified` | Text is accepted. Still do not implement until it moves to `implementing`. |
| `implementing` | The one open spec. Its first unchecked task is the only work in progress. |
| `done` | Every task in that file is checked and its tests pass. |

## Order

`000` → `001` → `002` → … → `NNN`.

Gates:

- `001` establishes <foundation capability> before feature specs, including root `README*` stub and `LICENSE` from the first commit.
- `002` provides the build and test harness before feature specs (`003`..).
- Feature / surface specs (`003`..) complete before public documentation ids.
- Documentation specs are the last numbered ids; deep README content and `docs/` wait until code and tests for earlier specs exist. The bootstrap `README*` + `LICENSE` are already present from `001`.
- <Additional architectural gates explaining why earlier specs must be `done` before later ones.>

## Specs

| Id | Status | Depends on | Spec |
| --- | --- | --- | --- |
| 000 | `done` | none | [Constitution](000-constitution.md) |
| 001 | `<status>` | 000 | [Foundation](001-foundation.md) |
| 002 | `<status>` | 001 | [Test infrastructure](002-test-infrastructure.md) |
| 003 | `<status>` | 001, 002 | [<Feature title>](003-<slug>.md) |
| NNN | `<status>` | <earlier ids> | [Documentation](NNN-documentation.md) |
```

---

### 2. `specs/TEMPLATE.md`

`TEMPLATE.md` locks the section structure required of every numbered spec (`001`..`NNN`). Customize the parenthetical hints in `## Invariants`, `## Behavior`, and `## Acceptance` to match the project's language (Go packages/types, Rust crates/traits, C++ classes/headers, assembly routines/registers, Python modules). Include `- Kind: documentation` only on documentation specs (omit `- Kind:` on `non-doc` specs).

```markdown
# NNN — Title

- Status: `draft`
- Depends on: `000`
<!-- Add `- Kind: documentation` ONLY on final documentation specs; omit on code/test specs -->

## Goal

One sentence: the observable capability that exists when this spec is done (what a human can run or see).

## Invariants

Rules inherited from [000-constitution.md](000-constitution.md) that this spec must keep true. Add only the constraints that are specific here (types, packages/modules, interfaces, memory bounds, error handling, syntax rules).

## Behavior

The rules a caller can observe: public APIs, function signatures, structs/types, interfaces, return values, errors, side effects, and exact error messages. Numbers, formulas, and semantics live in this file. This text does not point at another implementation.

## Acceptance

The tests and human checkpoints that lock the rules above. Name the test files, test functions, CLI/demo commands, and demonstration scripts that verify each rule. When this spec exposes a usable surface, include at least one human-runnable checkpoint (binary, CLI, demo, or named test) — not “docs files exist”. If the checkpoint is only a named test (no CLI yet), say so explicitly. Weak “files exist / non-empty” acceptance is allowed only on documentation specs.

## Out of scope

What stays in a later spec. Name the spec id.

## Tasks

Check a box only in the change that implements that task. One change implements one task and stops. Set this spec to `done` in [INDEX.md](INDEX.md) only when every box is checked. Prefer one git commit per task. Keep each task atomic — do not join independent deliverables with "and".

- [ ] NNN.1 Short name — what becomes true, and which test or command locks it
```

---

### 3. `specs/000-constitution.md`

`000-constitution.md` defines the global invariants inherited by `001`..`NNN`. It never has implementation tasks (`## Tasks` is always `None. This constitution is inherited by all subsequent specifications.`).

Required sections in `000-constitution.md`:

```markdown
# 000 — Constitution

- Status: `<done|specified>`
- Depends on: none

## Goal

Lock the architectural rules, <language> conventions, data representations, domain invariants, command/API vocabulary, and project layout so implementations do not drift across specifications.

## Language

Code, comments, commit messages, documentation, and technical files are English. Files named `*-PT.md` are Brazilian Portuguese.

## Workspace

<Materialize the concrete repository layout from skeleton-scaffold (Contract Mode) and the stack's skeleton chain (skeleton-go, skeleton-rust, skeleton-cpp, skeleton-pascal, skeleton-python, skeleton-platformio, or skeleton-monorepo), plus skeleton-makefile, skeleton-deb when compiled CLI and `deb: true`, skeleton-ins when `ins: true`, skeleton-gitignore, and skeleton-readme. Map every top-level directory/file and internal package/crate/module to its role:>

| Directory / File | Role |
| --- | --- |
| `Makefile` | Build orchestrator and contributor entry point |
| `.make/` | Bash helper scripts (`build.sh`, `test.sh`, `quality.sh`, …) |
| `target/` | Build output (`target/debug/<project>`, `target/release/<project>`), git-ignored |
| `<project>/cmd/<project>/` | Application CLI entry point (`main.go`) |
| `<project>/internal/...` | <Role of each internal package/module/crate> |
| `specs/` | Architectural specifications governing the project |
| `LICENSE` | Project license (required from the first commit / foundation) |
| `README.md` | English overview (stub required from first commit; full depth in the last documentation spec) |
| `README-PT.md` | Brazilian Portuguese overview (stub with README when bilingual; full depth with documentation specs) |
| `docs/` | Public guides (created/filled by the last documentation specs, not by foundation) |

## Target environment & <Language> standards

- **Toolchain**: <Language and minimum version, e.g. Go 1.23+, Rust 1.80+, C++20, Python 3.12+>.
- **External Dependencies**: <List allowed third-party libraries or state "Standard library only">.
- **Formatting & Quality**: <Formatters, linters, and `make quality` expectations>.
- **Architecture & Entry Point**: <Import hierarchy, layer isolation rules, entry-point size/responsibility, clean exit codes>.

## <Domain Model / Memory Model / Data Representation & Limits>

<Document all project-wide data rules, numeric widths, normalization rules, limits table, state machines, safety defaults, or hardware cycle/memory models. Use numbered lists and markdown tables with exact values.>

## <Command Vocabulary / API Surface / Supported Platforms>

<When applicable, include tables of all supported commands, keywords, built-in functions, operators, drivers, or presets and which spec implements them.>

## Specs are the definition

Behavior is whatever the spec text says. A spec does not point to an external repository or non-existent tools. All interfaces, package boundaries, error messages, and behaviors live within these files.

## Tests & validation

<Describe the verification levels: unit test commands, package/module coverage, and integration/regression demo suites.>

## Work order

Specs follow numerical order: `000` through `NNN`. When extending or implementing:
- Specs begin as `draft` or `specified`.
- Exactly one spec is `implementing` at a time.
- Tasks are checked off one by one, with passing tests before marking the spec `done`.
- Implement code and tests for feature specs before public documentation specs. Root `README*` stub and `LICENSE` are required in the first commit / earliest foundation tasks; full bilingual README depth and `docs/` tasks run last.
- **spec-implement-all** drains non-documentation work across suites before documentation tasks.

## Out of scope

This spec does not implement executable code or package files.

## Tasks

None. This constitution is inherited by all subsequent specifications.
```

---

### 4. Numbered Specifications (`specs/001-foundation.md` .. `specs/NNN-<slug>.md`)

`001-foundation.md` and `002-test-infrastructure.md` use those filenames. From `003` on, the slug is kebab-case and names the capability. Every numbered spec must follow `TEMPLATE.md` exactly:

1. **Header & Metadata**:
   ```markdown
   # NNN — Title

   - Status: `<draft|specified|implementing|done>`
   - Depends on: `<000, ...>`
   <!-- Optional, required on documentation specs only: `- Kind: documentation` -->
   ```
2. **`## Goal`**:
   - Exactly **one sentence** stating the **observable** capability that exists when this spec is done (what a human can run or see).
3. **`## Invariants`**:
   - Start with `From [000-constitution.md](000-constitution.md):` followed by bullet points stating the specific constitutional rules this spec relies on or enforces, plus local package/type/boundary invariants.
4. **`## Behavior`**:
   - Group into clear `###` subsections by component, package/module, struct/type, or algorithm step.
   - Include concrete code blocks showing exact data structures, type definitions, interfaces/traits, function signatures, or EBNF grammars when applicable.
   - Specify step-by-step observable behavior, edge cases, boundary values, return values, and **exact error strings** (e.g., ``?SYNTAX ERROR``, ``Cannot open file: <path>\n``).
5. **`## Acceptance`**:
   - List the exact test files (e.g., `internal/lexer/lexer_test.go`), test function names (`Test*`), and CLI/demo commands that lock every rule in `## Behavior`.
   - Include at least one human-runnable checkpoint when the spec exposes a usable surface (binary, CLI, demo, or named test). Do **not** use “create `docs/`” or “full README narrative” as the checkpoint for harness or feature specs. Foundation **may** (and usually **must**) accept existence of the bootstrap `README*` stub and `LICENSE` as part of early tasks — that is not documentation-last work. If the only checkpoint is a named unit/integration test (no CLI yet), state that explicitly. Pure prerequisite specs may justify a test-only checkpoint in one short clause.
   - On documentation specs only, acceptance may include bilingual pairing, link checks, non-empty `docs/` files, and expanded README content beyond the stub.
6. **`## Out of scope`**:
   - Bullet list of related capabilities deferred to later specs, explicitly naming the target spec ID in backticks (e.g., `- Expression evaluation (\`005\`).`).
7. **`## Tasks`**:
   - When tasks are unchecked (`[ ]`), optionally include the standard execution instruction paragraph from `TEMPLATE.md`.
   - List tasks in implementation order as:
     ```markdown
     - [ ] NNN.1 <Short name> — <what becomes true, and which test or command locks it>.
     - [ ] NNN.2 <Short name> — <what becomes true, and which test or command locks it>.
     ```
   - Each task is one atomic, testable commit unit (typically 2–7 per spec). Split when a bullet would create types **and** wire CLI **and** add unrelated tests in one commit. Do not join independent deliverables with "and". Keep one task aggregated only when Behavior/Acceptance show an indivisible unit (e.g. a new symbol plus its locking test that cannot compile halfway).

---

## Updating an Existing Suite

When `specs/` already exists, do not rewrite the whole suite by default. Reconcile drift against code and tests, tighten weak Goals/Acceptance/Tasks, add the next vertical slice as `NNN+1` (or split an oversized draft), and preserve stable ids/slugs unless the user asks to renumber. When the suite has evolved into a delta log or drifted significantly and you want a clean state-only suite rebuilt from the current codebase, use **spec-rewrite** instead. After generating or updating, prefer running **spec-audit** before **spec-implement-next** / **spec-implement-all**.

---

## Executing Tasks from Specs

When a repository has `specs/` and the user asks to implement work from it, do not improvise a second loop:

- **Rewrite an evolved suite from current code/tests** — follow **spec-rewrite** (zero-delta, runs **spec-audit** automatically at the end).
- **Tighten the suite text before implementing** — follow **spec-audit** (especially after a fresh or updated write).
- **One task, then a commit** — follow **spec-implement-next**.
- **Every open task, one commit each** — follow **spec-implement-all**.

One spec is `implementing` at a time. One task is implemented per commit. Promoting the next spec happens on the next **spec-implement-next** run, not inside the run that marked the previous spec `done`.

---

## Validation Checklist

Before finishing, verify all of the following:

- [ ] **skeleton-scaffold** (Contract Mode) and the full applicable chain (`skeleton-<lang>`, `skeleton-makefile`, `skeleton-deb` for compiled CLIs when `deb: true`, `skeleton-ins` when `ins: true`, `skeleton-gitignore`, `skeleton-readme`) were loaded, `.skeleton.yaml` was honored (and specified in `000`/`001` with all five keys), and concrete rules were materialized across `000`, `001`, `002`, optional packaging, and final documentation specs (canonical `projectname/`/`project_name/` layout, Makefile opening lines/single alphabetical `.PHONY`/`.make/` scripts/`quality` with tests/no target aliases, `build` (debug) / `build-linux` (Linux release) profiles with `build-windows` when `windows: true` or `ins: true` or legacy `AGENTS.md` names Windows, `install`/`uninstall` (`~/.local/bin`) only when `install: true`, simple release-copy `install-system`/`uninstall-system` (`/usr/local/bin`, `sudo` only if needed) only when `install_system: true`, `deb` (manual `dpkg` install only) when `deb: true`, `ins` (NSIS setup `.exe`) when `ins: true`, bannered `.gitignore` with `dist/` only when `deb: true` or `ins: true` and no AI tooling ignores, and bootstrap README stub → full bilingual README).
- [ ] `specs/INDEX.md`, `specs/TEMPLATE.md`, `specs/000-constitution.md`, `specs/001-foundation.md`, `specs/002-test-infrastructure.md`, and every later `specs/003-*.md`..`specs/NNN-*.md` exist.
- [ ] No other file uses the id `001` or `002`. `002-test-infrastructure.md` depends only on `001`.
- [ ] Every file in `specs/` is written 100% in English.
- [ ] Every link in `specs/INDEX.md` resolves to an existing file in `specs/`, and every numbered spec file is listed in `specs/INDEX.md`.
- [ ] Every numbered spec (`001`..`NNN`) contains the exact six sections from `TEMPLATE.md` in order: `## Goal`, `## Invariants`, `## Behavior`, `## Acceptance`, `## Out of scope`, `## Tasks`.
- [ ] `000-constitution.md` has `## Tasks` set to `None. This constitution is inherited by all subsequent specifications.`
- [ ] No spec references external repositories or unstated behavior ("Specs are the definition").
- [ ] Each numbered spec (`001`..`NNN`) states an observable outcome in `## Goal` / `## Acceptance`, or an explicit one-clause justification that this slice is a pure prerequisite with a test-only checkpoint.
- [ ] Human checkpoints for non-documentation specs are CLI/binary/demo/named tests — not “`docs/` files exist”. Foundation may lock bootstrap `README*` + `LICENSE`.
- [ ] `001-foundation` (or the earliest rebuild commit) requires root `LICENSE` and `README.md` stub (`README-PT.md` when bilingual).
- [ ] Every documentation / deep-README / `docs/` spec carries `- Kind: documentation` and sits in the **last** consecutive documentation block; no Documentation spec sits before feature specs in the same suite.
- [ ] No obvious multi-deliverable task remains without an indivisible-commit justification.
- [ ] If `TODO.md` existed, 100% of its items are represented in `## Tasks` across `001`..`NNN`, and `TODO.md` is removed if confirmed by the user.
- [ ] If a persistent project memory tool is available in the session, durable architectural decisions established in the suite were recorded (without duplicating spec prose).
- [ ] **spec-audit** is recommended next before implementation starts.

## Related Skills

- **skeleton-scaffold** — Project layout conventions (`skeleton-go`, `skeleton-rust`, `skeleton-cpp`, `skeleton-pascal`, `skeleton-python`, `skeleton-platformio`, `skeleton-monorepo`) reflected in `000-constitution.md`
- **skeleton-makefile** — Standard `Makefile` and `.make/` targets documented in the constitution and build/test specs
- **skeleton-deb** — Standard Debian `.deb` packaging target (`deb`, binary at `/usr/bin`; manual `dpkg` install) for compiled CLIs when documented in foundation/harness specs
- **skeleton-ins** — Windows NSIS installer target (`ins`, setup `.exe` in `dist/`) for compiled CLIs when `ins: true`
- **skeleton-gitignore** — Canonical `.gitignore` sections referenced in the constitution
- **skeleton-readme** — Bootstrap `README*` stub (first commit) vs full bilingual depth; `docs/` and deep README land in last documentation specs
- **git-commit-suggest** — Suggest Conventional Commits commands after completing each spec task
- **spec-rewrite** — Rewrite an existing `specs/` suite from scratch around current code/tests (zero-delta) and run **spec-audit** automatically
- **spec-audit** — Structural and cross-spec audit (docs-last, human checkpoints, atomic-task splits); run after write, before implement
- **spec-implement-next** — Implement the next unchecked task and commit it (defers docs while code work remains)
- **spec-implement-all** — Drain non-doc work across suites, then documentation tasks

