# KyawForge v1.3.9-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.8-spec.md` (commit `775eab3`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.9-spec.md`
**Trigger:** independent review of v1.3.8 — pristine inventory incomplete; ambiguous `§3.2` references
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI, restore drill, anchor test, ledger reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. Blocker 1 — pristine must cover the outbound ledger and peers

v1.3.8's predicate named `notification_admissions` and generic categories only, so a propagated `§9.1.6`
`outbound_events` row (a `PENDING` pre-send intent or an `AMBIGUOUS` outcome), a `peer_seq_allocations` row, a peer
reconciliation record or a tombstone could have passed as "pristine" and let a bootstrap orphan them.

**§9.1.5 §3.2 is now the authoritative inventory** (16 stores), each requiring **zero rows in every state**:

| # | Store | Notable states that block bootstrap |
|---|---|---|
| 1 | `notification_admissions` | every admission state, incl. dedup rows |
| 2 | notification profile records | active, expired, revoked |
| 3 | `kf_runtime` | identity, run metadata, `restore_state` |
| 4 | `kf_clock_guard` | the high-water row |
| 5 | `executions`, `outbox`, `effect_attempts` | every execution state |
| 6 | approval store | every approval state |
| 7 | device registry | paired, pending, revoked |
| 8 | `daemon_nonce` store | any nonce |
| 9 | per-device sequence state | counters and watermarks |
| 10 | idempotency records and reservations | any row |
| 11 | tombstones (sequence, recovered) | any row, permanent included |
| 12 | `outbound_events` ledger | **`PENDING`, recorded outcome, or `AMBIGUOUS`** |
| 13 | `peer_seq_allocations` | any per-peer seq/watermark |
| 14 | peer reconciliation and inventory records | any result/evidence/release row |
| 15 | memory-engine tables | any memory/embedding |
| 16 | audit records | admission, approval, effect, restore, bootstrap |

**§3.3** adds the out-of-database check: the anchor must be absent, and no vault material, update/recovery journal,
backup marker or exported reconciliation file may exist (or be uninspectable). **`UNPROVEN`** — unreadable page,
missing required table, unknown or newer `schema_epoch` — is treated exactly as **not pristine**. §6 and canonical
rows 1–3 now point at the inventory, and no longer rely on generic wording.

## 2. Blocker 2 — qualified references

The document has a top-level §3.2 (`node:sqlite` accuracy, COR-11) and the nested pristine definition. Every
bootstrap-related reference now reads **§9.1.5 §3.2** (patch history, review record, canonical row 2, branch A,
pseudocode comment, §6, AC-118, §21, §22.30). The two genuine top-level references (T-COMPAT-02 entries and COR-11)
are unchanged, and §9.1.5 §3.2 states that it is the only intended target.

## 3. Coverage

AC-mcp-118/121/125 extended to the full inventory; T-INT-106 updated and **T-INT-113** added; **V159–V163** added:
pristine with every store empty; one `PENDING` ledger row; `AMBIGUOUS`/peer seq rows; any other durable record;
out-of-database state. Counts: **252→253 tests**, **236→237 AC-linked**, ACs unchanged at 328.

## 4. Canonical metrics (recomputed from the committed file)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,526 logical lines**, **489,102 bytes**.
- 328 ACs (328 mapped), 253 tests (237 AC-linked + 16 non-AC), 0 duplicate/undefined/orphaned, 132 `KF_ERR_*`,
  TH-57, R-01…R-32, V1–V163, 6 diagrams.

## 5. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
