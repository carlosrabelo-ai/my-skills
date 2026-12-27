---
name: skeleton-deb
description: Standard Debian .deb packaging for compiled CLI binaries (make deb, binary in /usr/bin; manual install via dpkg). Creates or updates packaging scripts. Use when building .deb packages or when a compiled project needs the deb Make target.
mode: agent
category: tooling
shared: true
---

# Debian Package Skeleton

Unified skill for packaging **compiled CLI binaries** as Debian `.deb` files. Installation and removal of the `.deb` are **always manual** (`sudo dpkg -i` / `sudo dpkg -r`) — never wired into `make install-system` / `make uninstall-system`, which simply copy/remove `target/release/<binary>` in `/usr/local/bin` (see **skeleton-makefile**).

**Scope**: Go, C++, Rust, Pascal (and other compiled CLI trees that ship a binary under `target/release/`) when `deb: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold** → Project Configuration). **Not** for Python or interpreted entry points, and skipped completely when `deb: false`. A leftover YAML key `package:` is treated as `deb:` during migration, then rewritten to `deb:`.

## Context Detection

1. Check `.skeleton.yaml` (see **skeleton-scaffold** → Project Configuration):
   - If `deb: false`: skip this skill completely (no `deb` target, no `.make/deb.sh`, and no `dist/` unless `ins: true`).
2. Confirm the project is a **compiled binary** CLI (has `make build-linux` producing `target/release/<name>`; see **skeleton-makefile** → Build Profiles).
3. Check for `.make/deb.sh` and the Makefile target `deb`. If a legacy `package` target or `.make/package.sh` exists, rename them to `deb` / `.make/deb.sh` and remove any leftover `package` alias.
4. If missing → create from the templates below.
5. If present but drifting → bring them in line with **## Canonical Format**.

Language skeletons (**skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**) own the Makefile wiring; this skill owns only the packaging contract and the canonical `.make/deb.sh`.

---

## Install Path Rules

| Path | Mechanism |
|------|-----------|
| `~/.local/bin` | `make install` / `make uninstall` (user-local copy of `target/release/<binary>`; see **skeleton-makefile**) |
| `$PREFIX/bin` | `PREFIX=/opt/foo make install` / `make uninstall` |
| `/usr/local/bin` | `make install-system` / `make uninstall-system` (system-wide copy of `target/release/<binary>`, `sudo` only if needed; see **skeleton-makefile**) |
| `/usr/bin` | **Only** via `.deb`: `make deb`, then manual `sudo dpkg -i dist/<package>_*.deb` / `sudo dpkg -r <package>` |

`make deb` only builds the `.deb` archive under `dist/`. Installing or removing the `.deb` is **always manual** (`sudo dpkg -i` / `sudo dpkg -r`) — never invoke `dpkg` from Make. `install-system` / `uninstall-system` belong to **skeleton-makefile** and perform a simple copy/remove of `target/release/<binary>` into `/usr/local/bin`.

---

## Canonical Format

### Makefile target

`deb` is **separate from the build targets**. Do **not** declare `deb: build-linux` — require a prior `make build-linux` (Linux release binary); if the binary is missing, `deb.sh` errors with a hint. Do **not** keep a `package` target or a `package: deb` alias — `deb` is the one canonical packaging target.

```makefile
deb: ## Build a .deb into dist/ (requires prior make build-linux)
	@./.make/deb.sh
```

For C++ / Rust / Pascal (root orchestrator + component Makefile):

**Root:**
```makefile
deb: ## Build a .deb into dist/ (requires prior make build-linux)
	@$(MAKE) -C projectname deb
```

**Component (`projectname/Makefile`):**
```makefile
deb: ## Build a .deb into dist/ (requires prior make build-linux)
	@../.make/deb.sh
```

Add `deb` to `.PHONY` (alphabetically with the other targets); do not add `package`.

### `.make/deb.sh`

Place next to other `.make/` scripts. `ROOT_DIR` is the directory that owns `target/` and `dist/` (the repo root, where `.make/` lives). Every compiled skeleton (Go, C++, Rust, Pascal) writes the Linux release binary to `target/release/<binary>`, so the same `SRC` works for all of them.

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
echo "Install manually with: sudo dpkg -i $OUT"
```

Make executable: `chmod +x .make/deb.sh`.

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

### Install / remove the package (manual)

```bash
make build-linux
make deb
sudo dpkg -i dist/project-name_*.deb
sudo dpkg -r project-name
```

---

## Migrating an Existing Project

1. Remove any `dpkg` invocation from `install-system` / `uninstall-system` (they should simply copy/remove `target/release/<binary>` in `/usr/local/bin` per **skeleton-makefile**).
2. Remove `SYSTEM=1` branches from `.make/install.sh` and `.make/uninstall.sh` (keep `PREFIX` and `~/.local/bin`).
3. Rename a legacy `package` target to `deb`, rename `.make/package.sh` to `.make/deb.sh`, and drop any leftover `package` alias (and `package` from `.PHONY`).
4. If `.skeleton.yaml` still uses `package:`, rewrite that key to `deb:` with the same boolean.
5. Point every "missing binary" hint at `make build-linux` (Linux release); `make build` is the debug build (see **skeleton-makefile** → Build Profiles).
6. Update README Installation / Development per **skeleton-readme** (user install, system copy install, and manual `.deb` instructions).
7. Verify: `make build-linux && make deb` produces a `.deb`; `dpkg-deb -c dist/*.deb` lists `usr/bin/<binary>`; optionally test manual `sudo dpkg -i dist/*.deb` and `sudo dpkg -r <package>`.

---

## Anti-Patterns

- Running `dpkg -i` / `dpkg -r` from `make install-system` / `make uninstall-system` — `.deb` installation/removal is always manual; `make install-system` only copies `target/release/<binary>` to `/usr/local/bin`.
- Adding `SYSTEM=1` branches to `.make/install.sh` — keep `install` (`~/.local/bin`) and `install-system` (`/usr/local/bin`) as separate targets/scripts.
- Packaging the debug binary (`target/debug/`) — the `.deb` always ships `target/release/<binary>`.
- Keeping a leftover `package` target or a `package: deb` alias — `deb` is the canonical target.
- Declaring `deb: build-linux` so `deb` silently rebuilds — keep build and packaging separate.
- Installing the staged binary under `/usr/local/bin` inside the `.deb` — use `/usr/bin`.
- Shipping Python/venv entry points with this skill — out of scope.
- Leaving `dist/deb-root/` in the tree after a failed build without cleanup guidance.

---

## Related Skills

- **skeleton-makefile** — Shared Make conventions; user-local `install` / `uninstall` (`~/.local/bin`), `PREFIX`, and system-wide `install-system` / `uninstall-system` (`/usr/local/bin`); no target aliases
- **skeleton-ins** — Windows NSIS installer (`make ins` → `dist/*.exe`) when `ins: true`
- **skeleton-go** — Go CLI wiring for `deb` and canonical `install` / `install-system` scripts
- **skeleton-cpp** — C++ orchestrator + component `deb` wiring
- **skeleton-rust** — Rust orchestrator + component `deb` wiring
- **skeleton-pascal** — Pascal orchestrator + component `deb` wiring
- **skeleton-readme** — Documents `make install`, `make install-system`, and `make deb` (manual `dpkg`) in Installation / Development
- **skeleton-gitignore** — Ignores `dist/`
- **skeleton-scaffold** — Chains this skill after **skeleton-makefile** for compiled CLIs (Go, C++, Rust, Pascal) when `deb: true`
