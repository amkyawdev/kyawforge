# KyawForge v1.2.7-spec — Traceability (C9.3 stale-worker gate wording)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.7-spec.md` (base `96fe4a3`, v1.2.6-spec)
**Audit:** GPT-6 follow-up — C9.3 semantics accepted; stale-worker gate wording precision
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Evidence:** documentation checks only. **No test, build, runtime or crash-injection run was performed.**

---

## 1. C9.3-w wording traceability

| Location | Required wording | Evidence in v1.2.7 |
|---|---|---|
| Crash row 5 (scenario C, W1 stale) | attempts the CAS; zero rows; no gate commit; no handler | "Old worker wakes after replacement claim and **attempts** the dispatch-gate CAS … **Zero rows affected, no gate commit, no handler invocation**" |
| Crash row 10 (scenario G) | attempted CAS affects zero rows | "**Attempted gate CAS affects zero rows** …"; action: "No handler invocation, no gate commit" |
| V131 | attempts; zero rows; no gate commit; no handler; `0 → 0` | "Stale W1 wakes and **attempts** the dispatch-gate CAS \| W1: `0 → 0`; **zero rows affected; no gate commit** \| No handler invocation" |
| V111 | attempts; zero rows; no gate commit; `0 → 0` | "Stale worker **attempts** the dispatch-gate CAS … The CAS affects **zero rows**: no gate commit …" |
| V112 | stale worker's gate **attempt**; zero rows | "races the stale worker's gate **attempt** … the attempted gate CAS affects **zero rows (no gate commit)**" |
| V113 | attempted CAS affects zero rows | "The attempted gate CAS affects **zero rows** on token/epoch (no gate commit)" |
| V119 | attempted CAS; zero rows; no gate commit | "The attempted gate CAS affects **zero rows** (no gate commit, `0 → 0`)" |
| V100 | attempted CAS; zero rows; no gate commit | "The attempted `DISPATCHED` CAS affects **zero rows** (no gate commit)" |
| RACE-1…3 | attempts; zero rows; no gate commit | "**attempts** the dispatch-gate CAS … **zero rows affected, no gate commit**" |

## 2. A–G counter table (unchanged numerically)

| Scenario | Subject | gate_commits → invocation_attempts |
|---|---|---|
| **A** claim commit, crash before gate | W1/E1 | **0 → 0** |
| **B** lease expires, reclaim succeeds | W1/E1 (original) | **0 → 0** |
| **B** replacement worker gates + call begins | W2/E2 | **1 → 1** |
| **C** old worker wakes, attempts the gate CAS | W1/E1 (stale) | **0 → 0** |
| **C** replacement worker gates + call begins | W2/E2 | **1 → 1** |
| **D** normal path | W1/E1 | **1 → 1** |
| **E** crash after gate commit, before call | W1/E1 | **1 → 0** |
| **F** crash during handler / completion failure | W1/E1 | **1 → 1** |
| **G** attempted gate CAS affects zero rows | W1/E1 | **0 → 0** |

W1/W2 rows remain separate; no value moved.

## 3. Invariants (unchanged)

| Rule | Statement |
|---|---|
| Scope | per worker, per admission, per `claim_epoch` deltas |
| Per worker | `invocation_attempts ≤ gate_commits ≤ 1` |
| Per admission | `Σ_w gate_commits ≤ 1` |
| Gate ≠ invocation | `1 → 0` is valid after a crash before the call |
| Non-gate events | claim, reclaim, renewal, expiry CAS, recovery scan, stale wake-up, zero-row CAS never increment `gate_commits` |
| Two workers | separate rows; replacement `1 → 1` never merged into stale `0 → 0` |

## 4. Coverage accounting

| Metric | Value |
|---|---|
| `AC-*` criteria | **317** |
| ACs mapped | **317 / 317 (100%)** |
| Test definitions | **240** |
| Referenced test IDs | **240** |
| AC-linked tests | **224** |
| NON-AC verification tests | **16** |
| 224 + 16 | **240** |
| Tests in both / neither class | **0 / 0** |
| Duplicate definitions / undefined refs / orphaned | **0 / 0 / 0** |
| Vectors defined | V1–V134 (pre-existing gap V71–V82) |

No ID was added, removed, or renumbered in this revision.

## 5. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.7-spec.md` | **5,320** | **366,813** |
| `KYAWFORGE_v1.2.7_CHANGELOG.md` | **61** | **4,353** |
| `KYAWFORGE_v1.2.7_TRACEABILITY.md` | **112** | **5,872** |
| `KYAWFORGE_v1.2.7_RISKS.md` | **148** | **9,915** |

**Counting method:** UTF-8 decode → CRLF/CR → LF → `len(splitlines())` (trailing LF adds no line);
bytes = raw UTF-8. The same script reproduces v1.2.2 (4,946 / 320,173), v1.2.3 (5,125 / 340,169),
v1.2.4 (5,203 / 350,676), v1.2.5 (5,255 / 357,888) and v1.2.6 (5,312 / 364,963).

---

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.7, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| Row 5 states an attempted, rejected zero-row CAS | PASS |
| V131 states attempts / zero rows / no gate commit / no handler | PASS |
| RACE-1…3, V100, V111, V112, V113, V119 aligned | PASS |
| No remaining "opens the gate" outside the §22.19 defect quotation | PASS |
| A–G values unchanged; W1/W2 rows separate | PASS |
| Glossary, invariants, V128–V134 unchanged | PASS |
| AC-mcp-113/114, T-INT-99/100, T-SEC-80 unchanged | PASS |
| 317 ACs / 240 tests / 224 + 16 classification | PASS |
| C1–C9.2 regression anchors present | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion counts agree with the spec | PASS |

**Total: 74 / 74 documentation checks passed.**

## 7. Checks NOT run

- No runtime, concurrency, crash-injection, SQLite lock-timing, telemetry or performance test.
- No lint, type check, build, CI, dependency install (no code exists).
- No GPT-6 approval, PM approval, M0 closure, or M1 authorization claimed.

## 8. Notes

1. This revision changes wording only; no semantic, numeric, or structural change.
2. The stale worker's gate is always described as an **attempt** that is rejected with zero rows.
3. v1.2.6 remains the revision in which C9.3 semantics were accepted; history is unchanged.
