---
name: skeleton-deb
description: Standard Debian .deb packaging for compiled CLI binaries (make package, make install-system / uninstall-system via dpkg, binary in /usr/bin). Creates or updates packaging scripts. Use when building .deb packages, system-wide install via dpkg, or when a compiled project needs the package Make targets.
mode: agent
category: tooling
shared: true
---

# Debian Package Skeleton

Unified skill for packaging **compiled CLI binaries** as Debian `.deb` files. System-wide install goes through the package (`make install-system` → `dpkg -i`) — never through a sudo copy to `/usr/local/bin`.

**Scope**: Go, C++, Rust, Pascal (and other compiled CLI trees that ship a binary under `target/release/`) when `package: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold** → Project Configuration). **Not** for Python or interpreted entry points, and skipped completely when `package: false`.

## Context Detection

1. Check `.skeleton.yaml` (see **skeleton-scaffold** → Project Configuration):
   - If `package: false`: skip this skill completely (no `package`, `install-system`, `uninstall-system` targets, no `.make/package.sh` / `.make/install-system.sh` / `.make/uninstall-system.sh`, and no `dist/`).
   - If `package: true` (or omitted) and `install_system: false`: wire `package` and `.make/package.sh` only; omit `install-system` and `uninstall-system`.
2. Confirm the project is a **compiled binary** CLI (has `make build-linux` producing `target/release/<name>`; see **skeleton-makefile** → Build Profiles).
3. Check for `.make/package.sh`, `.make/install-system.sh`, `.make/uninstall-system.sh` and the Makefile targets `package`, `install-system`, `uninstall-system` (remove any redundant `deb` alias if present).
4. If missing → create from the templates below.
5. If present but drifting → bring them in line with **## Canonical Format**.

Language skeletons (**skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**) own the Makefile wiring; this skill owns the packaging contract and the canonical `.make/package.sh`, `.make/install-system.sh`, and `.make/uninstall-system.sh`.

---

## Install Path Rules

| Path | Mechanism |
|------|-----------|
| `~/.local/bin` | `make install` / `make uninstall` (user-local; see **skeleton-makefile**) |
| `$PREFIX/bin` | `PREFIX=/opt/foo make install` |
| `/usr/bin` | **Only** via `.deb`: `make package` → `make install-system` (`sudo dpkg -i`); removed with `make uninstall-system` (`sudo dpkg -r`) |

`install-system` / `uninstall-system` **never copy files** themselves — they only hand the `.deb` to `dpkg`, so the package manager tracks every installed file. Do **not** add `SYSTEM=1` copy-to-`/usr/local/bin` flows; rewrite legacy copy-based `install-system` targets to the scripts below when migrating.

---

## Canonical Format

### Makefile target

`package` is **separate from the build targets**. Do **not** declare `package: build-linux` — require a prior `make build-linux` (release binary); if the binary is missing, `package.sh` errors with a hint. Likewise `install-system` does not depend on `package`. Never add a `deb` alias target (`deb: package`) — keep one canonical target per action.

```makefile
package: ## Build a .deb into dist/ (requires prior make build-linux)
	@./.make/package.sh

install-system: ## Install the .deb system-wide (requires prior make package)
	@./.make/install-system.sh

uninstall-system: ## Remove the system-wide .deb package
	@./.make/uninstall-system.sh
```

For C++ / Rust / Pascal (root orchestrator + component Makefile):

**Root:**
```makefile
package: ## Build a .deb into dist/ (requires prior make build-linux)
	@$(MAKE) -C projectname package

install-system: ## Install the .deb system-wide (requires prior make package)
	@$(MAKE) -C projectname install-system

uninstall-system: ## Remove the system-wide .deb package
	@$(MAKE) -C projectname uninstall-system
```

**Component (`projectname/Makefile`):**
```makefile
package: ## Build a .deb into dist/ (requires prior make build-linux)
	@../.make/package.sh

install-system: ## Install the .deb system-wide (requires prior make package)
	@../.make/install-system.sh

uninstall-system: ## Remove the system-wide .deb package
	@../.make/uninstall-system.sh
```

Add `package`, `install-system`, and `uninstall-system` to `.PHONY` (alphabetically with the other targets); do not add `deb`.

### `.make/package.sh`

Place next to other `.make/` scripts. `ROOT_DIR` is the directory that owns `target/` and `dist/` (the repo root, where `.make/` lives). Every compiled skeleton (Go, C++, Rust, Pascal) writes the release binary to `target/release/<binary>`, so the same `SRC` works for all of them.

```bash
#!/usr/bin/env bash
set -euo pipefail

BINARY_NAME="${BINARY_NAME:-project-name}"
PACKAGE_NAME="${PACKAGE_NAME:-$BINARY_NAME}"
ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
TARGET_DIR="${TARGET_DIR:-$ROOT_DIR/target}"
SRC="$TARGET_DIR/release/$BINARY_NAME"
DIST_DIR="$ROOT_DIR/dist"
STAGE="$DIST_DIR/deb-root"

VERSION="${VERSION:-$(git -C "$ROOT_DIR" describe --tags --always --dirty 2>/dev/null || echo 0.0.0)}"
# Debian versions cannot have a leading "v".
VERSION="${VERSION#v}"
ARCH="$(dpkg --print-architecture 2>/dev/null || echo amd64)"
MAINTAINER="${MAINTAINER:-$(git -C "$ROOT_DIR" config user.email 2>/dev/null || echo unknown@localhost)}"
MAINTAINER_NAME="${MAINTAINER_NAME:-$(git -C "$ROOT_DIR" config user.name 2>/dev/null || echo Unknown)}"
DESCRIPTION="${DESCRIPTION:-$PACKAGE_NAME command-line tool}"

if [ ! -x "$SRC" ]; then
  echo "error: missing binary: $SRC" >&2
  echo "hint:  run make build-linux first" >&2
  exit 1
fi

if ! command -v dpkg-deb >/dev/null 2>&1; then
  echo "error: dpkg-deb not found (install dpkg)" >&2
  exit 1
fi

rm -rf "$STAGE"
install -D -m 755 "$SRC" "$STAGE/usr/bin/$BINARY_NAME"
mkdir -p "$STAGE/DEBIAN"

cat >"$STAGE/DEBIAN/control" <<EOF
Package: ${PACKAGE_NAME}
Version: ${VERSION}
Section: utils
Priority: optional
Architecture: ${ARCH}
Maintainer: ${MAINTAINER_NAME} <${MAINTAINER}>
Description: ${DESCRIPTION}
EOF

OUT="${DIST_DIR}/${PACKAGE_NAME}_${VERSION}_${ARCH}.deb"
mkdir -p "$DIST_DIR"
dpkg-deb --root-owner-group --build "$STAGE" "$OUT"
rm -rf "$STAGE"

echo "Package ready: $OUT"
echo "Install with: make install-system"
```

Make executable: `chmod +x .make/package.sh`.

### `.make/install-system.sh`

Installs the newest `.deb` for this package from `dist/`. It never builds or packages on its own.

```bash
#!/usr/bin/env bash
set -euo pipefail

BINARY_NAME="${BINARY_NAME:-project-name}"
PACKAGE_NAME="${PACKAGE_NAME:-$BINARY_NAME}"
ROOT_DIR="$(cd "$(dirname "$0")/.." && pwd)"
DIST_DIR="$ROOT_DIR/dist"

DEB="$(ls -t "$DIST_DIR/${PACKAGE_NAME}"_*.deb 2>/dev/null | head -n 1 || true)"
if [ -z "$DEB" ]; then
  echo "error: no .deb for $PACKAGE_NAME in $DIST_DIR" >&2
  echo "hint:  run make build-linux && make package first" >&2
  exit 1
fi

SUDO=""
[ "$(id -u)" -eq 0 ] || SUDO="sudo"

echo "Installing $DEB..."
$SUDO dpkg -i "$DEB"
```

### `.make/uninstall-system.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

BINARY_NAME="${BINARY_NAME:-project-name}"
PACKAGE_NAME="${PACKAGE_NAME:-$BINARY_NAME}"

if ! dpkg-query -W -f='${Status}' "$PACKAGE_NAME" 2>/dev/null | grep -q 'install ok installed'; then
  echo "Not installed: $PACKAGE_NAME"
  exit 0
fi

SUDO=""
[ "$(id -u)" -eq 0 ] || SUDO="sudo"

echo "Removing $PACKAGE_NAME..."
$SUDO dpkg -r "$PACKAGE_NAME"
```

Make both executable: `chmod +x .make/install-system.sh .make/uninstall-system.sh`. Keep `BINARY_NAME` / `PACKAGE_NAME` identical across the three scripts.

**Variables** (export from Makefile when useful):

| Variable | Default | Role |
|----------|---------|------|
| `BINARY_NAME` | project binary name | File under `target/release/` and installed as `/usr/bin/$BINARY_NAME` |
| `PACKAGE_NAME` | same as `BINARY_NAME` | Debian package name (lowercase, digits, `+`, `-`, `.`) |
| `VERSION` | `git describe` or `0.0.0` | Control `Version` (leading `v` stripped) |
| `MAINTAINER` / `MAINTAINER_NAME` | git user | Control `Maintainer` |
| `DESCRIPTION` | short one-liner | Control `Description` |

### Output layout

```
dist/
└── project-name_1.2.3_amd64.deb
```

`dist/` is already covered by **skeleton-gitignore**. Staging lives under `dist/deb-root/` only during the build and is removed afterward.

### Install / remove the package

```bash
make build-linux
make package
make install-system      # sudo dpkg -i dist/project-name_*.deb
make uninstall-system    # sudo dpkg -r project-name
```

---

## Migrating an Existing Project

1. Rewrite copy-based `install-system` / `uninstall-system` targets (anything that copies into `/usr/local/bin` or `/usr/bin`) to delegate to `.make/install-system.sh` / `.make/uninstall-system.sh` as above.
2. Remove `SYSTEM=1` branches from `.make/install.sh` and `.make/uninstall.sh` (keep `PREFIX` and `~/.local/bin`).
3. Add the `package` target and `.make/package.sh` as above, and remove any redundant `deb` alias target (and `deb` from `.PHONY`).
4. Point every "missing binary" hint at `make build-linux` (release); `make build` is the debug build (see **skeleton-makefile** → Build Profiles).
5. Update README Installation / Development per **skeleton-readme** (user install + `.deb` for system-wide).
6. Verify: `make build-linux && make package` produces a `.deb`; `dpkg-deb -c dist/*.deb` lists `usr/bin/<binary>`; `make install-system` then `make uninstall-system` round-trips cleanly.

---

## Anti-Patterns

- Copying the binary to `/usr/local/bin` or `/usr/bin` with `sudo` from Make (copy-based `install-system` / `SYSTEM=1`).
- Packaging the debug binary (`target/debug/`) — the `.deb` always ships `target/release/<binary>`.
- Adding a redundant `deb: package` alias target alongside `package` — keep one canonical target per action.
- Declaring `package: build-linux` or `install-system: package` so targets silently rebuild — keep each step separate.
- Installing the staged binary under `/usr/local/bin` inside the `.deb` — use `/usr/bin`.
- Shipping Python/venv entry points with this skill — out of scope.
- Leaving `dist/deb-root/` in the tree after a failed build without cleanup guidance.

---

## Related Skills

- **skeleton-makefile** — Shared Make conventions; user-local `install` / `uninstall` and `PREFIX`; no target aliases
- **skeleton-go** — Go CLI wiring for `package`, `install-system`, `uninstall-system`
- **skeleton-cpp** — C++ orchestrator + component `package`, `install-system`, `uninstall-system`
- **skeleton-rust** — Rust orchestrator + component `package`, `install-system`, `uninstall-system`
- **skeleton-pascal** — Pascal orchestrator + component `package`, `install-system`, `uninstall-system`
- **skeleton-readme** — Documents `make package` and `make install-system` in Installation / Development
- **skeleton-gitignore** — Ignores `dist/`
- **skeleton-scaffold** — Chains this skill after **skeleton-makefile** for compiled CLIs (Go, C++, Rust, Pascal)
