---
name: skeleton-rust
description: Standard Rust project layout (repo root + projectname/ package, Cargo.toml, src/tests, Makefile + .make/ scripts, cargo, rustfmt, clippy). Creates from scratch or reorganizes existing projects. Modeled on skeleton-cpp conventions.
mode: agent
category: project
shared: true
---

# Rust Skeleton

Unified skill for organizing Rust projects that use a **root orchestrator Makefile** plus a **named subdirectory** (`projectname/`) holding the Cargo package. Automation lives in **`.make/`** at the repository root; Cargo’s build output (`target/`) is directed to the **repository root** via **`.cargo/config.toml`** (`target-dir = "target"`), so binaries live directly at **`target/debug/projectname`** (`make build`) and **`target/release/projectname`** (`make build-linux`) with no separate `bin/` copy. Root `Makefile` delegates with `$(MAKE) -C projectname`; the component `Makefile` invokes `../.make/*.sh`.

## Layout

> **Infrastructure and `.cargo/config.toml` at the repository root. The Cargo package lives under `projectname/`. Sources under `projectname/src/`. Integration tests under `projectname/tests/`. Build output in `target/` at the repository root.**

```
project-name/                    ← git root (kebab-case repo folder)
├── Makefile                     ← orchestrator: $(MAKE) -C projectname
├── .cargo/
│   └── config.toml              ← [build] target-dir = "target"
├── .make/                       ← shell scripts (see below)
├── target/                      ← Cargo build output (gitignored)
├── README.md
└── projectname/                 ← package root (hyphens removed from project-name)
    ├── Cargo.toml
    ├── Cargo.lock               ← commit for applications
    ├── Makefile                 ← delegates to ../.make/*.sh
    ├── src/
    │   ├── main.rs              ← binary entry (thin: argv + dispatch)
    │   └── lib.rs               ← optional domain crate
    └── tests/                   ← integration tests (cargo test)
        └── *.rs
```

**Naming**:

- **`project-name`**: repository directory (often kebab-case).
- **`projectname`**: inner package directory — ASCII only, hyphens removed (`my-app` → `myapp`).
- **Package and binary name**: the same string as the directory, `projectname`. Set `[package] name` and `[[bin]] name` to that string so `target/release/projectname` matches `cargo build --release`.

## Conventions

- **Edition**: **2024**. If the installed `cargo` rejects it, set `edition = "2021"` in `Cargo.toml` rather than inventing a second layout.
- **Toolchain**: `cargo` on `PATH` (`rustup` default). Do not vendor the compiler.
- **Build**: `make build` runs `cargo build` (debug) into `target/debug/projectname`; `make build-linux` runs `cargo build --release` into `target/release/projectname` (both at the repo root via `.cargo/config.toml`). `make build-windows` exists only when `windows: true` or `ins: true` in `.skeleton.yaml` (or legacy `AGENTS.md` names Windows; see **skeleton-makefile** → Build Profiles). `make check` is the fastest loop (`cargo check`).
- **Tests**: `cargo test` (unit tests inside `src/`, integration tests in `tests/*.rs`). No third-party test harness is required.
- **Quality**: **`cargo fmt`** and **`cargo clippy -- -D warnings`**.
- **Lockfile**: commit **`Cargo.lock`** for applications. Do not gitignore it.
- **Library-only crates** (no `src/main.rs`): skip `make install`. `make test` still runs `cargo test`.

## Context Detection

1. **Signals** (any suggest Rust): `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`, many `*.rs`.
2. **Establish root**: if the user points at a directory that contains `Cargo.toml` and `src/main.rs`, that directory may be **`projectname/`** — the git root is usually one level above (where `.make/` and the orchestrator `Makefile` live). Confirm with `git rev-parse --show-toplevel`.
3. **If structure already matches** this skill’s canonical layout → small fixes only (scripts, `.gitignore`, README).
4. **If structure is flat or ad hoc** → follow **## Migrating an Existing Rust Project**.
5. **Green field** → follow **## Creating from Scratch**.
6. A root `Cargo.toml` with `[workspace]` and multiple members is **not** this skill. Use **skeleton-monorepo** and apply this skill inside each member that is a single package.

---

## Migrating an Existing Rust Project

### Mandatory Checklist

#### Before

- [ ] `git status` clean or user accepts a WIP branch
- [ ] `cargo test` passes with the current layout
- [ ] Map the current package to `projectname/` (`Cargo.toml`, `src/`, `tests/`)

#### During

- [ ] Introduce `projectname/` (or rename existing) consistent with naming rules
- [ ] Move `Cargo.toml`, `Cargo.lock`, `src/`, and `tests/` into `projectname/`
- [ ] Root `Makefile` only delegates; **`.make/`** scripts call `cargo`
- [ ] Add `.cargo/config.toml` at the repo root (`target-dir = "target"`); remove any legacy `bin/` copy step and `bin/.gitkeep`
- [ ] Align `[package] name` and `[[bin]] name` with **`projectname`**

#### After

- [ ] `make build` produces `target/debug/<binary>` and `make build-linux` produces `target/release/<binary>` at the repo root
- [ ] `build-windows` exists only if `windows: true` or `ins: true` in `.skeleton.yaml` (or legacy `AGENTS.md` names Windows)
- [ ] `make test` passes
- [ ] `make quality` passes where `cargo`, `rustfmt`, and `clippy` are installed
- [ ] **skeleton-gitignore** includes a **RUST** section (`target/`; `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml`)
- [ ] `git check-ignore -v projectname/src/main.rs` prints nothing
- [ ] No `cargo` invocations in the root `Makefile` beyond `$(MAKE) -C projectname`

### Migration Scenarios

#### Scenario A: Flat package at repository root

**Before**: `Cargo.toml`, `src/`, and maybe `tests/` mixed at the git root.

**Steps**:

1. Pick **`projectname`** from the repo name (hyphens removed).
2. `mkdir -p projectname .cargo` and add `.cargo/config.toml` (`target-dir = "target"`)
3. Move the package: `git mv Cargo.toml Cargo.lock src tests projectname/` (skip paths that are absent).
4. Replace the root **`Makefile`** with an orchestrator that only runs `$(MAKE) -C projectname`.
5. Add **`projectname/Makefile`** and **`.make/`** scripts per **## Canonical Makefile and Scripts**.
6. Set the package name and binary name to **`projectname`**.

#### Scenario B: Sources under `src/` at root, manifest already nested

**Before**: `./src` at the git root, or a `Cargo.toml` whose `src/` is not under `projectname/`.

**Steps**:

1. Create **`projectname/`** and move **`Cargo.toml`**, **`src/`**, and **`tests/`** into it.
2. Add **`.cargo/config.toml`** at the repository root (`target-dir = "target"`).
3. Add the orchestrator root **`Makefile`** with `$(MAKE) -C projectname`.
4. Move **`.make/`** (if any) to the repo root; fix **`ROOT_DIR`** / **`REPO_ROOT`** / **`TARGET_DIR`** to match **## Script Environment Variables**.

#### Scenario C: Adding tests from scratch

1. Add **`tests/<name>.rs`** for integration tests, or `#[cfg(test)]` modules next to the code they cover.
2. `make test` must run `cargo test --manifest-path` on that package. Do not shell out to a hand-rolled test binary.

---

## Creating from Scratch

1. Create the layout from **## Layout**; use **`mkdir -p projectname/src .cargo .make`**.
2. Add **`README.md`** (or invoke **skeleton-readme**).
3. Add **`.gitignore`** with a **RUST** section from **skeleton-gitignore**.
4. Add **`.cargo/config.toml`**, **`projectname/Cargo.toml`**, and **`projectname/src/main.rs`**.
5. Implement **`.make/`** scripts and both **Makefiles** from **## Canonical Makefile and Scripts**.
6. Run **`make setup`**, **`make build`**, **`make test`**.

### `.cargo/config.toml`

```toml
[build]
target-dir = "target"
```

### `projectname/Cargo.toml`

```toml
[package]
name = "projectname"
version = "0.1.0"
edition = "2024"

[[bin]]
name = "projectname"
path = "src/main.rs"
```

### `projectname/src/main.rs`

```rust
fn main() {
    println!("hello");
}
```

---

## Canonical Makefile and Scripts

### Root `Makefile` (orchestrator only)

```makefile
MAKEFLAGS += --no-print-directory

.DEFAULT_GOAL := help

.PHONY: build build-linux check clean deb fmt help install install-system lint quality run setup test uninstall uninstall-system

help: ## Show available targets
	@$(MAKE) -C projectname help

setup: ## Fetch crate dependencies
	@$(MAKE) -C projectname setup

build: ## Debug build into target/debug/
	@$(MAKE) -C projectname build

build-linux: ## Release build for Linux into target/release/
	@$(MAKE) -C projectname build-linux

run: ## Run debug binary
	@$(MAKE) -C projectname run

test: ## Run cargo test
	@$(MAKE) -C projectname test

check: ## Type-check with cargo check
	@$(MAKE) -C projectname check

lint: ## Run clippy
	@$(MAKE) -C projectname lint

fmt: ## Format with rustfmt
	@$(MAKE) -C projectname fmt

quality: ## fmt + clippy + test
	@$(MAKE) -C projectname quality

install: ## Install to ~/.local/bin (requires prior make build-linux)
	@$(MAKE) -C projectname install

uninstall: ## Remove from ~/.local/bin (sudo only if needed)
	@$(MAKE) -C projectname uninstall

deb: ## Build a .deb into dist/ (requires prior make build-linux)
	@$(MAKE) -C projectname deb

install-system: ## Install to /usr/local/bin (requires prior make build-linux)
	@$(MAKE) -C projectname install-system

uninstall-system: ## Remove from /usr/local/bin
	@$(MAKE) -C projectname uninstall-system

clean: ## Remove target/ and dist/
	@$(MAKE) -C projectname clean
```

Replace **`projectname`** with the actual directory name. Recipe lines are tabs.

### Component `projectname/Makefile`

```makefile
MAKEFLAGS += --no-print-directory

.DEFAULT_GOAL := help

.PHONY: build build-linux check clean deb fmt help install install-system lint quality run setup test uninstall uninstall-system

help: ## Show available targets
	@echo "projectname - Available targets"
	@echo ""
	@grep -hE '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) \
		| sort \
		| awk 'BEGIN {FS = ":.*## "} {printf "  %-15s %s\n", $$1, $$2}'

setup: ## Fetch crate dependencies
	@../.make/setup.sh

build: ## Debug build into target/debug/
	@../.make/build.sh

build-linux: ## Release build for Linux into target/release/
	@../.make/build-linux.sh

run: ## Run debug binary
	@../.make/run.sh

test: ## Run cargo test
	@../.make/test.sh

install: ## Install to ~/.local/bin (requires prior make build-linux)
	@../.make/install.sh

uninstall: ## Remove from ~/.local/bin (sudo only if needed)
	@../.make/uninstall.sh

deb: ## Build a .deb into dist/ (requires prior make build-linux)
	@../.make/deb.sh

install-system: ## Install to /usr/local/bin (requires prior make build-linux)
	@../.make/install-system.sh

uninstall-system: ## Remove from /usr/local/bin
	@../.make/uninstall-system.sh

check: ## Type-check with cargo check
	@../.make/check.sh

lint: ## Run clippy
	@../.make/lint.sh

fmt: ## Format with rustfmt
	@../.make/fmt.sh

quality: ## fmt + clippy + test
	@../.make/quality.sh

clean: ## Remove target/ and dist/
	@../.make/clean.sh
```

Paths assume **`projectname/Makefile`** is one level below the repo root; **`.make/`** lives next to the orchestrator **`Makefile`**.

**Windows (opt-in)**: only when `windows: true` or `ins: true` in `.skeleton.yaml` (or legacy `AGENTS.md` names Windows), add `build-windows` to both Makefiles (and to `.PHONY`) and create `.make/build-windows.sh`:

```makefile
# root
build-windows: ## Release build for Windows into target/release/
	@$(MAKE) -C projectname build-windows

# projectname/Makefile
build-windows: ## Release build for Windows into target/release/
	@../.make/build-windows.sh
```

**Windows installer (opt-in)**: only when `ins: true` in `.skeleton.yaml`, add `ins` to both Makefiles (and to `.PHONY`) and create `.make/ins.sh` from **skeleton-ins**:

```makefile
# root
ins: ## Build a Windows NSIS installer into dist/ (requires prior make build-windows)
	@$(MAKE) -C projectname ins

# projectname/Makefile
ins: ## Build a Windows NSIS installer into dist/ (requires prior make build-windows)
	@../.make/ins.sh
```

### Script environment variables

Every script starts with:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

Use:

- **`ROOT_DIR`**: absolute path to **`projectname/`** (package root):
  `ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"`
  (replace **`projectname`**).
- **`REPO_ROOT`**: repository root (parent of **`projectname/`**):
  `REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"`
- **`TARGET_DIR`**: defaults to **`"$REPO_ROOT/target"`** (matching `.cargo/config.toml`). Same variable name and default as **skeleton-go**, **skeleton-cpp**, and **skeleton-pascal**.
- **`BINARY_NAME`**: executable basename (default **`projectname`**), matching `[[bin]] name`
- **`CARGO="${CARGO:-cargo}"`**
- Manifest flag: `--manifest-path "$ROOT_DIR/Cargo.toml"`

### Build profiles

Build profiles follow **skeleton-makefile** → Build Profiles. Cargo already maps them to directories:

| Script | Command | Output |
|--------|---------|--------|
| `build.sh` | `cargo build` (dev profile) | `target/debug/projectname` |
| `build-linux.sh` | `cargo build --release` | `target/release/projectname` |
| `build-windows.sh` | `cargo build --release --target x86_64-pc-windows-gnu`, then copy | `target/release/projectname.exe` |

### `.make/build.sh` (template, debug)

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
CARGO="${CARGO:-cargo}"

echo "Building $BINARY_NAME (debug)..."
$CARGO build --manifest-path "$ROOT_DIR/Cargo.toml"
echo "Done: $TARGET_DIR/debug/$BINARY_NAME"
```

### `.make/build-linux.sh` (template, release)

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
CARGO="${CARGO:-cargo}"

echo "Building $BINARY_NAME (release)..."
$CARGO build --release --manifest-path "$ROOT_DIR/Cargo.toml"
echo "Done: $TARGET_DIR/release/$BINARY_NAME"
```

### `.make/build-windows.sh` (template, only when `windows: true` or `ins: true` in `.skeleton.yaml` or legacy `AGENTS.md` names Windows)

Requires `rustup target add x86_64-pc-windows-gnu` and the `mingw-w64` linker. Cargo writes cross-compiled output under `target/<triple>/release/`; the script copies the `.exe` next to the Linux release binary.

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
CARGO="${CARGO:-cargo}"
TRIPLE="${WINDOWS_TRIPLE:-x86_64-pc-windows-gnu}"

echo "Building $BINARY_NAME (windows release)..."
$CARGO build --release --target "$TRIPLE" --manifest-path "$ROOT_DIR/Cargo.toml"
mkdir -p "$TARGET_DIR/release"
cp "$TARGET_DIR/$TRIPLE/release/$BINARY_NAME.exe" "$TARGET_DIR/release/$BINARY_NAME.exe"
echo "Done: $TARGET_DIR/release/$BINARY_NAME.exe"
```

### `.make/run.sh` (template)

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
BIN="$TARGET_DIR/debug/$BINARY_NAME"

if [ ! -x "$BIN" ]; then
    echo "Binary not found: $BIN" >&2
    echo "Run 'make build' first." >&2
    exit 1
fi

exec "$BIN" "$@"
```

### `.make/test.sh` (template)

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO test --manifest-path "$ROOT_DIR/Cargo.toml" "$@"
```

### `.make/setup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO fetch --manifest-path "$ROOT_DIR/Cargo.toml"
```

### `.make/check.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO check --manifest-path "$ROOT_DIR/Cargo.toml" --all-targets
```

### `.make/lint.sh`

Require **`cargo clippy`**. Fail on warnings:

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO clippy --manifest-path "$ROOT_DIR/Cargo.toml" --all-targets -- -D warnings
```

### `.make/fmt.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO fmt --manifest-path "$ROOT_DIR/Cargo.toml" --all
```

### `.make/quality.sh`

Sequence: **`cargo fmt`**, then **`cargo clippy -- -D warnings`**, then **`cargo test`**. Stop on the first failure (`set -euo pipefail`).

### `.make/clean.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
CARGO="${CARGO:-cargo}"

$CARGO clean --manifest-path "$ROOT_DIR/Cargo.toml"
rm -rf "$REPO_ROOT/dist"
```

### `.make/install.sh` / `.make/uninstall.sh` / `.make/install-system.sh` / `.make/uninstall-system.sh`

Same convention as **skeleton-makefile** / **skeleton-go**: building and installing are separate (no `install: build-linux` or `install-system: build-linux`); `install` / `uninstall` → `~/.local/bin` (optional `PREFIX`) from the **release** binary (when `install: true` in `.skeleton.yaml`); `install-system` / `uninstall-system` → `/usr/local/bin` (simple copy/remove of `target/release/$BINARY_NAME`, `sudo` only if needed; when `install_system: true`); `.deb` packaging via `deb` (when `deb: true`, binary at `/usr/bin` inside `dist/*.deb`, installed/removed manually with `dpkg` — see **skeleton-deb** and **skeleton-scaffold** → Project Configuration). Windows NSIS packaging via `ins` (when `ins: true` — see **skeleton-ins**). Use `TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"` and `SRC="$TARGET_DIR/release/$BINARY_NAME"`, with the hint `run make build-linux first`. Prefer the full `install.sh`, `uninstall.sh`, `install-system.sh`, and `uninstall-system.sh` bodies from **skeleton-go**, `deb.sh` from **skeleton-deb**, and `ins.sh` from **skeleton-ins**.

---

## Monorepo / Cargo workspace

- **Monorepo**: each Rust component gets its own **`projectname/`** subtree with this layout; the git root **`Makefile`** delegates per component (see **skeleton-monorepo**). **If several Rust components share one repository**, give each component its own **`.cargo/config.toml`** inside the component directory (setting `target-dir = "target"`, so each component gets `<component>/target/debug/` and `<component>/target/release/`). Do **not** point multiple Rust packages at one shared `CARGO_TARGET_DIR`.
- A virtual **`[workspace]`** manifest at the git root is out of scope. Do not flatten workspace members into this single-package layout unless the user asks for that migration.

---

## Chaining

When scaffolding or reorganizing a complete Rust project, follow this chain in order:

1. **`skeleton-rust`** — Establish `projectname/` (`Cargo.toml`, `src/`, `tests/`), root orchestrator + component `Makefile`, and `.make/` scripts
2. **`skeleton-makefile`** — Verify opening lines, single alphabetical `.PHONY`, `grep+awk` help, and install conventions
3. **`skeleton-deb`** — Only when `deb: true` in `.skeleton.yaml` (default `true`): wire `deb` and `.make/deb.sh` (`.deb` in `dist/`, installed manually via `dpkg`, for binary crates)
4. **`skeleton-ins`** — Only when `ins: true` in `.skeleton.yaml` (default `false`): wire `ins` and `.make/ins.sh` (NSIS setup in `dist/`)
5. **`skeleton-gitignore`** — Add **SECRETS**, **RUST** (`target/`, `*.rs.bk`; `dist/` only when `deb: true` or `ins: true`), **EDITORS**, and **OS**
6. **`skeleton-readme`** — Create or update `README.md` and `README-PT.md`
7. **`git-commit-suggest`** — Draft and run the `git commit` command

## Related Skills

- **skeleton-cpp** — Parallel “named subfolder + root orchestrator” mental model
- **skeleton-pascal** — Same orchestrator shape for a Free Pascal program (`fpc`, `src/main.pas`, `target/units/`)
- **skeleton-go** — Same orchestrator shape; install/uninstall script bodies live there
- **skeleton-makefile** — Make opening lines, `.PHONY`, help, `.make/` delegation, build profiles (debug / release / Windows), `install` / `install-system` conventions
- **skeleton-deb** — `.deb` packaging (`deb`, binary at `/usr/bin`; manual `dpkg` install)
- **skeleton-ins** — Windows NSIS installer (`ins`, setup `.exe` in `dist/`) when `ins: true`
- **skeleton-gitignore** — Add a **RUST** section for `target/`, `dist/`, `*.rs.bk`
- **skeleton-readme** — Documentation structure after layout is stable
- **skeleton-monorepo** — When the Rust package is one part of a multi-language repo
- **skeleton-scaffold** — Use when the repo is unknown or multi-stack; detection table lives there — this skill applies once Rust is chosen
- **git-commit-suggest** — Suggest or run `git commit` after scaffolding or reorganizing
