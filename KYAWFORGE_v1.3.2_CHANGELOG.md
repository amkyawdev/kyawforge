# KyawForge v1.3.2-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.1-spec.md` (commit `8d8fe87`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.2-spec.md`
**Trigger:** Independent review of v1.3.1 — R‑26 clock continuity: persisted high‑water cannot detect a rollback above it
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, runtime validation, benchmark, crash injection, or product test was performed.

---

## 1. The blocker, analysed rather than patched

**The review scenario is possible.** Under the v1.3.1 contract the high‑water value advances only when a write
transaction that samples `:now` commits. Therefore:

| Step | State |
|---|---|
| 1 | last committed transaction persisted `now_high_water = 10:00` |
| 2 | wall time advances to 10:05; the worker is idle or stopped — **no** commit, so the persisted value stays 10:00 |
| 3 | wall time moves backward to 10:03 |
| 4 | the worker restarts; `10:03 ≥ 10:00` passes |
| 5 | a lease created at 10:00 with expiry 10:04 still looks **live**, although ~5 minutes of real time passed |

Nothing in the database records wall time between the last commit and the rollback, so step 4 cannot be
distinguished from a correct 10:03. **v1.3.1's wording implied general detection; that implication was wrong
and is withdrawn.**

## 2. What was changed (v1.3.2)

| # | Change | Sections |
|---|---|---|
| 1 | §9.1.4 states three claims with proofs and limits: **C1** within‑run backward step (provable via Δwall/Δmonotonic), **C2** rollback below the last committed `:now` (provable), and **C3** idle‑window rollback at/above the high‑water (**not provable — documented as undetectable**), with the 10:00 → 10:05 → 10:03 walkthrough | §9.1.1 rule 8, §9.1.4 |
| 2 | **Run‑scoped lease rule**: at DB‑worker start, before any claim or gate CAS, invalidate every pre‑restart claim (`CLAIMED` → reclaim only for idempotent contracts, else `UNKNOWN`; `DISPATCHED` → `UNKNOWN`), then rebaseline `now_high_water` + `rebaseline_count` in the same transaction, audited | §9.1.4, crash rows 2–3, startup algorithm, §21 |
| 3 | **Recovery is a restart**, not a privileged command; no manual rebaseline path exists or is authorised | §9.1.4, §23.6 |
| 4 | Coverage for the new rule: **AC‑mcp‑115**, **AC‑mcp‑116**, **T‑INT‑101**, **T‑INT‑102**, **V135**, **V136** | §9.7, §14.2, §14.8 |
| 5 | **R‑31** rewritten to name the undetectable idle‑window rollback and its mitigation; status stays OPEN | §18 |

## 3. Why the safety argument now closes (and what it costs)

- The DB worker is the single writer and single process (§8.1), so every live claim visible at startup is by
  definition pre‑restart. Removing all of them **before** the baseline moves means no lease can predate the
  baseline, so no rollback — detected or not — can resurrect one.
- No trusted time source is required for this. Elapsed downtime remains **unknown** and is not needed for safety.
- **Cost:** a restart abandons in‑flight claims. Undispatched claims are re‑eligible only for idempotent targets;
  dispatched work becomes `UNKNOWN` and needs reconciliation. This is a liveness cost, and the PM must ratify it
  (§23.6).

## 4. What remains unknowable (stated, not solved)

- True elapsed downtime.
- Whether an external effect ran during downtime (always `UNKNOWN`; reconcile).
- Whether a rollback happened inside an idle window (C3) — undetectable from persisted state.

## 5. External trust assumption for the alternative

Preserving leases across a restart would require an independent trusted time source (authenticated time, or a
hardware monotonic counter with a formally sound persistence mapping). The baseline has neither; that is
§23.6 option (b), a new dependency, not an available capability.

## 6. Preserved

C9.3 glossary/equations, A–G values, W1/W2, stale‑worker attempted‑CAS wording, V128–V134, AC‑mcp‑113/114,
T‑INT‑99/100, T‑SEC‑80, C8‑A.3, C8‑A.4, C8‑B, C7, C6, C9; R‑30 metric semantics (DB‑derived `gate_commits`,
per‑metric coverage, telemetry‑only `gate_attempts`, `invocation_attempts` null when unobserved, D1–D3 / P1 /
T1–T3); PM Decision 20 wording; §19.6 risk record.

## 7. Document integrity

- Method: UTF‑8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF‑8.
- Spec: **6,033 logical lines**, **428,045 bytes**.
- Counts (verified from the full source, changed only because the new rule required coverage):
  **319 ACs** (317 + AC‑mcp‑115/116), **319/319 mapped**, **242 tests** (240 + T‑INT‑101/102),
  **226 AC‑linked + 16 non‑AC**, 0 duplicate/undefined/orphaned; 131 `KF_ERR_*`; TH‑57; **R‑01…R‑31**; 6 diagrams.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
No TBD closed (TBD‑32/34/35/36/37 OPEN); PM decisions 21–26 `PM_DECISION_REQUIRED`; no risk accepted; no
approval, M0 closure or M1 authorisation claimed.
