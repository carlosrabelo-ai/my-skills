---
name: skeleton-gitignore
description: >-
  Standard .gitignore structure (SECRETS, project-type, EDITORS, OS; optional
  EXCEPTIONS). Supports Go, Python, Node, C++, Rust, Pascal, PlatformIO (ESP32/ESP8266), and Ansible;
  never adds AI/agent tooling ignores. Creates from scratch or updates existing files.
mode: agent
category: git
shared: true
---

# .gitignore Skeleton

Unified skill for writing project `.gitignore` files following a consistent pattern. Handles both new projects and updating existing files that deviate from the standard.

## Context Detection

Before starting, determine the context:

1. **Check for `.gitignore`** in the current directory (or the target directory):
   ```bash
   find . -name ".gitignore" -maxdepth 1
   ```

2. **If `.gitignore` exists** → this is an existing file that needs updating. Follow ## Migrating an Existing .gitignore below.

3. **If `.gitignore` does not exist** → create from scratch. Follow ## Creating from Scratch below.

4. **Detect project type** (pick the matching project-type section; combine only in true multi-stack single-root cases):
   - **Go** — `go.mod`
   - **Python** — `pyproject.toml` / `setup.py` / `.venv`
   - **Node** — `package.json`
   - **C++** — `CMakeLists.txt`, substantial `*.cpp` / `*.hpp`, `compile_commands.json`, or a Makefile-driven C++ toolchain without PlatformIO
   - **Rust** — `Cargo.toml`
   - **Pascal** — `*.pas`, `*.pp`, `*.lpr`, `*.lpi`, or `fpc.cfg`
   - **PlatformIO** — `platformio.ini`, or clear ESP32/ESP8266 / Arduino-PlatformIO layout
   - **Ansible** — `site.yml` / `playbook*.yml` / `ansible.cfg` / `roles/`

5. **Detect monorepo**: if no language files exist at the git root but subdirectories contain them (e.g. `api-server/go.mod`, `pipeline/pyproject.toml`, `firmware/platformio.ini`), this is a monorepo. Follow ## Monorepo below instead of the single-project flow.

---

## Migrating an Existing .gitignore

> **You MUST verify and apply EVERY item in the checklist below.
> Do not skip items because the .gitignore looks "mostly correct".**

### Mandatory Checklist

**Before:**
- [ ] Read the current `.gitignore` in full
- [ ] Detect project type (`go.mod`, `pyproject.toml`, `package.json`, `CMakeLists.txt` / `*.cpp`, `Cargo.toml`, `*.pas` / `*.lpr`, `platformio.ini`, `ansible.cfg`, etc.)
- [ ] Note whether an AI/agent tooling section or entries are present (to strip)
- [ ] Note which scenarios apply

**After:**
- [ ] `# SECRETS` section present with `.env` and credentials (Scenario 1)
- [ ] Project-type section complete and accurate (Scenario 2: GO, PYTHON, NODE, CPP, RUST, PASCAL, PLATFORMIO, or ANSIBLE)
- [ ] Sections in priority order: SECRETS → Project → EDITORS → OS → EXCEPTIONS (Scenario 3)
- [ ] `# EDITORS` and `# OS` sections present (Scenario 4)
- [ ] All section headers use `====` banner format and ALL CAPS titles (Scenario 5)
- [ ] No AI/agent tooling section (`.claude/`, `.cursor/`, `.aider*`, etc.) — remove if present (Scenario 6)
- [ ] `# EXCEPTIONS` section at the bottom if `.gitkeep` files need to be preserved (Scenario 2/Ansible)
- [ ] **Go: source tree is not ignored** — `/binary-name` + `!/binary-name/`, never a bare binary name; `git check-ignore -v` on the real source `main.go` prints nothing (Scenario 2 / ## Never Ignore Source)

### Migration Scenarios

#### Scenario 1: Missing Secrets Section

**When**: The `.gitignore` does not ignore `.env` or credential files.

**Add at the very top**:

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json
```

If `.env.example` should also be ignored (no template needed), remove the `!.env.example` negation.

---

#### Scenario 2: Missing or Incomplete Project-Type Section

**When**: The `.gitignore` is missing entries for the detected stack, or has only partial coverage.

**Go — missing or incomplete**

```gitignore
# ============================================================================
# GO
# ============================================================================

# Directories
target/
dist/

# Files
/project-name
!/project-name/
coverage.out
coverage.html
```

Replace `project-name` with the actual binary name. Never write a bare binary-name line — Git treats it as a file and a directory of that exact string, which hides the source tree when the binary and the source folder share a name (see ## Never Ignore Source). Include `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold** → Project Configuration).

**Python — missing or incomplete**

```gitignore
# ============================================================================
# PYTHON
# ============================================================================

# Directories
__pycache__/
.venv/
*.egg-info/
dist/
build/
.pytest_cache/
htmlcov/
.tox/
.mypy_cache/
.pytype/
.ruff_cache/

# Files
*.py[cod]
*.pyo
MANIFEST
.coverage
.coverage.*
```

**Node — missing or incomplete**

```gitignore
# ============================================================================
# NODE
# ============================================================================

# Directories
node_modules/
dist/
.next/
out/

# Files
*.tsbuildinfo
```

**C++ — missing or incomplete**

Detect by presence of `CMakeLists.txt`, multiple `*.cpp` / `*.hpp`, `compile_commands.json`, or a Makefile-driven C++ toolchain (and the project is not PlatformIO-only — then see **PLATFORMIO** / **skeleton-cpp** as appropriate).

```gitignore
# ============================================================================
# CPP
# ============================================================================

# Directories
target/
dist/
obj/

# Files
*.a
*.d
*.o
*.out
*.so
compile_commands.json
```

`target/` holds the debug binary (`target/debug/`), the release binary (`target/release/`), and the test binary (`target/test/`); `dist/` (only when `deb: true` or `ins: true` in `.skeleton.yaml`; see **skeleton-scaffold**) holds `.deb` packages and Windows installers. Both are created by the build scripts, so no placeholder is tracked.

**Rust — missing or incomplete**

Detect by presence of `Cargo.toml` (see **skeleton-rust**). Do not ignore `Cargo.lock` for an application, and do not ignore `*.rs` or the package directory.

```gitignore
# ============================================================================
# RUST
# ============================================================================

# Directories
target/
dist/

# Files
*.rs.bk
```

`target/` is Cargo’s build tree at the repository root (via `.cargo/config.toml`), and `dist/` (only when `deb: true` or `ins: true` in `.skeleton.yaml`; see **skeleton-scaffold**) holds `.deb` packages and Windows installers. From the git root, `git check-ignore -v projectname/src/main.rs` must print nothing.

**Pascal — missing or incomplete**

Detect by presence of `*.pas`, `*.pp`, `*.lpr`, `*.lpi`, or `fpc.cfg` (see **skeleton-pascal**). Do not ignore `*.pas`, `*.pp`, `*.inc`, or `*.lpr`.

```gitignore
# ============================================================================
# PASCAL
# ============================================================================

# Directories
target/
dist/

# Files
*.ppu
*.o
*.or
```

`target/` holds the program (`target/debug/`, `target/release/`), the test program (`target/test/`), and the `fpc -FU` unit output (`target/units/`). Include `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold**). From the git root, `git check-ignore -v projectname/src/main.pas` must print nothing.

**PLATFORMIO (ESP32/ESP8266) — missing or incomplete**

Detect by presence of `platformio.ini`, or an unambiguous ESP32/ESP8266 Arduino layout using PlatformIO. Prefer **PLATFORMIO** over **CPP** when PlatformIO is the build system (see **skeleton-platformio**).

```gitignore
# ============================================================================
# PLATFORMIO
# ============================================================================

# Directories
.pio/

# Files
src/secret.h
*.bin
*.elf
```

`src/secret.h` holds credentials; keep `src/secret.h.template` tracked. `.vscode/` is covered by **EDITORS** — do not duplicate it here.

**Ansible — missing or incomplete**

Detect by presence of `site.yml`, `playbook*.yml`, `ansible.cfg`, or `roles/`.

```gitignore
# ============================================================================
# ANSIBLE
# ============================================================================

# Directories
inventory/
group_vars/

# Files
*.retry
*.log
ansible.log
```

If the project has `inventory/` or `group_vars/` directories with `.gitkeep` files, also add an `# EXCEPTIONS` section **at the bottom**:

```gitignore
# ============================================================================
# EXCEPTIONS (preserve these)
# ============================================================================

# Inventory — preserve placeholder
!inventory/.gitkeep

# Variables — preserve placeholder
!group_vars/all/.gitkeep
```

---

#### Scenario 3: Sections Out of Priority Order

**When**: The existing sections exist but are not in the correct order.

**Correct order** (top = highest priority):

```
# SECRETS
# [GO | PYTHON | NODE | CPP | RUST | PASCAL | PLATFORMIO | ANSIBLE | other project-type]
# EDITORS
# OS
# EXCEPTIONS   ← only if needed; always last
```

Steps:
1. Extract each section as a block (from the `====` banner to the blank line before the next).
2. Reorder the blocks to match the priority sequence above.
3. Keep a single blank line between sections.

---

#### Scenario 4: Missing Editors or OS Sections

**When**: The `.gitignore` ignores project files but has no entries for editor artifacts or OS files.

**Add EDITORS section** (after project-type, before OS):

```gitignore
# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~
```

**Add OS section** (always last, before EXCEPTIONS if any):

```gitignore
# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

---

#### Scenario 5: Missing Banner Format or Lowercase Section Titles

**When**: Section headers use plain `# Name` comments instead of the `====` banner format, or titles are not ALL CAPS.

**Convert every section header** from:
```gitignore
# Editors
```

To:
```gitignore
# ============================================================================
# EDITORS
# ============================================================================
```

Also convert entries to use `# Directories` / `# Files` subsections within each section.

---

#### Scenario 6: AI / Agent Tooling Section Present

**When**: The `.gitignore` has a section or entries that ignore AI/agent tooling directories or configs (common names: `AI TOOLS`, `AI`, `AGENTS`, or bare entries for `.claude/`, `.cursor/`, `.agents/`, `.codex/`, `.aider*`, `.continue/`, `.gemini/`, `.windsurf/`, etc.).

**Do not keep these in the model.** Remove the whole section and those entries. Agent skill folders and editor-agent configs are project decisions — this skill never adds them and strips them on migration.

Exception: keep an entry only if the user explicitly asks to ignore a specific path.

---

### Migration Rules

- **Preserve all existing entries** — migration adds and reorders; it does not remove entries unless they are duplicates, clearly wrong, or AI/agent tooling ignores (Scenario 6).
- **One blank line between sections** — consistent formatting makes the file scannable.
- **Do not add project-type sections that don't apply** — a Go project does not need `node_modules/`.
- **Never add an AI/agent tooling section** — not in create, not in migrate.
- **Section titles are ALL CAPS** — `# SECRETS`, `# GO`, `# PYTHON`, `# NODE`, `# CPP`, `# RUST`, `# PASCAL`, `# PLATFORMIO`, `# ANSIBLE`, `# EDITORS`, `# OS`, `# EXCEPTIONS`.
- **Every section uses the `====` banner format** — no plain `# Name` headers.

---

## Creating from Scratch

Every project needs a `.gitignore`. The order of sections reflects priority — the most critical entries come first so they are never accidentally removed or overlooked during edits.

**Key principle**: SECRETS is always present and always first. Credentials and local state must never be committed.

Write the file using the sections defined in ## Canonical .gitignore Format below, selecting the project-type section that matches the detected stack.

After writing a **GO** section, you MUST run the ## Never Ignore Source check before finishing.

---

## Canonical .gitignore Format

Sections in priority order (top = highest priority):

```
# SECRETS           ← always first, always present
# [Project type]    ← GO | PYTHON | NODE | CPP | RUST | PASCAL | PLATFORMIO | ANSIBLE | other
# EDITORS           ← always present
# OS                ← always present
# EXCEPTIONS        ← only when needed; always last
```

Do **not** add a section for AI/agent tooling. Canonical sections stop at EDITORS / OS / EXCEPTIONS.

### Formatting Rules

- Every section has a `====` banner header spanning 76 characters.
- Section titles are ALL CAPS.
- Entries within each section are grouped under `# Directories` and `# Files` subsections (omit a subsection only if it has no entries).
- One blank line between the banner and the first subsection.
- One blank line between the last entry of one section and the banner of the next.

### Section 1 — SECRETS (mandatory, always first)

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json
```

The `!.env.example` negation keeps the example file in version control so contributors can bootstrap their environment.

### Section 2 — Project Type (pick one; combine only when truly needed)

**GO**

```gitignore
# ============================================================================
# GO
# ============================================================================

# Directories
target/
dist/

# Files
/project-name
!/project-name/
coverage.out
coverage.html
```

Replace `project-name` with the actual binary name. Use `/project-name` (a file in the same directory as this `.gitignore`) plus `!/project-name/` so a stray `go build` binary is ignored and a directory of that exact name stays tracked. The skeleton-go source directory drops hyphens (`project-name` → `projectname/`). A bare `project-name` line ignores `project-name` and `project-name/`; it hides the source tree only when those two names are the same string. Ignore `target/` (build output at `target/debug/<binary>` and `target/release/<binary>`) and include `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold**). After writing, run the ## Never Ignore Source check.

**PYTHON**

```gitignore
# ============================================================================
# PYTHON
# ============================================================================

# Directories
__pycache__/
.venv/
*.egg-info/
dist/
build/
.pytest_cache/
htmlcov/
.tox/
.mypy_cache/
.pytype/
.ruff_cache/

# Files
*.py[cod]
*.pyo
MANIFEST
.coverage
.coverage.*
```

**NODE**

```gitignore
# ============================================================================
# NODE
# ============================================================================

# Directories
node_modules/
dist/
.next/
out/

# Files
*.tsbuildinfo
```

**CPP**

```gitignore
# ============================================================================
# CPP
# ============================================================================

# Directories
target/
dist/
obj/

# Files
*.a
*.d
*.o
*.out
*.so
compile_commands.json
```

**RUST**

```gitignore
# ============================================================================
# RUST
# ============================================================================

# Directories
target/
dist/

# Files
*.rs.bk
```

Use when `Cargo.toml` is present. Commit `Cargo.lock` for applications — do not list it here. Do not add a bare package-name line; that ignores the `projectname/` source tree when the binary basename matches the directory. Ignore `target/` (Cargo output at the root via `.cargo/config.toml`) and `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold**). `git check-ignore -v projectname/src/main.rs` must print nothing.

**PASCAL**

```gitignore
# ============================================================================
# PASCAL
# ============================================================================

# Directories
target/
dist/

# Files
*.ppu
*.o
*.or
```

Use when `*.pas`, `*.pp`, `*.lpr`, `*.lpi`, or `fpc.cfg` is present (see **skeleton-pascal**). Do not ignore `*.pas`, `*.pp`, `*.inc`, or `*.lpr`. `target/` holds the program, the test program, and the `fpc -FU` units (`target/units/`). Include `dist/` only when `deb: true` or `ins: true` in `.skeleton.yaml` (default `true`; see **skeleton-scaffold**). `git check-ignore -v projectname/src/main.pas` must print nothing.

**PLATFORMIO** (ESP32 / ESP8266)

```gitignore
# ============================================================================
# PLATFORMIO
# ============================================================================

# Directories
.pio/

# Files
src/secret.h
*.bin
*.elf
```

Use when `platformio.ini` (or equivalent PlatformIO layout) is present. Prefer this over **CPP** for embedded PlatformIO projects. Keep `src/secret.h.template` tracked; ignore only `src/secret.h`. Same section for ESP32 and ESP8266.

**ANSIBLE**

```gitignore
# ============================================================================
# ANSIBLE
# ============================================================================

# Directories
inventory/
group_vars/

# Files
*.retry
*.log
ansible.log
```

Detect Ansible projects by presence of `site.yml`, `playbook*.yml`, `ansible.cfg`, or a `roles/` directory.

### Section 3 — EDITORS (mandatory)

```gitignore
# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~
```

Editor and IDE junk only. Do **not** list AI/agent skill or config directories here.

### Section 4 — OS (mandatory)

```gitignore
# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

### Section 5 — EXCEPTIONS (optional, always last)

Use when a section above blocks an entire directory but a placeholder file inside must be preserved (e.g., `.gitkeep` to track an otherwise-empty directory in version control).

```gitignore
# ============================================================================
# EXCEPTIONS (preserve these)
# ============================================================================

# Some-dir — preserve placeholder
!some-dir/.gitkeep
```

**Rules**:
- Only include this section when at least one negation is needed.
- Always place it **last** — negations only work if they appear after the ignore rule they override.
- One `!` line per file to preserve; do not use wildcards in negations.
- Add a comment above each negation explaining what directory it belongs to.
- Compiled stacks (Go, C++, Rust, Pascal) ignore the whole `target/` tree and need no placeholder exception.

### Complete Examples

**Go Project**

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json

# ============================================================================
# GO
# ============================================================================

# Directories
target/
dist/

# Files
/project-name
!/project-name/
coverage.out
coverage.html

# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~

# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

**Python Project**

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json

# ============================================================================
# PYTHON
# ============================================================================

# Directories
__pycache__/
.venv/
*.egg-info/
dist/
build/
.pytest_cache/
htmlcov/
.tox/
.mypy_cache/
.pytype/
.ruff_cache/

# Files
*.py[cod]
*.pyo
MANIFEST
.coverage
.coverage.*

# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~

# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

**PlatformIO Project** (ESP32 / ESP8266)

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json

# ============================================================================
# PLATFORMIO
# ============================================================================

# Directories
.pio/

# Files
src/secret.h
*.bin
*.elf

# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~

# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

**Ansible Project**

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
*.key
*.pem
credentials.json
vault.yml
*.vault

# ============================================================================
# ANSIBLE
# ============================================================================

# Directories
inventory/
group_vars/

# Files
*.retry
*.log
ansible.log

# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~

# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db

# ============================================================================
# EXCEPTIONS (preserve these)
# ============================================================================

# Inventory — preserve placeholder
!inventory/.gitkeep

# Variables — preserve placeholder
!group_vars/all/.gitkeep
```

Note: Ansible projects use `vault.yml` and `*.vault` for encrypted secrets — add these to the SECRETS section. The `!.env.example` negation is omitted since Ansible projects don't use `.env` templates.

---

## Never Ignore Source

Go source lives in a directory named after the project with hyphens removed: binary `project-name`, source tree `projectname/`. Gitignore patterns match that string literally. A bare line matches both a file and a directory of the same name.

A bare `project-name` line ignores a file `project-name` and a directory `project-name/`. It leaves `projectname/` tracked. The source tree is hidden only when the binary name and the source directory are the same string — no hyphen to remove, so both are `projectname`. Then `git add` silently skips every `.go` file.

**Required pattern** (stray binary in the directory that contains this `.gitignore`):

```gitignore
/project-name
!/project-name/
```

- `/project-name` — ignore a **file** named `project-name` next to this `.gitignore`. `target/` already covers `target/debug/project-name` and `target/release/project-name`. This pattern does not match `projectname/`.
- `!/project-name/` — keep a **directory** of that exact name tracked. Under the canonical layout that directory is not the source tree; the negation is the safety net for when the two names are the same string.

**Forbidden:** a bare binary-name line under `# Files` (no leading `/`, no directory negation).

**Mandatory check** after create or migrate. Pass the real source path from the git root (`projectname` in the canonical layout; `api-server/apiserver` when the component is `api-server`). Must print nothing:

```bash
git check-ignore -v projectname/cmd/*/main.go
git status --short --ignored -- projectname/
```

If either command shows the source tree as ignored, fix `.gitignore` before finishing. Do not commit or tell the user the project is ready while source is ignored.

---

## Anti-Patterns

- **Plain `# Name` section headers** — always use the `====` banner format with ALL CAPS title.

- **No Directories/Files subsections** — entries without grouping are harder to scan; always split into `# Directories` and `# Files`.

- **Committing `.env`** — always ignore it. Provide `.env.example` instead.

- **Ignoring `node_modules/` in a Go project** — only include the section that matches the project type.

- **Bare binary name in a Go `.gitignore`** — a line like `project-name` matches a file and a directory of that exact name. When that name is also the source directory, `git add` skips every `.go` file. Always `/binary-name` plus `!/binary-name/`. See ## Never Ignore Source.

- **Using `*` globs broadly** — prefer explicit entries over `*` wildcards that may accidentally block legitimate files. Ignore build output as a directory (`target/`) instead of globbing binaries.

- **EXCEPTIONS section not last** — negations placed before the ignore rules they override have no effect.

- **AI/agent tooling ignores** — never add `.claude/`, `.cursor/`, `.agents/`, `.codex/`, `.aider*`, `.continue/`, `.gemini/`, or similar. Remove them on migrate (Scenario 6).

- **CPP section on a PlatformIO project** — use **PLATFORMIO** (`.pio/`, `src/secret.h`) when `platformio.ini` is present.

- **Ignoring `Cargo.lock` or `*.rs` on a Rust application** — commit the lockfile; ignore `target/` and `dist/` only (see **skeleton-rust**).

- **Ignoring `*.pas`, `*.pp`, `*.inc`, or `*.lpr`** — those files are source. Ignore `target/`, `*.ppu`, and `*.o` (see **skeleton-pascal**). `git check-ignore -v projectname/src/main.pas` must print nothing.

- **Duplicate editor globs** — list each pattern once (`*.swo` once, not twice).

---

## Monorepo

In a monorepo the SECRETS, EDITORS and OS sections live **only in the root `.gitignore`**. Each component has its own `.gitignore` containing only its project-type section. This avoids duplicating boilerplate in every component.

```
monorepo/
├── .gitignore          ← SECRETS + EDITORS + OS (never AI/agent tooling)
├── api-server/
│   └── .gitignore      ← GO only
├── pipeline/
│   └── .gitignore      ← PYTHON only
├── firmware/
│   └── .gitignore      ← PLATFORMIO only
└── infra/
    └── .gitignore      ← ANSIBLE only (+ EXCEPTIONS if needed)
```

### Root `.gitignore`

Contains all shared sections. No project-type section — those belong in components.

```gitignore
# ============================================================================
# SECRETS
# ============================================================================

# Directories
# (none - secrets are typically files)

# Files
.env
.env.*
!.env.example
*.key
*.pem
credentials.json

# ============================================================================
# EDITORS
# ============================================================================

# Directories
.vscode/
.idea/

# Files
*.swp
*.swo
*~

# ============================================================================
# OS
# ============================================================================

# Files
.DS_Store
Thumbs.db
```

### Component `.gitignore`

Contains only the section for that component's stack.

**Go component** (`api-server/.gitignore`):

```gitignore
# ============================================================================
# GO
# ============================================================================

# Directories
target/
dist/

# Files
/api-server
!/api-server/
coverage.out
coverage.html
```

Patterns in `api-server/.gitignore` are relative to `api-server/`. `/api-server` ignores a stray binary at the component root (repository path `api-server/api-server`). The skeleton-go source tree is `api-server/apiserver/` (hyphens removed), a different string, so that pattern leaves it tracked. `!/api-server/` keeps a directory literally named `api-server` inside the component tracked — required when the binary name and the source folder are the same string. Run the ## Never Ignore Source check on `api-server/apiserver/cmd/*/main.go`.

**Python component** (`pipeline/.gitignore`):

```gitignore
# ============================================================================
# PYTHON
# ============================================================================

# Directories
__pycache__/
.venv/
*.egg-info/
dist/
build/
.pytest_cache/
htmlcov/
.tox/
.mypy_cache/
.pytype/
.ruff_cache/

# Files
*.py[cod]
*.pyo
MANIFEST
.coverage
.coverage.*
```

**Rust component** (`service/.gitignore`):

```gitignore
# ============================================================================
# RUST
# ============================================================================

# Directories
target/
dist/

# Files
*.rs.bk
```

Do not ignore `Cargo.lock` or `*.rs`. From the component, `git check-ignore -v projectname/src/main.rs` must print nothing.

**Pascal component** (`service/.gitignore`):

```gitignore
# ============================================================================
# PASCAL
# ============================================================================

# Directories
target/
dist/

# Files
*.ppu
*.o
*.or
```

Do not ignore `*.pas`, `*.pp`, `*.inc`, or `*.lpr`. From the component, `git check-ignore -v projectname/src/main.pas` must print nothing.

**PlatformIO component** (`firmware/.gitignore`):

```gitignore
# ============================================================================
# PLATFORMIO
# ============================================================================

# Directories
.pio/

# Files
src/secret.h
*.bin
*.elf
```

**Ansible component** (`infra/.gitignore`):

```gitignore
# ============================================================================
# ANSIBLE
# ============================================================================

# Directories
inventory/
group_vars/

# Files
*.retry
*.log
ansible.log

# ============================================================================
# EXCEPTIONS (preserve these)
# ============================================================================

# Inventory — preserve placeholder
!inventory/.gitkeep

# Variables — preserve placeholder
!group_vars/all/.gitkeep
```

### Monorepo Migration Checklist

When a monorepo has a root `.gitignore` that doesn't follow this pattern:

- [ ] Root `.gitignore` has SECRETS, EDITORS, OS — no project-type sections and no AI/agent tooling
- [ ] Each component has its own `.gitignore` with only its project-type section (GO, PYTHON, NODE, CPP, RUST, PASCAL, PLATFORMIO, ANSIBLE, …)
- [ ] No duplicate SECRETS blocks inside components
- [ ] All section headers use `====` banner format and ALL CAPS titles

---

## Related Skills

- **skeleton-go** — Go layout that informs the Go section entries
- **skeleton-python** — Python layout that informs the Python section entries
- **skeleton-cpp** — C++ layout that informs the CPP section (`target/`, `dist/`, `obj/`, artifacts)
- **skeleton-rust** — Rust layout that informs the RUST section (`target/`, `dist/`, `*.rs.bk`)
- **skeleton-pascal** — Pascal layout that informs the PASCAL section (`target/`, `*.ppu`, `*.o`, `dist/`)
- **skeleton-deb** — Generates `.deb` packages under `dist/`, covered by compiled CLI ignore entries
- **skeleton-ins** — Generates Windows NSIS installers under `dist/`, covered by compiled CLI ignore entries
- **skeleton-platformio** — PlatformIO (ESP32/ESP8266) layout that informs embedded ignore entries
- **skeleton-monorepo** — Root orchestrator + self-contained components
- **skeleton-scaffold** — Chains this skill after layout, makefile, and deb / ins (when applicable)
- **skeleton-readme** — Usually applied after gitignore in the scaffold chain
- **git-commit-suggest** — Stage and commit `.gitignore` changes cleanly