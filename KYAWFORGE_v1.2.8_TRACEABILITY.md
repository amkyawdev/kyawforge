# KyawForge v1.2.8-spec — Traceability (decision-readiness package)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.8-spec.md` (base `9218f08`, v1.2.7-spec)
**Trigger:** PM task `0ac008e0…` — remaining M0 risk resolution / decision package
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Evidence:** documentation checks only. **No test, build, runtime, crash-injection or product test ran.**

---

## 1. Risk/TBD → section → decision → status

| Item | Spec location | What v1.2.8 adds | Decision | Status |
|---|---|---|---|---|
| R-26 / TBD-32 | §9.1.1 (guard rules), §15.6 (protocol), §21 (default marked unvalidated) | Guard model, 3 derivations, bounds, fail-closed rules, measurement protocol | §23.1 (decision 21) | **PM_DECISION_REQUIRED** — TBD-32 OPEN |
| R-28 / TBD-34 | §9.1.2 (report schema), §21 | `kf.invocation_accounting/v1`, partial/null rules, redaction, retention | §23.2 (decision 22) | **PM_DECISION_REQUIRED** — TBD-34 OPEN |
| R-29 / TBD-35 | §14.10 (checker contract), §21 | `kf.test_classification/v1`, 11 `KF_CHK_*` codes, 7 fixtures, 10 cases | §23.3 (decision 23) | **PM_DECISION_REQUIRED** — TBD-35 OPEN |
| R-30 / TBD-36 | §9.1.3 (event schema), §21 | `kf.counter_event/v1`, events, ordering, gaps, invariants I1–I6 | §23.4 (decision 24) | **PM_DECISION_REQUIRED** — TBD-36 OPEN |
| R-23 / R-25 dependency | §23.4 (dependency check) | Guard → reclaim rate → R-23/R-25 exposure; TBD-31 prerequisite | within §23.1/§23.4 | Noted; no new decision |

## 2. Decision records — required elements present

| Decision | Question | ≥2 options | Recommendation | Trade-offs / failure modes | Evidence gate | Status |
|---|---|---|---|---|---|---|
| 21 lease guard | yes | (a) measured p99.9+margin, (b) static `lease_ms/8`, (c) adaptive | (a) with (b) interim | too small → R-26; too large → reclaims, R-23/R-25 exposure; over-cap must refuse | §15.6 per platform + clock-step + reclaim rate + PM profile table | PM_DECISION_REQUIRED |
| 22 accounting report | yes | (a) DB-derived, (b) telemetry-first | (a) | (b) can contradict the DB; (a) limited by retention; `partial` misuse | field review + redaction plan + retention alignment | PM_DECISION_REQUIRED |
| 23 classification checker | yes | (a) spec-derived manifest, (b) independent manifest, (c) docs-only | (a) | (b) second truth; (a) extractor drift; (c) repeats v1.2.4 finding | determinism + fixtures + CHK-01…10 results | PM_DECISION_REQUIRED |
| 24 counter telemetry | yes | (a) append-only stream, (b) derive from rows, (c) stream authoritative | (a) with (b) fallback | (b) cannot see attempts; (c) gap looks like inactivity; on-path outage | glossary mapping + I1–I6 fixtures + gap drill + clock steps | PM_DECISION_REQUIRED |

## 3. Non-regression anchors (verified in the committed text)

| Anchor | Status |
|---|---|
| C9.3 counter glossary and 6 equations | Present, unchanged |
| A–G crash rows and values (0→0, 0→0, 1→1, 0→0, 1→1, 1→1, 1→0, 0→0) | Present, unchanged |
| W1/W2 separation; stale-worker `0 → 0` wording ("attempts … zero rows … no gate commit") | Present, unchanged |
| V128–V134 | Present, unchanged |
| AC-mcp-113 / AC-mcp-114 | Present, unchanged |
| T-INT-99 / T-INT-100 / T-SEC-80 | Present, unchanged |
| C8-A.3 live-lease CAS, `:now` after lock | Present |
| C8-A.4 fresh token + epoch, immutable effect key | Present |
| C8-B dedup, C7 matrix, C6 fail-closed | Present |
| C9 at-most-once handler invocation attempt | Present |

## 4. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.8-spec.md` | **5,653** | **391,373** |
| `KYAWFORGE_v1.2.8_CHANGELOG.md` | **102** | **6,185** |
| `KYAWFORGE_v1.2.8_TRACEABILITY.md` | **105** | **6,570** |
| `KYAWFORGE_v1.2.8_RISKS.md` | **148** | **9,819** |

| Metric | v1.2.7 | v1.2.8 |
|---|---|---|
| ACs | 317 | **317** |
| ACs mapped | 317/317 | **317/317** |
| Tests defined / referenced | 240 / 240 | **240 / 240** |
| AC-linked | 224 | **224** |
| NON-AC | 16 | **16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` codes | 131 | **131** (unchanged; `KF_CHK_*` are checker codes) |
| Threats / risks | TH-57 / R-30 | **TH-57 / R-30** |
| Vectors | V1–V134 (gap V71–V82) | **V1–V134 (gap V71–V82)** |
| Diagrams | 6 | **6** |

**Counting method:** UTF-8 decode → CRLF/CR → LF → `len(splitlines())` (trailing LF adds no line);
bytes = raw UTF-8. The same script reproduces v1.2.2 (4,946 / 320,173) through v1.2.7
(5,320 / 366,813).

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.8; M0 OPEN; M1 ON HOLD; PM decisions pending | PASS |
| Four items each have a question, ≥2 options, recommendation, trade-offs, evidence gate, status | PASS |
| No TBD-32/34/35/36 marked closed or resolved | PASS |
| 250 ms labelled unvalidated candidate default | PASS |
| No benchmark result claimed; protocol only | PASS |
| Schemas marked PROPOSED / unimplemented | PASS |
| Report schema forbids inferring invocation from commit or effect from invocation | PASS |
| Checker codes are `KF_CHK_*`, not `KF_ERR_*` | PASS |
| Telemetry schema keeps `invocation_attempts ≤ gate_commits ≤ 1` and `Σ_w gate_commits ≤ 1` | PASS |
| Telemetry off the authorization durability path; audit-before-dispatch unchanged | PASS |
| C9.3 glossary, A–G values, W1/W2 separation, V128–V134 preserved | PASS |
| AC/test/vector/error-code counts unchanged | PASS |
| Sections, fences, tables, headings; cross-references resolve | PASS |
| Companion documents agree with the full spec | PASS |

**Total: 82 / 82 documentation checks passed.**

## 6. Checks NOT run

- No lease-latency benchmark, contention run, clock-step test, or crash injection.
- No telemetry, reporting, checker or CI implementation; no CI job exists.
- No lint, type check, build, dependency install (no code exists).
- No PM or GPT-6 approval, M0 closure, or M1 authorization.

## 7. Unresolved items (all deliberately open)

1. TBD-32 — guard value and per-platform profile (evidence: §15.6 runs).
2. TBD-34 — accounting report schema adoption, retention and key-handling rule.
3. TBD-35 — classifier adoption, severity mapping and gating point.
4. TBD-36 — telemetry schema adoption and degraded-mode policy.
5. TBD-31 — per-target idempotency survey, prerequisite for reclaim tuning.
6. R-23 / R-25 accept-or-mitigate decisions remain with the PM (unchanged).
