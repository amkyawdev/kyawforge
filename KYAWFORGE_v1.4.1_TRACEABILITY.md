# KyawForge v1.4.1-spec — Traceability (SQLite file creation, staging, publish)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.1-spec.md`
**Baseline:** v1.4.0 at `f3ab448b1cdf12d19e0d8ac5882849765df5d340`
**Trigger:** bootstrap blocker — SQLite may create a missing DB file on read-write open before `BEGIN IMMEDIATE`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No filesystem durability test, restore drill, anchor test, crash injection, benchmark, build, CI run, or product test ran.**

---

## 1. Blocker → requirement → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| Canonical DB inspected read-only; no file created | §9.1.5 §3.2 | AC-mcp-126 | T-INT-116, T-INT-117 | V170, V174 |
| Canonical never opened read-write before bootstrap commit | §9.1.5 §4.3–§9.1.5 §4.7 | AC-mcp-121, AC-mcp-126 | T-INT-116 | V169–V173 |
| INTENT records `db_path`, `db_dir_realpath`, `staging_dir`, `file_lease` | §9.1.5 §3 | AC-mcp-125, AC-mcp-126 | T-INT-116 | V169 |
| `DB_ABSENT` uses INTENT-bound B1/B2 staging | §9.1.5 §3.3, §9.1.5 §4.7 | AC-mcp-125, AC-mcp-126 | T-INT-116 | V169–V173 |
| `DB_BASELINE_EMPTY` uses direct mode on existing file | §9.1.5 §4.7 | AC-mcp-121, AC-mcp-126 | T-INT-116 | — |
| SQLite opens only existing staging file; no `SQLITE_OPEN_CREATE` | §9.1.5 §4.7 | AC-mcp-126 | T-INT-116 | V170 |
| One bootstrap transaction, no second identity | §9.1.5 §4.2–§9.1.5 §4.7 | AC-mcp-121, AC-mcp-125 | T-INT-116 | V169–V172 |
| Crash after INTENT before file creation | §9.1.5 §4.7 S0 | AC-mcp-121, AC-mcp-125 | T-INT-116 | V169 |
| Crash after zero-byte staging file before `BEGIN` | §9.1.5 §4.7 S1/S2 | AC-mcp-125, AC-mcp-126 | T-INT-116 | V170 |
| Crash during bootstrap transaction before commit | §9.1.5 §4.7 S2/S4 | AC-mcp-125, AC-mcp-126 | T-INT-116 | V171 |
| Crash after staging commit before publish | §9.1.5 §4.7 S3 | AC-mcp-121, AC-mcp-125 | T-INT-116 | V172 |
| Crash after publish before CLEAN | §9.1.5 §4.7 P1–P3 | AC-mcp-121, AC-mcp-125 | T-INT-116 | V173 |
| Pre-existing unrelated zero-byte DB | §9.1.5 §3.2, §9.1.5 §4 row 3/13 | AC-mcp-118, AC-mcp-126 | T-INT-117 | V174 |
| Pre-existing malformed/partial DB not attributable | §9.1.5 §4 row 13 | AC-mcp-118, AC-mcp-126 | T-INT-117 | V175 |
| Symlink/path substitution or unsupported primitives | §9.1.5 §3, §9.1.5 §4.7 | AC-mcp-126 | T-INT-117 | V176 |
| Concurrent boot while bootstrap pending | §9.1.5 §4 row 15, §9.1.5 §4.7 | AC-mcp-121, AC-mcp-126 | T-INT-118 | V177 |
| Atomic no-replace publish, no replacing rename | §9.1.5 §4.7 | AC-mcp-126 | T-INT-116, T-INT-117 | V172, V176 |
| Zero-byte/malformed canonical never adopted | §9.1.5 §3.2, §9.1.5 §4 row 13 | AC-mcp-118, AC-mcp-126 | T-INT-117 | V174, V175 |
| B1/B2 matching/foreign rules | §9.1.5 §3.3 | AC-mcp-118, AC-mcp-126 | T-INT-117 | V176 |
| No second identity/intent replacement/duplicate publish | §9.1.5 §4.5 | AC-mcp-121, AC-mcp-125 | T-INT-116, T-INT-118 | V171, V177 |
| Every pristine/bootstrap reference qualified | §0.1.1, §9.1.5, §21, §22.29–§22.33 | AC-mcp-121 | T-INT-108 | — |

## 2. Authoritative inventories

### 2.1 In-database (16 stores, unchanged)

Admissions; notification profiles; `kf_runtime`; `kf_clock_guard`; `executions`/`outbox`/`effect_attempts`; approvals;
device registry; `daemon_nonce`; per-device sequence state; idempotency records/reservations; tombstones;
`outbound_events` in every state including `PENDING`/recorded outcome/`AMBIGUOUS`; `peer_seq_allocations`; peer
reconciliation/inventory records; memory-engine tables; audit records.

### 2.2 Out-of-database O1–O8 (unchanged)

1. trust anchor
2. vault ciphertext/header and key directory
3. wrapped `MK`, recovery blob or passphrase-derived key material
4. update journal/staging tree/`current`/`previous` state
5. recovery/rotation journal
6. backup marker/manifest/lock
7. exported reconciliation file/evidence
8. any other deployment-declared durable operational state

`EXT_CLEAR` requires every O1–O8 location to be inspectable and `ABSENT`. `EXT_CLEAR_BOOTSTRAP(anchor)` allows only
the exact bootstrap INTENT and B1/B2 `ABSENT` or `MATCHING`; every O2–O8 location remains `ABSENT`.

### 2.3 Bootstrap-bound B1/B2 (new)

- **B1:** `<db_dir_realpath>/.kyawforge-bootstrap-<db_uuid>-<file_lease>`; mode `0700`; not a symlink; same device;
  contains only `lease.json`, `db.sqlite` and transient SQLite sidecars during staging.
- **B2:** `lease.json` with canonical JSON `{schema:"kf.bootstrap_lease/v1", db_uuid, run_id, file_lease, db_path,
  staging_dir}` and a checksum.
- B1/B2 are `ABSENT`, `MATCHING` or `FOREIGN`. `FOREIGN` or B1/B2 without a matching bootstrap INTENT is
  `QUARANTINE`; they are never adopted.

## 3. Section-reference audit (reproducible)

**Method.** A Python checker reads only the four v1.4.1 files. For every line containing a `§3.x` reference, it
requires either a fully qualified **`§9.1.5 §3.2`** / **`§9.1.5 §3.3`** on the same line, or an allowlisted
top-level context: `node:sqlite`/COR-11/T-COMPAT-02 for top-level §3.2, and platform support/T-COMPAT-03 for
top-level §3.3. Any other line is **ambiguous** and fails. Historical patch notes in the v1.4.1 spec are checked
too; the v1.4.0 files are not edited.

**Result:** **0 ambiguous references; 41 lines carry a qualified §9.1.5 §3.2, 53 carry a qualified §9.1.5 §3.3, 5 are top-level §3.2 exceptions, 5 are top-level §3.3 exceptions.**

Intentional exceptions:

| Context | Count | Why retained |
|---|---|---|
| Top-level §3.2 (`node:sqlite` / COR-11) | **5** | Runtime accuracy, not pristine |
| Top-level §3.3 (platform support) | **5** | Platform matrix, not out-of-database state |

## 4. ID, coverage, and count audit

| Metric | v1.4.0 | v1.4.1 |
|---|---|---|
| AC definition rows / unique IDs | 328 / 328 | **329 / 329** |
| ACs mapped to ≥1 test | 328 / 328 | **329 / 329** |
| Test definition rows / unique IDs | 255 / 255 | **258 / 258** |
| AC-linked / NON-AC | 239 / 16 | **242 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats | 32 / 58 | **32 / 59** |
| Vector definition rows | 156 | **165** |
| Vector ID ceiling | V168 | **V177** |
| Vector gaps | V71–V82 | **V71–V82 (pre-existing)** |
| Diagrams | 6 | **6** |
| Sections | 0–25 | **0–25** |

**Method.** Definitions are table rows whose first cell is exactly the ID; prose mentions never count. Test IDs use
`T-[A-Z0-9]+-NN` (so `T-A11Y-*` is included). Vector rows are counted separately from the ID ceiling: V71–V82 are a
pre-existing gap and are not counted as defined. `Orphaned` means an AC with no test mapping or a test in neither
class; vector rows are checked for unique IDs and definition rows, not for a one-to-one citation from every AC.
Lines: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.1-spec.md` | **6,902** | **531,125** |
| `KYAWFORGE_v1.4.1_CHANGELOG.md` | **131** | **7,176** |
| `KYAWFORGE_v1.4.1_TRACEABILITY.md` | **144** | **9,207** |
| `KYAWFORGE_v1.4.1_RISKS.md` | **127** | **10,586** |

## 5. Documentation checks actually executed

**53/53 individual documentation checks passed; the grouped list below has 13 items. 0 ambiguous references; no runtime or product test ran.**

Checks run:

1. Spec version is v1.4.1 and supersedes v1.4.0.
2. Patch record §22.33 exists and names the SQLite file-creation blocker.
3. Status line keeps M0 OPEN, M1 ON HOLD, PM approval pending.
4. Canonical rows 11–13 distinguish S0–S4, P1–P3 and row 13 quarantine.
5. §9.1.5 §3.2 states read-only inspection and no canonical `SQLITE_OPEN_CREATE`.
6. §9.1.5 §3.3 defines B1/B2 and `EXT_CLEAR_BOOTSTRAP`.
7. §4.3 pseudocode has no `assert database is absent or pristine`; `BS_PREPARE`, `BS_DIRECT`, `BS_COMMIT`,
   `BS_PUBLISH` are defined; every branch terminates in `READY` or `STOPPED`.
8. §4.7 defines S0–S4/P1–P4, exclusive create, no-replace publish, fsync, path/lease binding and platform scope.
9. AC-mcp-126 exists; AC-mcp-118/121/125 reference V169–V177.
10. T-INT-116/117/118 and V169–V177 exist; TH-59 exists.
11. 329 unique AC rows; 258 unique test rows; 242 AC-linked + 16 non-AC; 0 duplicate/undefined/orphaned.
12. 165 unique vector rows, ceiling V177, gap V71–V82 only; 59 unique TH rows; 32 unique R rows; 132 unique
    `KF_ERR_*`; 6 diagrams; sections 0–25.
13. Exactly four new paths and no modifications/deletions; commit parent is the v1.4.0 baseline.

**Not executed:** any runtime, product/unit/integration test, filesystem durability or power-loss test, restore
drill, secure-anchor test, crash injection, benchmark, CI run, build, or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. PM Decision 27 / TBD-38 remain
OPEN / `PM_DECISION_REQUIRED`. No approval, M0 closure, or M1 authorisation is claimed.
