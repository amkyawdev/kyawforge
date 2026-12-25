# KyawForge v1.4.0-spec — Traceability (absent-DB blocker, qualified references)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.0-spec.md`
**Baseline:** v1.3.9 at `46f36413606a313be08bf298f503ea8a309fb96a`
**Trigger:** blocker repair — an absent database file could bypass the §9.1.5 §3.3 inspection; N-55 used an unqualified top-level section reference
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, crash injection, benchmark, build, CI run, or product test ran.**

---

## 1. Blocker → requirement → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| Bootstrap requires `DB_SIDE_PRISTINE` **and** `EXT_CLEAR` | §9.1.5 §3.2–§9.1.5 §3.3 | AC-mcp-118, AC-mcp-121, AC-mcp-125 | T-INT-106, T-INT-112, T-INT-114, T-INT-115 | V164 |
| `DB_ABSENT` alone is never sufficient | §9.1.5 §3.2, §4 row 1, §6 | AC-mcp-118, AC-mcp-125 | T-INT-114 | V164 |
| Absent DB + no external state, every O1–O8 positively `ABSENT` | §9.1.5 §3.3 | AC-mcp-118, AC-mcp-121, AC-mcp-125 | T-INT-114 | V164 |
| Absent DB + vault material | §9.1.5 §3.3 O2–O3 | AC-mcp-118, AC-mcp-125 | T-INT-115 | V165 |
| Absent DB + update or recovery journal | §9.1.5 §3.3 O4–O5 | AC-mcp-118, AC-mcp-125 | T-INT-115 | V166 |
| Absent DB + backup marker or exported reconciliation | §9.1.5 §3.3 O6–O7 | AC-mcp-118, AC-mcp-125 | T-INT-115 | V167 |
| Absent DB + unknown/unreadable/uninspectable location | §9.1.5 §3.3 O1–O8 | AC-mcp-118, AC-mcp-125 | T-INT-115 | V168 |
| Rows 1–3 mutually exclusive and exhaustive | §9.1.5 §4 | AC-mcp-118 | T-INT-106 | V155, V156, V159, V164–V168 |
| Pseudocode uses explicit `D`/`E` guards; no OR bypass; `BS_COMMIT` re-inspects | §9.1.5 §4.3–§9.1.5 §4.4 | AC-mcp-121, AC-mcp-125 | T-INT-114 | V164 |
| 16-store inventory preserved | §9.1.5 §3.2 | AC-mcp-118, AC-mcp-125 | T-INT-106, T-INT-113 | V159–V163 |
| `UNPROVEN` is not pristine | §9.1.5 §3.2 item 3 | AC-mcp-118 | T-INT-106 | V156, V159, V168 |
| N-55 and every pristine reference fully qualified | §0.1.1, §9.1.5, §21, §22.29–§22.32; risks N-55/N-61 | AC-mcp-121 | T-INT-108 | — |
| No historical file changed; four new paths only | commit audit | — | — | — |

## 2. Authoritative inventories

### 2.1 In-database (16 stores, unchanged from v1.3.9)

1. `notification_admissions`
2. notification profile records
3. `kf_runtime`
4. `kf_clock_guard`
5. `executions`, `outbox`, `effect_attempts`
6. approval store
7. device registry
8. `daemon_nonce`
9. per-device sequence state
10. idempotency records and reservations
11. tombstones (sequence and recovered)
12. `outbound_events` ledger — any state, including `PENDING`, recorded outcome and `AMBIGUOUS`
13. `peer_seq_allocations`
14. peer reconciliation and inventory records
15. memory-engine tables
16. audit records

### 2.2 Out-of-database (O1–O8, new closed manifest)

| # | Location |
|---|---|
| O1 | trust anchor (all configured backends) |
| O2 | vault ciphertext/header and key directory |
| O3 | wrapped `MK`, recovery blob or passphrase-derived key material |
| O4 | update journal, staging tree, `current`/`previous` state |
| O5 | recovery/rotation journal |
| O6 | backup marker, manifest or lock |
| O7 | exported reconciliation file or evidence |
| O8 | any other deployment-declared durable operational state |

`EXT_CLEAR` requires every O1–O8 location to be inspectable and `ABSENT`. Any `PRESENT` or `UNKNOWN` is not
pristine and forces `QUARANTINE`.

## 3. Section-reference audit (top-level vs nested, reproducible)

**Method.** A Python checker reads only the four v1.4.0 files. For every line containing a `§3.x` reference, it
requires either:

- a fully qualified **`§9.1.5 §3.2`** / **`§9.1.5 §3.3`** on the same line; or
- an allowlisted top-level context: `node:sqlite` / COR-11 / T-COMPAT-02 for top-level §3.2, and platform support /
  T-COMPAT-03 for top-level §3.3.

Any other line is **ambiguous** and fails the check. Historical patch notes in the v1.4.0 spec are checked too;
the v1.3.9 files are not edited.

**Result:** **0 ambiguous references; 42 lines carry a qualified §9.1.5 §3.2, 66 carry a qualified §9.1.5 §3.3, 6 are top-level §3.2 exceptions, 6 are top-level §3.3 exceptions.**

Intentional exceptions (retained because they are not bootstrap/pristine references):

| Context | Count | Why retained |
|---|---|---|
| Top-level §3.2 (`node:sqlite` / COR-11) | **6** | Runtime accuracy, not pristine |
| Top-level §3.3 (platform support) | **6** | Platform matrix, not out-of-database state |

## 4. ID, coverage, and count audit

| Metric | v1.3.9 | v1.4.0 |
|---|---|---|
| AC definition rows / unique IDs | 328 / 328 | **328 / 328** |
| ACs mapped to ≥1 test | 328 / 328 | **328 / 328** |
| Test definition rows / unique IDs | 253 / 253 | **255 / 255** |
| AC-linked / NON-AC | 237 / 16 | **239 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats | 32 / 57 | **32 / 58** |
| Vector definition rows | 151 | **156** |
| Vector ID ceiling | V163 | **V168** |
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
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.0-spec.md` | **6,634** | **502,875** |
| `KYAWFORGE_v1.4.0_CHANGELOG.md` | **121** | **6,722** |
| `KYAWFORGE_v1.4.0_TRACEABILITY.md` | **145** | **8,012** |
| `KYAWFORGE_v1.4.0_RISKS.md` | **124** | **9,396** |

## 5. Documentation checks actually executed

**43/43 individual documentation checks passed; the grouped list below has 13 items. 0 ambiguous references; no runtime or product test ran.**

Checks run:

1. Spec version is v1.4.0 and supersedes v1.3.9.
2. Patch record §22.32 exists and names both blockers.
3. Status line keeps M0 OPEN, M1 ON HOLD, PM approval pending.
4. Canonical rows 1–3 require both halves; row 3 covers `DB_ABSENT` + external state.
5. §9.1.5 §3.2 defines `DB_SIDE_PRISTINE`, `EXT_CLEAR`, `PROVEN`, and the four/tri-state result sets.
6. §9.1.5 §3.3 lists O1–O8 and states that file absence is not a bypass.
7. The pseudocode contains no `assert database is absent or pristine`; `D`/`E`/`D2`/`E2` are defined; every branch
   terminates in `READY` or `STOPPED`.
8. AC-mcp-118/121/125 require both halves and reference V164–V168.
9. T-INT-114/115 exist; V164–V168 exist; TH-58 exists.
10. N-55 is qualified; N-61 exists; R-01…R-32 remain OPEN.
11. 328 unique AC rows; 255 unique test rows; 239 AC-linked + 16 non-AC; 0 duplicate/undefined/orphaned.
12. 156 unique vector rows, ceiling V168, gap V71–V82 only; 58 unique TH rows; 32 unique R rows; 132 unique
    `KF_ERR_*`; 6 diagrams; sections 0–25.
13. Exactly four new paths and no modifications/deletions; commit parent is the v1.3.9 baseline.

**Not executed:** any runtime, product/unit/integration test, restore drill, secure-anchor durability or power-loss
test, ledger reconciliation, crash injection, benchmark, CI run, build, or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. PM Decision 27 / TBD-38 remain
OPEN / `PM_DECISION_REQUIRED`. No approval, M0 closure, or M1 authorisation is claimed.
