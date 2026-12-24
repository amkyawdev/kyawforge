# KyawForge v1.2.2-spec — C8-A Corrected Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.2-spec.md`
**Audit:** GPT-6 audit of v1.2.1 → C8-A blockers
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation.**

---

## 1. C8-A.1 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| First-claim CAS predicates, one row | §9.1.1 | AC-mcp-79 | T-INT-77 |
| Reclaim expired `CLAIMED` CAS | §9.1.1 | AC-mcp-79 | T-INT-77 |
| Reject unexpired `CLAIMED` | §9.1.1 | AC-mcp-79 | T-INT-77 |
| Non-retryable expiry → `UNKNOWN` | §9.1.1 | AC-mcp-84 | T-SEC-76 |
| Concurrent recovery workers one winner | §9.1.1 | AC-mcp-80 | T-INT-78 |
| Dispatch gate token+epoch | §9.1.1 | AC-mcp-81 | T-INT-79 |
| Lease renewal ownership | §9.1.1 | AC-mcp-89 | T-INT-84 |
| Recovery startup algorithm | §9.1.1 | AC-mcp-92 | T-INT-86 |
| Eight crash windows | §9.1.1 | AC-mcp-85, AC-mcp-90 | T-INT-81, T-INT-85 |
| Bounded busy / fail closed | §9.1.1 | AC-mcp-87, AC-mcp-88 | T-INT-83 |

## 2. C8-A.2 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Identities distinct | §9.1.1 | AC-mcp-78 | T-INT-77, T-INT-80 |
| Immutable effect key, unique, persisted | §9.1.1 | AC-mcp-82 | T-INT-80 |
| Stable key across retries; token changes | §9.1.1 | AC-mcp-82 | T-INT-80 |
| Retry only with target-enforced idempotency | §9.1.1 | AC-mcp-83 | T-SEC-76 |
| No idempotency → UNKNOWN | §9.1.1 | AC-mcp-84 | T-SEC-76 |
| `DISPATCHED`/`UNKNOWN` never auto-retried | §9.1.1 | AC-mcp-85 | T-INT-81 |
| Completion failure → UNKNOWN | §9.1.1 | AC-mcp-86 | T-INT-82 |
| Terminal immutability | §9.1.1 | AC-mcp-90 | T-INT-85 |
| Vectors V97–V110 | §9.1.1 | AC-mcp-91 | T-SEC-77 |

## 3. Vector coverage

| Case | Vector | Test |
|---|---|---|
| Reclaim expired CLAIMED | V97 | T-INT-77 |
| Reject unexpired CLAIMED | V98 | T-INT-77 |
| Two concurrent recovery workers | V99 | T-INT-78 |
| Stale worker dispatch CAS rejected | V100 | T-INT-79 |
| Stable effect key, changing claim token | V101 | T-INT-80 |
| Target-enforced idempotent retry | V102 | T-SEC-76 |
| Target without idempotency → UNKNOWN | V103 | T-SEC-76 |
| DISPATCHED crash never auto-retried | V104 | T-INT-81 |
| Completion commit failure | V105 | T-INT-82 |
| SQLite busy retry exhaustion | V106 | T-INT-83 |
| Admission/claim commit failure | V107 | T-INT-83 |
| Lease renewal ownership | V108 | T-INT-84 |
| Effect key persisted before dispatch | V109 | T-INT-80 |
| Terminal immutability | V110 | T-INT-85 |

---

## 4. Counts (reproducible)

| Metric | Value |
|---|---|
| Spec logical lines | **4,946** |
| Spec bytes (UTF-8) | **320,173** |
| `AC-*` criteria | **294** |
| Mapped to ≥1 `T-*` | **294 / 294 (100%)** |
| `T-*` referenced | **223** |
| `T-*` defined | **223** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **130** |
| Threats / risks | **TH-53 / R-25** |
| Diagrams | **6** |

**Line method:** UTF-8 decode → CRLF/CR normalized to LF → `len(splitlines())`; trailing LF adds no
line; bytes are raw UTF-8.

**Mapping method:** extract all `AC-*`; each `T-` row contributes its AC IDs; set difference empty;
defined tests equal referenced tests with no duplicates.

---

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.2, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| Reclaim SQL for expired CLAIMED; non-retryable expiry | PASS |
| Effect key distinct/immutable/unique/persisted | PASS |
| 8 crash windows; state machine reclaimable vs non-retryable | PASS |
| Recovery startup algorithm | PASS |
| V97–V110, AC-mcp-78…92, T-INT-77…86, T-SEC-76/77 | PASS |
| C1–C8 regression (including C8-B dedup/index/window/pruning) | PASS |
| Mermaid, fences, tables, headings, sections 0–25, refs | PASS |
| R-01…R-25, TH-01…TH-53, COR-06/07 | PASS |
| 294/294 AC mapping; 0 duplicate/undefined | PASS |

**Total: 128 / 128 checks.**

## 6. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No local API probe in this revision.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
