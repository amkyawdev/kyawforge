# KyawForge v1.4.1-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.0-spec.md` (commit `f3ab448b1cdf12d19e0d8ac5882849765df5d340`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.1-spec.md`
**Trigger:** bootstrap correctness blocker — SQLite may create a missing database file on read-write open before `BEGIN IMMEDIATE`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, filesystem durability test, restore drill, anchor test, crash injection, benchmark, or product test was performed.

---

## 1. Blocker — SQLite file creation precedes the bootstrap transaction

v1.4.0 §4.3 did this:

```text
BS_COMMIT(anchor):
  BEGIN IMMEDIATE
    D2 := inspect_database_state_locked()
```

Opening a SQLite connection to a missing path may create the file **before** `BEGIN IMMEDIATE`. A `DB_ABSENT` state
could therefore become an unattributable zero-byte canonical file before `D2` was sampled. The pending bootstrap
INTENT then had no safe recovery: the file was neither `DB_ABSENT` nor `DB_BASELINE_EMPTY`, so row 11 did not apply
and row 13 quarantined. The protocol could also be read as authorising adoption of a file it did not create.

v1.4.1 removes that path:

- The canonical database is inspected **read-only**; a missing path yields `DB_ABSENT` and no file is created.
- The canonical path is **never opened read-write** before the bootstrap transaction commits.
- `DB_ABSENT` bootstrap uses an INTENT-bound staging directory (B1), lease receipt (B2) and staging database.
- SQLite opens only the **existing staging file** with `SQLITE_OPEN_READWRITE` and no `SQLITE_OPEN_CREATE`.
- Only the committed, verified staging file is published to the canonical path with an atomic **no-replace**
  operation (`renameat2(RENAME_NOREPLACE)` or `link` + `unlink`).
- `DB_BASELINE_EMPTY` bootstrap uses direct mode on the existing canonical file; SQLite does not create it.

## 2. Bootstrap INTENT and staging binding

The bootstrap INTENT now records:

```text
intent = {run_id, run_counter=1, bootstrap=true,
          db_path, db_dir_realpath, staging_dir, file_lease}
```

- `db_dir_realpath` is re-resolved and compared byte-for-byte on recovery.
- `staging_dir` is `<db_dir_realpath>/.kyawforge-bootstrap-<db_uuid>-<file_lease>` on the same filesystem.
- `file_lease` is a 128-bit CSPRNG value; `lease.json` (B2) binds the directory, DB path, `db_uuid`, `run_id` and
  lease with a checksum.
- B1/B2 are `ABSENT`, `MATCHING` or `FOREIGN`. `FOREIGN`, a missing lease, a symlink, wrong owner/mode/device,
  extra files or an unreadable lease is `QUARANTINE`.
- A pending INTENT never authorises adoption of a file it did not create.

## 3. Crash-safe staging state machine

**Pre-commit (row 11): S0–S4**

| State | Evidence | Action |
|---|---|---|
| S0 | INTENT only; B1/B2/staging DB absent | Create B1/B2/staging DB exclusively |
| S1 | B1/B2 matching; staging DB absent | Create staging DB exclusively |
| S2 | staging DB zero-byte or valid empty with no identity/run row | Open existing staging DB; run one bootstrap transaction |
| S3 | staging DB committed with exact INTENT identity/pair | Publish atomically; CLEAN after canonical verification |
| S4 | foreign/mismatched/symlink/extra file/unreadable/malformed/partial schema without identity | `QUARANTINE`; never delete, truncate, adopt or re-run |

**Post-commit (row 12): P1–P4**

| State | Evidence | Action |
|---|---|---|
| P1 | canonical committed exact pair; B1/B2 absent | CLEAN only; no DB mutation |
| P2 | canonical committed exact pair; B1/B2 matching; staging DB absent | CLEAN only; remove B1/B2 after CLEAN |
| P3 | canonical committed exact pair; staging DB same inode or exact committed duplicate | CLEAN only; cleanup after CLEAN |
| P4 | canonical committed exact pair but B1/B2 foreign/mismatched | `QUARANTINE` |

The canonical table rows 11–13 now point at these states. Row 11 covers S0–S4, row 12 covers P1–P3, and row 13
quarantines P4, zero-byte/partial/malformed canonical files, path/lease/identity mismatches and any other state.

## 4. Primitives, platform scope, and honest limits

Staging mode requires:

- exclusive directory creation (`mkdir`, mode `0700`);
- `O_CREAT|O_EXCL|O_NOFOLLOW` for the lease and staging DB;
- `fstat` regular-file/same-device/owner/mode checks;
- `SQLITE_OPEN_READWRITE` without `SQLITE_OPEN_CREATE`;
- WAL + `synchronous=FULL`, `wal_checkpoint(TRUNCATE)`, clean close with no `-wal`/`-shm` sidecar;
- atomic no-replace publish (`renameat2(RENAME_NOREPLACE)` or `link` + `unlink`);
- file and parent-directory `fsync`.

If a platform cannot provide these, bootstrap is `BOOTSTRAP_UNAVAILABLE`/`QUARANTINE`; there is no fallback to
SQLite creating the canonical file or to a replacing `rename`. Linux/Android/Termux are baseline targets subject to
T-COMPAT execution; macOS is `UNVERIFIED`; Windows staging is `UNAVAILABLE` unless an adapter proves the primitives.
These are documentation-level requirements, not runtime claims.

## 5. Reconciled artifacts

| Artifact | Change |
|---|---|
| §9.1.5 §3 | Bootstrap INTENT fields, path/lease binding |
| §9.1.5 §3.2 | Read-only SQLite open rule; no canonical create |
| §9.1.5 §3.3 | B1/B2 staging artifacts and `EXT_CLEAR_BOOTSTRAP` |
| §9.1.5 §4 rows 11–13 | S0–S4 / P1–P3 / row 13 quarantine |
| §9.1.5 §4.1–§4.7 | Staging/direct branches, pseudocode, lock order, S0–S4/P1–P4 |
| §9.1.5 §6 | Absent file staging mode, baseline-empty direct mode |
| AC-mcp-118/121/125 | Extended for staging/publish and no canonical create |
| AC-mcp-126 | New SQLite file-creation safety criterion |
| T-INT-116/117/118 | Staging protocol, adoption refusal, concurrent boot |
| V169–V177 | INTENT-only, staging-empty, partial transaction, committed-before-publish, publish-before-CLEAN, zero-byte, malformed, path/primitive, concurrent boot |
| TH-59 | SQLite file-creation/adoption threat |
| R-32 / N-62–N-64 | Mitigation and notes updated; R-01…R-32 remain OPEN |

## 6. Coverage

- ACs: **328 → 329** (AC-mcp-126 added; 118/121/125 extended)
- Tests: **255 → 258** (**242** AC-linked + **16** non-AC)
- Vector definition rows: **156 → 165**; ID ceiling **V177**
- Threats: **58 → 59** (TH-59)
- Risks: **32** (R-01…R-32, all `OPEN — not PM-accepted`; no new risk ID)
- New tests: **T-INT-116** (staging protocol), **T-INT-117** (adoption refusal), **T-INT-118** (concurrent boot)

## 7. Canonical metrics (recomputed from the committed files)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,902 logical lines**, **531,125 bytes**.
- 329 ACs, 258 tests (242 AC-linked + 16 non-AC), 0 duplicate/undefined/orphaned, 132 `KF_ERR_*`, TH-59,
  R-01…R-32, V1–V177 (156 definition rows; V71–V82 pre-existing gap), 6 diagrams.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
