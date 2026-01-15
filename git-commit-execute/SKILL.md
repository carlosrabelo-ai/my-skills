---
name: git-commit-execute
description: >-
  Delegate repository diff analysis to git-commit-suggest (delegated mode) and
  immediately execute the resulting Conventional Commits git add and git commit
  commands without pushing.
disable-model-invocation: true
mode: manual
category: git
shared: true
---

# Git Commit Execute

Create a single local atomic commit by delegating diff analysis, file selection, and Conventional Commits message drafting to **git-commit-suggest** in delegated mode, then executing the resulting command pair immediately.

## Rules

- **Manual invocation only**: Run only when explicitly invoked by the user (or by an authorized workflow).
- **Single source of commit rules**: Always delegate staging paths and message drafting to **git-commit-suggest** in delegated mode — do not fork Conventional Commits, exclusion, or formatting rules here. This inherits:
  - Exactly one `git add` command and one `git commit` command.
  - Conventional Commits formatting in English.
  - No `Co-authored-by` trailers.
  - No `specs/` paths, spec numbers, or task IDs in commit messages.
  - Never stage secrets, build artifacts, or untracked/locally excluded `specs/` or `TODO*.md` files.
- **Never push**: Do not run `git push` unless the user explicitly asks.
- **No-op guard**: If there are no committable changes (clean working tree or only ignored/locally excluded files), stop without committing and report that nothing was committed.

## Workflow

1. **Phase 1 — Draft (`git-commit-suggest`, delegated mode)**:
   - Read and follow **git-commit-suggest** in **delegated mode** to inspect `git status`, `git diff`, and `git diff --staged`.
   - If there are no eligible changes to commit, stop here and report that the working tree has nothing to commit.
   - Capture the exact `git add` + `git commit` command pair and brief file summary.
2. **Phase 2 — Execute**:
   - Run the exact `git add` and `git commit` commands produced in Phase 1.
   - Do not push.
3. **Phase 3 — Verify & Report**:
   - Run `git log -1 --stat` and `git status --short`.
   - Report the commit hash, commit message, brief file summary, and the exact command pair executed.

## Related Skills

- **git-commit-suggest** — Drafts the `git add` and `git commit` command pair in delegated mode
- **github-repo-editor** — Updates GitHub repository metadata after commits are ready
- **spec-implement-next** — Implements one spec task and commits via `git-commit-suggest`
- **spec-implement-all** — Drains open spec queues one task and one commit at a time
- **skeleton-scaffold** — Commit scaffolded or reorganized repository structure cleanly
