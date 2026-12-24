# KyawForge v1.1.4-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.3-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.4-spec.md`
**Trigger:** GPT-6 security review of v1.1.3 → `REQUEST_CHANGES` (findings B1–B4)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**; verdict remains `REQUEST_CHANGES` / `PENDING`
**Scope:** Documentation only. No code, dependencies, or source changes. All modules `PLANNED`.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **B1** Approval race | §1.5 (full replacement), §7.2, §8.4, §10.3, §10.3.1 (new), §10.5, §13.4, §20, §21 | Explicit state machine, write-once binding, compare-and-set single use, no revival, no context drift |
| **B2** Sequence gap | §8.4, §10.3.2 (new), §10.5, §13.4, §14.2–14.4, §20, §21 | Expired intent never advances the watermark; signed tombstone and bounded authenticated resync are the only advancement paths |
| **B3** Nonce atomicity | §8.4, §10.3 (step 7 + failure table), §10.3.3 (new), §10.5, §13.4, §14.2–14.4, §20, §21 | `daemon_nonce` compare-and-set inside the same UoW; concurrent replay has exactly one winner |
| **B4** Consistency | §0.3, §6, §15, §16, §19, §22.6, §23; test matrix §14.2–14.4; §14.8 (new) | Stale v1.1.2 self-references updated; R-15 in every residual-risk range; 100% AC↔test mapping |

---

## 2. B1 — Approval race

**State machine (§1.5).** Seven states: `PENDING`, `GRANTED`, `CONSUMED`, `EXPIRED`, `DENIED`,
`REVOKED`, `SUPERSEDED`. Only nine transitions are allowed (table in §1.5). `CONSUMED`, `EXPIRED`,
`DENIED`, `REVOKED`, `SUPERSEDED` are terminal and immutable. A terminal approval is never revived,
re-bound, or reused; a new authorization always gets a new `approval_ref`.

**Write-once binding.** The approval row carries `approval_ref`, `command_id`, `device_id`,
`daemon_id`, `task_id`, `tool_id`, `canonical_args_hash`, `intent_hash`, `issued_at`,
`expires_at`, lifecycle columns, and `decision_signature`. `task_id` was added to `CommandIntent`
so the approval tuple is fully covered by the device signature.

**Atomic single use.** Consumption is one compare-and-set inside the effect UoW:

`UPDATE approvals SET state='CONSUMED', ... WHERE approval_ref=? AND state='GRANTED' AND expires_at>? AND command_id=? AND device_id=? AND daemon_id=? AND task_id=? AND tool_id=? AND canonical_args_hash=? AND intent_hash=?`

Exactly one row must be affected; zero rows is a typed rejection. The effect commits in the same
UoW, so an approval cannot be consumed without its effect or vice versa.

**No context drift.** Bound fields are write-once. Changing command/tool/args/task/intent/expiry
moves the approval to `SUPERSEDED` and requires a new one. A `PENDING` approval with no matching
command after 60 s moves to `EXPIRED`; a late command cannot revive it.

## 3. B2 — Sequence gap

- Rejecting an expired queued intent returns `last_acked_seq` and **does not advance** the daemon
  watermark.
- **Signed tombstone (`SequenceSkip`)**: device-signed declaration of skipped sequences with reason
  and per-entry `intent_hash`/`expires_at`. The daemon verifies the signature, checks that the
  sequences are not applied and the entries are expired or beyond retention, then inserts immutable
  tombstones and advances the watermark in one UoW.
- **Authenticated resync**: `ResyncChallenge` → `ResyncAck`, bounded by `max_advance` (default 64)
  and `last_acked_seq`. Challenge nonces are single-use and consumed in the same UoW.
- **Unauthorized advancement impossible**: the watermark changes only via an applied intent, a
  signed tombstone, or a signed resync ack. The daemon never advances it unilaterally.
- **Deterministic failure**: after 3 attempts or 5 minutes, the device becomes `NEEDS_REPAIR`
  (`KF_ERR_DEVICE_NEEDS_REPAIR`) and must re-pair; the watermark is unchanged.

## 4. B3 — Nonce atomicity

- `session_nonces(device_id, nonce, issued_at, expires_at, consumed_at, consumed_by_uow)` with a
  unique key on `(device_id, nonce)`.
- Consumption is `UPDATE ... WHERE device_id=? AND nonce=? AND consumed_at IS NULL AND expires_at>?`.
  Exactly one row must be affected; otherwise `KF_ERR_NONCE_REPLAY`.
- The same UoW contains nonce consumption, sequence advance (or tombstone), idempotency record,
  approval consumption, effect, and audit (§8.4).
- **Concurrent replay:** two proofs with the same nonce race on the same row; SQLite serializes
  writers, exactly one commits, the loser performs no effect.
- TTL 60 s, retention 120 s; pruning never removes an unconsumed, unexpired nonce.

## 5. B4 — Consistency

- Stale self-references updated to v1.1.4 (non-goals heading, monorepo tree, §15 report-only,
  §16 milestone note, §19.1 baseline confirmation, §22.3 status).
- Historical references intentionally retained: `Supersedes`, review-record history, §22.4/§22.5
  changelog headings.
- `R-15` now appears in every residual-risk range and PM record (§19.6, §22.2, §23 #19).
- **Acceptance coverage:** all **124/124** `AC-*` criteria are referenced by at least one `T-*` test;
  new grouped suites T-INT-22…T-INT-32 and T-SEC-25…T-SEC-27 close the gaps. §14.8 makes 100%
  mapping a release gate.
- 83 test IDs are defined; 0 dangling test references; 0 dangling `§` references.

## 6. Preservation

| Item | Status |
|---|---|
| RFC 9266 `tls-exporter` fail-closed policy | Unchanged (§10.4.3, §10.4.6) |
| MCP revision-specific semantics | Unchanged (§9.1, §9.5, §9.6) |
| COR-06 Secret Vault / COR-07 Cloud Consent | Unchanged |
| INV-01…INV-10, TH-01…TH-26, TB-1…TB-6 | Preserved (TH-17/23–26 extended/added) |
| D-01…D-15, R-01…R-15 | Preserved |
| Module status | 100% `PLANNED` |

## 7. Version bookkeeping

- Header: `v1.1.4-spec`; supersedes `v1.1.3-spec` (and v1.1.2, v1.1.1, v1.1.0).
- Patch line: `v1.1.4 — GPT-6 security review corrections B1–B4; see §22.6`.
- Review state: `REQUEST_CHANGES` / `PENDING`; `PATCH_READY_FOR_GPT6_REVIEW`; **M0 OPEN**.
- No GPT-6 approval is claimed. No test was executed.
