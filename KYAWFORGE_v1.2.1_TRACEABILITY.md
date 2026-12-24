# KyawForge v1.2.1-spec — C8-A/C8-B Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.1-spec.md`
**Audit:** GPT-6 audit of v1.2.0 → `REQUEST_CHANGES` (C8-A, C8-B); C7 PASS
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation.**

---

## 1. C8-B → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Atomic dedup check + insert in one transaction | §9.1.1 | AC-mcp-65 | T-INT-66, T-INT-68 |
| DB-enforced uniqueness for active window | §9.1.1 | AC-mcp-66 | T-INT-66, T-INT-68 |
| Canonical body hash, dedup key inputs/scoping/window | §9.1.1 | AC-mcp-67 | T-INT-67, T-INT-69 |
| Conflict returns existing admission + 202, no dispatch | §9.1.1 | AC-mcp-68 | T-INT-66, T-INT-68 |
| Busy/locked retry bounds; no double admission | §9.1.1 | AC-mcp-69 | T-INT-76 |
| Pruning cannot reopen race | §9.1.1 | AC-mcp-70 | T-INT-69 |

## 2. C8-A → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Durable claim CAS, one winner | §9.1.1 | AC-mcp-71 | T-INT-70 |
| Token/epoch fencing for DISPATCHED and completion | §9.1.1 | AC-mcp-72 | T-INT-71, T-INT-74, T-INT-75 |
| Commit ordering claim → DISPATCHED → handler → completion | §9.1.1 | AC-mcp-73 | T-INT-61, T-INT-71 |
| Crash windows before claim/after claim/after dispatch/during/after success | §9.1.1 | AC-mcp-74 | T-INT-71, T-INT-72, T-INT-73, T-INT-74 |
| Idempotent vs non-idempotent recovery | §9.1.1 | AC-mcp-75 | T-SEC-74 |
| No exactly-once external claim; UNKNOWN/reconciliation | §9.1.1 | AC-mcp-76 | T-INT-72, T-INT-73 |
| Vectors V83–V96 | §9.1.1 | AC-mcp-77 | T-SEC-75 |

## 3. Vector coverage (a–l)

| Required case | Vector | Test |
|---|---|---|
| a. Two concurrent identical | V83 | T-INT-66 |
| b. Concurrent different | V84 | T-INT-67 |
| c. Duplicate during admission tx | V85 | T-INT-68 |
| d. Dedup expiry boundary | V86 | T-INT-69 |
| e. Concurrent boot recovery workers | V87 | T-INT-70 |
| f. Crash after claim before dispatch | V88 | T-INT-71 |
| g. Crash after DISPATCHED before handler | V89 | T-INT-72 |
| h. Crash during handler | V90 | T-INT-73 |
| i. Handler success, completion commit fails | V91 | T-INT-74 |
| j. Stale lease / fencing | V92 | T-INT-75 |
| k. Idempotent vs non-idempotent recovery | V93, V94 | T-SEC-74 |
| l. SQLite busy / admission commit failure | V95, V96 | T-INT-76 |

---

## 4. Counts (reproducible)

| Metric | Value |
|---|---|
| Spec logical lines | **4,825** |
| Spec bytes (UTF-8) | **309,823** |
| `AC-*` criteria | **279** |
| Mapped to ≥1 `T-*` | **279 / 279 (100%)** |
| `T-*` referenced | **211** |
| `T-*` defined | **211** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **128** |
| Threats / risks | **TH-50 / R-23** |
| Diagrams | **6** |

**Line method:** UTF-8 decode → CRLF/CR normalized to LF → `len(splitlines())`; trailing LF adds no
line; bytes are raw UTF-8.

**Mapping method:** extract all `AC-*`; each `T-` row contributes its AC IDs; set difference empty;
defined tests equal referenced tests with no duplicates.

---

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.1, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| C8-B atomic tx, unique index, conflict 202, busy, pruning | PASS |
| C8-A claim CAS, fencing, ordering, crash windows, no exactly-once | PASS |
| C7 and C1–C6 regression | PASS |
| Mermaid, fences, tables, headings, sections 0–25, refs | PASS |
| R-01…R-23, TH-01…TH-50, COR-06/07 | PASS |
| 279/279 AC mapping; 0 duplicate/undefined | PASS |

**Total: 115 / 115 checks.**

## 6. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No local API probe in this revision.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
