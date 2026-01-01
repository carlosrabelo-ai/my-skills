---
name: skeleton-deb
description: Standard Debian .deb packaging for compiled CLI binaries (make package, binary in /usr/bin). Creates or updates packaging scripts. Use when building .deb packages, system-wide install via dpkg, or when a compiled project needs the package Make target.
mode: agent
category: tooling
shared: true
---

# Debian Package Skeleton

Unified skill for packaging **compiled CLI binaries** as Debian `.deb` files. System-wide install goes through the package (`dpkg -i` / apt) — not through `make install` with sudo to `/usr/local/bin`.

**Scope**: Go, C++, Rust, Pascal (and other compiled CLI trees that ship a binary under `target/release/`). **Not** for Python or interpreted entry points.

## Context Detection

1. Confirm the project is a **compiled binary** CLI (has `make build` producing `target/release/<name>`).
2. Check for `.make/package.sh` and the Makefile target `package` (remove any redundant `deb` alias if present).
3. If missing → create from the templates below.
4. If present but drifting → bring them in line with **## Canonical Format**.

Language skeletons (**skeleton-go**, **skeleton-cpp**, **skeleton-rust**, **skeleton-pascal**) own the Makefile wiring; this skill owns the packaging contract and the canonical `.make/package.sh`.

---

## Install Path Rules

| Path | Mechanism |
|------|-----------|
| `~/.local/bin` | `make install` / `make uninstall` (user-local; see **skeleton-makefile**) |
| `$PREFIX/bin` | `PREFIX=/opt/foo make install` |
| `/usr/bin` | **Only** via `.deb` (`make package` → `sudo dpkg -i dist/….deb`) |

Do **not** add `install-system` / `uninstall-system` or `SYSTEM=1` copy-to-`/usr/local/bin` flows. Remove leftover copies of those targets when migrating.

---

## Canonical Format

### Makefile target

`package` is **separate from `build`**. Do **not** declare `package: build` — require a prior `make build`; if the binary is missing, `package.sh` errors with a hint. Never add a `deb` alias target (`deb: package`) — keep one canonical target per action.

```makefile
package: ## Build a .deb into dist/ (requires prior make build)
	@./.make/package.sh
```

For C++ / Rust / Pascal (root orchestrator + component Makefile):

**Root:**
```makefile
package: ## Build a .deb into dist/ (requires prior make build)
	@$(MAKE) -C projectname package
```

**Component (`projectname/Makefile`):**
```makefile
package: ## Build a .deb into dist/ (requires prior make build)
	@../.make/package.sh
```

Add `package` to `.PHONY` (alphabetically with the other targets); do not add `deb`.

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
  echo "hint:  run make build first" >&2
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
echo "Install with: sudo dpkg -i $OUT"
```

Make executable: `chmod +x .make/package.sh`.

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
make build
make package
sudo dpkg -i dist/project-name_*_*.deb
sudo apt remove project-name    # or: sudo dpkg -r project-name
```

---

## Migrating an Existing Project

1. Delete `install-system` / `uninstall-system` Makefile targets if present.
2. Remove `SYSTEM=1` branches from `.make/install.sh` and `.make/uninstall.sh` (keep `PREFIX` and `~/.local/bin`).
3. Add the `package` target and `.make/package.sh` as above, and remove any redundant `deb` alias target (and `deb` from `.PHONY`).
4. Update README Installation / Development per **skeleton-readme** (user install + `.deb` for system-wide).
5. Verify: `make build && make package` produces a `.deb`; `dpkg-deb -c dist/*.deb` lists `usr/bin/<binary>`.

---

## Anti-Patterns

- Copying the binary to `/usr/local/bin` with `sudo` from Make (`install-system` / `SYSTEM=1`).
- Adding a redundant `deb: package` alias target alongside `package` — keep one canonical target per action.
- Declaring `package: build` so packaging silently rebuilds — keep `build` and `package` separate.
- Installing the staged binary under `/usr/local/bin` inside the `.deb` — use `/usr/bin`.
- Shipping Python/venv entry points with this skill — out of scope.
- Leaving `dist/deb-root/` in the tree after a failed build without cleanup guidance.

---

## Related Skills

- **skeleton-makefile** — Shared Make conventions; user-local `install` / `uninstall` and `PREFIX`; no target aliases
- **skeleton-go** — Go CLI wiring for `package` and `.make/package.sh`
- **skeleton-cpp** — C++ orchestrator + component `package`
- **skeleton-rust** — Rust orchestrator + component `package`
- **skeleton-pascal** — Pascal orchestrator + component `package`
- **skeleton-readme** — Documents `make package` and `.deb` install in Installation / Development
- **skeleton-gitignore** — Ignores `dist/`
- **skeleton-scaffold** — Chains this skill after **skeleton-makefile** for compiled CLIs (Go, C++, Rust, Pascal)
