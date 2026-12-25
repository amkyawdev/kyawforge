# KyawForge v1.4.2-spec — Traceability (staging lease and exact identity receipt)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.2-spec.md`
**Baseline:** v1.4.1 at `5885dc71f7191330295f2e32349a6e9a46ec607a`
**Trigger:** staging recovery blockers — missing lease adoption and unbound staging DB identity
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No filesystem durability test, restore drill, anchor test, crash injection, benchmark, build, CI run, or product test ran.**

---

## 1. Blocker → requirement → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| B2 lease written before the staging DB | §9.1.5 §3.3, §9.1.5 §4.7 | AC-mcp-126 | T-INT-116, T-INT-119 | V169, V178 |
| Missing B2 with existing B1/DB ⇒ quarantine; never create lease around existing | §9.1.5 §3.3, §9.1.5 §4.7 | AC-mcp-126, AC-mcp-127 | T-INT-119 | V178, V184 |
| B3 identity receipt written after DB creation before SQLite | §9.1.5 §3.3, §9.1.5 §4.7 | AC-mcp-127 | T-INT-116, T-INT-119 | V170, V179 |
| B3 binds exact `dev`/`ino` to INTENT/lease | §9.1.5 §3, §9.1.5 §3.3 | AC-mcp-127 | T-INT-119 | V179–V181 |
| B2/B3 MAC keyed by anchor-held `receipt_key`; unkeyed hash is not authentication | §9.1.5 §3, §9.1.5 §3.3, §9.1.5 §4.7 | AC-mcp-127 | T-INT-119 | V181 |
| Missing B3 with existing DB ⇒ quarantine | §9.1.5 §3.3, §9.1.5 §4.7 S4 | AC-mcp-127 | T-INT-119 | V179 |
| B3 without DB ⇒ quarantine | §9.1.5 §3.3, §9.1.5 §4.7 S4 | AC-mcp-127 | T-INT-119 | V182 |
| Replaced inode ⇒ quarantine | §9.1.5 §3.3, §9.1.5 §4.7 S4 | AC-mcp-127 | T-INT-119 | V180 |
| Receipt MAC/field/path/lease mismatch ⇒ quarantine | §9.1.5 §3.3 | AC-mcp-127 | T-INT-119 | V181 |
| Foreign empty staging DB ⇒ quarantine | §9.1.5 §3.3, §9.1.5 §4.7 S4 | AC-mcp-126, AC-mcp-127 | T-INT-119 | V184 |
| Canonical inode must equal B3 after publish | §9.1.5 §4.7 P1–P4 | AC-mcp-127 | T-INT-119 | V183 |
| P1/P2 CLEAN-only; P3/P4 quarantine | §9.1.5 §4 row 12/13, §9.1.5 §4.7 | AC-mcp-121, AC-mcp-127 | T-INT-116, T-INT-119 | V172, V173, V183 |
| No second identity/intent replacement/duplicate publish | §9.1.5 §4.5 | AC-mcp-121, AC-mcp-125 | T-INT-116, T-INT-118 | V171, V177 |
| Every pristine/bootstrap reference qualified | §0.1.1, §9.1.5, §21, §22.29–§22.34 | AC-mcp-121 | T-INT-108 | — |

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

### 2.3 Bootstrap-bound B1/B2/B3

- **B1:** staging directory; mode `0700`; not a symlink; same device; contains `lease.json`, `identity.json`,
  `db.sqlite` and transient SQLite sidecars during staging.
- **B2 (`lease.json`):** written immediately after B1 and before the staging DB; exact INTENT/lease/path fields,
  `record_hash`, `receipt_mac`.
- **B3 (`identity.json`):** written immediately after exclusive DB creation and before SQLite opens it; exact
  `staging_dev`, `staging_ino`, `size_at_creation=0`, INTENT/lease/path fields, `record_hash`, `receipt_mac`.
- `record_hash` is corruption-only; `receipt_mac` is HMAC-SHA256 under the anchor-held `receipt_key`.
- Missing B2 with existing B1/DB, missing B3 with existing DB, B3 without DB, inode/MAC/field/path/lease mismatch,
  foreign empty DB and canonical inode ≠ B3 are `QUARANTINE`; B1/B2/B3 without a bootstrap INTENT are O8 and
  `QUARANTINE`.

## 3. Section-reference audit (reproducible)

**Method.** A Python checker reads only the four v1.4.2 files. For every line containing a `§3.x` reference, it
requires either a fully qualified **`§9.1.5 §3.2`** / **`§9.1.5 §3.3`** on the same line, or an allowlisted
top-level context: `node:sqlite`/COR-11/T-COMPAT-02 for top-level §3.2, and platform support/T-COMPAT-03 for
top-level §3.3. Any other line is **ambiguous** and fails. Historical patch notes in the v1.4.2 spec are checked
too; the v1.4.1 files are not edited.

**Result:** **0 ambiguous references; 36 lines carry a qualified §9.1.5 §3.2, 63 carry a qualified §9.1.5 §3.3, 5 are top-level §3.2 exceptions, 5 are top-level §3.3 exceptions.**

Intentional exceptions:

| Context | Count | Why retained |
|---|---|---|
| Top-level §3.2 (`node:sqlite` / COR-11) | **5** | Runtime accuracy, not pristine |
| Top-level §3.3 (platform support) | **5** | Platform matrix, not out-of-database state |

## 4. ID, coverage, and count audit

| Metric | v1.4.1 | v1.4.2 |
|---|---|---|
| AC definition rows / unique IDs | 329 / 329 | **330 / 330** |
| ACs mapped to ≥1 test | 329 / 329 | **330 / 330** |
| Test definition rows / unique IDs | 258 / 258 | **259 / 259** |
| AC-linked / NON-AC | 242 / 16 | **243 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats | 32 / 59 | **32 / 60** |
| Vector definition rows | 165 | **172** |
| Vector ID ceiling | V177 | **V184** |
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
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.2-spec.md` | **6,998** | **544,355** |
| `KYAWFORGE_v1.4.2_CHANGELOG.md` | **111** | **6,019** |
| `KYAWFORGE_v1.4.2_TRACEABILITY.md` | **142** | **8,873** |
| `KYAWFORGE_v1.4.2_RISKS.md` | **129** | **11,414** |

## 5. Documentation checks actually executed

**49/49 individual documentation checks passed; the grouped list below has 14 items. 0 ambiguous references; no runtime or product test ran.**

Checks run:

1. Spec version is v1.4.2 and supersedes v1.4.1.
2. Patch record §22.34 exists and names both staging blockers.
3. Status line keeps M0 OPEN, M1 ON HOLD, PM approval pending.
4. B2 is written before the staging DB; B3 is written before SQLite opens it.
5. Missing B2 with existing B1/DB ⇒ quarantine; no new lease around existing staging.
6. B3 binds exact `dev`/`ino`; missing B3, replaced inode, MAC/field mismatch, B3 without DB and foreign empty DB
   ⇒ quarantine.
7. B2/B3 `receipt_mac` is keyed by anchor-held `receipt_key`; unkeyed `record_hash` is not authentication.
8. Canonical inode must equal B3 after publish; P1/P2 CLEAN-only; P3/P4 quarantine.
9. §4.3 has no unsafe OR; BS_PREPARE/BS_DIRECT/BS_COMMIT/BS_PUBLISH are defined; every branch terminates.
10. §4.7 defines S0–S4/P1–P4 and explicit crash windows.
11. AC-mcp-126/127, T-INT-116/117/118/119 and V169–V184 exist; TH-59/60 exist.
12. 330 unique AC rows; 259 unique test rows; 243 AC-linked + 16 non-AC; 0 duplicate/undefined/orphaned.
13. 172 unique vector rows, ceiling V184, gap V71–V82 only; 60 unique TH rows; 32 unique R rows; 132 unique
    `KF_ERR_*`; 6 diagrams; sections 0–25.
14. Exactly four new paths and no modifications/deletions; commit parent is the v1.4.1 baseline.

**Not executed:** any runtime, product/unit/integration test, filesystem durability or power-loss test, restore
drill, secure-anchor test, crash injection, benchmark, CI run, build, or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. PM Decision 27 / TBD-38 remain
OPEN / `PM_DECISION_REQUIRED`. No approval, M0 closure, or M1 authorisation is claimed.
