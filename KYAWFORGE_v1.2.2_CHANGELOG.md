# KyawForge v1.2.2-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.1-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.2-spec.md`
**Trigger:** GPT-6 audit of v1.2.1 → C8-A blockers (reclaim SQL, unstable effect token)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C8-A.1** Expired `CLAIMED` not reclaimable | §9.1.1, §13.4, §14.2–14.4, §20, §21 | Separate reclaim CAS; non-retryable expiry CAS; recovery startup algorithm |
| **C8-A.2** Unstable effect token | §9.1.1, §13.4, §14.2–14.4, §20, §21 | Immutable `effect_idempotency_key`; `claim_token` per attempt; epoch fencing |
| Regression | §8.13, §9.1, §13.4, §19, §22 | C1–C8 re-verified |

---

## 2. C8-A.1 — Reclaimable expired claims

v1.2.1's claim SQL matched only `state='ADMITTED'`, so an expired `CLAIMED` row could never be
reclaimed. v1.2.2 defines three explicit CAS paths, each requiring exactly one affected row:

- **First claim** (`ADMITTED → CLAIMED`): `state='ADMITTED' AND dispatch_started_at IS NULL AND claim_token IS NULL`.
- **Reclaim** (`CLAIMED → CLAIMED`): `state='CLAIMED' AND dispatch_started_at IS NULL AND claim_lease_expires_at<=:now AND retry_contract='TARGET_ENFORCED_IDEMPOTENT'`, atomically replacing `claim_token`/owner/lease and incrementing `claim_epoch`.
- **Non-retryable expiry** (`CLAIMED → UNKNOWN`): same expiry predicate with `retry_contract='NO_IDEMPOTENCY'`; no handler.

**Dispatch gate:** `CLAIMED → DISPATCHED` requires `admission_id`, current `claim_token`, current
`claim_epoch`, and `dispatch_started_at IS NULL`; zero rows means the worker must not invoke.

**Lease renewal** requires current token+epoch and a live lease; stale renewal affects 0 rows.

**Recovery startup algorithm:** ADMITTED → first claim; expired CLAIMED → reclaim if idempotent,
else UNKNOWN; expired DISPATCHED → UNKNOWN (no retry); UNKNOWN → reconciliation; never modify
terminal rows.

**Transaction strategy:** each CAS in `BEGIN IMMEDIATE`; bounded `SQLITE_BUSY`/`LOCKED` retry;
exhaustion → 503 with no dispatch. SQLite write serialization plus affected-row checks means two
recovery workers cannot both win.

**Eight crash windows** are tabulated: before first claim; after claim before `DISPATCHED`; lease
expiry with two racing workers; stale worker waking after replacement; after `DISPATCHED` before
handler; during handler; handler success with completion failure; `SQLITE_BUSY`/commit failure. Each
row records durable state, retry permission, token values, expected dispatch count, and action.

## 3. C8-A.2 — Stable effect idempotency

Identities are now distinct:

| Identifier | Lifetime | Mutability |
|---|---|---|
| `admission_id` | Admission | Immutable |
| `effect_idempotency_key` | Admission | **Immutable**, unique, persisted before dispatch, reused on retries |
| `claim_token` | One attempt | Fresh per claim/reclaim; **never** the effect key |
| `claim_epoch` | Admission | Monotonic fencing generation |
| `claim_owner`, lease | One attempt | Replaced per claim |

`effect_idempotency_key` is a 128-bit CSPRNG generated in the admission UoW, scoped to
`(profile_id, endpoint, method)`, protected by `UNIQUE(effect_idempotency_key)`, and passed to the
handler. If the target cannot enforce idempotency, `retry_contract=NO_IDEMPOTENCY` and an expired
claim becomes `UNKNOWN` instead of being retried.

**No exactly-once external guarantee.** Database fencing prevents stale *database* writes; it cannot
stop an already-running stale external worker. Target-side idempotency is required for safe retry;
otherwise UNKNOWN/manual reconciliation.

## 4. Regression C1–C8

| Finding | Result |
|---|---|
| C1 | TH-34 DB-only; TH-36 external residual |
| C2 | Restart order/precedence/CAS |
| C3 | Normative/local separation |
| C4 | Single precedence order |
| C5 | References and counts |
| C6 | No notification bypass |
| C7 | Header/`_meta` matrix preserved |
| C8-B | Atomic dedup transaction, partial unique index, 5-minute window, 202 same admission, pruning rules preserved |

## 5. Document integrity

- Line method: UTF-8 decode, CRLF/CR→LF, `len(splitlines())`; trailing LF adds no line.
- Totals: **294 ACs**, **223 tests**, 294/294 mapped, 0 duplicates, 0 undefined, 0 test-only;
  130 error codes; TH-01…TH-53; R-01…R-25; 6 diagrams.
- Spec: **4,946 logical lines**, **320,173 bytes**.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
