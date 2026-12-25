# KyawForge v1.3.6-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.5-spec.md` (commit `91db674`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.6-spec.md`
**Trigger:** independent review of v1.3.5 — AC-mcp-118 vs §9.1.5 contradiction; INTENT/run-id replacement ambiguity
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI, restore drill, anchor test, ledger reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. Fix 1 — one canonical boot table

§9.1.5 §4 is now the single authoritative classification (11 rows), and AC-mcp-118/121 restate it exactly:

| # | Anchor | Database | Result |
|---|---|---|---|
| 1 | absent / unreadable / corrupt / unwritable | any | `QUARANTINE` |
| 2 | different `db_uuid` | — | `QUARANTINE` |
| 3 | CLEAN `(k,q)` | `(k,q)` exact | `BOOT_FRESH` |
| 4 | CLEAN `(k,q)` | anything else (incl. equal counter, different id) | `QUARANTINE` |
| 5 | INTENT `{completed (k,q), intent (r,k+1)}` | `(k,q)` | `BOOT_RECOVERY_PRE_DB_COMMIT` |
| 6 | INTENT, same | `(k+1,r)` | `BOOT_RECOVERY_POST_DB_COMMIT` |
| 7 | INTENT, same | anything else | `QUARANTINE` |
| 8 | absent | empty database | `BOOTSTRAP` once |
| 9 | absent | non-empty database | `QUARANTINE` (no auto-create) |
| 10 | any | counter decrease or skip | `QUARANTINE` |
| 11 | any | boot lock not acquired | exit, no state change |

**The single narrow exception.** `A.run_counter > D.run_counter` may proceed **only** in row 5 and
`A.run_counter < D.run_counter` **only** in row 6, both requiring `phase=INTENT` and exact completed+intent pairs.
Every other anchor-ahead, database-ahead or equal-counter-different-id state quarantines; there is no third
exception. This removes the contradiction: AC-mcp-118 no longer rejects the authenticated INTENT window.

## 2. Fix 2 — no intent replacement, no premature run id

Three mutually exclusive branches, specified with normative pseudocode:

| Branch | Precondition | Database work | Anchor work |
|---|---|---|---|
| `BOOT_RECOVERY_PRE_DB_COMMIT` | row 5 | run the **pending** transaction once: `(intent.run_counter, intent.run_id)` + §9.1.4 invalidation/rebaseline/audit | CLEAN the **same** intent |
| `BOOT_RECOVERY_POST_DB_COMMIT` | row 6 | **none** — startup mutations already durable | CLEAN the **same** intent |
| `BOOT_FRESH` | row 3 (or bootstrap) | new random run id: `(k+1, r)` + invalidation/rebaseline/audit | INTENT first, then CLEAN |

Prohibitions while `phase=INTENT`: no new run id, no intent replacement/deletion/re-signing/supersession, no fresh
boot, no second startup transaction. Lock order is boot lock → anchor read → database read → anchor write →
database transaction → anchor write; anchor writes are atomic (rename+fsync or secure-store transaction) and
checksummed. Branch B never re-runs the database startup work, and branch A is guarded by `D == (k,q)`, so a crash
at any boundary either completes idempotently or quarantines — never processing before CLEAN.

## 3. Fix 3 — consistency and coverage

- T-INT-106/108 rewritten; **T-INT-111** added (concurrent boot exclusion + idempotent repeated retry);
  **V151–V154** added (PRE/POST recovery, wrong pair, concurrency); V145/V146 clarified; V128–V150 untouched.
- §21 anchor row, R-32 mitigation, AC-118/121, §22.27 record annotated as refined by §22.28; §22.28 records the
  change. Prior invariants untouched (C9.3 A–G, W1/W2, DB counters, R-30 D/P/T, C1–C3, run-scoped leases,
  §9.1.6 ledger/identity/tombstones).

## 4. Canonical metrics (recomputed from the committed file)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,371 logical lines**, **469,096 bytes**.
- **327 ACs**, **327/327 mapped**, **251 tests**, **235 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned;
  **132 `KF_ERR_*`**; TH-57; **R-01…R-32**; **V1–V154** (gap V71–V82); 6 diagrams.

## 5. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
