# KyawForge v1.4.3-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.2-spec.md` (commit `0ef34d9b6001f234f3e9802b9ffdd2269c8a378e`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.3-spec.md`
**Trigger:** two staging-recovery blockers — publish directory durability and ambiguous CLEAN cleanup
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, filesystem durability test, restore drill, anchor test, crash injection, benchmark, or product test was performed.

---

## 1. Blocker 01 — publish directory durability

v1.4.2 did not define both-directory durability for publish. v1.4.3 defines it:

- `fsync(staging_db)` before publish.
- **renameat2:** `renameat2(staging_db, db_path, RENAME_NOREPLACE)` → `fsync(destination_parent)` →
  `fsync(source_parent)`.
- **link + unlink:** `link(staging_db, db_path)` → `fsync(destination_parent)` → `unlink(staging_db)` →
  `fsync(source_parent)`.

CLEAN is not written until both directory fsyncs and the canonical read-only inode/identity check succeed. Any
link/rename/unlink or directory fsync failure is `PUBLISH_OR_DIRECTORY_FSYNC_FAILED` ⇒ `QUARANTINE`; CLEAN is not
written. The spec does not claim durability stronger than the filesystem's directory fsync reports.

Explicit publish crash windows:

- after rename/link before destination fsync: canonical absent ⇒ S3 re-publish; canonical exact with B3 inode ⇒
  P1/P2; both absent ⇒ row 13 quarantine;
- after destination fsync before source fsync, or after link before unlink: canonical exact with B3 inode, source may
  remain ⇒ P2;
- after unlink before source fsync: canonical exact with B3 inode; source may reappear ⇒ P2, or be absent ⇒ P1;
- after both fsyncs before CLEAN: P1/P2.

## 2. Blocker 02 — CLEAN with stale staging artifacts

v1.4.2 had a contradiction: row 6 said CLEAN + exact DB ⇒ `BOOT_FRESH`; §4.6 quarantined B1/B2/B3 without a matching
INTENT; §4.7 allowed stale matching artifacts to be removed after CLEAN; and `BS_PUBLISH` wrote CLEAN before
`cleanup_staging`. v1.4.3 resolves this with one authoritative rule:

**CLEAN carries an authenticated cleanup record:**

```text
cleanup = {staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}
```

- Row 6 permits **no cleanup artifacts** or a **matching subset** and runs `CLEANUP_RECOVERY` idempotently before
  `BOOT_FRESH`.
- Row 7 quarantines **foreign/mismatched** artifacts; a CLEAN state never adopts or deletes an unproven artifact.
- A crash after CLEAN or during any subset of cleanup leaves CLEAN plus a matching subset; the next boot resumes
  cleanup. A crash during authorized cleanup is not itself a quarantine reason.
- Cleanup removes B2, fsyncs B1; removes B3, fsyncs B1; removes the staging DB, fsyncs B1; removes B1, fsyncs its
  parent. Each step is idempotent.
- The CLEAN cleanup record is retained after cleanup; absent matching artifacts mean cleanup is complete.

## 3. Reconciled artifacts

| Artifact | Change |
|---|---|
| §9.1.5 §3 | CLEAN cleanup record and retained evidence |
| §9.1.5 §4 rows 6/7 | CLEAN matching subset vs foreign/mismatched artifacts |
| §9.1.5 §4.2 | `CLEANUP_RECOVERY` before `BOOT_FRESH` |
| §9.1.5 §4.4 | both-directory fsync and CLEAN-before-cleanup ordering |
| §9.1.5 §4.6 | matching CLEAN cleanup record exception |
| §9.1.5 §4.7 | publish durability, CLEAN cleanup recovery, crash windows |
| AC-mcp-126/128 | publish fsync and CLEAN cleanup coverage |
| T-INT-120 | publish durability and cleanup recovery |
| V185–V192 | eight publish/cleanup crash vectors |
| TH-61 | publish durability / cleanup misclassification threat |
| R-32 / N-62–N-68 | mitigation and notes updated; R-01…R-32 remain OPEN |

## 4. Coverage

- ACs: **330 → 331** (AC-mcp-128 added; AC-mcp-126 extended)
- Tests: **259 → 260** (**244** AC-linked + **16** non-AC)
- Vector definition rows: **172 → 180**; ID ceiling **V192**
- Threats: **60 → 61** (TH-61)
- Risks: **32** (R-01…R-32, all `OPEN — not PM-accepted`; no new risk ID)
- New test: **T-INT-120**
- New AC: **AC-mcp-128**
- New vectors: **V185–V192**

## 5. Canonical metrics (recomputed from the committed files)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **7,118 logical lines**, **559,179 bytes**.
- 331 ACs, 260 tests (244 AC-linked + 16 non-AC), 0 duplicate/undefined/orphaned, 132 `KF_ERR_*`, TH-61,
  R-01…R-32, V1–V192 (180 definition rows; V71–V82 pre-existing gap), 6 diagrams.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
