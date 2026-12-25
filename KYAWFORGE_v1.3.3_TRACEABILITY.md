# KyawForge v1.3.3-spec — Traceability (restore quarantine, fence, reconciliation)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md`
**Baseline:** v1.3.2 at `ea949f1`; main HEAD at request time `8b36fd5` (README-only commit)
**Trigger:** independent review — restore / anti-rollback / at-most-once blocker
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, fence test, runtime or product test ran.**

---

## 1. Restore hazards → rule → AC → test → vector

| Hazard | Rule (§9.1.5) | AC | Test | Vector |
|---|---|---|---|---|
| **H1** resurrected `ADMITTED` row whose effect already ran | Quarantine blocks claim/dispatch; reconciliation must prove absence before any re-dispatch | AC-mcp-117, AC-mcp-119 | T-INT-103, T-INT-105 | V137, V140 |
| **H2** post-snapshot admissions/effects lost | No admission while quarantined (503); peer gap attestation required for release | AC-mcp-117, AC-mcp-119 | T-INT-103, T-INT-105 | V137, V138 |
| **H3** stale `DISPATCHED`/`UNKNOWN` outcome | Completion refused during quarantine; outcome reconciled or left `RECONCILIATION_REQUIRED` | AC-mcp-119 | T-INT-105 | V140 |
| Restore detection impossible in-DB | Optional out-of-database fence; failure modes fail closed | AC-mcp-118 | T-INT-104 | V139 |
| Evidence unavailable or ambiguous | Stay in `QUARANTINE`/`RECONCILING`; no timeout resumes | AC-mcp-119 | T-INT-105 | V138 |

## 2. State and transaction contract

| Element | Specification |
|---|---|
| `kf_runtime.restore_state` | `NORMAL` / `QUARANTINE` / `RECONCILING`; single row |
| Gate precondition | The gate transaction asserts `restore_state='NORMAL'` (and the admission is not quarantined) **before** the CAS; otherwise rollback, CAS affects 0 rows, no handler |
| Admission while quarantined | Rejected `503 KF_ERR_RESTORE_QUARANTINE`; no row created |
| Completion while quarantined | Refused; rows stay `DISPATCHED`/`UNKNOWN` |
| Release transaction | Reconciliation record + `restore_state='NORMAL'` + new fence generation + the §9.1.4 rebaseline, atomically |
| Authority | PM/operator-signed reconciliation record (decision 27); reviewers cannot authorise |

## 3. Fence contract

| Observation | Result |
|---|---|
| missing / unreadable / unwritable | `QUARANTINE` |
| `db_uuid` mismatch | `QUARANTINE` |
| `generation` older than the database | `QUARANTINE` |
| equal generation + `clean_shutdown` | `NORMAL` (run-scoped rule still applies) |
| equal generation + unclean shutdown | `NORMAL` (crash, not restore) |

Durability: atomic rename + fsync, written only by the single DB-worker process. **Limitation:** excluded from
backups by policy; a full-directory restore defeats it — stated in §9.1.5 §5 and §8, never hidden.

## 4. At-most-once argument (and its boundary)

- No dispatch happens unless one of: (a) the admission is `NORMAL`, never dispatched, and its contract permits
  the attempt; (b) reconciliation proved `DENIED` for an idempotent never-dispatched row.
- A `CONFIRMED` effect is terminal and never dispatched again.
- Post-restore work is blocked until the peer's gap deliveries are accounted for; if they cannot be, the system
  stays quarantined.
- **Boundary:** without the fence, detection is impossible; the guarantee is preserved by refusing service, at the
  cost of availability and manual reconciliation.

## 5. Counts (reproducible, from the committed file)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md` | **6,183** | **442,737** |
| `KYAWFORGE_v1.3.3_CHANGELOG.md` | **76** | **5,657** |
| `KYAWFORGE_v1.3.3_TRACEABILITY.md` | **109** | **6,016** |
| `KYAWFORGE_v1.3.3_RISKS.md` | **116** | **8,474** |

| Metric | v1.3.2 | v1.3.3 |
|---|---|---|
| ACs / mapped | 319 / 319 | **322 / 322** |
| Tests defined / referenced | 242 / 242 | **245 / 245** |
| AC-linked / NON-AC | 226 / 16 | **229 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 131 | **132** |
| Risks | R-01…R-31 | **R-01…R-32** |
| Vectors | V1–V136 | **V1–V140** (gap V71–V82) |
| Threats / diagrams | TH-57 / 6 | **TH-57 / 6** |

**Method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Remote HEAD verified (`8b36fd5`), v1.3.2 ancestry present | PASS |
| H1/H2/H3 enumerated with the 10:00/10:05/10:08 walkthrough | PASS |
| Arbitrary restore declared unsupported; no automatic recovery claim | PASS |
| Quarantine blocks admission, claim, dispatch, completion; gate asserts state | PASS |
| Fence contract + durability + limitation stated | PASS |
| Reconciliation evidence, outcomes and release gating | PASS |
| AC-mcp-117/118/119 mapped to T-INT-103/104/105; V137–V140 defined | PASS |
| R-32 present in §18, §19.6, §23 #19 and this document; all `OPEN` | PASS |
| §19.6 register completeness = 32 IDs | PASS |
| C9.3 counters, A–G, W1/W2, V128–V136, AC-113/114/115/116, T-INT-99/100/101/102, T-SEC-80 | PASS (unchanged) |
| R-30 metric semantics, D1–D3 / P1 / T1–T3 | PASS |
| PM Decision 20 points at v1.3.3; no stale current-version pointer | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion documents agree with the spec | PASS |

**Total: 76 / 76 documentation checks passed.**

## 7. Checks NOT run

- No restore drill, backup/restore execution, fence durability test, clock-step test, or crash injection.
- No implementation of `restore_state`, fence, reconciliation tooling or CI.
- No lint, type check, build, dependency install.
- No PM or reviewer approval, M0 closure, M1 authorisation.

## 8. Unresolved (deliberately open)

TBD-32 (guard value/profile), TBD-34 (report schema), TBD-35 (classifier), TBD-36 (telemetry),
TBD-37 (clock-guard tooling), **TBD-38 (restore fence + reconciliation tooling)**; PM decisions **21–27**;
R-01…R-32 acceptance; TBD-31.
