# KyawForge v1.3.7-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.6-spec.md` (commit `2cb11cc`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.7-spec.md`
**Trigger:** independent review of v1.3.6 — three boot blockers (absent anchor, bootstrap protocol, persistence order)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI, restore drill, anchor test, ledger reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. Blocker 1 — absent anchor is now mutually exclusive

v1.3.6 said both "absent anchor ⇒ quarantine" and "absent anchor + empty DB ⇒ bootstrap". v1.3.7 replaces this with
one exhaustive table (rows 1–15):

| Case | Result |
|---|---|
| absent anchor + database **file absent** | `BOOTSTRAP_NEW` |
| absent anchor + database present and **pristine** | `BOOTSTRAP_NEW` |
| absent anchor + any identity, run metadata, admission, claim, lease, audit, idempotency, outbox or tombstone row, or unknown/newer `schema_epoch` | `QUARANTINE` |
| anchor unreadable, checksum/auth-invalid, unwritable | `QUARANTINE` (never bootstrap) |
| readable anchor with a different `db_uuid` (including a missing database) | `QUARANTINE` |

**§3.2 defines "pristine"** as: file absent **or** baseline schema present **and** no identity row **and** no run
metadata **and** zero admissions **and** no claim/lease/audit/idempotency/outbox/tombstone rows. Emptiness of one
application table is explicitly not sufficient, and an unprovable distinction quarantines. §4.6 adds: an anchor
deleted after a database initialisation commit is row 3 ⇒ `QUARANTINE`; the anchor is never silently recreated.

## 2. Blocker 2 — bootstrap is a complete crash-safe protocol

The undefined jump to a non-existent `FRESH` label and the shared `COMMIT` assertion on a prior `(k,q)` pair are
gone. Bootstrap has its own branch and its own commit block:

1. under the exclusive boot lock, prove pristine;
2. mint **exactly one** `db_uuid` and one `run_id` (counter 1);
3. durably persist `INTENT {bootstrap=true, db_uuid, completed=null, intent={r,1}}`;
4. one `BEGIN IMMEDIATE` transaction: create schema if absent, write identity, run metadata `(1,r)`, startup
   invalidation (no-op), baseline rebaseline, `BOOTSTRAP` audit;
5. durably persist `CLEAN (db_uuid, 1, r)`, then `READY`.

Recovery: crash before step 4 ⇒ `RECOVERY_BOOTSTRAP_PRE_COMMIT` reuses the recorded identity and runs the
transaction once; crash after step 4 ⇒ `RECOVERY_BOOTSTRAP_POST_COMMIT` performs **no** database mutation and only
writes CLEAN. A second bootstrap is never permitted, and an interrupted bootstrap is never treated as a fresh one.
The pseudocode defines every label (`BOOTSTRAP_NEW`, `BS_COMMIT`, `NORMAL_COMMIT`, all recovery labels) and every
path ends in `READY` or `STOPPED`; `NORMAL_COMMIT` is unreachable from a bootstrap row, so no assertion is applied
to a non-existent pair.

## 3. Blocker 3 — persistence order stated normatively

§3.1 now states: **INTENT is durable before the database transaction it protects; the transaction commits only
after that INTENT is durable; CLEAN is durable after the matching commit.** The earlier phrasing that could be read
as "every anchor write happens after the database commit" is removed, and §4.2/§4.3/§4.5 follow the same order for
fresh boot, pre-DB recovery and post-DB recovery.

## 4. Coverage

AC-mcp-118 and AC-mcp-121 rewritten to the new table; **AC-mcp-125** added (bootstrap crash-safety); T-INT-106/108
rewritten, **T-INT-112** added; **V155–V158** added (bootstrap new, pristine-vs-non-pristine, crash before/after the
bootstrap commit, absent anchor after init). Counts move 327→328 ACs, 251→252 tests, 235→236 AC-linked.

## 5. Canonical metrics (recomputed from the committed file)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,448 logical lines**, **478,426 bytes**.
- **328 ACs**, **328/328 mapped**, **252 tests**, **236 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned;
  **132 `KF_ERR_*`**; TH-57; **R-01…R-32**; **V1–V158** (gap V71–V82); 6 diagrams.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
