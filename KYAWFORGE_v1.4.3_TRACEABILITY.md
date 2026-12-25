# KyawForge v1.4.3-spec — Traceability (publish durability and CLEAN cleanup)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.3-spec.md`
**Baseline:** v1.4.2 at `0ef34d9b6001f234f3e9802b9ffdd2269c8a378e`
**Trigger:** publish directory durability and ambiguous CLEAN cleanup
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No filesystem durability test, restore drill, anchor test, crash injection, benchmark, build, CI run, or product test ran.**

---

## 1. Blocker → requirement → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| Publish fsyncs destination parent and source staging directory | §9.1.5 §4.4, §9.1.5 §4.7 | AC-mcp-126, AC-mcp-128 | T-INT-120 | V185–V188 |
| No CLEAN before both directory fsyncs and canonical inode check | §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V185, V188 |
| Crash after renameat2 before both fsyncs | §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V185 |
| Crash after link before unlink | §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V186 |
| Crash after unlink before source fsync | §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V187 |
| Crash after destination fsync before source fsync | §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V188 |
| CLEAN carries authenticated cleanup record | §9.1.5 §3, §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V189–V192 |
| Row 6 allows no artifacts or matching subset; idempotent cleanup | §9.1.5 §4 rows 6/7, §9.1.5 §4.2 | AC-mcp-128 | T-INT-120 | V189–V191 |
| Row 7 quarantines foreign/mismatched artifacts | §9.1.5 §4 row 7, §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V192 |
| Crash during authorized cleanup is resumed, not quarantined solely for crash | §9.1.5 §4.2, §9.1.5 §4.7 | AC-mcp-128 | T-INT-120 | V189–V191 |
| No adoption/deletion of unproven artifact | §9.1.5 §4.6, §9.1.5 §4.7 | AC-mcp-127, AC-mcp-128 | T-INT-119, T-INT-120 | V192 |
| B2/B3 identity preserved | §9.1.5 §3.3 | AC-mcp-126, AC-mcp-127 | T-INT-116, T-INT-119 | V178–V184 |
| No second identity/intent replacement/duplicate publish | §9.1.5 §4.5 | AC-mcp-121, AC-mcp-125 | T-INT-116, T-INT-118 | V171, V177 |
| Every pristine/bootstrap reference qualified | §0.1.1, §9.1.5, §21, §22.29–§22.35 | AC-mcp-121 | T-INT-108 | — |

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
the exact bootstrap INTENT and B1/B2/B3 `ABSENT` or `MATCHING`; every O2–O8 location remains `ABSENT`.

### 2.3 Bootstrap-bound B1/B2/B3 and CLEAN cleanup

- **B1:** staging directory; `0700`; not a symlink; same device; contains `lease.json`, `identity.json`, `db.sqlite`
  and transient sidecars.
- **B2 (`lease.json`):** written immediately after B1 and before the staging DB; exact INTENT/lease/path fields,
  `record_hash`, `receipt_mac`.
- **B3 (`identity.json`):** written immediately after exclusive DB creation and before SQLite opens it; exact
  `staging_dev`, `staging_ino`, `size_at_creation=0`, INTENT/lease/path fields, `record_hash`, `receipt_mac`.
- **CLEAN cleanup record:** `{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}`. Row 6 permits
  no artifacts or a matching subset and cleans idempotently; row 7 quarantines foreign/mismatched artifacts.
- `record_hash` is corruption-only; `receipt_mac` is HMAC-SHA256 under the anchor-held `receipt_key`.
- A CLEAN state never adopts or deletes an unproven artifact.

## 3. Section-reference audit (reproducible)

**Method.** A Python checker reads only the four v1.4.3 files. For every line containing a `§3.x` reference, it
requires either a fully qualified **`§9.1.5 §3.2`** / **`§9.1.5 §3.3`** on the same line, or an allowlisted
top-level context: `node:sqlite`/COR-11/T-COMPAT-02 for top-level §3.2, and platform support/T-COMPAT-03 for
top-level §3.3. Any other line is **ambiguous** and fails. Historical patch notes in the v1.4.3 spec are checked
too; the v1.4.2 files are not edited.

**Result:** **0 ambiguous references; 36 lines carry a qualified §9.1.5 §3.2, 53 carry a qualified §9.1.5 §3.3, 5 are top-level §3.2 exceptions, 5 are top-level §3.3 exceptions.**

Intentional exceptions:

| Context | Count | Why retained |
|---|---|---|
| Top-level §3.2 (`node:sqlite` / COR-11) | **5** | Runtime accuracy, not pristine |
| Top-level §3.3 (platform support) | **5** | Platform matrix, not out-of-database state |

## 4. ID, coverage, and count audit

| Metric | v1.4.2 | v1.4.3 |
|---|---|---|
| AC definition rows / unique IDs | 330 / 330 | **331 / 331** |
| ACs mapped to ≥1 test | 330 / 330 | **331 / 331** |
| Test definition rows / unique IDs | 259 / 259 | **260 / 260** |
| AC-linked / NON-AC | 243 / 16 | **244 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats | 32 / 60 | **32 / 61** |
| Vector definition rows | 172 | **180** |
| Vector ID ceiling | V184 | **V192** |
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
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.3-spec.md` | **7,118** | **559,179** |
| `KYAWFORGE_v1.4.3_CHANGELOG.md` | **93** | **4,880** |
| `KYAWFORGE_v1.4.3_TRACEABILITY.md` | **140** | **8,609** |
| `KYAWFORGE_v1.4.3_RISKS.md` | **131** | **12,320** |

## 5. Documentation checks actually executed

**50/50 individual documentation checks passed; the grouped list below has 13 items. 0 ambiguous references; no runtime or product test ran.**

Checks run:

1. Spec version is v1.4.3 and supersedes v1.4.2.
2. Patch record §22.35 exists and names both blockers.
3. Status line keeps M0 OPEN, M1 ON HOLD, PM approval pending.
4. Publish fsyncs destination parent and source staging directory before CLEAN.
5. No CLEAN before both directory fsyncs and canonical inode/identity check.
6. CLEAN carries authenticated cleanup evidence; row 6 matching subset; row 7 foreign/mismatched quarantine.
7. Crash after CLEAN/during cleanup resumes idempotently; not quarantined solely for the crash.
8. No adoption/deletion of unproven artifacts.
9. §4.3 defines CLEANUP_RECOVERY/BOOT_FRESH_START; every branch terminates.
10. AC-mcp-126/127/128, T-INT-116–120 and V169–V192 exist; TH-59/60/61 exist.
11. 331 unique AC rows; 260 unique test rows; 244 AC-linked + 16 non-AC; 0 duplicate/undefined/orphaned.
12. 180 unique vector rows, ceiling V192, gap V71–V82 only; 61 unique TH rows; 32 unique R rows; 132 unique
    `KF_ERR_*`; 6 diagrams; sections 0–25.
13. Exactly four new paths and no modifications/deletions; commit parent is the v1.4.2 baseline.

**Not executed:** any runtime, product/unit/integration test, filesystem durability or power-loss test, restore
drill, secure-anchor test, crash injection, benchmark, CI run, build, or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. PM Decision 27 / TBD-38 remain
OPEN / `PM_DECISION_REQUIRED`. No approval, M0 closure, or M1 authorisation is claimed.
