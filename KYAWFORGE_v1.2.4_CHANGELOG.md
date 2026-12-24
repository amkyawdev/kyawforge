# KyawForge v1.2.4-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.3-spec.md` (commit `3cdd20a`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.4-spec.md`
**Trigger:** GPT-6 audit of v1.2.3 → C9 (contradictory handler-invocation guarantee after the durable dispatch gate)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, assets, or M1 work. No product test was run.

---

## 1. Finding and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C9** Gate success said "invoke the handler exactly once"; crash window 5 / V89 allow zero invocations | §9.1.1, §9.7, §13.4, §14.2–§14.3, §18, §21, §22.16 | Gate commit authorizes at most one invocation attempt; three counters separated; every contradictory invocation phrase corrected |
| Regression | §8.13, §9.1, §13.4, §19, §22.16 | C1–C8 re-audited; C8-A.3/A.4 and C8-B preserved |

No historical artifact (v1.1.0 … v1.2.3) was modified or deleted. The four v1.2.4 files are new.

---

## 2. C9 — the contradiction

The v1.2.3 gate table said a successful commit means "invoke the handler **exactly once**". Crash
window 5 (and V89) says a crash after the `DISPATCHED` commit and before the call leaves `UNKNOWN`
with **no** automatic retry — i.e. **zero** invocations. Both could not be true.

### 2.1 Corrected semantic model (§9.1.1, rules A–H)

| Rule | Binding statement |
|---|---|
| A | A successful gate commit authorizes **at most one** handler invocation attempt and does **not** guarantee that one occurs. |
| B | After the commit the worker may begin one attempt; it must not begin a second for that admission/`claim_epoch`. |
| C | Crash after the commit, before the call → `DISPATCHED`, **zero** attempts → `UNKNOWN`, no retry. |
| D | Crash during the handler, or after the effect before completion → `UNKNOWN`, **one** attempt, no retry; reconcile with the immutable `effect_idempotency_key` and target observability. |
| E | Three quantities are counted separately and never equated: **gate commits**, **invocation attempts begun**, **externally completed effects**. |
| F | Ordering unchanged: durable `DISPATCHED` commit → invocation outside any transaction → durable completion; no retry after `DISPATCHED`. |
| G | The guarantee is **at-most-once handler invocation attempt**; nothing implies at-least-once, guaranteed execution, or exactly-once processing. |
| H | A gate commit is not proof of an invocation; an attempt is not proof of an effect. |

| Quantity | Bound |
|---|---|
| `gate_commits` | ≤ 1 per admission/`claim_epoch` |
| `invocation_attempts` | ≤ 1 per admission/`claim_epoch`; may be 0 after a crash |
| `external_effects` | No database bound; `UNKNOWN` unless the target can prove or disprove |

### 2.2 What enforces "no second invocation"

1. **Durable state:** no path returns `DISPATCHED` to `CLAIMED`; recovery only moves an expired
   `DISPATCHED` row to `UNKNOWN` and never requeues it, so repeated scans and concurrent recovery
   workers cannot re-invoke.
2. **Process-local control flow:** the worker that committed the gate makes at most one call in one
   linear code path.

**Stated limitation:** a database cannot atomically guarantee a handler call across a process crash.
The design prefers a possible zero invocation with `UNKNOWN` over a duplicate effect, and reconciles
the zero-invocation case instead of recording success.

### 2.3 Documents and tables updated together

- Gate outcome table: success row now authorizes an attempt; no "exactly once".
- Mutual-exclusion paragraph: "at most one gate commit and at most one invocation **attempt**"; gate
  count is never used as an invocation or effect count.
- Crash-window table: new column **"gate commits → invocation attempts"** (1 → 0 or 1; 1 → 0 for a
  kill before the call), plus row 11 for the zero-invocation kill.
- State machine: `DISPATCHED` means "authorized to attempt once", not "invoked" or "effect performed".
- Recovery startup algorithm: no requeue of `DISPATCHED`; no re-invocation.
- Commit ordering: the attempt may never begin; that is `UNKNOWN`, not a retry.
- V89 and V120 corrected; V121–V127 added for the seven required cases.
- AC-mcp-100 rewritten; AC-mcp-105…112 added; AC-exec-02 tightened to "at most one dispatch attempt".
- Wording audit: `AC-bridge-09` no longer says "exactly once" (now "stored result without
  re-execution"); V97/V118 no longer say "handler once". Remaining "exactly once" statements are
  database-scoped (state transitions, approval consumption) and explicitly labelled as such.

---

## 3. New IDs (nothing reused or renumbered)

AC-mcp-105…112, T-INT-94…97, T-SEC-79, V121…V127, TH-56, R-28.

---

## 4. Regression C1–C8

| Finding | Result |
|---|---|
| C1 | TH-34 DB-only; TH-36 external residual; TH-56 added without weakening either |
| C2 | Restart order/precedence/CAS unchanged |
| C3 | MCP normative text vs KyawForge local notification-extension policy still separated |
| C4 | Single error-precedence order unchanged |
| C5 | References and counts recomputed; 0 duplicate, 0 undefined, 0 unmapped |
| C6 | Mandatory validation and audit-before-dispatch fail-closed behaviour unchanged |
| C7 | Header/`_meta` consistency matrix unchanged |
| C8-A.3 | Live-lease dispatch gate, `BEGIN IMMEDIATE`, `:now` after lock, zero-row stop, expired lease cannot be renewed — preserved |
| C8-A.4 | V93 retry: fresh `claim_token`, `claim_epoch+1`, same immutable `effect_idempotency_key`/`admission_id` — preserved |
| C8-B | Atomic database-enforced dedup, 5-minute window, duplicate 202/no second dispatch, pruning — preserved |
| Non-claims | No exactly-once external effect; database fencing cannot stop a running stale worker; no exactly-once handler invocation |

---

## 5. Document integrity

- Counting method: UTF-8 decode → CRLF/CR → LF → `len(splitlines())` (a trailing LF adds no line);
  bytes are raw UTF-8.
- Spec: **5,203 logical lines**, **350,676 bytes**.
- Totals: **315 ACs**, **236 tests**, 315/315 mapped, 0 duplicate definitions, 0 undefined test
  references, 0 AC references without a definition; 131 error codes; TH-01…TH-56; R-01…R-28; 6 diagrams.
- Pre-existing vector gap V71–V82 preserved; no ID reassigned.

---

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`.
v1.2.3 remains `REQUEST_CHANGES` (C9); it is not retroactively approved. No approval, no M0 closure,
no M1 authorization is claimed. No implementation, build, or product test was performed.
