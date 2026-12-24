# KyawForge v1.2.5-spec — Traceability (C9.1 wording, C9.2 two-class test coverage)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.5-spec.md` (base `17dbb3b`, v1.2.4-spec)
**Audit:** GPT-6 audit of v1.2.4 → C9.1 (T-INT-94 regression), C9.2 (17 unclassified tests)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Evidence:** documentation checks only. **No test executed; no implementation exists.**

---

## 1. C9.1 — invocation-wording traceability

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Normal path only: one attempt begins after a successful commit | §14.2 | AC-mcp-105, AC-mcp-106 | T-INT-94 |
| Crash after commit before call: zero attempts, `UNKNOWN`, no retry | §14.2 | AC-mcp-107 | T-INT-95 |
| Crash during handler / completion failure: one attempt, `UNKNOWN`, no retry | §14.2 | AC-mcp-108 | T-INT-96 |
| Restart/recovery on `DISPATCHED`: no re-invocation | §14.2 | AC-mcp-110 | T-INT-97 |
| Repeated and concurrent scans: no second invocation | §14.2 | AC-mcp-106, AC-mcp-110 | T-INT-98 |
| Vectors: normal path scoped; crash counts | §9.1.1 | AC-mcp-102, AC-mcp-112 | T-SEC-78, T-SEC-79 |

**Audit result:** no test title, assertion, vector, AC, summary, or prose in v1.2.5 states that a
successful gate commit guarantees an invocation. Remaining "guarantee" occurrences are negations or
the at-most-once phrasing.

## 2. C9.2 — AC-linked coverage (315 ACs, 221 tests)

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| AC→test mapping complete (315/315) | §9.7, §14.2–§14.6 | all `AC-*` | all AC-linked tests |
| Certificate-only binding rejected as session binding (new mapping) | §10.4.3, §14.3 | AC-bridge-19 | T-SEC-20 |
| Non-AC tests excluded from AC coverage and reported separately | §14.8–§14.9 | — (by definition) | 16 tests in §3 below |

**Method:** every `AC-*` row and every `T-*` definition row is extracted; a test is AC-linked when its
`Proves` cell names at least one valid `AC-*`; `AC − mapped` is empty (315/315). `T-SEC-20` is the only
new AC mapping in this revision; it is genuine (AC-bridge-19 forbids a certificate-only path), not a
number-matching exercise.

## 3. C9.2 — NON-AC verification coverage (16 tests)

Each row also appears in spec §14.9 with full method and expected evidence.

| Test | Class | Source | Threat / risk / decision | Expected evidence |
|---|---|---|---|---|
| T-INT-01 | ARCH | §5.1–§5.3 | Layering; INV-10 | Import-graph report: 0 cycles, 0 forbidden edges |
| T-INT-06 | ARCH | §8.5 | COR-05 no-loss | 0 lost committed UoWs under two-writer contention |
| T-SEC-14 | THREAT | §7.6, §9.2–§9.3 | TH-01/02/14; R-07 | Per-case enforcement label; no daemon crash |
| T-COMPAT-01 | COMPAT | §3.1 | D-01/D-02; R-04 | Per-cell pass/fail with runtime versions |
| T-COMPAT-02 | COMPAT | §3.2 | COR-11; R-04 | Pragma dump, backup result, typed errors |
| T-COMPAT-03 | COMPAT | §3.3 | R-07, R-13 | Platform capability report with fail-closed cells |
| T-COMPAT-04 | COMPAT | §10.4.4 | TBD-01/TBD-02 | Device matrix: API level, keystore, result |
| T-COMPAT-05 | COMPAT | §10.4.4 | COR-04 | Supported/unsupported cert cell matrix |
| T-COMPAT-06 | COMPAT | §9.1 | D-13; R-11 | Negotiation/lifecycle transcript per server |
| T-COMPAT-07 | COMPAT | §9.1 | TBD-13 | Session vs stateless transcript per revision |
| T-COMPAT-09 | COMPAT | §9.1 | D-13 | Per-revision header matrix |
| T-PERF-01 | PERF | §15.1–§15.3 | D-12; R-08 | p50/p95/max RSS report |
| T-PERF-02 | PERF | §15.1–§15.3 | D-12; R-08 | p50/p95/p99 RSS/CPU/DB report |
| T-PERF-03 | PERF | §8.5, §15.3 | D-12 | Latency percentiles + overflow behaviour |
| T-PERF-04 | PERF | §8.9, §15.3 | D-12 | seconds/GB table |
| T-PERF-05 | PERF | §15.3 | D-12 | Time-to-ready distribution |

## 4. Accounting proof — every test in exactly one class

| Check | Value |
|---|---|
| Defined `T-*` definitions | **237** |
| Referenced `T-*` IDs | **237** |
| AC-linked tests | **221** |
| NON-AC verification tests | **16** |
| 221 + 16 | **237** (equals defined and referenced) |
| Tests in both classes | **0** |
| Tests in neither class | **0** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Orphaned (defined but never referenced) tests | **0** |
| `AC-*` criteria | **315** |
| ACs mapped to ≥1 test | **315 / 315 (100%)** |

**Classification method:** the `Proves` cell of each definition row is evaluated for a valid `AC-*`
reference; the complement is the non-AC set; the non-AC set is compared against §14.9 rows (all 16
present, all with source/method/evidence); the union must equal the defined set with no overlap.

## 5. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.5-spec.md` | **5,255** | **357,888** |
| `KYAWFORGE_v1.2.5_CHANGELOG.md` | **118** | **6,402** |
| `KYAWFORGE_v1.2.5_TRACEABILITY.md` | **141** | **7,389** |
| `KYAWFORGE_v1.2.5_RISKS.md` | **144** | **9,672** |

| Metric | v1.2.4 | v1.2.5 |
|---|---|---|
| Tests defined | 236 | **237** |
| AC-linked tests | 219 | **221** |
| Non-AC verification tests | 17 (unclassified) | **16 (classified)** |
| ACs | 315 | **315** |
| ACs mapped | 315/315 | **315/315** |
| `KF_ERR_*` codes | 131 | **131** |
| Threats / risks | TH-56 / R-28 | **TH-56 / R-29** |
| Diagrams | 6 | **6** |

**Counting method:** read as UTF-8, normalize CRLF/CR to LF, `len(text.splitlines())` (a trailing LF
adds no line); bytes = `len(text.encode("utf-8"))`. The same script reproduces the published v1.2.2
(4,946 / 320,173), v1.2.3 (5,125 / 340,169) and v1.2.4 (5,203 / 350,676) values.

---

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.5, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| T-INT-94 normal-path wording; no "exactly one attempt begins" | PASS |
| Separate tests for crash-after-commit, crash-during-handler, restart, repeated/concurrent scans | PASS |
| V121 scoped to the normal path | PASS |
| Full-document scan for guaranteed-invocation phrasing | PASS |
| 16 non-AC tests marked in definition tables | PASS |
| §14.9 has source, threat/risk/decision, method, evidence for all 16 | PASS |
| T-SEC-20 → AC-bridge-19 genuine mapping | PASS |
| Two-class rule with counts (237 = 221 + 16) | PASS |
| Accounting: 0 dual, 0 missing, 0 duplicate, 0 undefined, 0 orphaned | PASS |
| C1–C9 regression text intact | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion counts agree with the spec | PASS |

**Total: 62 / 62 documentation checks passed.**

## 7. Checks NOT run

- No unit, integration, security, performance, compatibility, crash, race, or UI test.
- No import-graph tool, contention harness, device matrix, or benchmark run.
- No lint, type check, build, CI, dependency install (no code exists).
- No GPT-6 approval, M0 closure, or M1 authorization claimed.

## 8. Notes

1. **No AC was invented.** Only `T-SEC-20` gained an AC reference, because AC-bridge-19 already states
   the requirement. The other 16 tests remain non-AC by design.
2. **Non-AC ≠ lower priority.** §14.7 makes a missing non-AC evidence row release-blocking.
3. **Pre-existing vector gap** V71–V82 is preserved; no ID was reassigned.
4. **History intact:** v1.2.4 stays `REQUEST_CHANGES` (C9.1/C9.2).
