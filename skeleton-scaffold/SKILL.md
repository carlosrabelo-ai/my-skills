---
name: skeleton-scaffold
description: >-
  Central orchestrator with two modes: Apply Mode (detects project type, applies
  one language/platform skeleton, then chains skeleton-makefile, skeleton-deb
  for compiled CLIs, skeleton-gitignore, and skeleton-readme) and Contract Mode
  (read-only layout and tooling specification consumed by spec-write,
  spec-rewrite, spec-audit, and spec-implement-next).
mode: agent
category: project
shared: true
---

# Skeleton Scaffold

**Single entry point** for scaffolding or reorganizing a repository:

1. Detect the stack using **## Detection** (below).
2. Apply **one** matching language or platform skeleton (that skill owns all layout rules — do not duplicate them here).
3. Chain the post-layout skills in **## Workflow** — do not stop after the language skeleton alone.

Project inventory docs may list skills but must **not** redefine detection; keep this file as the canonical table.

## Detection

Inspect the current directory (or the user-provided root) for these signals:

| Signal | Skeleton |
|--------|----------|
| `go.mod` | skeleton-go |
| `pyproject.toml`, `setup.py`, `setup.cfg`, `requirements.txt` | skeleton-python |
| `Cargo.toml` | skeleton-rust |
| `*.pas`, `*.pp`, `*.lpr`, `*.lpi`, or `fpc.cfg` | skeleton-pascal |
| `CMakeLists.txt`, `compile_commands.json`, or substantial `*.cpp` / `*.hpp` under `src/` (general C++ application or library) | skeleton-cpp |
| `platformio.ini`, or unambiguous Arduino / ESP8266 / ESP32 embedded layout without the general C++ row above | skeleton-platformio |
| Multiple top-level or clear per-component language roots (e.g. several `go.mod`, mixed stacks, or orchestrator + components) | skeleton-monorepo |
| None of the above | Ask the user |

**Tie-breaks:**

- If several rows could match a **multi-language git root**, prefer **skeleton-monorepo**, then apply the per-component skeleton inside each component directory as that component’s skill describes.
- If a root `Cargo.toml` is a `[workspace]` with multiple members, prefer **skeleton-monorepo**, then apply **skeleton-rust** inside each member package.
- If both **skeleton-cpp** and **skeleton-platformio** could match, prefer **skeleton-platformio** only when `platformio.ini` or embedded intent is clear; otherwise prefer **skeleton-cpp**.
- If **skeleton-pascal** matches together with another language row at the same root, ask the user which skeleton to apply.

## Project Configuration (`.skeleton.yaml`)

An optional YAML file at the repository root (`.skeleton.yaml`) toggles optional scaffolding, Makefile, packaging, `.gitignore`, and README capabilities. In a monorepo, a component-level `<component>/.skeleton.yaml` overrides root keys for that component.

| Key | Default | Controls |
| --- | --- | --- |
| `install` | `true` | User-local `make install` / `make uninstall` (`~/.local/bin` or `$PREFIX/bin`) and `.make/install.sh` / `.make/uninstall.sh` |
| `package` | `true` (compiled Go/C++/Rust/Pascal CLIs), `false` otherwise | `skeleton-deb` `make package` (`.deb` in `dist/`, manual `dpkg` install only), `.make/package.sh`, `dist/` in `.gitignore` (compiled stacks), and `dist/` removal in `.make/clean.sh` |
| `install_system` | `true` (compiled Go/C++/Rust/Pascal CLIs), `false` otherwise | `make install-system` / `make uninstall-system` (simple copy/remove of `target/release/<binary>` in `/usr/local/bin`, `sudo` only if needed) and `.make/install-system.sh` / `.make/uninstall-system.sh` |
| `windows` | `false` (legacy fallback: `true` if `AGENTS.md` names Windows when key is omitted) | `make build-windows` and `.make/build-windows.sh` |

All four flags are independent (`install-system` copies `target/release/<binary>` directly to `/usr/local/bin` and does not use `.deb`).

Example for a project without install, packaging, or Windows cross-compilation:

```yaml
install: false
package: false
install_system: false
windows: false
```

## Workflow

1. **Detect** using the table above, and read `.skeleton.yaml` if present (otherwise apply the defaults above).
2. **Confirm** with the user (example: *"Detected: C++. Applying skeleton-cpp — proceed?"*).
3. **Apply** the chosen skeleton — read and follow that skill’s full instructions.
4. **Apply skeleton-makefile** — read and follow that skill for the Makefile(s) this stack owns (repo root after a single-stack layout; root orchestrator after **skeleton-monorepo**; also each component Makefile when the layout skill left them non-canonical), honoring `.skeleton.yaml` flags (`install`, `package`, `install_system`, `windows`). Do **not** skip this step because the language skill already wrote a Makefile — **skeleton-makefile** is the canonical structure pass.
5. **Apply skeleton-deb** when the chosen layout is **skeleton-go**, **skeleton-cpp**, **skeleton-rust**, or **skeleton-pascal** **and** `package: true` in `.skeleton.yaml` (compiled CLI packaging: `package` target and `.make/package.sh`; no `deb` alias; `.deb` installation/removal is always manual via `dpkg`). Skip when `package: false`, and skip for **skeleton-python**, **skeleton-platformio**, and **skeleton-monorepo** at the git root (monorepo components get deb from their language skeleton / a later per-component pass when `package: true`).
6. **Apply skeleton-gitignore** — create or update `.gitignore`. Include `dist/` for compiled stacks only when `package: true` in `.skeleton.yaml` (omit `dist/` when `package: false`). For Go, confirm the source folder stays tracked: `/binary-name` plus `!/binary-name/`, never a bare binary name. From the git root, `git check-ignore -v projectname/cmd/*/main.go` must print nothing (monorepo: `component/projectname/cmd/*/main.go`). For Rust, ignore `target/` (and `dist/` if `package: true`); `git check-ignore -v projectname/src/main.rs` must print nothing. For Go, C++, and Pascal, ignore `target/` (and `dist/` if `package: true`; build output lives in `target/debug/` and `target/release/`); for Pascal also ignore `*.ppu` and `*.o`; do not ignore `*.pas` or `*.lpr`; `git check-ignore -v projectname/src/main.pas` must print nothing.
7. **Apply skeleton-readme** — create or update `README.md` (and bilingual files per that skill), documenting only the targets enabled by `.skeleton.yaml`.

## Spec Integration (Contract Mode)

When consulted by **spec-write**, **spec-rewrite**, **spec-audit**, or **spec-implement-next**, **skeleton-scaffold** operates in **Contract Mode** rather than Apply Mode:

1. **Detect the stack and config:** use **## Detection** above, or on greenfield repositories with no source/build files yet, read the stack from `specs/000-constitution.md`, `TODO.md`, `AGENTS.md`, or the user's prompt (ask if still ambiguous). Read `.skeleton.yaml` if present (or user-stated capability overrides on greenfield repos) using the defaults in **## Project Configuration (`.skeleton.yaml`)**.
2. **Do not create or edit code/build files during spec authoring or audit:** **spec-write**, **spec-rewrite**, and **spec-audit** only read this contract to write or validate `specs/`; actual file creation happens later during implementation or Apply Mode.
3. **Resolve the full chain:** load the matching language/platform skeleton plus **skeleton-makefile**, **skeleton-deb** (only when the stack is a compiled CLI in Go, C++, Rust, or Pascal **and** `package: true` — including compiled CLI components inside a monorepo; skip when `package: false`, for pure libraries, Python, and PlatformIO), **skeleton-gitignore**, and **skeleton-readme**.
4. **Materialize concrete rules in the specs:** following *"Specs are the definition"*, spell out exact directory paths, Makefile targets, `.make/*.sh` scripts, ignore rules, and packaging steps directly inside `specs/` — never write a vague pointer such as *"follow skeleton-rust"*.

### Chain → Spec Suite Mapping

| Chain step | Target specs | Concrete contract to materialize |
| --- | --- | --- |
| **skeleton-scaffold** + `skeleton-<lang>` | `000-constitution.md`, `001-foundation.md` | Exact directory tree (`projectname/` for Go/C++/Rust/Pascal; `project_name/` for Python; `src/` for PlatformIO; per-component roots for monorepo), module/manifest location, `.skeleton.yaml` whenever any key differs from default, build output in gitignored `target/` for compiled stacks (`target/debug/` from `make build`, `target/release/` from `make build-linux`; no `bin/.gitkeep`), and minimal runnable entry point |
| **skeleton-gitignore** | `000-constitution.md`, `001-foundation.md` | Bannered sections (`SECRETS`, `<STACK>` including `dist/` for compiled CLIs only when `package: true`, `EDITORS`, `OS`; `EXCEPTIONS` if needed), no AI/agent tooling ignores, source-not-ignored check (`git check-ignore`) |
| **skeleton-readme** (`Bootstrap Stub Mode`) + `LICENSE` | `001-foundation.md` | Root `LICENSE`, `README.md` stub, and matching `README-PT.md` stub (when bilingual) in the earliest task/commit |
| **skeleton-makefile** | `000-constitution.md`, `002-test-infrastructure.md` | Root `Makefile` (plus `projectname/Makefile` for C++/Rust/Pascal), executable `.make/*.sh`, `MAKEFLAGS += --no-print-directory`, `.DEFAULT_GOAL := help`, single alphabetical `.PHONY`, `grep+awk` `help`, `quality` including tests, `clean` removing `target/` (and `dist/` when `package: true`), build profiles for compiled stacks (`build` = debug, `build-linux` = release, `build-windows` only when `windows: true` or legacy `AGENTS.md` names Windows), user-local `install`/`uninstall` (`~/.local/bin`, from the release binary) only when `install: true`, system-wide `install-system`/`uninstall-system` (`/usr/local/bin`, simple copy/remove of `target/release/<binary>`, `sudo` only if needed) only when `install_system: true`, and no target aliases (one canonical target per action) |
| **skeleton-deb** (compiled Go/C++/Rust/Pascal CLIs with `package: true`) | `000-constitution.md`, `002-test-infrastructure.md` or `non-doc` packaging spec | `package` target (no `deb` alias) packaging the release binary from `target/release/`, `.make/package.sh`, binary staged to `/usr/bin`, `.deb` output under `dist/`; installation and removal are always manual (`sudo dpkg -i` / `sudo dpkg -r`), never via `install-system`. Skip completely when `package: false` |
| **skeleton-readme** (full structure + bilingual sync) | Final `NNN-documentation.md` (`- Kind: documentation`) | Full canonical README section order, `Highlights`, `Development` targets matching `.skeleton.yaml`, and identical section structure in `README-PT.md` |

## Notes

- If detection is ambiguous, ask the user to pick a skeleton.
- Never apply more than one **language/platform** skeleton to the same component directory at once.
- In monorepos: fix each component with its skeleton first; use **skeleton-monorepo** for the git root orchestrator layout; still run **skeleton-makefile** on the root orchestrator Makefile afterward.
- Related skills listed under a language skeleton are **not** a substitute for this chain — **skeleton-scaffold** must invoke makefile (and deb when applicable) explicitly.
- After scaffolding or reorganizing, common next steps are **git-commit-suggest** (to commit changes with `git commit`) and **spec-write** (when setting up or updating a `specs/` suite).

## Delegated and chained skills

| Phase | Skills |
|-------|--------|
| Layout (pick one) | **skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**, **skeleton-python**, **skeleton-platformio**, **skeleton-monorepo** |
| Always after layout | **skeleton-makefile** |
| After layout when Go / C++ / Rust / Pascal | **skeleton-deb** |
| Always after makefile (and deb if any) | **skeleton-gitignore**, then **skeleton-readme** |

## Related Skills

- **skeleton-go** — Layout when `go.mod` is detected
- **skeleton-python** — Layout when Python packaging signals are detected
- **skeleton-cpp** — Layout for general C++ applications/libraries
- **skeleton-rust** — Layout when `Cargo.toml` is detected
- **skeleton-pascal** — Layout when Free Pascal sources (`.pas`, `.lpr`, `.lpi`) are detected
- **skeleton-platformio** — Layout for PlatformIO Arduino (ESP32 / ESP8266)
- **skeleton-monorepo** — Layout when multiple language roots share one git repo
- **skeleton-makefile** — Always chained after the layout skill (canonical Make structure)
- **skeleton-deb** — Chained after makefile for Go / C++ / Rust / Pascal compiled CLIs
- **skeleton-gitignore** — Always chained after makefile (and deb if any)
- **skeleton-readme** — Always chained after gitignore
- **git-commit-suggest** — Suggest the `git commit` command once scaffolding is complete
- **spec-write** — Consumes this skill's Contract Mode and chain when authoring `000`..`NNN`
- **spec-rewrite** — Consumes this skill's Contract Mode and chain when rewriting `specs/` from current code/tests
- **spec-audit** — Audits `specs/` layout and tooling contracts against this skill's chain
- **spec-implement-next** — Consults this chain whenever a spec task creates or changes layout, Makefile, deb packaging, `.gitignore`, or README files
