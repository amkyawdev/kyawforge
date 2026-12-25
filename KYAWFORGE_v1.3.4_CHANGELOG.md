# KyawForge v1.3.4-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md` (commit `2c2fc99`; main HEAD at request time `a49c9e6`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.4-spec.md`
**Trigger:** independent review of v1.3.3 — four findings (A trust anchor, B H2 completeness, C AC-118 contradiction, D policy/safety conflation)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, restore drill, anchor test, peer reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. A — full-directory restore can no longer silently pass

v1.3.3's fence could be rolled back with the data directory, so an old `db_uuid`/generation pair could falsely
pass. v1.3.4 requires an **out-of-rollback trust anchor** and states the impossibility plainly.

| Element | Specification |
|---|---|
| Anchor content | `{anchor_version, db_uuid, run_counter, last_run_id, written_at}` |
| Placement (PM-selected) | OS secure storage, TPM NV counter, external medium/host excluded from backups, or an opt-in remote witness — **never** inside the data directory |
| Authority / access | Daemon OS user only, owner-only permissions, unreadable to plugins/children, no network write unless the witness is enabled |
| Monotonicity | `run_counter` +1 per completed boot, never decreases |
| Durability / order | Atomic write after the database startup commit, never before |
| Availability | unreadable / unreachable / unwritable ⇒ `QUARANTINE` |
| Loss / corruption | missing anchor on a **non-empty** database ⇒ `QUARANTINE`; **no auto-create**, so deleting the anchor cannot bypass the check |
| Boot classification | `A.run_counter > D.run_counter` ⇒ restore detected; equal counters + equal `last_run_id` ⇒ normal; equal counters + different ids ⇒ crash during that boot (retry); `A.run_counter < D.run_counter` ⇒ interrupted anchor write (complete it) |
| Crash windows | enumerated between the database commit and the anchor write, and between the anchor write and processing |
| Stated limit | a restore that also rolls back the anchor is **undetectable**; that configuration is declared unsupported |

## 2. B — H2 completeness is proven, not asserted

- Peer keeps a **signed, hash-chained, per-peer monotonic ledger** of every notification sent:
  `{seq, sent_at, profile_id, endpoint, method, body_hash, response_status, admission_id?}`.
- Daemon stores, per peer, a checkpoint `{peer_id, seq, chain_hash}`.
- Completeness is proven only by **contiguous sequence numbers and a chain hash that verifies from the checkpoint
  to the peer's signed head**; a bare "nothing else was sent" is not proof.
- Post-checkpoint 2xx entries whose `admission_id` is absent from the restored database become **recovered
  tombstones**: `state=UNKNOWN`, `reconciliation_state=REQUIRED`, dedup active for `RECOVERED_DEDUP_RETENTION`
  (90 days). A re-delivery then returns `202` with **no dispatch**, and the lost effect can never be dispatched
  again.
- Gaps, duplicates, out-of-order records, an unsigned head, an unavailable peer or an untrusted peer keep
  quarantine; no dispatch, no timeout resume.
- Requeue only when the target independently proves no effect **and** enforces idempotency/fencing **and** the
  effect key is known to the daemon — so lost rows are never re-dispatched.
- Reconciliation replay is idempotent; results and the release decision are audited atomically.

## 3. C — AC-mcp-118 contradiction removed

`clean_shutdown` is **no longer evidence** in either direction. The decision is the anchor counter/run-id
comparison, and absent/false/unknown evidence cannot produce `NORMAL`. The rule table, AC-mcp-118, tests and
vectors (V141–V144) now agree; the v1.3.3 fence record is annotated as superseded.

## 4. D — safety versus policy

§9.1.5 now opens with an explicit split:

- **Normative in this draft:** fail-closed behaviour — while trust is absent or uncertain there is no admission,
  claim, reclaim, expiry transition, gate CAS, handler invocation or completion, and **no auto-clear**.
- **Not adopted — PM decision 27:** anchor type, whether an unanchored deployment is permitted, and who authorises
  release. Until the PM decides, only the fail-closed mode applies and no policy is described as approved.

## 5. Coverage added

AC-mcp-120 (H2 completeness and tombstones), rewritten AC-mcp-118 (anchor) and AC-mcp-119 (release gating with
anchor + chain-verified ledger), T-INT-106/107, V141–V144, updated R-32 and §23.7 (five anchor options).

## 6. Preserved

C9.3 counters/A–G, W1/W2, stale-worker wording, V128–V140, AC-mcp-113…119, T-INT-99…105, T-SEC-80, C8-A.3,
C8-A.4, C8-B, C7, C6, C9, R-30 DB-vs-telemetry semantics, C1–C3 clock analysis, run-scoped leases, decision 20
wording (now v1.3.4).

## 7. Canonical metrics

- Method: read as UTF-8 → CRLF/CR → LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,254 logical lines**, **452,717 bytes**.
- **323 ACs** (322 + AC-mcp-120), **323/323 mapped**, **247 tests** (245 + T-INT-106/107),
  **231 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned; **132 `KF_ERR_*`**; TH-57; **R-01…R-32**;
  V1–V144 (gap V71–V82); 6 diagrams.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
