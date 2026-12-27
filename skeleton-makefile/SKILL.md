---
name: skeleton-makefile
description: Standard Makefile structure (opening lines, .PHONY, self-doc help, .make/ script delegation). Creates from scratch or updates existing files.
mode: agent
category: tooling
shared: true
---

# Makefile Skeleton

Unified skill for writing project Makefiles following a consistent pattern. Handles both new projects and updating existing files that deviate from the standard.

## Context Detection

Before starting, determine the context:

1. **Check for `Makefile`** in the current directory (or the target directory):
   ```bash
   find . -name "Makefile" -maxdepth 1
   ```

2. **If `Makefile` exists** → this is an existing file that needs updating. Follow **## Migrating an Existing Makefile** below.

3. **If `Makefile` does not exist** → create from scratch. Follow **## Creating from Scratch** below.

4. **In both cases**, the canonical format rules in **## Canonical Makefile Format** apply.

---

## Migrating an Existing Makefile

> **You MUST verify and apply EVERY item in the checklist below.
> Do not skip items because the Makefile looks "mostly correct".**

### Mandatory Checklist

**Before:**
- [ ] Read the entire Makefile
- [ ] List all targets that exist
- [ ] Identify which standard targets are missing
- [ ] Note targets with multi-line shell (candidates for `.make/` extraction)
- [ ] Check `.make/` directory for existing scripts

**During:**
- [ ] Add mandatory opening lines (Scenario 1) first — this is always safe
- [ ] Consolidate `.PHONY` (Scenario 3) — no behavior change, safe to do early
- [ ] Convert help target (Scenario 2) — then verify `make help` output looks correct
- [ ] Add variables block (Scenario 6) — before updating targets that use them
- [ ] Extract shell to `.make/` scripts (Scenario 4) — test each target after extraction
- [ ] Add missing standard targets (Scenario 5) — test each new target

**After:**
- [ ] `make help` shows all expected targets
- [ ] `make build` produces the expected output (the debug build, when the toolchain has one — see **## Build Profiles**)
- [ ] `make build-linux` produces the Linux release binary (compiled projects)
- [ ] `make test` runs and passes
- [ ] `make quality` runs without errors
- [ ] `make clean` removes build artifacts
- [ ] No duplicate targets or target aliases (one canonical target per action; leftover `package` is renamed to `deb`)

### Migration Scenarios

#### Scenario 1: Add Mandatory Opening Lines

**When**: The Makefile does not start with `MAKEFLAGS` and/or `.DEFAULT_GOAL`.

**Before:**
```makefile
BINARY_NAME := myapp

.PHONY: build test
```

**After:**
```makefile
MAKEFLAGS += --no-print-directory

.DEFAULT_GOAL := help

.PHONY: build test
```

Steps:
1. Insert `MAKEFLAGS += --no-print-directory` as the very first line.
2. Leave a blank line.
3. Insert `.DEFAULT_GOAL := help` as the third line.
4. Leave a blank line before anything else.

If the file already has one but not the other, add only the missing line in the correct position.

---

#### Scenario 2: Convert Printf-Based Help to Grep/Awk

**When**: The `help` target uses `@printf` or `@echo` with hard-coded target names. Changing or adding a target requires manually updating the help text.

**Before (printf pattern):**
```makefile
help:
	@printf "\nBuild:\n"
	@printf "  build       Compile binary\n"
	@printf "  install     Install binary\n"
	@printf "\nQuality:\n"
	@printf "  lint        Run linter\n"
	@printf "  fmt         Format code\n"
```

**After (grep+awk pattern):**
```makefile
help: ## Show available targets
	@echo "myapp - Available targets"
	@echo ""
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) \
		| sort \
		| awk 'BEGIN {FS = ":.*## "} {printf "  %-15s %s\n", $$1, $$2}'
```

Steps:
1. Replace the entire `help` target body with the grep+awk block above.
2. Add `## description` inline comments to every target that should appear in help:
   ```makefile
   build: ## Debug build into target/debug/
   build-linux: ## Release build for Linux into target/release/
   install: ## Install to ~/.local/bin (requires prior make build-linux)
   uninstall: ## Remove from ~/.local/bin (sudo only if needed)
   deb: ## Build a .deb into dist/ (requires prior make build-linux; compiled CLIs)
   install-system: ## Install to /usr/local/bin (requires prior make build-linux)
   uninstall-system: ## Remove from /usr/local/bin
   lint: ## Run linter
   fmt: ## Format code
```
3. Targets without `##` are silently excluded — use this for internal helper targets.
4. Add `help` to the `.PHONY` list if not already present.

---

#### Scenario 3: Consolidate `.PHONY`

**When**: `.PHONY` declarations are scattered through the file, or each target has its own `.PHONY` line.

**Before:**
```makefile
.PHONY: build
build:
	@./.make/build.sh

.PHONY: test
test:
	@./.make/test.sh

.PHONY: clean
clean:
	@rm -rf target/ dist/
```

**After:**
```makefile
.PHONY: build build-linux clean deb help install install-system lint test uninstall uninstall-system version
```

Steps:
1. Collect every non-file target name from all `.PHONY` lines.
2. Sort them alphabetically.
3. Replace all `.PHONY` lines with a single declaration at the top of the file, after the opening lines and before the variables block.
4. Remove the individual `.PHONY: target` lines scattered through the file.

---

#### Scenario 4: Extract Multi-Line Shell to `.make/`

**When**: A target contains more than 2-3 shell lines. The logic is hard to read, test, or reuse.

**Before:**
```makefile
build-linux:
	@echo "Building $(BINARY_NAME)..."
	@mkdir -p target/release
	@CGO_ENABLED=0 go build \
		-ldflags="$(LDFLAGS)" \
		-o target/release/$(BINARY_NAME) \
		./cmd/$(BINARY_NAME)
	@echo "Done: target/release/$(BINARY_NAME)"
```

**After:**
```makefile
build-linux: ## Release build for Linux into target/release/
	@./.make/build-linux.sh
```

And `.make/build-linux.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
BINARY_NAME="myapp"
TARGET_DIR="${TARGET_DIR:-$ROOT_DIR/target}"
VERSION=$(git describe --tags --always --dirty 2>/dev/null || echo dev)
BUILD_TIME=$(date -u +%Y-%m-%dT%H:%M:%SZ)
LDFLAGS="-s -w -X main.version=$VERSION -X main.buildTime=$BUILD_TIME"

mkdir -p "$TARGET_DIR/release"
echo "Building $BINARY_NAME..."
CGO_ENABLED=0 go build -ldflags="$LDFLAGS" -o "$TARGET_DIR/release/$BINARY_NAME" ./cmd/"$BINARY_NAME"
echo "Done: $TARGET_DIR/release/$BINARY_NAME"
```

Steps:
1. Create `.make/` directory if it does not exist.
2. Extract the shell lines to `.make/script-name.sh`.
3. Add `#!/usr/bin/env bash` and `set -euo pipefail` at the top of every new script.
4. Make the script executable: `chmod +x .make/script-name.sh`.
5. Replace the target body with `@./.make/script-name.sh`.
6. Variables that were in the Makefile (BINARY_NAME, VERSION, etc.) move into the script as local variables.

Common scripts to extract: `build.sh`, `build-linux.sh`, `test.sh`, `install.sh`, `uninstall.sh`, `setup.sh`.

**Install / uninstall convention** (Makefile targets + `.make/install.sh` / `.make/uninstall.sh`):

Optional targets are gated by `.skeleton.yaml` (see **skeleton-scaffold** → Project Configuration): emit `install` / `uninstall` only when `install: true` (default), `install-system` / `uninstall-system` only when `install_system: true` (default for compiled CLIs; independent of `deb`), `deb` only when `deb: true` (default for compiled CLIs), and `ins` only when `ins: true` (default `false`). Omit disabled targets, scripts, and `.PHONY` entries. In `.make/clean.sh`, remove `dist/` only when `deb: true` or `ins: true` (or for Python/Node projects that emit `dist/`).

Building and installing are **separate**. Do **not** declare `install: build-linux` (or `install: build`) — `make install` only copies an already-built **release** binary from `target/release/`. Run `make build-linux` first; if the binary is missing, `install.sh` should error with a hint to run it. Do **not** pick the install path from `id -u`. Escalate with `sudo` only for the copy/remove when the destination is not writable (never compile under sudo).

For **compiled** CLIs, `make install-system` simply copies `target/release/<binary>` to `/usr/local/bin` (`sudo` only if needed) and `make uninstall-system` removes `/usr/local/bin/<binary>`. Neither target depends on `build-linux`, `deb`, or `ins`, and neither runs `dpkg`; do not add `SYSTEM=1` branches to `install.sh`. Debian packaging (`make deb` → `dist/`, binary at `/usr/bin`) lives in **skeleton-deb**, and `.deb` installation/removal is always manual (`sudo dpkg -i` / `sudo dpkg -r`). Windows NSIS packaging (`make ins` → `dist/*-setup.exe`) lives in **skeleton-ins** and consumes `target/release/<binary>.exe` after `make build-windows`.

```makefile
install: ## Install to ~/.local/bin (requires prior make build-linux)
	@./.make/install.sh

uninstall: ## Remove from ~/.local/bin (sudo only if needed)
	@./.make/uninstall.sh

install-system: ## Install to /usr/local/bin (requires prior make build-linux)
	@./.make/install-system.sh

uninstall-system: ## Remove from /usr/local/bin
	@./.make/uninstall-system.sh
```

| Target / env | Destination |
|--------------|-------------|
| `make install` (default) | `~/.local/bin` |
| `PREFIX=/opt/foo make install` | `$PREFIX/bin` |
| `make uninstall` (default) | `~/.local/bin` |
| `PREFIX=/opt/foo make uninstall` | `$PREFIX/bin` |
| `make install-system` (compiled CLIs) | `/usr/local/bin` (copies `target/release/<binary>`, `sudo` only if needed) |
| `make uninstall-system` (compiled CLIs) | removes `/usr/local/bin/<binary>` (`sudo` only if needed) |
| `make deb` (compiled CLIs) | `.deb` in `dist/` with binary at `/usr/bin` (manual `sudo dpkg -i` / `sudo dpkg -r`; see **skeleton-deb**) |
| `make ins` (compiled CLIs, `ins: true`) | NSIS setup `.exe` in `dist/` (see **skeleton-ins**) |

Prefer the invoking user's home when the script runs under `sudo` (`SUDO_USER` → `getent passwd`). Use `install -D -m 755` for the copy. Under sudo, if the destination is inside the user's home, install as that user (`sudo -u "$SUDO_USER" install …`).

Canonical script bodies for `install.sh`, `uninstall.sh`, `install-system.sh`, and `uninstall-system.sh` live in **skeleton-go** and are referenced by the other compiled skeletons; keep this rule when writing or updating them. (Python may use `install: setup` for the venv — that is not a `build` dependency, and Python has no `install-system`.) **skeleton-deb** owns only `deb` / `.make/deb.sh`. **skeleton-ins** owns only `ins` / `.make/ins.sh`.

---

#### Scenario 5: Add Missing Standard Targets

**When**: One or more standard targets are absent.

**`quality` meta-target** (groups all quality checks, including tests):
```makefile
quality: ## Run all quality checks
	@./.make/quality.sh
```

The composition of `quality` is language-specific — see the respective skeleton (skeleton-go, skeleton-python, etc.) for the exact checks (`fmt`, `vet`/lint, typecheck, and `test`). Always include running the test suite inside `quality` so automated loops such as **spec-implement-next** can rely on `make quality` without skipping tests.

Add the new target names to `.PHONY` after adding them.

---

#### Scenario 6: Add Variables Block

**When**: The Makefile hard-codes names, paths, or version strings directly inside targets.

Place the variables block after `.PHONY` and before the first target. Use `:=` (immediate assignment) for static values; use `$(shell ...)` for values derived at build time.

Language-specific variable patterns (Go's `BINARY_NAME`, `LDFLAGS`, `VERSION`; Rust's `BINARY_NAME`; Pascal's `BINARY_NAME`; PlatformIO's `UPLOAD_PORT`) are defined in the respective skeleton. Refer to skeleton-go, skeleton-python, skeleton-cpp, skeleton-rust, skeleton-pascal, or skeleton-platformio for the canonical variables block for that language.

---

### Migration Rules

- **One canonical target per action — never add target aliases** (for example: no `package: deb`, `format: fmt`, or `tests: test`). Rename non-standard targets directly to the canonical name, update scripts and README references, and remove redundant aliases. A leftover `package` target is renamed to `deb`. Legacy `dpkg`-based `install-system` / `uninstall-system` targets (or `SYSTEM=1` branches in install/uninstall scripts) are rewritten to the simple `/usr/local/bin` copy/remove scripts consuming `target/release/<binary>`; `.deb` installation and removal are always manual (`sudo dpkg -i` / `sudo dpkg -r`).
- **Legacy single `build` that produced a release binary** — split it into `build` (debug → `target/debug/`) and `build-linux` (Linux release → `target/release/`) per **## Build Profiles**, and point `install` / `deb` hints at `make build-linux`
- **Adapt the Makefile where the skill is running** — when invoked from **skeleton-scaffold**, rewrite the current directory Makefile (and the paired `projectname/Makefile` for C++/Rust/Pascal) to these names even if the rest of the layout already looks canonical
- Always test `make help` after converting the help target — if grep finds nothing, check that `##` comments are on the correct targets
- Scripts in `.make/` must be executable (`chmod +x`) before the Makefile delegates to them
- Do not add targets that are not needed by the project — migrate to the standard, not beyond it

---

## Creating from Scratch

The Makefile is the single developer interface for a project — you always type `make <something>`, never a raw tool command directly. It should be short, self-documenting, and delegate complex logic to `.make/` scripts.

**Key principle**: The Makefile orchestrates; `.make/` scripts do the work. If a target needs more than one shell line, extract it to a script.

**Why `.make/`**: Use a hidden dot-directory at the project root for shell scripts so the top-level tree stays focused on source and config. When refactoring older repos, rename `make/` → `.make/` and update Makefile paths accordingly.

Generic targets that apply to any project type:

```makefile
build: ## Build project
	@./.make/build.sh

test: ## Run tests
	@./.make/test.sh

clean: ## Remove build artifacts
	@./.make/clean.sh

quality: ## Run all quality checks
	@./.make/quality.sh
```

`quality` is a meta-target grouping all quality checks (format, lint, type-check, vet — varies by language). See the language skeleton for the specific composition.

Language-specific targets (`build-linux`, `build-windows`, `fmt`, `lint`, `vet`, `typecheck`, `setup`, `install`, `uninstall`, `deb`, `ins`, `install-system`, `uninstall-system`, `version`, `flash`, `monitor`, etc.) are defined in each respective skeleton; build profiles follow **### Build Profiles** below.

**Complete generic example** (project without a specific language skeleton):

```makefile
MAKEFLAGS += --no-print-directory

.DEFAULT_GOAL := help

.PHONY: build clean help quality test

help: ## Show available targets
	@echo "myproject - Available targets"
	@echo ""
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) \
		| sort \
		| awk 'BEGIN {FS = ":.*## "} {printf "  %-15s %s\n", $$1, $$2}'

build: ## Build project
	@./.make/build.sh

test: ## Run tests
	@./.make/test.sh

quality: ## Run all quality checks
	@./.make/quality.sh

clean: ## Remove build artifacts
	@./.make/clean.sh
```

---

## Canonical Makefile Format

### Mandatory Opening Lines

Every Makefile starts with these two lines, in this order:

```makefile
MAKEFLAGS += --no-print-directory

.DEFAULT_GOAL := help
```

`MAKEFLAGS += --no-print-directory` suppresses the "Entering/Leaving directory" noise that appears when delegating with `$(MAKE) -C`. `.DEFAULT_GOAL := help` ensures that bare `make` (with no target) shows usage instead of building something unexpectedly.

These two lines are non-negotiable. They go before everything else.

### `.PHONY` Declaration

Declare all non-file targets in a single `.PHONY` line at the top, right after the opening lines:

```makefile
.PHONY: build clean help quality test
```

List targets alphabetically. A target missing from `.PHONY` will silently do nothing if a file with that name exists in the directory.

Do not scatter `.PHONY` declarations throughout the file.

### Variables Block

Define variables after `.PHONY`. Use only what the project actually needs.

Language-specific variables (Go's `BINARY_NAME`, `LDFLAGS`, `VERSION`; ESP32's `UPLOAD_PORT`) are defined in the respective skeleton. A generic project with no build metadata typically has no variables block.

### Self-Documenting `help` Target

The `help` target reads `##` inline comments from each target and formats them into a usage table:

```makefile
help: ## Show available targets
	@echo "project-name - Available targets"
	@echo ""
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) \
		| sort \
		| awk 'BEGIN {FS = ":.*## "} {printf "  %-15s %s\n", $$1, $$2}'
```

Every target that should appear in the help output must have an `##` inline comment. Targets without `##` are silently excluded — use this for internal helper targets.

### Delegate-to-`.make/` Pattern

If a target needs more than one shell line, extract the logic to a `.make/` script and delegate:

```makefile
build: ## Build project
	@./.make/build.sh

test: ## Run tests
	@./.make/test.sh
```

The `@` prefix suppresses echoing the command. Scripts start with `#!/usr/bin/env bash` and `set -euo pipefail`.

### Build Profiles

Compiled projects (Go, C++, Rust, Pascal) separate the everyday development build from the shippable one. Development always happens on Linux, so bare `make build` is always the fast debug build; final Linux and Windows binaries come from `build-linux` and `build-windows`.

| Target | Profile | Output | When it exists |
|--------|---------|--------|----------------|
| `build` | debug (symbols, no optimization/stripping) | `target/debug/<binary>` | Always, when the toolchain has a debug profile |
| `build-linux` | Linux release (optimized, stripped) | `target/release/<binary>` | Always for compiled projects |
| `build-windows` | Windows release, cross-compiled | `target/release/<binary>.exe` | When `windows: true` **or** `ins: true` in `.skeleton.yaml` (legacy fallback: the project's `AGENTS.md` names Windows when `windows` is omitted and `ins` is false) |

Rules:

- **`build` never writes `target/release/`.** `run` executes `target/debug/<binary>` (requires prior `make build`).
- **`install`, `install-system`, `deb`, and everything downstream of the Linux release consume `target/release/<binary>`** and hint `run make build-linux first` when it is missing. **`ins` consumes `target/release/<binary>.exe`** and hints `run make build-windows first`.
- **Windows is opt-in per project.** Before adding `build-windows` (and its `.make/build-windows.sh`), check `windows` or `ins` in `.skeleton.yaml` (or the project's `AGENTS.md` when `windows` is omitted and `ins` is false — see **skeleton-scaffold** → Project Configuration). If both `windows` and `ins` are disabled, do not add the target, script, toolchain checks, or README lines for it. When migrating, remove a `build-windows` that has no matching config/reference only after confirming with the user.
- **No debug profile** (interpreted languages, firmware toolchains such as PlatformIO): keep a single `build` with the toolchain's normal output; do not invent `build-linux`.
- Each script owns one profile: `.make/build.sh` (debug), `.make/build-linux.sh`, `.make/build-windows.sh`. Shared variables (binary name, version) are duplicated as local variables or sourced from one small helper; never make `build-linux` call `build`.

The per-language compiler flags for each profile live in the language skeleton (**skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**).

**What stays inline** (single-line targets):

```makefile
fmt: ## Format sources
	@tool format .

version: ## Show version
	@echo "$(VERSION)"
```

### Anti-Patterns

- **`all` target** — ambiguous; use named targets (`build`, `test`, `quality`).
- **Missing `MAKEFLAGS += --no-print-directory`** — directory messages pollute output with `$(MAKE) -C`.
- **Missing `.DEFAULT_GOAL := help`** — bare `make` builds the first target instead of showing usage.
- **Targets without `##` inline comments** — `help` produces nothing useful.
- **More than one shell line inside a target** — extract to a `.make/` script.
- **A second Makefile that contains build logic** — Go and Python keep one Makefile at the language root. C++, Rust, and Pascal use a root orchestrator plus `projectname/Makefile` whose recipes are one line each and only call `../.make/*.sh`. That pair is the standard, including inside a monorepo component. A Makefile under `src/` (or any second file that runs the compiler, `fpc`, or `cargo` itself) is the anti-pattern.
- **Scattered `.PHONY` declarations** — one declaration at the top.
- **Target aliases (`package: deb`, `format: fmt`, `tests: test`)** — keep one canonical target per action.
- **Leftover `package` target** — rename it to `deb`; Debian packaging is `make deb`.
- **Tabs replaced by spaces** — Make requires hard tab characters (`\t`) for recipe lines.

---

## Monorepo Usage

In a monorepo, the root Makefile is an orchestrator. It delegates to component scripts — it does not contain build logic itself. Component Makefiles each follow the same standard structure.

See **skeleton-monorepo** for the full monorepo layout, root Makefile patterns, and component naming conventions.

---

## Related Skills

- **skeleton-go** — Go Makefile with `BINARY_NAME`, `install` / `uninstall`, `deb`, and `.make/` scripts
- **skeleton-python** — Python Makefile with `setup`, `typecheck`, `.venv`, and user-local install convention
- **skeleton-cpp** — C++ layout with root orchestrator + component Makefile and `.make/` (g++, tests, Catch2)
- **skeleton-rust** — Rust layout with root orchestrator + component Makefile and `.make/` (`cargo build`, `cargo test`, clippy)
- **skeleton-pascal** — Pascal layout with root orchestrator + component Makefile and `.make/` (`fpc`, `ptop`)
- **skeleton-deb** — `.deb` packaging contract (`deb`, binary at `/usr/bin`; manual `dpkg` install) for compiled CLIs
- **skeleton-ins** — Windows NSIS installer contract (`ins`, setup `.exe` in `dist/`) for compiled CLIs when `ins: true`
- **skeleton-platformio** — PlatformIO Makefile (ESP32/ESP8266) with `flash`, `monitor`, `install-pio`, and PlatformIO scripts
- **skeleton-monorepo** — Root orchestrator Makefile pattern for multi-component repos
- **skeleton-readme** — Documents `make install` / `uninstall`, `make deb`, and `make ins` in Installation and Development
- **skeleton-scaffold** — Central detection; applies one language/platform skeleton, then this skill, deb / ins (for compiled CLIs), gitignore, and readme; adapts the Makefile in the directory where it is running
- **spec-implement-next** — Uses `make quality`, `make build`, and `make test` as Phase 1 verification gates
