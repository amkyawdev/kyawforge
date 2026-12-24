# KyawForge v1.1.7-spec — B10–B13 (round 2) Traceability Matrix

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.7-spec.md`
**Audit:** GPT-6 audit of v1.1.6 → `REQUEST_CHANGES` (B10–B13, round 2)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation; no visual verification.**

---

## 1. Finding → section → AC → test

| Finding | Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|---|
| B10r2 | No claim SQLite commits/rolls back external effects | §7.2, §8.4, §8.13, §10.3 | AC-exec-11, AC-exec-24, AC-bridge-04 | T-INT-39, T-SEC-32, T-SEC-45 |
| B10r2 | DB boundary: authorize + execution + outbox + audit, commit before dispatch | §8.13 | AC-exec-10, AC-exec-15 | T-INT-39, T-SEC-35 |
| B10r2 | Crash windows before/during/after effect and during reconciliation | §8.13 | AC-exec-31 | T-INT-47, T-INT-48 |
| B10r2 | Stale worker race and effect-boundary fencing classes | §8.13 | AC-exec-24…29 | T-INT-49, T-SEC-45, T-SEC-46, T-UNIT-17 |
| B10r2 | Target-enforced duplicate token rejection | §8.13 | AC-exec-26 | T-INT-51 |
| B10r2 | Duplicate outbox delivery | §8.13 | AC-exec-30 | T-INT-50 |
| B10r2 | Reconciliation to terminal | §8.13 | AC-exec-32 | T-INT-52 |
| B10r2 | At-most-once, no exactly-once external claim | §8.13 | AC-exec-05, AC-exec-07 | T-SEC-33 |
| B11r2 | Separate approval/execution machines and namespaces | §1.5, §8.13 | AC-exec-16, AC-exec-23 | T-UNIT-15, T-SEC-38 |
| B11r2 | 60 s wait vs 5 min approval TTL | §8.13 | AC-exec-33, AC-exec-34, AC-exec-35 | T-INT-53, T-UNIT-18 |
| B11r2 | Late approval / after cancellation | §8.13 | AC-exec-36, AC-exec-42 | T-INT-54 |
| B11r2 | Restart, reconnect, expired intent | §8.13 | AC-exec-37, AC-exec-38 | T-INT-56 |
| B11r2 | Duplicate approval and context mismatch | §8.13 | AC-exec-39, AC-exec-40 | T-INT-55 |
| B11r2 | Reservation/consumption timing | §8.13 | AC-exec-41 | T-SEC-47 |
| B12r2 | Request vs notification header scope | §9.1 | AC-mcp-23, AC-mcp-24, AC-mcp-25 | T-SEC-48, T-UNIT-19 |
| B12r2 | Invalid `x-mcp-header` excluded from `tools/list` | §9.1 | AC-mcp-26 | T-SEC-49 |
| B12r2 | Precedence labelled local policy | §9.1 | AC-mcp-27 | T-SEC-51 |
| B12r2 | Malformed sentinel rejected | §9.1 | AC-mcp-28 | T-SEC-50 |
| B12r2 | Duplicate/undeclared `Mcp-Param` | §9.1 | AC-mcp-29 | T-SEC-29, T-SEC-50 |
| B12r2 | Vectors V1–V20 | §9.1 | AC-mcp-30 | T-COMPAT-12, T-SEC-51 |
| B13r2 | Measured token contrast | §24.5 | AC-ui-19 | T-A11Y-07 |
| B13r2 | Dual focus ring | §24.5 | AC-ui-20 | T-A11Y-07, T-A11Y-04 |
| B13r2 | PC/Android/CLI screen responsibilities | §24.2–24.4 | AC-ui-21, AC-ui-22, AC-ui-24 | T-UX-11, T-UX-12, T-UX-13 |
| B13r2 | Long Burmese and 200% scaling | §24.5, §24.9 | AC-ui-23 | T-A11Y-08 |
| B13r2 | Design-review gate | §24.13 | AC-ui-18 | T-UX-10 |

---

## 2. Counts (machine-verifiable)

| Metric | Value |
|---|---|
| `AC-*` criteria | **225** |
| Mapped to ≥1 `T-*` | **225 / 225 (100%)** |
| `T-*` IDs referenced | **167** |
| `T-*` IDs defined | **167** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **118** |
| Threat rows | **TH-01…TH-39** |
| Risks | **R-01…R-18** |
| Mermaid diagrams | **6** (2 flowcharts, 1 sequence, 3 state machines) |
| Sections | **0–25** |
| Spec lines | **4,274** |

Mapping method: every `AC-*` identifier is extracted from the document; every table row beginning
with `T-` contributes the `AC-*` identifiers it names; the set difference must be empty. Defined
tests are rows of the form `| T-… |`; the set of referenced tests must equal the set of defined
tests.

---

## 3. Checks run (documentation only)

| Check | Result |
|---|---|
| Version v1.1.7, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| No approval claim | PASS |
| Contradiction scan: effect-UoW / atomic-effect wording | PASS |
| B10 fencing classes, token, TOCTOU, crash windows | PASS |
| B11 two timers, waiting state, reservation states | PASS |
| B12 request/notification scope, annotation exclusion, vectors | PASS |
| B13 measured ratios, dual ring, screens, AC-ui-19…24 | PASS |
| Mermaid validity and fence balance | PASS |
| Table column consistency | PASS |
| Heading uniqueness, sections 0–25, reference resolution | PASS |
| R-01…R-18, TH-01…TH-39, COR-06/07 preservation | PASS |
| 225/225 AC mapping, 0 orphan/undefined test IDs | PASS |

**Total: 54 / 54 checks.**

## 4. Checks NOT run

- No unit, integration, security, performance, crash-injection, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No API probe in this revision. The v1.1.5 Node exporter probe remains environment evidence only.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
