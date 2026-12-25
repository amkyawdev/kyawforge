# KyawForge v1.3.3-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.2-spec.md` (architecture commit `ea949f1`; main HEAD at request time `8b36fd5`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md`
**Trigger:** independent review of v1.3.2 — restore / anti-rollback / at-most-once blocker
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, restore drill, fence test, benchmark, crash injection, or product test was performed.

---

## 1. The blocker, analysed

A restore rolls back **every** database-local marker: admissions, dedup keys, `claim_epoch`, `now_high_water`, and
any generation value written inside the database — including the audit rows that would record the restore. So no
in-database value can prove freshness, and the v1.3.2 startup rule (which invalidates only `CLAIMED`/`DISPATCHED`)
does not cover the dangerous case.

| # | Post-restore fact | What a normal resume would do |
|---|---|---|
| **H1** | A pre-snapshot `ADMITTED` row was dispatched after the snapshot and its effect completed | The row is `ADMITTED` again → claimed → **dispatched a second time** |
| **H2** | Admissions created after the snapshot, and their dedup rows, are gone | A re-delivered notification looks new → admitted → dispatched although its effect may already have occurred |
| **H3** | `DISPATCHED`/`UNKNOWN` rows may have progressed further after the snapshot | Stale reconciliation state; the recorded outcome can be wrong |

**Worked case:** backup 10:00 with A `ADMITTED`; 10:05 A dispatched and its effect completes, B admitted and
dispatched; 10:08 restore the 10:00 snapshot; 10:09 start. A is `ADMITTED` again (H1), B is gone (H2).

## 2. Correction (v1.3.3)

**Arbitrary restore is not a supported recovery path.** The daemon enters `RESTORE_QUARANTINE` and refuses to
serve rather than resume into an untrusted history.

| Element | Specification |
|---|---|
| `restore_state` | `NORMAL` / `QUARANTINE` / `RECONCILING` in `kf_runtime`; anything other than `NORMAL` blocks claim, reclaim, expiry transition, gate CAS, admission and completion; POSTs return `503 KF_ERR_RESTORE_QUARANTINE`; the gate transaction asserts the state before the CAS |
| Optional fence | `{db_uuid, generation, clean_shutdown, written_at}` stored **outside** the database and **excluded from backups**; missing/unreadable/unwritable/mismatched/older ⇒ `QUARANTINE`; only equal generation + clean shutdown ⇒ `NORMAL` |
| Fence limitation | If the operator restores the whole state directory, the fence cannot help — stated plainly; the policy then falls back to quarantine + reconciliation |
| Reconciliation | Audited, PM/operator-authorized record: target evidence per immutable `effect_idempotency_key` (`CONFIRMED`/`DENIED`/`UNKNOWN`) plus the peer's gap attestation; `CONFIRMED` → terminal `SUCCEEDED` (no dispatch); `DENIED` re-queues only when `TARGET_ENFORCED_IDEMPOTENT` and never dispatched; otherwise `FAILED`; `UNKNOWN` → `RECONCILIATION_REQUIRED`; missing peer attestation keeps quarantine |
| Release | Only when no admission is unresolved; the new fence generation and the §9.1.4 rebaseline are written in the same transaction. **No timeout resumes service** |
| Safety vs liveness | At-most-once preserved by refusing to serve; all notification processing, dispatch and completion unavailable while quarantined; restore costs manual work proportional to un-reconciled admissions |

**What is not claimed:** that a restore is always detectable without the fence; that the fence survives a
full-directory restore; that any reconciliation or drill has been executed.

## 3. Coverage added

AC-mcp-117 (quarantine blocks all processing), AC-mcp-118 (fence failure modes), AC-mcp-119 (reconciliation and
release gating); T-INT-103/104/105; V137–V140 (including the 10:00/10:05/10:08 restore case and the ambiguous-
evidence hold); `KF_ERR_RESTORE_QUARANTINE`; **R-32** (register 31 → 32); PM decision 27; TBD-38.

## 4. Preserved

C9.3 counter semantics and A–G values, W1/W2, stale-worker attempted-CAS wording, V128–V136, AC-mcp-113/114/115/116,
T-INT-99/100/101/102, T-SEC-80, C8-A.3, C8-A.4, C8-B, C7, C6, C9; R-30 DB-vs-telemetry distinction with per-metric
coverage and D1–D3 / P1 / T1–T3; C1/C2/C3 clock analysis; run-scoped lease ordering; PM Decision 20 governance
wording (now pointing at v1.3.3); the §19.6 risk record (now 32 IDs, all `OPEN`).

## 5. Version references

- PM Decision 20 now names **v1.3.3** and keeps the "reviewers cannot approve" wording.
- All remaining `v1.3.1`/`v1.3.2` mentions are **intentional historical references** in §0.1.1, §19.7, §22.x and
  the supersede chain. No stale current-version pointer remains (`Version:` is v1.3.3, M0 row ratifies v1.3.3).

## 6. Canonical metrics

- Method: read as UTF-8 → CRLF/CR → LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`, computed from
  the committed file.
- Spec: **6,183 logical lines**, **442,737 bytes**.
- Counts verified from the full source: **322 ACs** (319 + 117/118/119), **322/322 mapped**, **245 tests**
  (242 + T-INT-103/104/105), **229 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned; **132 `KF_ERR_*`**
  (131 + `KF_ERR_RESTORE_QUARANTINE`); TH-57; **R-01…R-32**; V1–V140 (gap V71–V82); 6 diagrams.

## 7. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/**38** OPEN; PM decisions **21–27** `PM_DECISION_REQUIRED`; no risk accepted; no approval, M0
closure or M1 authorisation claimed.
