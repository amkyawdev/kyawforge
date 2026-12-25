# KyawForge v1.4.2-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.1-spec.md` (commit `5885dc71f7191330295f2e32349a6e9a46ec607a`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.2-spec.md`
**Trigger:** two staging-recovery blockers — a missing lease could authorize adoption, and the staging DB was not bound to its exact `dev`/`ino`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, filesystem durability test, restore drill, anchor test, crash injection, benchmark, or product test was performed.

---

## 1. Blocker 01 — missing lease never authorizes adoption

v1.4.1 `BS_PREPARE` could create a new `lease.json` around an already-existing staging directory/DB. That made a
missing lease non-blocking.

v1.4.2 fixes the order and the proof:

- B1 is created exclusively.
- **B2 (`lease.json`) is written immediately after B1 and before the staging DB exists.**
- If B1 already exists, B2 is **never** created. A missing B2 with an existing B1 or staging DB is
  `MISSING_LEASE_WITH_EXISTING_STAGING` ⇒ `QUARANTINE`.
- B2 may be created only when B1 is absent and is created by the current INTENT recovery operation; the staging DB
  must also be absent.
- B2 carries the exact INTENT/lease/path fields and an anchor-keyed MAC.

## 2. Blocker 02 — exact staging DB identity

B2 alone does not prove which staging DB was created. v1.4.2 adds B3 (`identity.json`):

- B3 is written **immediately after the staging DB is exclusively created and before SQLite opens it**.
- B3 records `staging_dev`, `staging_ino`, `size_at_creation=0`, the exact INTENT/lease/path fields, `record_hash`
  and `receipt_mac`.
- `receipt_mac` is HMAC-SHA256 keyed by the anchor-held 256-bit `receipt_key`; the key is never written to B2/B3.
- `record_hash` is an unkeyed corruption check only. It is **not** claimed to authenticate file ownership.
- Recovery verifies B3 against `fstat` before opening the staging DB, on the open handle, after close, before
  publish, and on the canonical file after publish.
- Missing B3 with an existing DB, B3 without a DB, replaced inode, MAC/field/path/lease mismatch, a foreign empty
  DB, or canonical `dev`/`ino` different from B3 is `QUARANTINE`.

## 3. State machine and crash windows

**Pre-commit S0–S4 (row 11):**

| State | Evidence | Action |
|---|---|---|
| S0 | B1/B2/B3 absent; staging DB absent | Create B1 then B2 |
| S1 | B1/B2 matching; staging DB absent; B3 absent | Create staging DB, `fstat`, write B3 |
| S2 | B1/B2/B3 matching; staging DB zero-byte/empty no identity; `dev`/`ino` equals B3 | Open existing staging DB; one bootstrap transaction |
| S3 | B1/B2/B3 matching; staging DB committed exact pair; `dev`/`ino` equals B3 | Publish with B3 inode verification |
| S4 | B1 without B2; B2/B3 foreign; DB without B3; B3 without DB; inode/MAC/field/path/lease mismatch; malformed/partial; foreign empty DB | `QUARANTINE` |

**Post-commit P1–P4 (row 12):**

| State | Evidence | Action |
|---|---|---|
| P1 | canonical exact pair; canonical `dev`/`ino` equals B3; B2/B3 matching; staging DB absent | CLEAN only |
| P2 | canonical exact pair; canonical `dev`/`ino` equals B3; B2/B3 matching; staging DB same inode | CLEAN only |
| P3 | canonical exact pair but canonical inode differs from B3, or staging DB is a foreign/different inode | `QUARANTINE` |
| P4 | B2/B3 missing, MAC/field/path/lease mismatch, or receipt/DB state inconsistent | `QUARANTINE` |

Explicit crash windows:

- after INTENT before B1/B2 ⇒ S0;
- after B1 before B2 ⇒ S4 quarantine (no lease creation around existing B1);
- after B2 before DB/B3 ⇒ S1;
- after DB before B3 ⇒ S4 quarantine (identity unproven);
- during the bootstrap transaction ⇒ S2 (SQLite rollback) or S4;
- after staging commit before publish ⇒ S3;
- after publish before CLEAN ⇒ P1/P2, with P3/P4 for inode/receipt mismatch;
- after CLEAN ⇒ no recovery work; matching B1/B2/B3 may be removed idempotently.

## 4. Reconciled artifacts

| Artifact | Change |
|---|---|
| §9.1.5 §3 | INTENT adds anchor-only `receipt_key` |
| §9.1.5 §3.3 | B1/B2/B3 formats and blocking validation |
| §9.1.5 §4 rows 11–13 | B2/B3 states, canonical inode equality, P3/P4 quarantine |
| §9.1.5 §4.2–§9.1.5 §4.7 | BS_PREPARE/BS_COMMIT/BS_PUBLISH, S0–S4/P1–P4, crash windows |
| §9.1.5 §6 | B2-before-DB and B3 identity in bootstrap eligibility |
| AC-mcp-126 | Extended for B2/B3 and receipt negatives |
| AC-mcp-127 | New exact staging identity criterion |
| T-INT-116/117/118 | Updated for B2/B3 |
| T-INT-119 | New receipt-identity negative test |
| V178–V184 | Missing lease, missing B3, replaced inode, receipt mismatch, receipt without DB, canonical inode mismatch, foreign empty DB |
| TH-59 / TH-60 | File creation and receipt-adoption threats |
| R-32 / N-62–N-66 | Mitigation and notes updated; R-01…R-32 remain OPEN |

## 5. Coverage

- ACs: **329 → 330** (AC-mcp-127 added; AC-mcp-126 extended)
- Tests: **258 → 259** (**243** AC-linked + **16** non-AC)
- Vector definition rows: **165 → 172**; ID ceiling **V184**
- Threats: **59 → 60** (TH-60)
- Risks: **32** (R-01…R-32, all `OPEN — not PM-accepted`; no new risk ID)
- New test: **T-INT-119**
- New AC: **AC-mcp-127**
- New vectors: **V178–V184**

## 6. Canonical metrics (recomputed from the committed files)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,998 logical lines**, **544,355 bytes**.
- 330 ACs, 259 tests (243 AC-linked + 16 non-AC), 0 duplicate/undefined/orphaned, 132 `KF_ERR_*`, TH-60,
  R-01…R-32, V1–V184 (172 definition rows; V71–V82 pre-existing gap), 6 diagrams.

## 7. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
