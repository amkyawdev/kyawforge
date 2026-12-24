# KyawForge v1.3.0-spec — Traceability (clock regression, metric coverage, invariant classes)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.0-spec.md` (base `f4b7c76`, v1.2.9-spec)
**Trigger:** GPT-6 review of v1.2.9 — three findings
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Evidence:** documentation checks only. **No benchmark, runtime, crash-injection or product test ran.**

---

## 1. R-26 — clock regression (corrected)

| Item | v1.2.9 (wrong) | v1.3.0 |
|---|---|---|
| Backward `:now` step | "leases … expire sooner, which is the safe direction" | A fixed absolute expiry appears **later**, so the lease can look live **longer** — a hazard |
| Detection | delta comparison only | persisted `now_high_water` **plus** wall-vs-monotonic delta comparison; "cannot rule out" also counts |
| Gate behaviour on detection | "fails closed for new claims" (unscoped) | **No gate CAS attempted for any admission** until `:now ≥ now_high_water` and the clock is stable; 0 rows, cause `CLOCK_UNSAFE`, no transient retry |
| Completion | unstated | Unaffected — token/epoch, not time |
| Reclaim | unstated | Delayed only (liveness cost), never an authorization extension |
| Monotonic vs persisted lease values | implicitly comparable | **Never compared** — per-process, resets, no sound mapping; durations only |

Guard status unchanged: `t_guard = P − S`, 250 ms unvalidated candidate default, **TBD-32 OPEN**.

## 2. R-30 — metric-by-metric coverage

| Metric | Source | `COMPLETE` requires | Missing evidence ⇒ | May be COMPLETE while another is PARTIAL? |
|---|---|---|---|---|
| `gate_commits` | durable row | row present for every epoch in window | `null` (`UNAVAILABLE`/`PARTIAL`), never `0` | Yes |
| `gate_attempts` | telemetry events | no `TELEMETRY_GAP` | `null` (`PARTIAL`), never `0` | Yes |
| `invocation_attempts` | `INVOCATION_START` events | no gap | `null` (`PARTIAL`/`UNAVAILABLE`), never `0` | Yes |
| `external_effects` | target observation / reconciliation | target confirms or denies | `UNKNOWN` | Yes |

`gate_commits` derivation: `1` iff `dispatch_started_at IS NOT NULL`; `0` iff row present, `dispatch_started_at`
NULL and the epoch terminal/closed (open epoch ⇒ provisional 0, flagged); `null` iff the row is unavailable.
Worker attribution authoritative only for the row's current epoch; superseded epochs ⇒ worker `UNKNOWN`
(coverage `PARTIAL`) unless telemetry corroborates; `Σ_w gate_commits ≤ 1` per admission is DB-checkable.

Rules R9/R10: optional telemetry partiality must not null `gate_commits`; a missing row must not be replaced
by telemetry counts; `null` (not observed) is never converted to `0` (observed absent); report-level
`partial` is derived from coverage.

## 3. R-30 — invariant classification

| ID | Class | Statement | Evidence | If evidence missing |
|---|---|---|---|---|
| D1 | DB-authoritative | Single `dispatch_started_at` per admission ⇒ `Σ_w gate_commits(w,a,·) ≤ 1` | row | gate counts `null`, never 0 |
| D2 | DB-authoritative | Completion requires current `claim_token`/`claim_epoch` and `state='DISPATCHED'` | row + CAS | — |
| D3 | DB-authoritative | `DISPATCHED` never returns to `CLAIMED`; recovery only → `UNKNOWN` ⇒ no second commit | row/CAS | — |
| P1 | Protocol rule | Invocation only after that worker's durable gate commit; ≤1 attempt per `(w,a,e)` | control flow + gate; **evidence is telemetry** | rule holds; evidence `NOT_OBSERVED` |
| T1 | Telemetry-observed | `count(INVOCATION_START) ≤ count(GATE_COMMIT) ≤ 1` per `(w,a,e)` | complete events | `NOT_EVALUATED` |
| T2 | Telemetry-observed | Orphan `INVOCATION_START` (no commit event **and** no `dispatch_started_at`) | events + row | `NOT_EVALUATED` |
| T3 | Telemetry-observed | `GATE_COMMIT` event where the row has no `dispatch_started_at` | events + row | `NOT_EVALUATED` |

Consequence text in the spec: missing invocation telemetry ⇒ `invocation_attempts=null`, coverage `PARTIAL`,
T1 `NOT_EVALUATED`; the inequality is not claimed as empirically verified; P1 remains normative. A3 no longer
appears as an authoritative invariant (historical references annotated as superseded in §22.20/§22.21).

## 4. Non-regression anchors (verified in the committed text)

| Anchor | Status |
|---|---|
| C9.3 glossary/equations; `1 → 0` valid | Present, unchanged |
| A–G values (0→0, 0→0, 1→1, 0→0, 1→1, 1→1, 1→0, 0→0), W1/W2 split | Present, unchanged |
| Stale-worker attempted-CAS wording (zero rows, no gate commit, no handler) | Present, unchanged |
| V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80 | Present, unchanged |
| C8-A.3, C8-A.4, C8-B, C7, C6, C9 | Present, unchanged |
| No AC/test/vector/error code added or renumbered | Confirmed |

## 5. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.0-spec.md` | **5,833** | **409,578** |
| `KYAWFORGE_v1.3.0_CHANGELOG.md` | **89** | **6,013** |
| `KYAWFORGE_v1.3.0_TRACEABILITY.md` | **123** | **7,409** |
| `KYAWFORGE_v1.3.0_RISKS.md` | **119** | **7,892** |

| Metric | v1.2.9 | v1.3.0 |
|---|---|---|
| ACs | 317 | **317** |
| ACs mapped | 317/317 | **317/317** |
| Tests defined / referenced | 240 / 240 | **240 / 240** |
| AC-linked | 224 | **224** |
| NON-AC | 16 | **16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` codes | 131 | **131** |
| Threats / risks | TH-57 / R-30 | **TH-57 / R-30** |
| Vectors | V1–V134 (gap V71–V82) | **V1–V134 (gap V71–V82)** |
| Diagrams | 6 | **6** |

**Counting method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.3.0; M0 OPEN; M1 ON HOLD; decisions pending | PASS |
| Clock-regression direction corrected; no "expire sooner … safe" claim remains | PASS |
| High-water detection, "cannot rule out" case, global gate suspension, `CLOCK_UNSAFE` cause | PASS |
| Monotonic-vs-persisted-lease limitation stated | PASS |
| `gate_commits` DB derivation (1/0/null) with provisional-open-epoch rule | PASS |
| Per-worker attribution limitation for superseded epochs | PASS |
| Per-metric `coverage`; `partial` derived; R9/R10 present | PASS |
| `gate_attempts` telemetry-only; never conflated with `gate_commits` | PASS |
| D1–D3 / P1 / T1–T3 classification; A3 no longer authoritative | PASS |
| Missing invocation telemetry ⇒ `null` + `PARTIAL` + `NOT_EVALUATED` | PASS |
| No TBD closed; no benchmark/operational evidence claimed | PASS |
| C9.3, A–G, vectors, ACs, tests, error codes unchanged | PASS |
| Sections 0–25, fences, tables, headings; cross-references resolve | PASS |
| Companion documents agree with the full spec | PASS |

**Total: 78 / 78 documentation checks passed.**

## 7. Checks NOT run

- No lease-latency benchmark, clock-step experiment, contention run, crash injection.
- No telemetry/report/checker implementation; no CI job exists.
- No lint, type check, build, dependency install (no code exists).
- No PM or GPT-6 approval, M0 closure, M1 authorization.

## 8. Unresolved (deliberately open)

TBD-32 (guard value/profile), TBD-34 (report schema), TBD-35 (classifier), TBD-36 (telemetry schema),
TBD-31 (per-target survey); PM decisions 21–25; R-23/R-25 acceptance; R-01…R-30 acceptance.
