---
name: git-commit-suggest
description: >-
  Analyze repository changes and produce a Conventional Commits git add and
  git commit command pair. Supports standalone suggestion and delegated
  execution modes.
disable-model-invocation: true
mode: manual
category: git
shared: true
---

# Git Commit Suggest

Analyze current repository changes and produce a single `git add` + `git commit` command pair using Conventional Commits formatting.

## Behavior

- **Standalone invocation** (when invoked directly by the user):
  - **Only suggest commands — never execute them.**
- **Delegated invocation** (when invoked as a sub-phase by another skill such as **git-commit-execute** or **spec-implement-next**):
  - Produce the exact staging paths, Conventional Commits message, and `git commit` command so the calling skill can execute them immediately.
- Always produce exactly **one** `git add` command and **one** `git commit` command.
- Never add `Co-authored-by` trailers.
- Never put `specs/` paths, spec numbers, or task IDs inside commit messages.
- Never stage untracked or locally excluded `specs/` or `TODO*.md` files (stage `specs/` updates only when `specs/` is tracked in git).

## Process

1. Run `git status` to see what changed.
2. Run `git diff` and `git diff --staged` to understand the changes.
3. Identify files that should be committed (skip secrets, build artifacts, lock files unless explicitly relevant, and local-only `specs/`).
4. Choose the right Conventional Commits type based on the changes.
5. Output the brief summary and the command pair (see **Output Format**).

## Conventional Commits Format

```
type(scope): short description in English
```

Types: `feat` · `fix` · `refactor` · `docs` · `test` · `chore` · `style` · `perf` · `ci` · `build`

Use `-m "body"` only when extra context is genuinely needed.

## Output Format

Show a brief summary of what changed (2–4 bullet points), then the command pair:

```bash
git add <file1> <file2> ...
git commit -m "type(scope): description"
```

If a body is needed:

```bash
git add <file1> <file2> ...
git commit -m "type(scope): description" -m "body explaining why"
```

No other text after the code block.

## Related Skills

- **git-commit-execute** — Invokes this skill in delegated mode and executes the resulting `git add` and `git commit` commands
- **github-repo-editor** — Often used after README/metadata work; this skill drafts the local commit if needed
- **spec-implement-next** — Implements one spec task, then invokes this skill in delegated mode and executes the commit
- **spec-implement-all** — Drains open spec queues one task and one commit at a time
- **skeleton-scaffold** — Commit scaffolded or reorganized repository structure cleanly
