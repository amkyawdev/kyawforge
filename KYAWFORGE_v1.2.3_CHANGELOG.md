# KyawForge v1.2.3-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.2-spec.md` (commit `c37eff9`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.3-spec.md`
**Trigger:** GPT-6 audit of v1.2.2 → C8-A.3 (expired lease passes the dispatch gate) and C8-A.4 (V93 `claim_token` contradiction)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, assets, or M1 work. No product test was run.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C8-A.3** Expired lease passed the `CLAIMED → DISPATCHED` CAS | §8.13, §9.1.1, §9.7, §13.4, §14.2–§14.3, §20, §21 | Live-lease predicate; one authoritative `:now`; zero-row semantics; gate/reclaim exclusivity; five dispatch races; renewal rules; no retry after `DISPATCHED`; outbox gate aligned |
| **C8-A.4** V93 said "re-dispatch with same `claim_token`" | §9.1.1, §9.7, §13.4, §14.2–§14.3 | V93 corrected; identity rotation fixed in prose, tables, vectors, ACs, tests |
| Regression | §13.4, §18, §19.7, §22.15 | C1–C8 re-audited; v1.2.2 C8-B dedup semantics preserved |

No historical artifact (v1.1.0 … v1.2.2) was modified or deleted. The four v1.2.3 files are new.

---

## 2. C8-A.3 — expired lease must not pass the dispatch gate

**Defect in v1.2.2.** The gate predicate was:

`admission_id AND state='CLAIMED' AND claim_token=:token AND claim_epoch=:epoch AND dispatch_started_at IS NULL`

It carried no lease term. A worker that woke after its lease expired — before a recovery worker
reclaimed — still satisfied every predicate and could commit `DISPATCHED` and invoke the handler,
producing a second attempt on a claim that was no longer its own.

**Corrected predicate (v1.2.3).** In one `BEGIN IMMEDIATE` transaction:

```sql
BEGIN IMMEDIATE;
-- :now := kf_now_ms()
UPDATE notification_admissions
   SET state='DISPATCHED', dispatch_started_at=:now
 WHERE admission_id=:id
   AND state='CLAIMED'
   AND claim_token=:token
   AND claim_epoch=:epoch
   AND dispatch_started_at IS NULL
   AND claim_lease_expires_at > :now + :guard_ms;
-- sqlite3_changes() MUST equal 1
COMMIT;
```

**One authoritative `:now`.** Integer Unix epoch milliseconds from the DB worker's clock, read **once
per write transaction, inside `BEGIN IMMEDIATE`, immediately before the CAS**; bound literally to every
predicate and timestamp write in that transaction; never pre-lock, never carried across a
`SQLITE_BUSY`/`LOCKED` retry; never mixed with SQLite `CURRENT_TIMESTAMP`/`strftime`. Boundary is
strict: live iff `>`, expired iff `<=`, equality is expired.

**Guard.** `claim_lease_guard_ms` (default 250 ms, range 0 … `lease_ms/4`) keeps the lease live past the
decision instant. The read-to-commit window is bounded by the guard, not eliminated, and the document
says so explicitly instead of claiming expired dispatches are impossible.

**Zero rows.** No handler, no external effect, no state change; the worker records
`KF_ERR_CLAIM_LEASE_EXPIRED`, treats itself as stale, and stops — no retry of that claim, no renewal, no
completion write.

**Resulting race outcomes (RACE-1 … RACE-5).**

| Race | Outcome |
|---|---|
| Stale gate after expiry, before reclaim | Live-lease predicate fails → 0 rows; row stays expired `CLAIMED` for recovery |
| Reclaim commits concurrently with the gate | Exactly one wins; the other sees 0 rows (reclaim first → token/epoch fail; gate first → `dispatch_started_at` no longer NULL) |
| Stale worker resumes after new token/epoch | 0 rows for the gate and for every later fenced write |
| Lease expires while waiting for the write lock | Retry re-reads `:now` after the lock; the expired lease fails the predicate |
| Renewal races the owner's own gate | Serialized: renewal first extends the lease; gate first makes renewal a 0-row no-op that is **not** lease loss |

**Mutual exclusion.** The gate needs `dispatch_started_at IS NULL` and sets it; reclaim needs
`dispatch_started_at IS NULL` plus an expired lease. Under one-writer serialization exactly one can
commit, so there is **at most one gate commit and at most one handler invocation per admission per
claim epoch**.

**Renewal.** Renewal now carries the same live-lease term. It cannot revive an expired lease, a stale
owner cannot renew, and renewal after `DISPATCHED` is an expected 0-row no-op. The lease gates only
pre-effect decisions; completion stays token+epoch fenced so a started effect remains recordable.

**No retry after `DISPATCHED`.** Unchanged and re-affirmed: `DISPATCHED` never returns to `CLAIMED`;
automatic retry exists only for expired `CLAIMED` under `TARGET_ENFORCED_IDEMPOTENT` with target-side
idempotency and observability. No exactly-once external effect is promised.

**Out-of-band consistency.** §8.13 gains the same rule for the outbox gate that authorizes an external
effect: `EXEC_DISPATCHING → EXEC_EFFECT_STARTED` must atomically require `lease_id=:epoch AND
lease_expires_at > :now + :guard_ms`, with zero rows meaning a stale dispatcher that must not invoke.

---

## 3. C8-A.4 — V93 token contradiction fixed

**Defect in v1.2.2.** Vector V93 read "`CLAIMED` expired; re-dispatch with same `claim_token`". That
contradicts the identity model: `claim_token` is fresh per claim attempt, `claim_epoch` is monotonic,
and only `effect_idempotency_key` is stable across permitted retries.

| Identifier | Lifetime | Mutability | Retry behaviour |
|---|---|---|---|
| `admission_id` | Admission | Immutable | Unchanged on every retry |
| `effect_idempotency_key` | Admission | **Immutable** | Reused unchanged on every permitted retry |
| `claim_token` | One attempt | Fresh per claim/reclaim | **New value on every retry; never reused** |
| `claim_epoch` | Admission | Monotonic | `+1` per successful claim/reclaim |
| `claim_owner`, lease | One attempt | Replaced per claim | New owner and deadline per attempt |

**Corrected V93.** `CLAIMED` expired → reclaim commits a **new** `claim_token` and `claim_epoch+1`,
`effect_idempotency_key` unchanged, one dispatch; at most one effect if the target honors the key; the
terminal state is recorded. Related references were corrected together: the identity table, the
identity paragraph, V117/V118/V120, AC-mcp-101, and TH-55. V101 was already consistent and is retained
as the explicit "token changes, effect key does not" vector.

---

## 4. Regression C1–C8

| Finding | Result |
|---|---|
| C1 | TH-34 DB-only; TH-36 external residual; TH-54/TH-55 added without weakening either |
| C2 | Restart order, precedence, and CAS unchanged |
| C3 | MCP normative text and KyawForge local notification-extension policy remain separated |
| C4 | Single documented error-precedence order unchanged |
| C5 | References, counts, and IDs recomputed; no duplicate or dangling ID |
| C6 | Mandatory validation intact; no notification validation bypass |
| C7 | Header/`_meta` consistency matrix unchanged |
| C8-B | Database-enforced dedup, atomic admission transaction, five-minute window, duplicate 202 with the same `admission_id`, no second dispatch, pruning rules — all preserved |
| C8-A | Immutable `admission_id`; immutable persisted `effect_idempotency_key`; fresh per-attempt `claim_token`; monotonic `claim_epoch`; owner/lease; exact CAS predicates with affected-row checks — all preserved and extended |

Re-affirmed non-claims: database fencing does not stop an already-running stale external worker, and no
exactly-once external-effect guarantee exists.

---

## 5. Document integrity

- Line method: UTF-8 decode, CRLF/CR → LF, `len(splitlines())`; a trailing LF adds no line.
- Totals: **307 ACs**, **231 tests**, 307/307 mapped, 0 duplicate definitions, 0 undefined test
  references, 0 AC references without a definition; 131 error codes; TH-01…TH-55; R-01…R-27; 6 diagrams.
- Spec: **5,125 logical lines**, **340,169 bytes**.
- New IDs only: AC-mcp-93…AC-mcp-104, AC-exec-50, T-INT-87…T-INT-93, T-SEC-78, V111…V120, TH-54,
  TH-55, R-26, R-27, `KF_ERR_CLAIM_LEASE_EXPIRED`. No existing ID was renumbered or reused.
- Known pre-existing gap: vector IDs V71–V82 were never assigned (true in v1.2.2 as well). The gap is
  preserved so no historical ID changes meaning.

---

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`.
No approval is claimed, no M0 closure, and no M1 authorization. No implementation or product test was
performed; the checks in the traceability document are documentation checks only.
