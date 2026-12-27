---
name: skeleton-ins
description: Standard Windows NSIS installer for compiled CLI binaries (make ins, setup .exe in dist/). Cross-builds with makensis on Linux. Creates or updates the installer script. Use when a compiled project needs a Windows installer Make target.
mode: agent
category: tooling
shared: true
---

# Windows Installer Skeleton

Unified skill for packaging **compiled CLI binaries** as a Windows NSIS installer. Development happens on Linux: `makensis` cross-builds the setup `.exe`. The installer ships the Windows release binary from `target/release/<binary>.exe`. Building the `.exe` (`make build-windows`) and building the installer (`make ins`) stay separate.

**Scope**: Go, C++, Rust, Pascal (and other compiled CLI trees that ship `target/release/<binary>.exe`) when `ins: true` in `.skeleton.yaml` (default `false`; see **skeleton-scaffold** → Project Configuration). **Not** for Python or interpreted entry points, and skipped completely when `ins: false`.

`ins: true` requires the Windows release binary, so `make build-windows` and `.make/build-windows.sh` must exist whenever `ins: true`, even if `windows:` would otherwise be omitted.

## Context Detection

1. Check `.skeleton.yaml` (see **skeleton-scaffold** → Project Configuration):
   - If `ins: false` (the default): skip this skill completely (no `ins` target, no `.make/ins.sh`).
2. Confirm the project is a **compiled binary** CLI that can produce `target/release/<name>.exe` via `make build-windows` (see **skeleton-makefile** → Build Profiles).
3. Check for `.make/ins.sh` and the Makefile target `ins`.
4. If missing → create from the templates below.
5. If present but drifting → bring them in line with **## Canonical Format**.

Language skeletons (**skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**) own the Makefile wiring; this skill owns only the installer contract and the canonical `.make/ins.sh`.

---

## Canonical Format

### Makefile target

`ins` is **separate from the build targets**. Do **not** declare `ins: build-windows` — require a prior `make build-windows`; if the `.exe` is missing, `ins.sh` errors with a hint.

```makefile
ins: ## Build a Windows NSIS installer into dist/ (requires prior make build-windows)
	@./.make/ins.sh
```

For C++ / Rust / Pascal (root orchestrator + component Makefile):

**Root:**
```makefile
ins: ## Build a Windows NSIS installer into dist/ (requires prior make build-windows)
	@$(MAKE) -C projectname ins
```

**Component (`projectname/Makefile`):**
```makefile
ins: ## Build a Windows NSIS installer into dist/ (requires prior make build-windows)
	@../.make/ins.sh
```

Add `ins` to `.PHONY` (alphabetically with the other targets). Emit `build-windows` in the same Makefile when `ins: true`.

### `.make/ins.sh`

Place next to other `.make/` scripts. `ROOT_DIR` is the directory that owns `target/` and `dist/` (the repo root, where `.make/` lives). The script writes a generated NSIS script under `dist/ins-root/` and removes that staging directory after a successful build.

```bash
#!/usr/bin/env bash
set -euo pipefail

BINARY_NAME="${BINARY_NAME:-project-name}"
ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$ROOT_DIR/target}"
SRC="$TARGET_DIR/release/${BINARY_NAME}.exe"
DIST_DIR="$ROOT_DIR/dist"
STAGE="$DIST_DIR/ins-root"

VERSION="${VERSION:-$(git -C "$ROOT_DIR" describe --tags --always --dirty 2>/dev/null || echo 0.0.0)}"
VERSION="${VERSION#v}"
PRODUCT_NAME="${PRODUCT_NAME:-$BINARY_NAME}"

if [ ! -f "$SRC" ]; then
  echo "error: missing binary: $SRC" >&2
  echo "hint:  run make build-windows first" >&2
  exit 1
fi

if ! command -v makensis >/dev/null 2>&1; then
  echo "error: makensis not found (install nsis)" >&2
  exit 1
fi

rm -rf "$STAGE"
mkdir -p "$STAGE" "$DIST_DIR"
cp "$SRC" "$STAGE/${BINARY_NAME}.exe"

NSI="$STAGE/installer.nsi"
OUT="${DIST_DIR}/${BINARY_NAME}-${VERSION}-setup.exe"

cat >"$NSI" <<EOF
Unicode true
Name "${PRODUCT_NAME}"
OutFile "${OUT}"
InstallDir "\$PROGRAMFILES64\\${PRODUCT_NAME}"
RequestExecutionLevel admin

Page directory
Page instfiles
UninstPage uninstConfirm
UninstPage instfiles

Section "Install"
  SetOutPath "\$INSTDIR"
  File "${STAGE}/${BINARY_NAME}.exe"
  WriteUninstaller "\$INSTDIR\\uninstall.exe"
  CreateDirectory "\$SMPROGRAMS\\${PRODUCT_NAME}"
  CreateShortCut "\$SMPROGRAMS\\${PRODUCT_NAME}\\${PRODUCT_NAME}.lnk" "\$INSTDIR\\${BINARY_NAME}.exe"
  CreateShortCut "\$SMPROGRAMS\\${PRODUCT_NAME}\\Uninstall.lnk" "\$INSTDIR\\uninstall.exe"
SectionEnd

Section "Uninstall"
  Delete "\$INSTDIR\\${BINARY_NAME}.exe"
  Delete "\$INSTDIR\\uninstall.exe"
  Delete "\$SMPROGRAMS\\${PRODUCT_NAME}\\${PRODUCT_NAME}.lnk"
  Delete "\$SMPROGRAMS\\${PRODUCT_NAME}\\Uninstall.lnk"
  RMDir "\$SMPROGRAMS\\${PRODUCT_NAME}"
  RMDir "\$INSTDIR"
SectionEnd
EOF

makensis "$NSI"
rm -rf "$STAGE"

echo "Installer ready: $OUT"
```

Make executable: `chmod +x .make/ins.sh`.

**Variables** (export from Makefile when useful):

| Variable | Default | Role |
|----------|---------|------|
| `BINARY_NAME` | project binary name | File under `target/release/` (`<name>.exe`) and installed program name |
| `PRODUCT_NAME` | same as `BINARY_NAME` | NSIS `Name` and Start Menu folder |
| `VERSION` | `git describe` or `0.0.0` | Filename `dist/<name>-<version>-setup.exe` (leading `v` stripped) |

### Output layout

```
dist/
└── project-name-1.2.3-setup.exe
```

`dist/` is already covered by **skeleton-gitignore**. Staging lives under `dist/ins-root/` only during the build and is removed afterward. A `.deb` from **skeleton-deb** may sit next to the setup `.exe` in the same `dist/` directory.

### Build the installer

```bash
make build-windows
make ins
```

Users run the generated `dist/*-setup.exe` on Windows. Do not invoke the installer from Make.

---

## Migrating an Existing Project

1. Set `ins: true` in `.skeleton.yaml` only when the project actually ships a Windows installer.
2. Ensure `windows: true` (or emit `build-windows` because `ins: true`) and that `make build-windows` writes `target/release/<binary>.exe`.
3. Add the `ins` target and `.make/ins.sh` as above.
4. Point every "missing binary" hint at `make build-windows`.
5. Update README Installation / Development per **skeleton-readme**.
6. Verify: `make build-windows && make ins` produces `dist/*-setup.exe`.

---

## Anti-Patterns

- Packaging the Linux release binary or the debug binary — the installer always ships `target/release/<binary>.exe`.
- Declaring `ins: build-windows` so `ins` silently rebuilds — keep build and installer generation separate.
- Running the setup `.exe` from Make — installer execution is always manual on Windows.
- Emitting `ins` when `ins: false` in `.skeleton.yaml`.
- Leaving `dist/ins-root/` in the tree after a failed build without cleanup guidance.
- Shipping Python/venv entry points with this skill — out of scope.

---

## Related Skills

- **skeleton-makefile** — Shared Make conventions and Windows release profile (`build-windows`)
- **skeleton-deb** — Debian `.deb` packaging (`make deb`) that may share `dist/`
- **skeleton-go** — Go CLI wiring for `build-windows` and optional `ins`
- **skeleton-cpp** — C++ orchestrator + component `ins` wiring
- **skeleton-rust** — Rust orchestrator + component `ins` wiring
- **skeleton-pascal** — Pascal orchestrator + component `ins` wiring
- **skeleton-readme** — Documents `make ins` in Installation / Development when enabled
- **skeleton-gitignore** — Ignores `dist/`
- **skeleton-scaffold** — Chains this skill after **skeleton-makefile** for compiled CLIs when `ins: true`
