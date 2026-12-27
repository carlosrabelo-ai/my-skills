---
name: spec-audit
description: >-
  Audits every file in a specs/ suite in numeric order and applies structural,
  cross-spec, and skeleton-scaffold chain compliance fixes without stopping
  between files: docs-last ordering, human checkpoints, atomic task splits,
  INDEX/shape/DAG/status parity, and layout/Makefile/deb/gitignore/README
  alignment. Use when auditing or tightening a spec suite.
disable-model-invocation: true
mode: manual
category: documentation
shared: true
---

# Audit Specs

Audit and fix every specification in the chosen `specs/` directory, in numeric order, without asking whether to continue between files. File shape and canonical classification (`non-doc` vs `documentation`) are owned by **spec-write**. Repository layout, Makefile, `.deb` packaging, `.gitignore`, and README rules are audited against **skeleton-scaffold** (`Contract Mode`) and its applicable chain. Product/domain rules (opcodes, APIs, error enums, domain semantics) come only from `000-constitution.md` and the project's `AGENTS.md`.

## Core rules

1. **Do not stop between specs.** Audit, edit, and go to the next id (`000`, then `001`, through the last file) until the suite validates.
2. **Keep the shape defined by spec-write.**
   - Each numbered spec keeps the six sections in this order: `## Goal` (one sentence, observable capability), `## Invariants` (starting with `From [000-constitution.md](000-constitution.md):`), `## Behavior`, `## Acceptance`, `## Out of scope`, `## Tasks`.
   - `000-constitution.md` keeps `## Tasks` as `None. This constitution is inherited by all subsequent specifications.`
   - The suite always contains `001-foundation.md` and `002-test-infrastructure.md`. No other file uses the id `001` or `002`. `002` depends only on `001`.
   - Every file in `specs/` stays in English.
3. **Keep `INDEX.md` and spec files strictly in sync.**
   - Every row in `INDEX.md` must match `- Status:` and `- Depends on:` in the target spec file.
   - At most one spec in a suite may be `implementing`.
   - `done` specs must have zero `[ ]` tasks and at least one `[x]` task; `draft` specs must have zero `[x]` tasks; `implementing` specs must have at least one `[ ]` task.
   - Dependencies must form a strict backward DAG (every listed id exists in `INDEX.md` and is numerically smaller than the current spec).
4. **Propagate shared facts.** If a change to spec `X` alters a name, limit, error string, or public signature that later specs or the constitution also state, update those files in the same pass so they do not contradict each other.
5. **Domain gates are local; skeleton contracts are global.** Apply domain/product checks (opcodes, APIs, formats, error enums) only when `000-constitution.md` or `AGENTS.md` states them — do not import another project's domain rules. By contrast, always audit repository layout, Makefiles, `.deb` packaging, `.gitignore`, and README structure against **skeleton-scaffold** (`Contract Mode`) and the stack's chain.
6. **Skeleton contract compliance.** Before auditing `000`..`NNN`, detect the stack and read `.skeleton.yaml` (if present, plus `000-constitution.md` overrides) via **skeleton-scaffold** (`Contract Mode`), then load its applicable chain (`skeleton-<lang>`, **skeleton-makefile**, **skeleton-deb** only when compiled Go/C++/Rust/Pascal CLI **and** `deb: true`, **skeleton-ins** only when `ins: true`, **skeleton-gitignore**, **skeleton-readme`). Respect intentionally disabled `.skeleton.yaml` flags (`install: false`, `deb: false`, `install_system: false`, `windows: false`, `ins: false`) — do not flag disabled targets or `dist/` as missing. Audit `000-constitution.md`, `001-foundation.md`, `002-test-infrastructure.md`, optional packaging, and documentation specs against the `Chain → Spec Suite Mapping` in **skeleton-scaffold**, and fix deviations immediately (for example: `Cargo.toml`/`src/` at root in Rust instead of `projectname/`, `cmd/` at root in Go, missing root+component Makefile pair in C++/Rust/Pascal, Makefile lacking `.make/` scripts or `quality` missing tests, Makefile target aliases such as `package: deb` / `format: fmt` / `tests: test`, leftover `package` instead of `deb`, `install-system` / `uninstall-system` missing when `install_system: true` or invoking `dpkg` instead of copying/removing `target/release/<binary>` in `/usr/local/bin`, `deb` missing when `deb: true`, `ins` missing when `ins: true`, `make build` producing a release binary instead of the debug build (release belongs to `build-linux`), `build-windows` present without `windows: true` or `ins: true` in `.skeleton.yaml` or Windows named in `AGENTS.md`, `.gitignore` missing banners/`target/` (or `dist/` when `deb: true` or `ins: true`) or ignoring AI tooling, build output in `bin/` instead of `target/debug/` / `target/release/` on compiled stacks, or missing `README*` stub + `LICENSE` in `001` / bilingual parity in final docs). Propagate fixes from `000` to `001`..`NNN` and ensure every rule is materialized concretely inside the spec text (not left as bare skill-name pointers).
7. **Human checkpoints.** Prefer vertical slices with early feedback. When `## Goal` or `## Acceptance` only describe internal types/packages with no runnable or named integration checkpoint, strengthen them to name what a human can run or see (CLI, demo, binary, or an explicit test-only checkpoint for a pure prerequisite). **Do not** treat “create `docs/`” or “full README narrative” as the checkpoint for harness or feature specs. Foundation **should** require bootstrap `README*` + `LICENSE` early (first commit).
8. **Documentation last.** Classify specs using the canonical rule in **spec-write** (`- Kind: documentation`, `*documentation*.md`, or Goal/Tasks primarily publishing `docs/**` or deep README expansion). Every documentation spec must carry `- Kind: documentation` and sit in a **final consecutive block** at the highest ids of the suite. If Documentation appears before feature specs — for example as `003` while later ids are product features — renumber or rewrite so documentation is last. **Bootstrap is mandatory early:** `001` (or the earliest rebuild tasks) must include root `LICENSE` and `README.md` stub (`README-PT.md` when bilingual).
9. **Weak acceptance.** “Files exist / non-empty” for `docs/**` or deep README content is allowed **only** on documentation specs. Feature and harness specs must name a command, demo, or test. Foundation may accept existence of bootstrap `README*` + `LICENSE` as early task acceptance.
10. **Split fat tasks.** If a `- [ ]` / `- [x]` task describes several independent deliverables (joined with "and", or spanning unrelated files/tests/behaviors), rewrite it as separate `NNN.M`, `NNN.M+1`, … tasks in the same pass, renumber following tasks, and update cross-references if any. Keep a task aggregated only when Behavior/Acceptance show one indivisible commit (for example a new symbol plus its locking test that cannot compile halfway).

## Workflow

### 1. Structural check

From the git root (or the directory that contains the chosen `specs/`), run the portable check below (`SPECS_DIR` defaults to `specs`; set it for a monorepo component path). Run it first to surface failures, fix them during the semantic pass, and require exit 0 again in Verify and report.

```bash
set -euo pipefail
SPECS_DIR="${SPECS_DIR:-specs}"

for req in INDEX.md TEMPLATE.md 000-constitution.md 001-foundation.md 002-test-infrastructure.md; do
  [ -f "$SPECS_DIR/$req" ] || { echo "ERROR: missing $SPECS_DIR/$req"; exit 1; }
done

bad=""
for f in "$SPECS_DIR"/001-*.md "$SPECS_DIR"/002-*.md; do
  [ -e "$f" ] || continue
  base="$(basename "$f")"
  case "$base" in
    001-foundation.md|002-test-infrastructure.md) ;;
    *) bad="$bad $base" ;;
  esac
done
[ -z "$bad" ] || { echo "ERROR: unexpected 001/002 file:$bad"; exit 1; }

grep -q "None. This constitution is inherited by all subsequent specifications." \
  "$SPECS_DIR/000-constitution.md" \
  || { echo "ERROR: constitution tasks phrase"; exit 1; }
grep -qE '^- Status: `(draft|specified|implementing|done)`' "$SPECS_DIR/000-constitution.md" \
  || { echo "ERROR: 000 missing valid Status line"; exit 1; }

dep=$(grep -m1 '^- Depends on:' "$SPECS_DIR/002-test-infrastructure.md" || true)
printf '%s\n' "$dep" | grep -q '`001`' || { echo "ERROR: 002 must depend on 001"; exit 1; }
printf '%s\n' "$dep" | grep -Eq '`00[3-9]`|`0[1-9][0-9]`|`[1-9][0-9]{2}`' \
  && { echo "ERROR: 002 depends on a later spec: $dep"; exit 1; }

# Every [NNN-*.md] link in INDEX.md must resolve
while IFS= read -r link; do
  target="${link#*](}"
  target="${target%)}"
  case "$target" in
    *.md) [ -f "$SPECS_DIR/$target" ] || { echo "ERROR: INDEX link missing file: $target"; exit 1; } ;;
  esac
done < <(grep -oE '\[[^]]+\]\([0-9]{3}-[^)]+\.md\)' "$SPECS_DIR/INDEX.md" || true)

# Parse INDEX.md table rows and verify bidirectional parity, status enum, uniqueness, and DAG
seen_ids=" "
impl_count=0
index_files=" "

while IFS=$'\t' read -r id idx_status idx_deps target; do
  [ -z "$id" ] && continue
  [ -f "$SPECS_DIR/$target" ] || { echo "ERROR: INDEX target missing: $target"; exit 1; }
  case "$target" in
    "${id}-"*.md) ;;
    *) echo "ERROR: INDEX id $id does not match filename $target"; exit 1 ;;
  esac
  case "$idx_status" in
    draft|specified|implementing|done) ;;
    *) echo "ERROR: invalid status in INDEX for $id: $idx_status"; exit 1 ;;
  esac
  if [ "$idx_status" = "implementing" ]; then
    impl_count=$((impl_count + 1))
  fi

  file_status=$(grep -m1 '^- Status:' "$SPECS_DIR/$target" \
    | sed -E 's/^- Status:[[:space:]]*//; s/`//g; s/[[:space:]]+$//' || true)
  if [ "$idx_status" != "$file_status" ]; then
    echo "ERROR: status mismatch for $target (INDEX=$idx_status, file=${file_status:-missing})"
    exit 1
  fi

  if [ "$id" != "000" ]; then
    file_deps=$(grep -m1 '^- Depends on:' "$SPECS_DIR/$target" \
      | sed -E 's/^- Depends on:[[:space:]]*//; s/`//g; s/[[:space:]]+//g' || true)
    if [ "$idx_deps" != "$file_deps" ]; then
      echo "ERROR: Depends on mismatch for $target (INDEX=$idx_deps, file=${file_deps:-missing})"
      exit 1
    fi
    if [ "$idx_deps" != "none" ] && [ -n "$idx_deps" ]; then
      IFS=',' read -ra dep_list <<< "$idx_deps"
      for d in "${dep_list[@]}"; do
        if [[ ! "$d" =~ ^[0-9]{3}$ ]]; then
          echo "ERROR: invalid dependency id '$d' in $target"
          exit 1
        fi
        if [[ ! "$d" < "$id" ]]; then
          echo "ERROR: forward or self dependency '$d' in $target ($id)"
          exit 1
        fi
        case "$seen_ids" in
          *" $d "*) ;;
          *) echo "ERROR: dependency '$d' in $target not listed earlier in INDEX.md"; exit 1 ;;
        esac
      done
    fi
  fi

  seen_ids="${seen_ids}${id} "
  index_files="${index_files}${target} "
done < <(awk '
  function trim(s) { gsub(/^[[:space:]]+|[[:space:]]+$/, "", s); return s }
  /^\|/ {
    n = split($0, cols, "|")
    if (n < 5) next
    id = trim(cols[2]); gsub(/`/, "", id)
    if (id !~ /^[0-9]{3}$/) next
    st = trim(cols[3]); gsub(/`/, "", st)
    dp = trim(cols[4]); gsub(/`|[[:space:]]/, "", dp)
    link = cols[5]
    if (match(link, /\([0-9]{3}-[^)]+\.md\)/)) {
      target = substr(link, RSTART + 1, RLENGTH - 2)
      print id "\t" st "\t" dp "\t" target
    }
  }
' "$SPECS_DIR/INDEX.md")

[ "$impl_count" -le 1 ] || { echo "ERROR: multiple specs marked implementing ($impl_count)"; exit 1; }

# Docs-last: *-documentation*.md or `- Kind: documentation` after 002 must form a final consecutive block
doc_seen=0
non_doc_after_doc=""
for f in $(ls "$SPECS_DIR"/[0-9][0-9][0-9]-*.md 2>/dev/null | LC_ALL=C sort); do
  base="$(basename "$f")"
  id="${base%%-*}"
  id="${id:0:3}"
  case "$index_files" in
    *" $base "*) ;;
    *) echo "ERROR: $base missing from INDEX.md table"; exit 1 ;;
  esac

  case "$id" in 000|001|002) ;; *)
    is_doc=0
    case "$base" in
      *-documentation.md|*documentation*.md) is_doc=1 ;;
    esac
    if grep -qE '^- Kind:[[:space:]]*`?documentation`?[[:space:]]*$' "$f"; then
      is_doc=1
    fi
    if [ "$is_doc" -eq 1 ]; then
      doc_seen=1
    elif [ "$doc_seen" -eq 1 ]; then
      non_doc_after_doc="$non_doc_after_doc $base"
    fi
    ;;
  esac

  [ "$id" = "000" ] && continue

  file_status=$(grep -m1 '^- Status:' "$f" \
    | sed -E 's/^- Status:[[:space:]]*//; s/`//g; s/[[:space:]]+$//' || true)
  case "$file_status" in
    draft|specified|implementing|done) ;;
    *) echo "ERROR: $base invalid Status line: $file_status"; exit 1 ;;
  esac
  grep -qE '^- Depends on:' "$f" || { echo "ERROR: $base missing Depends on line"; exit 1; }

  sections="$(awk '/^```/{b=!b; next} !b && /^## /{print}' "$f" | tr '\n' '|')"
  expected="## Goal|## Invariants|## Behavior|## Acceptance|## Out of scope|## Tasks|"
  [ "$sections" = "$expected" ] || { echo "ERROR: $base sections: $sections"; exit 1; }

  inv="$(awk '/^```/{b=!b; next} !b && /^## Invariants/{getline; while(/^$/){getline} print; exit}' "$f")"
  printf '%s\n' "$inv" | grep -q '000-constitution.md' \
    || { echo "ERROR: $base Invariants must cite 000-constitution.md"; exit 1; }

  open_cnt=$(grep -cE "^- \[ \] ${id}\.[0-9]+ " "$f" || true)
  done_cnt=$(grep -cE "^- \[x\] ${id}\.[0-9]+ " "$f" || true)
  total_cnt=$((open_cnt + done_cnt))
  [ "$total_cnt" -ge 1 ] || { echo "ERROR: $base has no ${id}.M tasks"; exit 1; }

  dups=$(grep -oE "^- \[( |x)\] ${id}\.[0-9]+" "$f" | awk '{print $NF}' | sort | uniq -d || true)
  [ -z "$dups" ] || { echo "ERROR: $base duplicate task ids: $dups"; exit 1; }

  case "$file_status" in
    done)
      [ "$open_cnt" -eq 0 ] && [ "$done_cnt" -ge 1 ] \
        || { echo "ERROR: $base is done but has open=$open_cnt done=$done_cnt"; exit 1; }
      ;;
    draft)
      [ "$done_cnt" -eq 0 ] \
        || { echo "ERROR: $base is draft but has checked tasks ($done_cnt)"; exit 1; }
      ;;
    implementing)
      [ "$open_cnt" -ge 1 ] \
        || { echo "ERROR: $base is implementing but has 0 open tasks (mark done?)"; exit 1; }
      ;;
  esac
done

[ -z "$non_doc_after_doc" ] || { echo "ERROR: non-documentation specs after documentation block:$non_doc_after_doc"; exit 1; }
echo "OK"
```

Human-observable Goal/Acceptance quality and semantic classification (when a doc-only spec omits `- Kind: documentation` and uses another filename slug) are checked in the semantic pass below. Add `- Kind: documentation` to any documentation spec missing it.

### 2. Audit each file

For each spec in numeric order (`000`, then `001`, …):

1. Read it.
2. Check structure against **spec-write** (six sections in order, one-sentence observable Goal, task ids `NNN.M`, Status/Depends/Kind lines, INDEX parity).
3. Semantic checklist (edit immediately on failure):
   - **Skeleton compliance** — Verify `000` (Workspace/toolchain and `.skeleton.yaml` overrides), `001` (directory layout, `.gitignore`, `.skeleton.yaml` with all five keys, `README*` stub + `LICENSE`), `002` (Makefile(s), `.make/*.sh`, `quality` with tests, no target aliases, optional `install`/`deb`/`ins`/`install-system`/`build-windows` matching `.skeleton.yaml`), optional packaging, and final documentation specs match **skeleton-scaffold** (`Contract Mode`) and its applicable chain, with concrete rules materialized directly in the spec text.
   - **Human checkpoint** — For non-documentation specs, `## Goal` / `## Acceptance` name what a human can run or see (CLI, demo, binary, named test), or state an explicit test-only checkpoint for a pure prerequisite. Never use “create docs” as that checkpoint for harness/features. On `001`, require bootstrap `README*` + `LICENSE` if missing from Tasks/Acceptance.
   - **Docs-last** — If this file is documentation (`docs/**` or deep README expansion), add `- Kind: documentation` if missing and ensure it sits in the final consecutive documentation block. Move/renumber when it sits before feature work. Do **not** classify initial `README*` + `LICENSE` tasks as documentation-last — they belong in foundation.
   - **Weak acceptance** — “Files exist / non-empty” for `docs/**` / deep README only on documentation specs; foundation may lock bootstrap `README*` + `LICENSE`; strengthen other feature acceptance to a command or test.
   - **Fat tasks** — split multi-deliverable tasks per Core rule 10; renumber and fix cross-references.
   - **Behavior ↔ Acceptance** — every normative rule in Behavior has a named test or command in Acceptance (doc specs may use link/pairing checks).
   - **Out of scope** — deferred items name a later spec id in backticks.
   - **Consistency** — align with `000-constitution.md` and earlier specs; propagate shared facts (Core rule 4).
4. Continue to the next id.

### 3. Verify and report

Run the structural check again. It must exit 0. Then give a short table:

| Spec | Structural | Skeleton | Tasks split | Human checkpoint | Docs-last | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 000 | … | ok / fixed | — | — | — | or `none` |
| 001 | … | ok / fixed | yes/no | adjusted/none | — / ok / fixed | … |

Use `none` when that column had no edits for that id. For `Skeleton`, use `ok` when the spec already matched the **skeleton-scaffold** chain, `fixed` when edited for layout/Makefile/deb/gitignore/README alignment, and `—` for pure domain specs unaffected by skeleton contracts. For `Docs-last`, use `ok` when the suite already ended with documentation (or has none), `fixed` when you moved/renumbered, and `—` for non-doc rows that needed no check.

If a persistent project memory tool is available in the session and the audit renumbered specs or settled durable contract fixes, update or supersede affected memory entries.

## Related Skills

- **spec-write** — Suite layout, status lifecycle, canonical `non-doc` vs `documentation` classification, vertical slices, atomic tasks, and section order this audit enforces
- **spec-rewrite** — Rewrites an existing `specs/` suite from scratch around current code/tests (zero-delta) and runs this audit automatically at the end
- **skeleton-scaffold** — Canonical Contract Mode and `Chain → Spec Suite Mapping` audited during the pass
- **skeleton-makefile** — Standard Makefile opening lines, single alphabetical `.PHONY`, `grep+awk` help, `.make/` scripts, and `quality` with tests
- **skeleton-deb** — `.deb` packaging contract (`deb`, `/usr/bin`; manual `dpkg` install) for compiled CLIs
- **skeleton-ins** — Windows NSIS installer contract (`ins`, setup `.exe` in `dist/`) for compiled CLIs when `ins: true`
- **skeleton-gitignore** — Canonical `.gitignore` banners (`dist/`, source-not-ignored, no AI tooling ignores)
- **skeleton-readme** — Bootstrap stub mode (`001`) and full bilingual README parity (`NNN`)
- **spec-implement-next** — Implements one task after the suite is consistent; defers documentation while code work remains
- **spec-implement-all** — Drains non-doc work across suites, then documentation tasks
