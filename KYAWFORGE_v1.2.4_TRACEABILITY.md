# KyawForge v1.2.4-spec — C9 Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.4-spec.md` (base `3cdd20a`, v1.2.3-spec)
**Audit:** GPT-6 audit of v1.2.3 → C9 (contradictory handler-invocation guarantee)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Evidence:** documentation checks only. **No test executed; no implementation exists.**

---

## 1. C9 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Gate commit authorizes at most one invocation attempt; guarantees none | §9.1.1, §9.7 | AC-mcp-105, AC-mcp-81 | T-INT-94, T-INT-79 |
| At most one attempt after a commit; never a second | §9.1.1 | AC-mcp-106 | T-INT-94 |
| Crash after commit before call: zero attempts, `UNKNOWN`, no retry | §9.1.1 | AC-mcp-107 | T-INT-95 |
| Crash during handler / after effect before completion: one attempt, `UNKNOWN`, reconcile | §9.1.1, §8.13 | AC-mcp-108 | T-INT-96 |
| Three counters distinct; never equated | §9.1.1, §21 | AC-mcp-109 | T-SEC-79 |
| Recovery never requeues `DISPATCHED`; no second attempt under repeated/concurrent scans | §9.1.1 | AC-mcp-110 | T-INT-97 |
| Stated limitation: DB cannot atomically guarantee the call across a crash | §9.1.1 | AC-mcp-111 | T-SEC-79 |
| No at-least-once / exactly-once implication; wording audit | §9.1.1, §13.4 | AC-mcp-112 | T-SEC-79 |
| No retry after `DISPATCHED`; at-most-once attempt wording | §9.1.1, §9.7 | AC-mcp-100 | T-INT-91 |
| Outbox crash path: at most one dispatch attempt | §8.13 | AC-exec-02 | T-INT-37 |
| Threat coverage | §13.4 | AC-mcp-107, AC-mcp-109 | T-INT-95, T-SEC-79 |

## 2. Vector coverage

| Case | Vector | Test |
|---|---|---|
| Gate commit succeeds, one attempt begins | V121 | T-INT-94 |
| Crash after commit before call: zero attempts, `UNKNOWN` | V122, V89 | T-INT-95 |
| Crash during handler: one attempt, `UNKNOWN` | V123, V90 | T-INT-96 |
| Handler success, completion commit fails: one attempt, `UNKNOWN` | V124, V91 | T-INT-96 |
| Restart/recovery sees `DISPATCHED`: no re-invocation | V125, V104 | T-INT-97 |
| Repeated/concurrent scans: no second attempt | V126 | T-INT-97 |
| Counters not equated | V127 | T-SEC-79 |
| Second gate attempt by same owner | V120 | T-INT-88 |

## 3. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.4-spec.md` | **5,203** | **350,676** |
| `KYAWFORGE_v1.2.4_CHANGELOG.md` | **116** | **6,719** |
| `KYAWFORGE_v1.2.4_TRACEABILITY.md` | **112** | **5,983** |
| `KYAWFORGE_v1.2.4_RISKS.md` | **138** | **9,255** |

| Metric | v1.2.3 | v1.2.4 |
|---|---|---|
| `AC-*` criteria | 307 | **315** |
| Mapped to ≥1 `T-*` | 307 / 307 | **315 / 315 (100%)** |
| `T-*` defined | 231 | **236** |
| `T-*` referenced | 231 | **236** |
| Duplicate test definitions | 0 | **0** |
| Undefined test references | 0 | **0** |
| AC references without a definition | 0 | **0** |
| `KF_ERR_*` codes | 131 | **131** |
| Threats / risks | TH-55 / R-27 | **TH-56 / R-28** |
| Diagrams | 6 | **6** |

**Counting method:** read the file as UTF-8, normalize CRLF/CR to LF, then
`len(text.splitlines())`; a trailing LF therefore adds no extra line. Byte counts are
`len(text.encode("utf-8"))`, i.e. raw UTF-8 bytes including every space and newline. The same script
produced the v1.2.2 and v1.2.3 published values (4,946 / 320,173 and 5,125 / 340,169), so the method
is stable across revisions.

**Mapping method:** every `AC-*` row and every `T-*` row is extracted; each `T-` row contributes its
AC IDs; `AC − mapped` and `T referenced − T defined` are both empty; duplicates counted per ID.

**New IDs (no reuse, no renumbering):** AC-mcp-105…112, T-INT-94…97, T-SEC-79, V121…V127, TH-56, R-28.

---

## 4. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.4, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| Gate success authorizes an attempt; no "exactly once" invocation wording | PASS |
| Rules A–H present; three-counter table present | PASS |
| Zero-invocation crash path stated (rule C, window 11, V122) | PASS |
| One-attempt crash path stated (rule D, V123/V124) | PASS |
| Crash table column "gate commits → invocation attempts" with correct values | PASS |
| State machine, commit ordering, recovery: no requeue/no re-invocation | PASS |
| Enforcement mechanisms and database-to-process limitation stated | PASS |
| Wording audit: remaining "exactly once" is database-scoped and labelled | PASS |
| V89/V120 corrected; V121–V127 added | PASS |
| AC-mcp-105…112 defined and mapped; AC-mcp-100/AC-exec-02 tightened | PASS |
| C1–C8 regression (C8-A.3, C8-A.4, C8-B, C7, C6, audit-before-dispatch) | PASS |
| 315/315 AC coverage; 0 duplicate/undefined/unreferenced | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion counts agree with the spec | PASS |

**Total: 64 / 64 documentation checks passed.**

## 5. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No process-kill injection, SQLite lock-timing, or clock measurement.
- No screenshot, device, accessibility, or assistive-technology run.
- No lint, type check, build, CI run, or dependency install (no code exists).
- No GPT-6 approval, M0 closure, or M1 authorization claimed.

## 6. Recorded notes and boundaries (no behaviour invented)

1. **Zero invocation is a first-class outcome.** It is `UNKNOWN` and reconciled; it is never reported
   as success and never automatically retried (R-28, N-19).
2. **No new guarantee is introduced.** The document does not promise that an attempt occurs, only that
   a second attempt cannot be authorized for the same admission/`claim_epoch`.
3. **Vector numbering gap.** V71–V82 were never defined in v1.1.x–v1.2.3; the gap is preserved.
4. **Historical status unchanged.** v1.2.3 remains `REQUEST_CHANGES` (C9); the C8-A.3/A.4 findings stay
   listed as applied, not as approved.
