---
name: skeleton-pascal
description: Standard Pascal project layout (repo root + projectname/ component, src/tests, Makefile + .make/ scripts, fpc, ptop). Creates from scratch or reorganizes existing projects. Same orchestrator shape as skeleton-cpp and skeleton-rust.
mode: agent
category: project
shared: true
---

# Pascal Skeleton

Unified skill for organizing Free Pascal projects that use a **root orchestrator Makefile** plus a **named subdirectory** (`projectname/`) holding all source. Automation lives in **`.make/`** at the repository root; all build output goes to **`target/`** at the repository root: the debug program in **`target/debug/`**, the release program in **`target/release/`**, the test program in **`target/test/`**, and compiled units in **`target/units/`**. Root `Makefile` delegates with `$(MAKE) -C projectname`; the component `Makefile` invokes `../.make/*.sh`.

This is the same shape as **skeleton-cpp** and **skeleton-rust**. **skeleton-go** also keeps infrastructure at the root and source under `projectname/`, but Go uses one Makefile because `go.mod` stays at the root. Pascal does not: both Makefiles exist, and neither runs `fpc` itself.

## Layout

> **Infrastructure at the repository root. All Pascal sources under `projectname/src/`. Tests under `projectname/tests/`.**

```
project-name/                    ← git root (kebab-case repo folder)
├── Makefile                     ← orchestrator: $(MAKE) -C projectname
├── .make/                       ← shell scripts (see below)
├── target/                      ← build output (gitignored): debug/, release/, test/, units/
├── README.md
└── projectname/                 ← component root (hyphens removed from project-name)
    ├── Makefile                 ← delegates to ../.make/*.sh
    ├── src/
    │   ├── main.pas             ← program (thin: argv + dispatch)
    │   └── *.pas                ← units used by the program and by tests
    └── tests/
        └── test_main.pas        ← test program
```

**Naming**:

- **`project-name`**: repository directory (often kebab-case).
- **`projectname`**: inner component directory — ASCII only, hyphens removed (`my-app` → `myapp`).
- **Program identifier and binary basename**: the same string as the directory, `projectname`. It must be a Pascal identifier (letter or underscore, then letters, digits, underscores). The executable appears as `target/debug/projectname` and `target/release/projectname`.

## Conventions

- **Dialect**: **ObjFPC** (`-Mobjfpc`). If the existing sources use `{$MODE DELPHI}` or `-Mdelphi`, keep that mode in `FPCFLAGS` instead of rewriting the dialect.
- **Compiler**: `fpc` on `PATH`. Do not vendor the compiler. Do not call `lazbuild`; a `.lpi` file is only a detection signal.
- **Build**: `make build` runs `fpc` on `src/main.pas` with debug info and writes `target/debug/projectname`; `make build-linux` writes the optimized, stripped `target/release/projectname`. Unit output (`-FU`) goes to `target/units/` (debug) or `target/units/release/` (release). See **skeleton-makefile** → Build Profiles.
- **Windows**: `make build-windows` cross-compiles to `target/release/projectname.exe` and exists **only** when `windows: true` or `ins: true` in `.skeleton.yaml` (legacy fallback: the project's `AGENTS.md` names Windows).
- **Tests**: compile `tests/test_main.pas` into `target/test/projectname-tests` and run it. Pass `-Fu` so tests can use units in `src/`. Do not compile `main.pas` into the test program — it is a program, not a unit. Domain code that tests must call lives in units under `src/`.
- **Check**: compile `src/main.pas` with warnings treated as errors (`-Sew`) into `target/units/`, not into `target/debug/` or `target/release/`.
- **Lint**: same compile with warnings and hints treated as errors (`-Sehw`).
- **Format**: **`ptop`** on `*.pas`, `*.pp`, `*.inc`, and `*.lpr` under `src/` and `tests/`.
- **Quality**: **`ptop`**, then lint, then test. Stop on the first failure.
## Context Detection

1. **Signals** (any suggest Pascal): `*.pas`, `*.pp`, `*.inc`, `*.lpr`, `*.lpi`, `fpc.cfg`.
2. **Establish root**: if the user points at a directory that contains `src/main.pas` and a component `Makefile`, that directory may be **`projectname/`** — the git root is usually one level above (where `.make/` and the orchestrator `Makefile` live). Confirm with `git rev-parse --show-toplevel`.
3. **If structure already matches** this skill’s canonical layout → small fixes only (scripts, `.gitignore`, README).
4. **If structure is flat or ad hoc** → follow **## Migrating an Existing Pascal Project**.
5. **Green field** → follow **## Creating from Scratch**.
6. A repository that also matches **skeleton-cpp**, **skeleton-go**, **skeleton-rust**, or **skeleton-python** at the same root is **not** decided here. Use **skeleton-scaffold** (it asks when two language rows match).

---

## Migrating an Existing Pascal Project

### Mandatory Checklist

#### Before

- [ ] `git status` clean or user accepts a WIP branch
- [ ] `fpc` compiles the current program
- [ ] Map the program file and units onto `projectname/src/` and tests onto `projectname/tests/`

#### During

- [ ] Introduce `projectname/` (or rename existing) consistent with naming rules
- [ ] Move the program to `projectname/src/main.pas` and units into `projectname/src/`
- [ ] Root `Makefile` only delegates; **`.make/`** scripts call `fpc` and `ptop`
- [ ] Remove legacy `bin/` (and `bin/.gitkeep`) and `projectname/units/`; build output lives in gitignored `target/`
- [ ] Set the `program` name to **`projectname`**

#### After

- [ ] `make build` produces `target/debug/<binary>` and `make build-linux` produces `target/release/<binary>`
- [ ] `build-windows` exists only if `windows: true` or `ins: true` in `.skeleton.yaml` (or legacy `AGENTS.md` names Windows)
- [ ] `make test` passes
- [ ] `make quality` passes where `fpc` and `ptop` are installed
- [ ] **skeleton-gitignore** includes a **PASCAL** section (`target/`, `*.ppu`, `*.o`; `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml`)
- [ ] `git check-ignore -v projectname/src/main.pas` prints nothing
- [ ] No `fpc` or `ptop` invocations in either Makefile

### Migration Scenarios

#### Scenario A: Flat sources at repository root

**Before**: `*.pas` and a `Makefile` mixed at the git root.

**Steps**:

1. Pick **`projectname`** from the repo name (hyphens removed).
2. `mkdir -p projectname/src projectname/tests`
3. Move the program to `projectname/src/main.pas` and other units into `projectname/src/`. Move test programs into `projectname/tests/`.
4. Replace the root **`Makefile`** with an orchestrator that only runs `$(MAKE) -C projectname`.
5. Add **`projectname/Makefile`** and **`.make/`** scripts per **## Canonical Makefile and Scripts**.
6. Point `uses` clauses at units that now live in `src/` (`-Fu` in the scripts covers that search path).

#### Scenario B: Lazarus project (`.lpi` / `.lpr`)

**Before**: a Lazarus project file and sources beside it.

**Steps**:

1. Create **`projectname/`** and move `*.pas`, `*.pp`, `*.inc`, and the program `.lpr` into `projectname/src/`.
2. If the program is `something.lpr`, either keep that filename and point `build.sh` at it, or rename it to `src/main.pas` and set `program projectname`.
3. Add the orchestrator and **`.make/`** scripts. Build with **`fpc`**, not `lazbuild`.
4. Leave `*.lpi` tracked only when the user still opens the project in Lazarus. Do not ignore `*.pas` or `*.lpr`.

#### Scenario C: Adding tests from scratch

1. Add **`tests/test_main.pas`** as its own `program`.
2. `make test` compiles that program with `-Fu` pointed at `src/` and runs `target/test/projectname-tests`. Do not shell out to a hand-rolled harness outside `fpc`.

---

## Creating from Scratch

1. Create the layout from **## Layout**; use **`mkdir -p projectname/src projectname/tests .make`** (`target/` is created by the build scripts).
2. Add **`README.md`** (or invoke **skeleton-readme**).
3. Add **`.gitignore`** with a **PASCAL** section from **skeleton-gitignore**.
4. Write **`projectname/src/main.pas`** and **`projectname/tests/test_main.pas`**.
5. Implement **`.make/`** scripts and both **Makefiles** from **## Canonical Makefile and Scripts**. Mark scripts executable (`chmod +x .make/*.sh`).
6. Run **`make setup`**, **`make build`**, **`make test`**.

### `projectname/src/main.pas`

```pascal
program projectname;

begin
  WriteLn('hello');
end.
```

### `projectname/tests/test_main.pas`

```pascal
program test_main;

procedure Check(Cond: Boolean; const Msg: String);
begin
  if not Cond then
  begin
    WriteLn('FAIL: ', Msg);
    Halt(1);
  end;
end;

begin
  Check(True, 'skeleton');
  WriteLn('ok');
end.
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

setup: ## Check that fpc is on PATH
	@$(MAKE) -C projectname setup

build: ## Debug build into target/debug/
	@$(MAKE) -C projectname build

build-linux: ## Release build for Linux into target/release/
	@$(MAKE) -C projectname build-linux

run: ## Run the debug program
	@$(MAKE) -C projectname run

test: ## Compile and run tests
	@$(MAKE) -C projectname test

check: ## Compile with warnings as errors
	@$(MAKE) -C projectname check

lint: ## Compile with warnings and hints as errors
	@$(MAKE) -C projectname lint

fmt: ## Format with ptop
	@$(MAKE) -C projectname fmt

quality: ## fmt + lint + test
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

setup: ## Check that fpc is on PATH
	@../.make/setup.sh

build: ## Debug build into target/debug/
	@../.make/build.sh

build-linux: ## Release build for Linux into target/release/
	@../.make/build-linux.sh

run: ## Run the debug program
	@../.make/run.sh

test: ## Compile and run tests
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

check: ## Compile with warnings as errors
	@../.make/check.sh

lint: ## Compile with warnings and hints as errors
	@../.make/lint.sh

fmt: ## Format with ptop
	@../.make/fmt.sh

quality: ## fmt + lint + test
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

- **`ROOT_DIR`**: absolute path to **`projectname/`**:
  `ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"`
  (replace **`projectname`**).
- **`REPO_ROOT`**: repository root (parent of **`projectname/`**):
  `REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"`
- **`TARGET_DIR`**: defaults to **`"$REPO_ROOT/target"`**. The debug program goes to `$TARGET_DIR/debug/`, the release program to `$TARGET_DIR/release/`, the test program to `$TARGET_DIR/test/`. Units: `$TARGET_DIR/units/` (debug, test, check, lint), `$TARGET_DIR/units/release/` (Linux release), `$TARGET_DIR/units/win64/` (Windows release) — separate so optimized and debug `.ppu` files never mix.
- **`BINARY_NAME`**: executable basename (default **`projectname`**).
- **`FPC="${FPC:-fpc}"`**
- **`SRC`**: `"$ROOT_DIR/src/main.pas"` for the program; `"$ROOT_DIR/tests/test_main.pas"` for tests.
- Shared flags: `-Mobjfpc -Sc`. Debug build adds `-g -gl -O-`; release builds add `-O2 -Xs`. The program search path for tests is `-Fu"$ROOT_DIR/src"`.

### `.make/setup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

FPC="${FPC:-fpc}"

command -v "$FPC" >/dev/null 2>&1 || { echo "fpc not found on PATH"; exit 1; }
echo "fpc $($FPC -iV)"
```

### Build profiles

Build profiles follow **skeleton-makefile** → Build Profiles:

| Script | Flags | Units | Output |
|--------|-------|-------|--------|
| `build.sh` | `-g -gl -O-` | `target/units/` | `target/debug/projectname` |
| `build-linux.sh` | `-O2 -Xs` | `target/units/release/` | `target/release/projectname` |
| `build-windows.sh` | `-Twin64 -Px86_64 -O2 -Xs` | `target/units/win64/` | `target/release/projectname.exe` |

### `.make/build.sh` (template, debug)

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
FPC="${FPC:-fpc}"

mkdir -p "$TARGET_DIR/debug" "$TARGET_DIR/units"
echo "Building $BINARY_NAME (debug)..."
$FPC -Mobjfpc -Sc -g -gl -O- -FU"$TARGET_DIR/units" -o"$TARGET_DIR/debug/$BINARY_NAME" "$ROOT_DIR/src/main.pas"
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
FPC="${FPC:-fpc}"
UNITS="$TARGET_DIR/units/release"

mkdir -p "$TARGET_DIR/release" "$UNITS"
echo "Building $BINARY_NAME (release)..."
$FPC -Mobjfpc -Sc -O2 -Xs -FU"$UNITS" -o"$TARGET_DIR/release/$BINARY_NAME" "$ROOT_DIR/src/main.pas"
echo "Done: $TARGET_DIR/release/$BINARY_NAME"
```

### `.make/build-windows.sh` (template, only when `windows: true` or `ins: true` in `.skeleton.yaml` or legacy `AGENTS.md` names Windows)

Requires the Free Pascal win64 cross units (`fpc -Twin64` must find the RTL for `x86_64-win64`).

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
FPC="${FPC:-fpc}"
UNITS="$TARGET_DIR/units/win64"

mkdir -p "$TARGET_DIR/release" "$UNITS"
echo "Building $BINARY_NAME (windows release)..."
$FPC -Twin64 -Px86_64 -Mobjfpc -Sc -O2 -Xs -FU"$UNITS" -o"$TARGET_DIR/release/$BINARY_NAME.exe" "$ROOT_DIR/src/main.pas"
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
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
FPC="${FPC:-fpc}"
TEST_BIN="$TARGET_DIR/test/${BINARY_NAME}-tests"

mkdir -p "$TARGET_DIR/test" "$TARGET_DIR/units"
$FPC -Mobjfpc -Sc -FU"$TARGET_DIR/units" -Fu"$ROOT_DIR/src" -o"$TEST_BIN" "$ROOT_DIR/tests/test_main.pas"
echo "Running tests..."
exec "$TEST_BIN" "$@"
```

### `.make/check.sh`

Compile the program with warnings as errors. Write the output under `target/units/` so `target/debug/` and `target/release/` only hold binaries from `make build` / `make build-linux`.

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
FPC="${FPC:-fpc}"

mkdir -p "$TARGET_DIR/units"
$FPC -Mobjfpc -Sc -Sew -FU"$TARGET_DIR/units" -o"$TARGET_DIR/units/$BINARY_NAME" "$ROOT_DIR/src/main.pas"
```

### `.make/lint.sh`

Same as check, and hints are errors too (`-Sehw`).

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"
BINARY_NAME="${BINARY_NAME:-projectname}"
FPC="${FPC:-fpc}"

mkdir -p "$TARGET_DIR/units"
$FPC -Mobjfpc -Sc -Sehw -FU"$TARGET_DIR/units" -o"$TARGET_DIR/units/$BINARY_NAME" "$ROOT_DIR/src/main.pas"
```

### `.make/fmt.sh`

Require **`ptop`**. Rewrite each source file in place.

```bash
#!/usr/bin/env bash
set -euo pipefail

ROOT_DIR="$(cd "$(dirname "$0")/../projectname" && pwd)"
PTOP="${PTOP:-ptop}"

command -v "$PTOP" >/dev/null 2>&1 || { echo "ptop not found on PATH"; exit 1; }
find "$ROOT_DIR/src" "$ROOT_DIR/tests" -type f \
  \( -name '*.pas' -o -name '*.pp' -o -name '*.inc' -o -name '*.lpr' \) -print0 |
while IFS= read -r -d '' src; do
  tmp="$(mktemp)"
  "$PTOP" "$src" "$tmp"
  mv "$tmp" "$src"
done
```

### `.make/quality.sh`

Sequence: **`ptop`**, then **`lint.sh`** (`-Sehw`), then **`test.sh`**. Stop on the first failure (`set -euo pipefail`).

### `.make/clean.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"

rm -rf "$TARGET_DIR" "$REPO_ROOT/dist"
```

(Omit `"$REPO_ROOT/dist"` when both `deb: false` and `ins: false` in `.skeleton.yaml`.)

### `.make/install.sh` / `.make/uninstall.sh` / `.make/install-system.sh` / `.make/uninstall-system.sh`

Same convention as **skeleton-makefile** / **skeleton-go**: building and installing are separate (no `install: build-linux` or `install-system: build-linux`); `install` / `uninstall` → `~/.local/bin` (optional `PREFIX`) from the **release** binary (when `install: true` in `.skeleton.yaml`); `install-system` / `uninstall-system` → `/usr/local/bin` (simple copy/remove of `target/release/$BINARY_NAME`, `sudo` only if needed; when `install_system: true`); `.deb` packaging via `deb` (when `deb: true`, binary at `/usr/bin` inside `dist/*.deb`, installed/removed manually with `dpkg` — see **skeleton-deb** and **skeleton-scaffold** → Project Configuration). Windows NSIS packaging via `ins` (when `ins: true` — see **skeleton-ins**). Use `TARGET_DIR="${TARGET_DIR:-$REPO_ROOT/target}"` and `SRC="$TARGET_DIR/release/$BINARY_NAME"`, with the hint `run make build-linux first`. Prefer the full `install.sh`, `uninstall.sh`, `install-system.sh`, and `uninstall-system.sh` bodies from **skeleton-go**, `deb.sh` from **skeleton-deb**, and `ins.sh` from **skeleton-ins**.

---

## Monorepo

- **Monorepo**: each Pascal component gets its own **`projectname/`** subtree with this layout; the git root **`Makefile`** delegates per component (see **skeleton-monorepo**). Each component owns its own **`target/`** at the component root (`<component>/target/debug/`, `target/release/`, `target/test/`, `target/units/`), so programs and units from different components never share an output directory.

---

## Chaining

When scaffolding or reorganizing a complete Pascal project, follow this chain in order:

1. **`skeleton-pascal`** — Establish `projectname/` (`src/`, `tests/`), root orchestrator + component `Makefile`, and `.make/` scripts
2. **`skeleton-makefile`** — Verify opening lines, single alphabetical `.PHONY`, `grep+awk` help, and install conventions
3. **`skeleton-deb`** — Only when `deb: true` in `.skeleton.yaml` (default `true`): wire `deb` and `.make/deb.sh` (`.deb` in `dist/`, installed manually via `dpkg`)
4. **`skeleton-ins`** — Only when `ins: true` in `.skeleton.yaml` (default `false`): wire `ins` and `.make/ins.sh` (NSIS setup in `dist/`)
5. **`skeleton-gitignore`** — Add **SECRETS**, **PASCAL** (`target/`, `*.ppu`, `*.o`; `dist/` only when `deb: true` or `ins: true`), **EDITORS**, and **OS**
6. **`skeleton-readme`** — Create or update `README.md` and `README-PT.md`
7. **`git-commit-suggest`** — Draft and run the `git commit` command

## Related Skills

- **skeleton-cpp** — Same root orchestrator plus `projectname/Makefile` shape (`src/`, `tests/`, `target/`, `.make/`)
- **skeleton-rust** — Same orchestrator shape for a Cargo package
- **skeleton-go** — Infrastructure at the root and source under `projectname/`; one Makefile, because `go.mod` stays at the root
- **skeleton-makefile** — Make opening lines, `.PHONY`, help, `.make/` delegation, build profiles (debug / release / Windows), `install` / `install-system` conventions
- **skeleton-deb** — `.deb` packaging (`deb`, binary at `/usr/bin`; manual `dpkg` install)
- **skeleton-ins** — Windows NSIS installer (`ins`, setup `.exe` in `dist/`) when `ins: true`
- **skeleton-gitignore** — Add a **PASCAL** section for `target/`, `*.ppu`, `*.o`, `dist/`
- **skeleton-readme** — Documentation structure after layout is stable
- **skeleton-monorepo** — When the Pascal component is one part of a multi-language repo
- **skeleton-scaffold** — Use when the repo is unknown or multi-stack; detection table lives there — this skill applies once Pascal is chosen
- **git-commit-suggest** — Suggest or run `git commit` after scaffolding or reorganizing
