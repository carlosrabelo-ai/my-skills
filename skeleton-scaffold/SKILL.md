---
name: skeleton-scaffold
description: >-
  Central orchestrator with two modes: Apply Mode (detects project type, always
  adapts directory structure and .skeleton.yaml, applies one language/platform
  skeleton, then chains makefile, deb/ins, gitignore, and readme) and Contract
  Mode (read-only layout and tooling specification consumed by spec-write,
  spec-rewrite, spec-audit, and spec-implement-next).
mode: agent
category: project
shared: true
---

# Skeleton Scaffold

**Single entry point** for scaffolding or reorganizing a repository:

1. Detect the stack using **## Detection** (below).
2. Always adapt the directory structure **and** `.skeleton.yaml` in the directory where this skill is running (see **## Structure and Configuration Adaptation**).
3. Apply **one** matching language or platform skeleton (that skill owns all layout rules — do not duplicate them here).
4. Chain the post-layout skills in **## Workflow** — do not stop after the language skeleton alone.

Apply Mode never skips adaptation because the tree or the config "already looks fine". Contract Mode stays read-only.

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

`.skeleton.yaml` at the repository root is the capability config for scaffolding, Makefile, packaging, `.gitignore`, and README. Apply Mode **always** creates or rewrites this file so every key below is present with an explicit boolean. In a monorepo, a component-level `<component>/.skeleton.yaml` overrides root keys for that component and is adapted the same way.

| Key | Default | Controls |
| --- | --- | --- |
| `install` | `true` | User-local `make install` / `make uninstall` (`~/.local/bin` or `$PREFIX/bin`) and `.make/install.sh` / `.make/uninstall.sh` |
| `deb` | `true` (compiled Go/C++/Rust/Pascal CLIs), `false` otherwise | `skeleton-deb` `make deb` (`.deb` in `dist/`, manual `dpkg` install only), `.make/deb.sh`, `dist/` in `.gitignore` (compiled stacks), and `dist/` removal in `.make/clean.sh` |
| `install_system` | `true` (compiled Go/C++/Rust/Pascal CLIs), `false` otherwise | `make install-system` / `make uninstall-system` (simple copy/remove of `target/release/<binary>` in `/usr/local/bin`, `sudo` only if needed) and `.make/install-system.sh` / `.make/uninstall-system.sh` |
| `windows` | `false` (legacy fallback: `true` if `AGENTS.md` names Windows when key is omitted) | `make build-windows` and `.make/build-windows.sh` |
| `ins` | `false` | `skeleton-ins` `make ins` (NSIS setup `.exe` in `dist/`), `.make/ins.sh`; also forces `build-windows` because the installer ships `target/release/<binary>.exe` |

A leftover `package:` key in an existing `.skeleton.yaml` is a legacy alias for `deb:`. On Apply Mode, rewrite it to `deb:` with the same boolean and stop emitting `package`.

The flags are independent, with one coupling: `ins: true` requires the Windows release binary, so enable `build-windows` when `ins: true`. `install-system` copies `target/release/<binary>` directly to `/usr/local/bin` and does not use `.deb`. `ins` does not use `.deb` either. `dist/` is ignored when `deb: true` **or** `ins: true`.

Example for a project without install, Debian packaging, Windows cross-compilation, or a Windows installer:

```yaml
install: false
deb: false
install_system: false
windows: false
ins: false
```

Example for a compiled CLI that ships Linux `.deb` packages and a Windows installer:

```yaml
install: true
deb: true
install_system: true
windows: true
ins: true
```

Development always happens on Linux: `make build` is the debug build (`target/debug/`). Final Linux and Windows binaries come from `make build-linux` and `make build-windows`.

## Structure and Configuration Adaptation

When this skill runs in Apply Mode, adapt **both** the project structure and `.skeleton.yaml` in the directory where it is running (current working directory, or the git root / component root that Detection established). Do this even when Detection finds an already-canonical language layout.

### Configuration file

1. Locate `.skeleton.yaml` at that root. In a monorepo, also adapt each `<component>/.skeleton.yaml` that exists or that the component pass creates.
2. If the file is missing, create it. Infer booleans from the current Makefile / `AGENTS.md` when those signals are unambiguous; otherwise write the stack defaults from the table above.
3. If the file exists, keep explicit user booleans, then rewrite the file to the current schema:
   - Rename leftover `package:` to `deb:` with the same boolean and drop `package`.
   - Add any missing key (`install`, `deb`, `install_system`, `windows`, `ins`) using inference or the stack default.
   - Write all five keys, one per line, in that order.
4. If `ins: true`, also write `windows: true` (the installer needs `build-windows`).
5. After rewriting, use this file — not leftover Makefile target names — as the source of truth for later chain steps.

Inference when a key is missing:

| Key | Infer `true` when | Otherwise |
| --- | --- | --- |
| `install` | Makefile has `install` | stack default (`true`) |
| `deb` | Makefile has `deb` or legacy `package` | stack default |
| `install_system` | Makefile has `install-system` | stack default |
| `windows` | Makefile has `build-windows`, or `AGENTS.md` names Windows | `false` |
| `ins` | Makefile has `ins` | `false` |

### Structure

Adapt the live tree to the detected skeleton chain:

1. Apply the language/platform layout rules (named source folder, `target/debug/` and `target/release/` for compiled stacks, `.make/` scripts, and so on).
2. Adapt the Makefile in the same directory — plus any paired `projectname/Makefile` for C++/Rust/Pascal — to the current conventions. Do not leave a legacy Makefile because it "already builds".
3. For compiled Go/C++/Rust/Pascal stacks: keep `build` as the **debug** build (`target/debug/`); ensure `build-linux` is the Linux **release** build (`target/release/`); add `build-windows` only when `windows: true` or `ins: true`.
4. Rename a legacy `package` target to `deb` and `.make/package.sh` to `.make/deb.sh` when `deb: true`; remove `package` entirely when `deb: false`.
5. Add `ins` and `.make/ins.sh` only when `ins: true`; remove them when `ins: false`.
6. Keep `install` / `uninstall` and `install-system` / `uninstall-system` gated by `install` and `install_system`.
7. Align `.gitignore`, README Development/Installation lines, and `.make/clean.sh` with the rewritten flags (`dist/` only when `deb: true` or `ins: true`).
8. Delegate remaining Makefile structure (opening lines, `.PHONY`, help, `.make/` scripts) to **skeleton-makefile**.

## Workflow

1. **Detect** using the table above.
2. **Confirm** with the user (example: *"Detected: C++. Applying skeleton-cpp — proceed?"*).
3. **Adapt structure and configuration** — run **## Structure and Configuration Adaptation** so `.skeleton.yaml` is created or rewritten and the live tree is brought to the current conventions.
4. **Apply** the chosen skeleton — read and follow that skill’s full instructions, honoring the rewritten `.skeleton.yaml`.
5. **Apply skeleton-makefile** — read and follow that skill for the Makefile(s) this stack owns (repo root after a single-stack layout; root orchestrator after **skeleton-monorepo**; also each component Makefile when the layout skill left them non-canonical), honoring `.skeleton.yaml` flags (`install`, `deb`, `install_system`, `windows`, `ins`). Do **not** skip this step because the language skill already wrote a Makefile — **skeleton-makefile** is the canonical structure pass. Re-run the Makefile part of **## Structure and Configuration Adaptation** on the Makefile in the directory where this skill is running.
6. **Apply skeleton-deb** when the chosen layout is **skeleton-go**, **skeleton-cpp**, **skeleton-rust**, or **skeleton-pascal** **and** `deb: true` in `.skeleton.yaml` (compiled CLI packaging: `deb` target and `.make/deb.sh`; `.deb` installation/removal is always manual via `dpkg`). Skip when `deb: false`, and skip for **skeleton-python**, **skeleton-platformio**, and **skeleton-monorepo** at the git root (monorepo components get deb from their language skeleton / a later per-component pass when `deb: true`).
7. **Apply skeleton-ins** when the chosen layout is a compiled CLI **and** `ins: true` (NSIS installer: `ins` target and `.make/ins.sh`; requires `build-windows`). Skip when `ins: false`, and skip for Python, PlatformIO, and the monorepo git root (components get ins from a later per-component pass when `ins: true`).
8. **Apply skeleton-gitignore** — create or update `.gitignore`. Include `dist/` for compiled stacks only when `deb: true` or `ins: true` in `.skeleton.yaml` (omit `dist/` when both are false). For Go, confirm the source folder stays tracked: `/binary-name` plus `!/binary-name/`, never a bare binary name. From the git root, `git check-ignore -v projectname/cmd/*/main.go` must print nothing (monorepo: `component/projectname/cmd/*/main.go`). For Rust, ignore `target/` (and `dist/` if `deb: true` or `ins: true`); `git check-ignore -v projectname/src/main.rs` must print nothing. For Go, C++, and Pascal, ignore `target/` (and `dist/` if `deb: true` or `ins: true`; build output lives in `target/debug/` and `target/release/`); for Pascal also ignore `*.ppu` and `*.o`; do not ignore `*.pas` or `*.lpr`; `git check-ignore -v projectname/src/main.pas` must print nothing.
9. **Apply skeleton-readme** — create or update `README.md` (and bilingual files per that skill), documenting only the targets enabled by `.skeleton.yaml`.

## Spec Integration (Contract Mode)

When consulted by **spec-write**, **spec-rewrite**, **spec-audit**, or **spec-implement-next**, **skeleton-scaffold** operates in **Contract Mode** rather than Apply Mode:

1. **Detect the stack and config:** use **## Detection** above, or on greenfield repositories with no source/build files yet, read the stack from `specs/000-constitution.md`, `TODO.md`, `AGENTS.md`, or the user's prompt (ask if still ambiguous). Read `.skeleton.yaml` if present (or user-stated capability overrides on greenfield repos) using the defaults in **## Project Configuration (`.skeleton.yaml`)**. Treat a leftover `package:` key as `deb:`. Specs must materialize the five current keys even when they match the defaults.
2. **Do not create or edit code/build files during spec authoring or audit:** **spec-write**, **spec-rewrite**, and **spec-audit** only read this contract to write or validate `specs/`; actual file creation happens later during implementation or Apply Mode.
3. **Resolve the full chain:** load the matching language/platform skeleton plus **skeleton-makefile**, **skeleton-deb** (only when the stack is a compiled CLI in Go, C++, Rust, or Pascal **and** `deb: true` — including compiled CLI components inside a monorepo; skip when `deb: false`, for pure libraries, Python, and PlatformIO), **skeleton-ins** (only when the same compiled CLI stacks have `ins: true`), **skeleton-gitignore**, and **skeleton-readme**.
4. **Materialize concrete rules in the specs:** following *"Specs are the definition"*, spell out exact directory paths, Makefile targets, `.make/*.sh` scripts, ignore rules, and packaging steps directly inside `specs/` — never write a vague pointer such as *"follow skeleton-rust"*.

### Chain → Spec Suite Mapping

| Chain step | Target specs | Concrete contract to materialize |
| --- | --- | --- |
| **skeleton-scaffold** + `skeleton-<lang>` | `000-constitution.md`, `001-foundation.md` | Exact directory tree (`projectname/` for Go/C++/Rust/Pascal; `project_name/` for Python; `src/` for PlatformIO; per-component roots for monorepo), module/manifest location, `.skeleton.yaml` with explicit `install` / `deb` / `install_system` / `windows` / `ins` keys, build output in gitignored `target/` for compiled stacks (`target/debug/` from `make build`, `target/release/` from `make build-linux`; no `bin/.gitkeep`), and minimal runnable entry point |
| **skeleton-gitignore** | `000-constitution.md`, `001-foundation.md` | Bannered sections (`SECRETS`, `<STACK>` including `dist/` for compiled CLIs only when `deb: true` or `ins: true`, `EDITORS`, `OS`; `EXCEPTIONS` if needed), no AI/agent tooling ignores, source-not-ignored check (`git check-ignore`) |
| **skeleton-readme** (`Bootstrap Stub Mode`) + `LICENSE` | `001-foundation.md` | Root `LICENSE`, `README.md` stub, and matching `README-PT.md` stub (when bilingual) in the earliest task/commit |
| **skeleton-makefile** | `000-constitution.md`, `002-test-infrastructure.md` | Root `Makefile` (plus `projectname/Makefile` for C++/Rust/Pascal), executable `.make/*.sh`, `MAKEFLAGS += --no-print-directory`, `.DEFAULT_GOAL := help`, single alphabetical `.PHONY`, `grep+awk` `help`, `quality` including tests, `clean` removing `target/` (and `dist/` when `deb: true` or `ins: true`), build profiles for compiled stacks (`build` = debug, `build-linux` = Linux release, `build-windows` when `windows: true` or `ins: true` or legacy `AGENTS.md` names Windows), user-local `install`/`uninstall` (`~/.local/bin`, from the Linux release binary) only when `install: true`, system-wide `install-system`/`uninstall-system` (`/usr/local/bin`, simple copy/remove of `target/release/<binary>`, `sudo` only if needed) only when `install_system: true`, and no target aliases (one canonical target per action) |
| **skeleton-deb** (compiled Go/C++/Rust/Pascal CLIs with `deb: true`) | `000-constitution.md`, `002-test-infrastructure.md` or `non-doc` packaging spec | `deb` target packaging the Linux release binary from `target/release/`, `.make/deb.sh`, binary staged to `/usr/bin`, `.deb` output under `dist/`; installation and removal are always manual (`sudo dpkg -i` / `sudo dpkg -r`), never via `install-system`. Skip completely when `deb: false` |
| **skeleton-ins** (compiled Go/C++/Rust/Pascal CLIs with `ins: true`) | `000-constitution.md`, `002-test-infrastructure.md` or `non-doc` packaging spec | `ins` target packaging the Windows release binary from `target/release/<binary>.exe`, `.make/ins.sh`, NSIS setup `.exe` under `dist/`; running the installer is always manual on Windows. Skip completely when `ins: false` |
| **skeleton-readme** (full structure + bilingual sync) | Final `NNN-documentation.md` (`- Kind: documentation`) | Full canonical README section order, `Highlights`, `Development` targets matching `.skeleton.yaml`, and identical section structure in `README-PT.md` |

## Notes

- If detection is ambiguous, ask the user to pick a skeleton.
- Never apply more than one **language/platform** skeleton to the same component directory at once.
- In monorepos: adapt the root `.skeleton.yaml` and structure first; fix each component with its skeleton (and component `.skeleton.yaml` when present); use **skeleton-monorepo** for the git root orchestrator layout; still run **skeleton-makefile** on the root orchestrator Makefile afterward.
- Apply Mode always adapts structure and `.skeleton.yaml`. Do not leave a missing or legacy config file in place.
- Related skills listed under a language skeleton are **not** a substitute for this chain — **skeleton-scaffold** must invoke makefile (and deb / ins when applicable) explicitly.
- After scaffolding or reorganizing, common next steps are **git-commit-suggest** (to commit changes with `git commit`) and **spec-write** (when setting up or updating a `specs/` suite).

## Delegated and chained skills

| Phase | Skills |
|-------|--------|
| Layout (pick one) | **skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**, **skeleton-python**, **skeleton-platformio**, **skeleton-monorepo** |
| Always after layout | **skeleton-makefile** |
| After layout when Go / C++ / Rust / Pascal | **skeleton-deb** (when `deb: true`), **skeleton-ins** (when `ins: true`) |
| Always after makefile (and deb / ins if any) | **skeleton-gitignore**, then **skeleton-readme** |

## Related Skills

- **skeleton-go** — Layout when `go.mod` is detected
- **skeleton-python** — Layout when Python packaging signals are detected
- **skeleton-cpp** — Layout for general C++ applications/libraries
- **skeleton-rust** — Layout when `Cargo.toml` is detected
- **skeleton-pascal** — Layout when Free Pascal sources (`.pas`, `.lpr`, `.lpi`) are detected
- **skeleton-platformio** — Layout for PlatformIO Arduino (ESP32 / ESP8266)
- **skeleton-monorepo** — Layout when multiple language roots share one git repo
- **skeleton-makefile** — Always chained after the layout skill (canonical Make structure)
- **skeleton-deb** — Chained after makefile for Go / C++ / Rust / Pascal compiled CLIs when `deb: true`
- **skeleton-ins** — Chained after makefile for Go / C++ / Rust / Pascal compiled CLIs when `ins: true`
- **skeleton-gitignore** — Always chained after makefile (and deb / ins if any)
- **skeleton-readme** — Always chained after gitignore
- **git-commit-suggest** — Suggest the `git commit` command once scaffolding is complete
- **spec-write** — Consumes this skill's Contract Mode and chain when authoring `000`..`NNN`
- **spec-rewrite** — Consumes this skill's Contract Mode and chain when rewriting `specs/` from current code/tests
- **spec-audit** — Audits `specs/` layout and tooling contracts against this skill's chain
- **spec-implement-next** — Consults this chain whenever a spec task creates or changes layout, Makefile, deb packaging, Windows installer, `.gitignore`, or README files
