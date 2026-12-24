# KyawForge v1.2.1-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.0-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.1-spec.md`
**Trigger:** GPT-6 audit of v1.2.0 → `REQUEST_CHANGES` (C8-A, C8-B); C7 PASS, C8 PARTIAL
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C8-A** Recovery claim/single dispatch | §9.1.1, §13.4, §14.2–14.4, §20, §21 | Durable claim CAS, epoch fencing, crash windows, idempotent vs non-idempotent recovery |
| **C8-B** Concurrent duplicate admission | §9.1.1, §13.4, §14.2–14.4, §20, §21 | Atomic dedup transaction, partial unique index, conflict 202, busy bounds, pruning safety |
| Regression | §8.13, §9.1, §13.4, §19, §22 | C1–C7 re-verified |

---

## 2. C8-B — Atomic duplicate admission

- **Canonical body hash:** SHA-256 over canonical JSON (UTF-8, sorted keys, no insignificant
  whitespace, no `id`).
- **Dedup key:** `SHA-256(peer_id ‖ profile_id ‖ endpoint ‖ method ‖ body_hash)` with `0x00`
  separators; exact scoping per peer/profile/endpoint/method.
- **One transaction:** `BEGIN IMMEDIATE` → expire active row for the key whose window ended → insert
  new admission with `dedup_active=1`, `dedup_expires_at=now+5 min` → commit.
- **Database-enforced uniqueness:** `CREATE UNIQUE INDEX ux_admission_active_dedup ON
  notification_admissions(dedup_key) WHERE dedup_active=1`.
- **Conflict:** `SQLITE_CONSTRAINT` → select the existing active row in the same transaction → return
  its `admission_id` with 202; **no second dispatch**.
- **Concurrency:** identical requests serialize; one inserts, the other returns the same admission.
  Different requests have different keys and both insert. A duplicate arriving mid-transaction waits
  for the write lock.
- **Busy:** `SQLITE_BUSY`/`SQLITE_LOCKED` retried under §8.5; exhaustion → 503, no admission.
- **Window/pruning:** five-minute window; pruning only deletes `dedup_active=0` rows beyond 90-day
  retention; active keys are never pruned, so a race cannot reopen.
- V83–V86, V95, V96; AC-mcp-65…70; T-INT-66…69, T-INT-76.

## 3. C8-A — Recovery claim and single-dispatch ownership

- **Claim CAS:** `UPDATE ... SET state='CLAIMED', claim_token=?, claim_owner=?, claim_epoch=claim_epoch+1, claim_lease_expires_at=?, attempts=attempts+1 WHERE admission_id=? AND state='ADMITTED' AND dispatch_started_at IS NULL AND (claim_token IS NULL OR claim_lease_expires_at<=now)`.
  Exactly one row must be affected.
- **Promotion with fencing:** `UPDATE ... SET state='DISPATCHED', dispatch_started_at=? WHERE admission_id=? AND state='CLAIMED' AND claim_token=? AND claim_epoch=?`; zero rows means the claim
  was lost and the handler must not run.
- **Completion:** separate fenced transaction; zero rows → `UNKNOWN` for reconciliation, never
  silently overwritten.
- **Ordering:** claim commit → `DISPATCHED` commit → handler → completion commit. The handler never
  runs inside a database transaction.
- **Crash windows:** before claim (claimable), after claim before `DISPATCHED` (lease expiry, new
  epoch; stale worker must not invoke), after `DISPATCHED` (UNKNOWN, no retry), during handler
  (UNKNOWN), after handler success before completion (SUCCEEDED or UNKNOWN on lost ownership).
- **Lease/fencing:** 30 s lease, monotonic `claim_epoch`; stale writes affect 0 rows. A stale worker
  that wakes and still invokes the handler can duplicate the external effect, hence `UNKNOWN`.
- **Idempotent vs non-idempotent:** automatic re-dispatch after claim expiry only for
  target-enforced, observable idempotent methods; otherwise `UNKNOWN` + reconciliation/new approval.
- **No exactly-once external effect is promised.**
- V87–V94; AC-mcp-71…77; T-INT-70…75, T-SEC-74/75; TH-47…50; R-22/R-23.

## 4. Regression C1–C7

| Finding | Result |
|---|---|
| C1 | TH-34 DB-only; TH-36 external residual |
| C2 | Restart order, precedence, CAS |
| C3 | Normative/local separation |
| C4 | Single precedence order |
| C5 | References and counts |
| C6 | No notification bypass |
| C7 (PASS) | Header/`_meta` matrix preserved; no coercion |

## 5. Document integrity

- Line method: UTF-8 decode, CRLF/CR→LF, `len(splitlines())`; trailing LF adds no line.
- Totals: **279 ACs**, **211 tests**, 279/279 mapped, 0 duplicates, 0 undefined, 0 test-only;
  128 error codes; TH-01…TH-50; R-01…R-23; 6 diagrams.
- Spec: **4,825 logical lines**, **309,823 bytes**.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
