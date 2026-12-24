# KyawForge v1.2.8-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.7-spec.md` (commit `9218f08`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.8-spec.md`
**Trigger:** PM task `0ac008e0…` — remaining M0 risk resolution / decision package (R-26, R-28, R-29, R-30)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Scope:** Documentation only. No implementation, build, dependency installation, CI run, runtime validation, crash injection, or product test was performed.

---

## 1. What this revision does — and does not do

| Does | Does not |
|---|---|
| Specifies the four outstanding areas precisely enough for a PM decision | Close TBD-32, TBD-34, TBD-35, or TBD-36 |
| Adds three proposed, versioned schemas and one measurement protocol | Adopt any schema or select a guard value |
| Adds 4 PM decision records with options, recommendation, trade-offs and evidence gates | Accept any risk on the PM's behalf |
| Preserves all C9.3 / C1–C9.2 content verbatim | Change any AC, test, vector, counter value or error code |

**No TBD is closed, no risk is accepted, no approval is claimed.**

---

## 2. R-26 / TBD-32 — lease-guard timing (§9.1.1, §15.6, §23.1)

- The timing model is restated: wall-clock `:now` read once inside `BEGIN IMMEDIATE`, guard requires
  `claim_lease_expires_at > :now + guard`, so the guard covers the read→COMMIT interval.
- The 250 ms value in §21 is explicitly labelled an **unvalidated candidate default**.
- Three derivations presented, none selected: (M1) measured p99.9 + margin, (M2) static `lease_ms/8`,
  (M3) bounded adaptive.
- Fail-closed rules that hold for any choice: `0 ≤ guard ≤ lease_ms/4`; out-of-range config rejected
  (`KF_ERR_MCP_CONFIG`); missing platform profile → static fallback + `UNVERIFIED`; over-cap need →
  refuse rather than silently raise.
- Measurement protocol (§15.6): `t_lock`, `t_decision`, `t_commit`, `t_total`; ≥10,000 nominal and
  ≥1,000 contended gate commits per platform; p50/p90/p99/p99.9/max; platforms and SQLite profile;
  clock-step invalidation; acceptance conditions.
- **TBD-32 stays OPEN**; decision question, options, recommendation and evidence gate in §23.1.

## 3. R-28 / TBD-34 — invocation-accounting report (§9.1.2, §23.2)

Proposed `kf.invocation_accounting/v1` records, per worker/admission/epoch: `gate_attempts`,
`gate_commits`, `invocation_attempts`, `external_effects` (`NONE_OBSERVED`/`COMPLETED`/
`REJECTED_DUPLICATE`/`FAILED_DEFINITE`/`UNKNOWN`), `reconciliation_state`, `partial`,
`missing_sources`, `effect_key_hash`, `record_hash`.

Rules that prevent the two forbidden inferences: an invocation is counted only from an
`INVOCATION_START` event; an effect is `COMPLETED` only on target confirmation; `partial=true` forces
`null` instead of `0` so missing telemetry is never reported as inactivity. Redaction excludes raw
keys, payloads, tokens and paths; retention follows the 90-day admission window.
**TBD-34 stays OPEN**; decision in §23.2.

## 4. R-29 / TBD-35 — test-classification checker (§14.10, §23.3)

Proposed `kf.test_classification/v1` manifest plus a deterministic checker with 11 fatal codes
(`KF_CHK_DUPLICATE`, `_UNDEFINED`, `_ORPHAN`, `_BOTH`, `_NEITHER`, `_AC_UNMAPPED`, `_AC_UNDEFINED`,
`_DUP_AC_ROW`, `_NONAC_EVIDENCE`, `_NONAC_CLASS`, `_MANIFEST_DRIFT`), 7 fixtures (`FX-COV-01…07`) and
10 checker acceptance cases (`CHK-01…10`), all as specifications only. `KF_CHK_*` are checker codes,
not `KF_ERR_*` runtime classes, so the §20 taxonomy is unchanged.
**TBD-35 stays OPEN**; decision in §23.3.

## 5. R-30 / TBD-36 — counter telemetry schema (§9.1.3, §23.4)

Proposed `kf.counter_event/v1` event stream distinguishing `GATE_ATTEMPT` (before the CAS),
`GATE_COMMIT` (only on 1 affected row), `GATE_REJECTED` (0 rows, with cause), `INVOCATION_START`
(requires `gate_event_id`), `COMPLETION_RECORDED`, `OUTCOME_UNKNOWN`, `RECONCILED`. Carries
`cas_affected_rows`, monotonic `seq` per admission/epoch, dedup key, optional hash chain, redaction
class, and a diagnostic-only `at`.

Invariants I1–I6 restate and enforce `invocation_attempts ≤ gate_commits ≤ 1` and
`Σ_w gate_commits ≤ 1`. Telemetry is explicitly off the authorization durability path: a telemetry
write failure never blocks or rolls back an authorization; gaps are marked, and the audit-before-
dispatch fail-closed rule is unchanged.
**TBD-36 stays OPEN**; decision in §23.4.

## 6. Dependency check — R-23 / R-25 (§23.4)

A larger guard shortens the usable claim window → more expiries → more reclaims. Reclaims are allowed
only for `TARGET_ENFORCED_IDEMPOTENT` targets, so every reclaim raises R-23 (stale worker duplication)
and R-25 (target ignores the effect key) exposure. Consequences: the §15.6 runs must report the reclaim
rate; §9.1.2/§9.1.3 must keep `external_effects` distinct from `invocation_attempts`; TBD-31 remains a
prerequisite for reclaim tuning. No other section introduces a new dependency.

## 7. Preserved (unchanged)

C9.3 counter glossary, equations (`invocation_attempts ≤ gate_commits ≤ 1`, `Σ_w gate_commits ≤ 1`,
`1 → 0` valid), 14-row A–G crash table with W1/W2 separation and all `0 → 0` stale-worker rows,
V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80, C8-A.3 live-lease CAS, C8-A.4 token rotation,
C8-B dedup, C7 header/`_meta`, C6 fail-closed, C9 at-most-once handler invocation attempt.

## 8. Document integrity

- Method: UTF-8 decode → CRLF/CR → LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,653 logical lines**, **391,373 bytes**.
- Totals unchanged: **317 ACs**, **317/317 mapped**, **240 tests**, **224 AC-linked + 16 non-AC**,
  0 duplicate/undefined/orphaned; 131 `KF_ERR_*`; TH-01…TH-57; R-01…R-30; 6 diagrams.
- No AC, test, vector, error code, threat or risk ID added, removed or renumbered.

## 9. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions 21–24 pending.
v1.2.7 remains independently reviewed PASS for its C9.3 wording patch; that is review, not PM
approval. No PM or GPT-6 approval, M0 closure or M1 authorization is claimed.
