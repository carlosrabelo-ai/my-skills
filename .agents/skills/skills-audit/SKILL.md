---
name: skills-audit
description: Audit all SKILL.md files in this repository for structural, cross-link, runtime-agnostic, and inventory parity deviations, and apply auto-fixable corrections.
disable-model-invocation: true
mode: manual
category: meta
shared: false
---

# Audit Skills

Read every public SKILL.md in this repository, check it against the structural and cross-skill rules below, report all deviations, and apply auto-fixable corrections in place.

## Scope

- Audit target: all `*/SKILL.md` files at the **project root** (one level deep, glob `<root>/*/SKILL.md`)
- Exclude: `.agents/skills/` (and legacy `.claude/skills/`, `.cursor/skills/`) — internal skills are not copied globally
- Determine the project root with `git rev-parse --show-toplevel` (from the repo root or any subdirectory)

## Checks

Run all checks on every file. Record findings keyed by the IDs below.

| ID | Rule |
|---|---|
| `FM-FIELDS` | All five frontmatter fields present: `name`, `description`, `mode`, `category`, `shared` |
| `FM-NAME` | `name` value matches the parent directory name exactly |
| `FM-VALUES` | `mode` ∈ {agent, manual} · `category` ∈ {git, go, python, tooling, documentation, project, github, meta} · `shared` is a boolean |
| `DESC-LEN` | `description` is at most **1024** characters |
| `DMI` | `mode: manual` requires `disable-model-invocation: true`; `mode: agent` requires **`disable-model-invocation` absent** (do not set `true`) |
| `CHANGELOG` | No `## Changelog` section exists anywhere in the file |
| `RELATED` | File contains a `## Related Skills` section |
| `RELATED-VALID` | Every bold `**skill-name**` reference in `## Related Skills` of a public skill resolves to an existing root `<skill-name>/SKILL.md` and never references internal skills (`skills-*`) |
| `AGNOSTIC` | Public skills (`shared: true`) never name specific runtimes (`Cursor`, `Claude`) or global destination paths (`~/.cursor/`, `~/.claude/`, `~/.commandcode/`, `~/.codex/`, `~/.config/opencode/`, `~/.gemini/`, `~/.qwen/`) |
| `LANG` | All content (headings and body) is in English — use contextual judgment, not mechanical word-matching |
| `INVENTORY-SYNC` | The set of root `*/SKILL.md` directories matches `AGENTS.md`, `README.md`, `README-PT.md`, and the snapshot in `.agents/skills/skills-sync/SKILL.md` |

Additionally, note (informational only, not an error) any `-create` skill missing a matching `-migrate` counterpart, or vice versa (check dynamically for `*-create` / `*-migrate` directories).

## Auto-Fix Rules

Apply the following fixes automatically, without asking for confirmation:

- **`CHANGELOG`** — Remove the `## Changelog` heading and all content under it until the next `##` heading or end of file. Reason: prohibited by project rules.
- **`FM-NAME`** — Correct the `name` field to match the directory name.
- **`DMI`** — If `mode: manual` and `disable-model-invocation` is missing or not `true`, set `disable-model-invocation: true` in the frontmatter. If `mode: agent` and `disable-model-invocation: true` is present, remove the `disable-model-invocation` line from frontmatter.
- **`RELATED`** — If `## Related Skills` is absent, append a stub at the end of the file. For **public** skills (`shared: true`), never reference project-local skills (`skills-sync`, `skills-audit`, `skills-sync-check`). Use:

  ```
  ## Related Skills

  - **skeleton-scaffold** — Central detection/orchestration when the project type is unknown.
  ```

  For **internal** skills only (`shared: false`), the stub may reference `skills-sync` / `skills-sync-check` / `skills-audit`.

Do **not** auto-fix the following — report only:

- Missing frontmatter fields (cannot infer correct values)
- Invalid `mode` or `category` values (requires human decision)
- Content in Portuguese (requires human translation)
- **`DESC-LEN`** when over 1024 characters (requires human editing)
- **`RELATED-VALID`**, **`AGNOSTIC`**, and **`INVENTORY-SYNC`** (require inspecting context or updating inventory docs)

## Steps

1. Determine the project root: `git rev-parse --show-toplevel`.
2. Run the read-only deterministic check below across all `*/SKILL.md` and inventory files:

```bash
python3 - <<'PY'
import glob, os, re

root = os.popen("git rev-parse --show-toplevel").read().strip()
os.chdir(root)
skills = sorted(glob.glob("*/SKILL.md"))
public = {os.path.dirname(p) for p in skills}
runtime_re = re.compile(r"(Cursor|Claude|~/\.cursor|~/\.claude|~/\.commandcode|~/\.codex|~/\.gemini|~/\.qwen|~/\.config/opencode|skills-audit|skills-sync)")

for p in skills:
    name = os.path.dirname(p)
    txt = open(p, encoding="utf-8").read()
    m = re.match(r"^---\n(.*?)\n---\n", txt, re.S)
    fm = m.group(1) if m else ""
    issues = []
    for k in ("name", "description", "mode", "category", "shared"):
        if not re.search(rf"^{k}:", fm, re.M):
            issues.append(f"FM-FIELDS({k})")
    nm = re.search(r"^name:\s*(\S+)", fm, re.M)
    if nm and nm.group(1) != name:
        issues.append(f"FM-NAME({nm.group(1)})")
    mm = re.search(r"^mode:\s*(\S+)", fm, re.M)
    mode = mm.group(1) if mm else ""
    dmi = bool(re.search(r"^disable-model-invocation:\s*true", fm, re.M))
    if mode == "manual" and not dmi:
        issues.append("DMI(missing)")
    if mode == "agent" and dmi:
        issues.append("DMI(extra)")
    dm = re.search(r"^description:\s*(>-)?\s*(.*?)(?=\n[a-z-]+:|\Z)", fm, re.M | re.S)
    desc = re.sub(r"\s+", " ", dm.group(2)).strip() if dm else ""
    if len(desc) > 1024:
        issues.append(f"DESC-LEN({len(desc)})")
    if "## Changelog" in txt:
        issues.append("CHANGELOG")
    rel = re.search(r"^## Related Skills\s*\n(.*?)(?=^## |\Z)", txt, re.M | re.S)
    if not rel:
        issues.append("RELATED")
    else:
        bad = [r for r in re.findall(r"\*\*([a-z0-9-]+)\*\*", rel.group(1)) if r not in public]
        if bad:
            issues.append(f"RELATED-VALID({','.join(bad)})")
    hits = sorted(set(runtime_re.findall(txt)))
    if hits:
        issues.append(f"AGNOSTIC({','.join(hits)})")
    print(f"{name:24s} {'OK' if not issues else 'ISSUES: ' + '; '.join(issues)}")

agents_set = set(re.findall(r"^\|\s*([a-z0-9-]+)\s*\|.*✓", open("AGENTS.md", encoding="utf-8").read(), re.M))
readme_set = set(re.findall(r"^\|\s*`([a-z0-9-]+)`\s*\|", open("README.md", encoding="utf-8").read(), re.M)) - {"skills-audit", "skills-sync", "skills-sync-check"}
readme_pt_set = set(re.findall(r"^\|\s*`([a-z0-9-]+)`\s*\|", open("README-PT.md", encoding="utf-8").read(), re.M)) - {"skills-audit", "skills-sync", "skills-sync-check"}
sync_blk = re.search(r"## What Gets Synced.*?```\n(.*?)```", open(".agents/skills/skills-sync/SKILL.md", encoding="utf-8").read(), re.S)
sync_set = {s.rstrip("/") for s in (sync_blk.group(1).split() if sync_blk else [])}
for label, s in [("AGENTS.md", agents_set), ("README.md", readme_set), ("README-PT.md", readme_pt_set), ("skills-sync", sync_set)]:
    diff_extra = sorted(s - public)
    diff_miss = sorted(public - s)
    if diff_extra or diff_miss:
        print(f"INVENTORY-SYNC {label}: missing={diff_miss} extra={diff_extra}")
PY
```

3. Also inspect `LANG` contextually on any edited files.
4. Print the full audit report (see format below).
5. Apply all auto-fixes in order: CHANGELOG removal → FM-NAME correction → DMI alignment → RELATED stub.
6. Print a summary line.
7. Do **not** commit — the user commits manually.

## Report Format

```
AUDIT REPORT
============
git-commit-suggest      OK
skeleton-go             OK
skeleton-gitignore      ISSUES:
  [CHANGELOG] ## Changelog section found → auto-fixed
skeleton-readme         ISSUES:
  [RELATED] Missing ## Related Skills section → auto-fixed

NOTE (informational): none

SUMMARY: 20 audited | 18 clean | 2 issues | 2 auto-fixed | 0 need manual attention
```

- One line per skill: either `OK` or `ISSUES:` followed by indented findings
- Each finding: `[ID] description → auto-fixed` or `[ID] description → manual attention needed`
- Informational pair notes go in a `NOTE` block after the per-skill list
- End with a single `SUMMARY` line

## Notes

- Safe to run multiple times — idempotent.
- Does not commit changes — the user commits manually.
- Skips `.agents/skills/` (and legacy `.claude/skills/`, `.cursor/skills/`) — internal skills are not audited.

## Related Skills

- **skills-sync** — Run after auditing and fixing to propagate corrected skills to all destinations (including ~/.cursor/skills/).
- **skills-sync-check** — Compare source skills against active destinations before syncing.
