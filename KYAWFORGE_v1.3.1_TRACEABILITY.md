# KyawForge v1.3.1-spec — Traceability (consolidated corrections)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.1-spec.md`
**Baseline:** `3891c57` (merge containing v1.3.0 docs commit `2c8d968`)
**Trigger:** GPT-6 review of v1.3.0 — findings A, B, C
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No benchmark, runtime, crash-injection or product test ran.**

---

## 1. A — R-26 high-water contract → sections → decisions → status

| Requirement | Where | Status |
|---|---|---|
| Backward step extends apparent liveness (hazard, not "expires sooner") | §9.1.1 rule 8, §15.6 | Corrected (v1.3.0), retained |
| Fail-closed on regression or uncertainty | §9.1.1 rule 8, §9.1.4 | Normative |
| No monotonic↔persisted-wall-clock comparison | §9.1.1 rule 8, §9.1.4 | Normative |
| Storage, scope, update/atomicity | §9.1.4 `kf_clock_guard`, DB scope, advance-before-CAS | Normative |
| Restart / replacement | §9.1.4 table | Normative |
| Restore / rollback / bootstrap | §9.1.4 table (+ R-14 watermark) | Normative; restore detection not proven |
| Safe recovery when missing/stale/reset/continuity unknown | §9.1.4 proposed rebaseline (claims invalidated first) | **PROPOSED — authority PM decision §23.6, tooling TBD-37** |
| Guard value / profile | §9.1.1, §15.6, §21 | **TBD-32 OPEN** |

Recovery is deliberately **not** claimed as available or tested. If §23.6 is not ratified, the system stays fail-closed.

## 2. B — governance text

| Item | Before | After |
|---|---|---|
| §23 #20 | "C9.3 terminology precision applied in v1.2.7 … full-document audit of v1.2.8" | Reviewers record findings only; current package **v1.3.1**; PM decides; documentation review ≠ PM acceptance |
| §0.1 | Roles table could read as reviewer authority | Adds "**Review authority only** … cannot approve architecture, accept risk, close M0, authorise M1" |
| §19.7 | Pending v1.3.0 review | v1.3.0 review recorded, v1.3.1 pending, PM decisions 21–26 pending, PM risk record pending |

## 3. C — risk register and acceptance record

| Check | Result |
|---|---|
| IDs in §18 | **31** (R-01…R-31) |
| IDs listed in §19.6 | **31** |
| Status per ID | `OPEN — not PM-accepted` |
| Acceptance authority | PM only (R-01/R-02/R-09 note §23 recommendation is advice) |
| §23 #19 range | R-01…R-31, "recommendation only; nothing accepted" |
| New risk | **R-31** rebaseline misuse (OPEN) |
| Orphaned / duplicated IDs | 0 / 0 |

## 4. Metric semantics preserved (R-30)

| Rule | Status |
|---|---|
| `gate_commits` DB-derived per `(admission, epoch)` | Retained |
| Partial telemetry must not null a complete DB-derived `gate_commits` | Retained (R9/R10) |
| Missing row evidence ⇒ `null`/`UNKNOWN`, never 0 | Retained |
| `gate_attempts` telemetry-only, separate | Retained |
| `invocation_attempts` null when event missing; no empirical claim | Retained |
| D1–D3 DB / P1 protocol / T1–T3 telemetry classes | Retained |

## 5. Non-regression anchors

| Anchor | Status |
|---|---|
| C9.3 glossary/equations; `1 → 0` valid | Present |
| A–G values (0→0, 0→0, 1→1, 0→0, 1→1, 1→1, 1→0, 0→0) and W1/W2 | Present |
| Stale-worker attempted CAS wording | Present |
| V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80 | Present |
| C8-A.3, C8-A.4, C8-B, C7, C6, C9 | Present |
| No AC/test/vector/error code added or renumbered | Confirmed |

## 6. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.1-spec.md` | **5,996** | **421,851** |
| `KYAWFORGE_v1.3.1_CHANGELOG.md` | **64** | **5,875** |
| `KYAWFORGE_v1.3.1_TRACEABILITY.md` | **121** | **6,076** |
| `KYAWFORGE_v1.3.1_RISKS.md` | **114** | **7,810** |

| Metric | v1.3.0 | v1.3.1 |
|---|---|---|
| ACs / mapped | 317 / 317 | **317 / 317** |
| Tests defined / referenced | 240 / 240 | **240 / 240** |
| AC-linked / NON-AC | 224 / 16 | **224 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 131 | **131** |
| Risks | R-01…R-30 | **R-01…R-31** |
| Threats / diagrams | TH-57 / 6 | **TH-57 / 6** |
| Vectors | V1–V134 (gap V71–V82) | **V1–V134 (gap V71–V82)** |

**Counting method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 7. Checks run (documentation only)

| Area | Result |
|---|---|
| Remote HEAD verified and v1.3.0 docs present in ancestry | PASS (`3891c57`, docs `2c8d968`) |
| §9.1.4 storage/scope/update/atomicity/restart/restore/rollback/bootstrap | PASS |
| Recovery marked proposed; authority PM decision §23.6; tooling TBD-37 | PASS |
| Backward-step direction and fail-closed wording preserved | PASS |
| No monotonic↔persisted-lease comparison anywhere | PASS |
| §23 #20 no longer references v1.2.7/v1.2.8; no reviewer-approval implication | PASS |
| §0.1 "review authority only" statement | PASS |
| §18 and §19.6 both contain 31 risk IDs; all OPEN; PM authority | PASS |
| §23 #19 range and "nothing accepted" | PASS |
| R-31 defined and referenced in §18/§19.6/§23 #19/§23.6/§9.1.4 | PASS |
| R-30 metric semantics and D/P/T classes retained | PASS |
| C9.3 / A–G / vectors / ACs / tests / error codes unchanged | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion documents agree with the spec (counts, ranges, statuses) | PASS |

**Total: 81 / 81 documentation checks passed.**

## 8. Checks NOT run

- No restore/rebuild drill, clock-step experiment, crash injection, benchmark, or lease-latency run.
- No implementation of `kf_clock_guard`, rebaseline tooling, telemetry, reports or CI; no CI job exists.
- No lint, type check, build, dependency install.
- No PM or reviewer approval, M0 closure, M1 authorisation.

## 9. Unresolved (all deliberately open)

TBD-32 (guard value/profile), TBD-34 (report schema), TBD-35 (classifier), TBD-36 (telemetry schema),
**TBD-37 (clock-guard/rebaseline tooling)**; PM decisions **21–26**; R-01…R-31 acceptance; TBD-31.
