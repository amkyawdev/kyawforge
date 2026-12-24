# KyawForge v1.2.6-spec — Traceability (C9.3 counter semantics)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.6-spec.md` (base `1692b17`, v1.2.5-spec)
**Audit:** GPT-6 audit of v1.2.5 → C9.3 (crash-window counter deltas)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Evidence:** documentation checks only. **No test executed; no implementation exists.**

---

## 1. C9.3 scenario → vector → test → AC

| Scenario (spec row) | Counters (per subject) | Vector | Test | AC |
|---|---|---|---|---|
| **A** claim commit, crash before gate (row 2) | W1 `0 → 0` | V128 | T-INT-99 | AC-mcp-114 |
| **B** lease expires, reclaim succeeds (row 3) | W1 `0 → 0`; reclaim counted separately | V129 | T-INT-100 | AC-mcp-114 |
| **B/C** replacement worker gates + call (rows 4, 6) | W2 `1 → 1` | V130 | T-INT-100 | AC-mcp-114 |
| **C** stale worker wakes (row 5) | W1 `0 → 0` | V131 | T-INT-100 | AC-mcp-114 |
| **D** normal path (row 7) | `1 → 1` | V121 | T-INT-94 | AC-mcp-105, AC-mcp-106, AC-mcp-113 |
| **E** crash after gate before call (row 8) | `1 → 0` | V122, V89 | T-INT-95 | AC-mcp-107, AC-mcp-113 |
| **F** crash during handler / completion failure (row 9) | `1 → 1`, outcome `UNKNOWN` | V123, V124, V90, V91 | T-INT-96 | AC-mcp-108, AC-mcp-113 |
| **G** gate CAS zero rows (row 10) | `0 → 0` | V132 | T-INT-99 | AC-mcp-113, AC-mcp-114 |
| Lock wait, lease expires (row 11) | `0 → 0` | V114 | T-INT-89 | AC-mcp-97, AC-mcp-113 |
| Renewal after expiry (row 12) | `0 → 0` | V115, V116 | T-INT-90 | AC-mcp-98, AC-mcp-113 |
| `SQLITE_BUSY`/commit failure (row 13) | `0 → 0` | V106, V107 | T-INT-83 | AC-mcp-87, AC-mcp-113 |
| Two recovery workers race (row 14) | both `0 → 0` | V133, V99 | T-INT-98 | AC-mcp-110, AC-mcp-114 |
| Equation audit across A–G | `attempts ≤ commits ≤ 1`; `Σ_w commits ≤ 1` | V134 | T-SEC-80 | AC-mcp-113, AC-mcp-114 |

## 2. Counter glossary and invariants (as specified)

| Rule | Statement |
|---|---|
| Scope | `gate_commits` and `invocation_attempts` are **per worker, per admission, per `claim_epoch` deltas**; `external_effects` has admission scope only |
| Increment (gate) | Only a `CLAIMED → DISPATCHED` CAS that affects exactly one row |
| Increment (invocation) | Only when the handler call actually begins |
| Exclusion | Claim, reclaim, renewal, expiry CAS, recovery scan, stale wake-up, zero-row/failed CAS never increment `gate_commits` |
| Invariant 1 | `invocation_attempts ≤ gate_commits ≤ 1` per worker/epoch |
| Invariant 2 | Gate commit does not imply an invocation; `1 → 0` is valid |
| Invariant 3 | Failed/zero-row/no gate = `0 → 0`, no handler |
| Invariant 4 | Claims/reclaims/renewals/scans are separate counters, never summed into gate commits |
| Invariant 5 | Two workers occupy separate rows; replacement `1 → 1` never merged into stale `0 → 0` |
| Invariant 6 | Mutual exclusion ⇒ `Σ_w gate_commits ≤ 1` per admission |

## 3. Coverage accounting

| Metric | Value |
|---|---|
| `AC-*` criteria | **317** |
| ACs mapped to ≥1 test | **317 / 317 (100%)** |
| Test definitions | **240** |
| Referenced test IDs | **240** |
| AC-linked tests | **224** |
| NON-AC verification tests (§14.9) | **16** |
| 224 + 16 | **240** (equals defined and referenced) |
| Tests in both classes | **0** |
| Tests in neither class | **0** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Orphaned tests | **0** |

The 16 non-AC tests and their classes are unchanged from v1.2.5 (§14.9: ARCH 2, THREAT 1, COMPAT 8,
PERF 5). The three new tests (T-INT-99, T-INT-100, T-SEC-80) are AC-linked, which is why AC-linked
coverage moved 221 → 224 while non-AC stayed 16. No existing mapping was removed or weakened.

## 4. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.6-spec.md` | **5,312** | **364,963** |
| `KYAWFORGE_v1.2.6_CHANGELOG.md` | **100** | **5,437** |
| `KYAWFORGE_v1.2.6_TRACEABILITY.md` | **127** | **6,629** |
| `KYAWFORGE_v1.2.6_RISKS.md` | **148** | **10,156** |

| Metric | v1.2.5 | v1.2.6 |
|---|---|---|
| Tests | 237 | **240** |
| AC-linked | 221 | **224** |
| Non-AC | 16 | **16** |
| ACs | 315 | **317** |
| `KF_ERR_*` | 131 | **131** |
| Threats / risks | TH-56 / R-29 | **TH-57 / R-30** |
| Vectors | V1–V134 (gap V71–V82) | **V1–V134 (gap V71–V82)** |
| Diagrams | 6 | **6** |

**Counting method:** UTF-8 decode → CRLF/CR → LF → `len(splitlines())` (trailing LF adds no line);
bytes = raw UTF-8. The same script reproduces v1.2.2 (4,946 / 320,173), v1.2.3 (5,125 / 340,169),
v1.2.4 (5,203 / 350,676) and v1.2.5 (5,255 / 357,888).

---

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.6, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| Counter glossary present with increment/exclusion rules | PASS |
| Invariants stated: `attempts ≤ commits ≤ 1`, `Σ commits ≤ 1`, `1 → 0` valid | PASS |
| Crash table has explicit Subject column and 14 rows | PASS |
| A–G values: 0→0, 0→0, 1→1, 0→0, 1→1, 1→1, 1→0, 0→0 | PASS |
| No `1 → 1` on any row without a gate commit | PASS |
| Two-worker rows split (rows 4/6, 14) | PASS |
| Reclaim/renewal/scan never counted as gate commits | PASS |
| V128–V134 defined; V89–V119 aligned | PASS |
| AC-mcp-113/114, T-INT-99/100, T-SEC-80 | PASS |
| No leftover `0 dispatch` / `1 dispatch` cells | PASS |
| C9 at-most-once model unchanged; T-INT-94 normal-path scoped | PASS |
| Two-class coverage: 240 = 224 + 16, no dual/missing | PASS |
| C1–C9.2 regression anchors present | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion counts agree with the spec | PASS |

**Total: 88 / 88 documentation checks passed.**

## 6. Checks NOT run

- No runtime, concurrency, crash-injection, SQLite lock-timing, or telemetry test.
- No import-graph tool, contention harness, device matrix, or benchmark run.
- No lint, type check, build, CI, dependency install (no code exists).
- No GPT-6 approval, M0 closure, or M1 authorization claimed.

## 7. Notes

1. **No semantics changed** beyond the counter definition: at-most-once attempt, possible zero
   invocation, `UNKNOWN` + reconciliation, no retry after `DISPATCHED`, no exactly-once effect.
2. **Counters are diagnostic, not authorization.** They cannot be used to prove an invocation or an
   effect; only durable state plus target observation can.
3. **Pre-existing vector gap** V71–V82 preserved; no ID reused.
4. **History intact:** v1.2.5 remains `REQUEST_CHANGES` (C9.3).
