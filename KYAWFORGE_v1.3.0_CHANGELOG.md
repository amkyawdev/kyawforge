# KyawForge v1.3.0-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.9-spec.md` (commit `f4b7c76`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.0-spec.md`
**Trigger:** GPT-6 review of v1.2.9 — three findings (clock-regression direction, `gate_commits` under partial telemetry, A3 classification)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Scope:** Documentation only. No implementation, build, CI run, runtime validation, benchmark, crash injection, or product test was performed.

---

## 1. Findings and corrections

| # | Finding | Correction | Sections |
|---|---|---|---|
| 1 | R-26 claimed a backward wall-clock step makes leases "expire sooner … safe direction" | Reversed and made fail-closed: a smaller `:now` makes a fixed expiry appear **later**; gate CAS is suspended until the clock is safe | §9.1.1 (rule 8), §15.6, §21, §22.22 |
| 2 | `gate_commits` was nulled whenever telemetry was partial, despite being DB-derived | Per-`(admission, epoch)` DB derivation with per-metric `coverage`; optional telemetry partiality cannot null `gate_commits` | §9.1.2, §18, §21, §22.22 |
| 3 | A3 called `invocation_attempts ≤ gate_commits ≤ 1` "authoritative" although invocation counts are best-effort telemetry | Invariants reclassified D1–D3 (DB), P1 (protocol rule), T1–T3 (telemetry-observed) | §9.1.3, §9.1.2, §22.22 |

---

## 2. R-26 — correct clock-regression semantics

| Clock event | Effect on a fixed `claim_lease_expires_at` | Safety reading |
|---|---|---|
| `:now` moves **backward** | Apparent remaining lease **grows**; the lease can look live **longer** | **Hazard** — must fail closed |
| `:now` moves **forward** | Apparent remaining lease shrinks; the lease expires earlier than real time | Conservative (may cost liveness) |

Normative rule 8 (§9.1.1):

- Lease columns store absolute wall-clock epoch ms, so lease comparisons always use the wall clock.
- A DB-wide `now_high_water` is persisted with the authoritative admission/audit write. Each new `:now` is
  compared against it, and wall deltas are compared against monotonic deltas between consecutive samples.
- If a regression is observed **or cannot be ruled out** (no monotonic source, missing high-water after a
  restore, unreadable metadata): **no gate CAS is attempted for any admission** until the wall clock is
  proven stable and `:now ≥ now_high_water`. Such attempts affect zero rows and are reported as rejected
  with cause `CLOCK_UNSAFE`, never retried as transient.
- Completion is unaffected (token/epoch, not time); reclaims simply happen later (liveness cost, never an
  authorization extension).
- A monotonic process clock is **never** compared with persisted lease timestamps: it is per-process,
  resets across restarts, and has no sound mapping to stored epochs. It measures durations only.

Guard selection is unchanged in status: the 250 ms value remains an unvalidated candidate default, and
**TBD-32 stays OPEN** pending measured `t_guard = P − S` evidence and PM ratification.

## 3. R-30 — `gate_commits` source of truth and per-metric coverage

- `gate_commits` is **DB-derived per `(admission, claim_epoch)`**: `1` iff `dispatch_started_at IS NOT NULL`;
  `0` iff the row is present with `dispatch_started_at IS NULL` and the epoch is terminal/closed (an open
  epoch yields a provisional 0 flagged non-final); `null` only when the row evidence is unavailable —
  never substituted by 0.
- Worker-level attribution is authoritative only for the row's **current** epoch; for superseded epochs the
  worker is `UNKNOWN` (coverage `PARTIAL`) unless telemetry corroborates. `Σ_w gate_commits ≤ 1` per
  admission remains DB-checkable from the single `dispatch_started_at` field.
- `gate_attempts` is telemetry-only and never conflated with `gate_commits`.
- Each metric has its own `coverage` entry (`COMPLETE` / `PARTIAL` / `UNAVAILABLE`); report-level `partial`
  is derived from those entries. Rules R9/R10 forbid nulling `gate_commits` because another metric is
  partial, and forbid replacing a missing row with telemetry counts.

## 4. R-30 — invariant classification

| Class | IDs | Meaning |
|---|---|---|
| DB-authoritative | D1, D2, D3 | Single `dispatch_started_at` per admission ⇒ `Σ_w gate_commits ≤ 1`; completion needs current token/epoch; `DISPATCHED` never returns to `CLAIMED` (no second commit) |
| Protocol rule | P1 | An invocation may begin only after that worker's durable gate commit, at most one attempt per `(worker, admission, epoch)`; enforced by control flow + gate, **evidence is telemetry** |
| Telemetry-observed | T1, T2, T3 | `count(INVOCATION_START) ≤ count(GATE_COMMIT) ≤ 1`; orphan-event findings; only on complete windows, else `NOT_EVALUATED` |

Missing invocation telemetry ⇒ `invocation_attempts = null`, coverage `PARTIAL`, T1 `NOT_EVALUATED`; the
window is **not** claimed to have empirically verified the inequality, while P1 continues to hold
normatively. No best-effort telemetry is described as authoritative.

## 5. Preserved (verified)

C9.3 glossary and equations, A–G values, W1/W2 separation, stale-worker attempted-CAS wording, V128–V134,
AC-mcp-113/114, T-INT-99/100, T-SEC-80, C8-A.3, C8-A.4, C8-B, C7, C6, C9. No counter meaning, equation,
vector, AC, test or error code changed; fail-closed semantics not weakened; no exactly-once external effect
claim.

## 6. Document integrity

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,833 logical lines**, **409,578 bytes**.
- Totals unchanged: **317 ACs**, **317/317 mapped**, **240 tests**, **224 AC-linked + 16 non-AC**,
  0 duplicate/undefined/orphaned; 131 `KF_ERR_*`; TH-57; R-01…R-30; 6 diagrams.

## 7. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions 21–25 pending.
No TBD closed, no benchmark or operational evidence claimed, no PM/GPT-6 approval, no M0 closure, no M1
authorization.
