# KyawForge v1.3.2-spec — Traceability (R‑26 clock continuity)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.2-spec.md`
**Baseline:** `8d8fe87` (v1.3.1, verified current remote HEAD and ancestor)
**Trigger:** independent review — persisted high‑water cannot detect an idle‑window rollback above it
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No benchmark, runtime, crash‑injection or product test ran.**

---

## 1. Detection claims and their status

| ID | Claim | Status | Where |
|---|---|---|---|
| C1 | Within one process run, a backward wall step between two consecutive `:now` samples is detectable | Provable (Δwall vs Δmonotonic) | §9.1.4 |
| C2 | A `:now` strictly below the persisted `now_high_water` is detectable | Provable (direct compare) | §9.1.4 |
| C3 | After an idle window, a rollback to a value **at or above** the high‑water is detectable | **NOT provable — undetectable from persisted state** | §9.1.4 (walkthrough), V136 |

**Reviewer's scenario:** high‑water 10:00 → wall 10:05 (idle, no commit) → wall 10:03 → restart. `10:03 ≥ 10:00`
passes, so the rollback is **not detected**. The document now says so explicitly and does not claim otherwise.

## 2. Why leases are still safe (the mechanism that closes it)

| Step (startup, one `BEGIN IMMEDIATE` transaction) | Effect |
|---|---|
| 1. Invalidate pre‑restart `CLAIMED` rows (`dispatch_started_at IS NULL`) | Idempotent contracts → reclaimable; otherwise `UNKNOWN` |
| 2. `DISPATCHED` rows → `UNKNOWN` | Effect may or may not have run; reconcile |
| 3. Rebaseline `now_high_water := :now`, `rebaseline_count+1`, reason `STARTUP_REBASELINE` | New baseline after all old leases are gone |
| 4. Audit row IDs, counts, old/new baseline | Reviewable |

No claim or gate CAS runs before the transaction commits. Basis: the DB worker is the single writer/process
(§8.1), so all live claims at startup are pre‑restart; after steps 1–2 no lease predates the baseline, so no
rollback can resurrect one — **with no trusted time source**.

| Failure mode | Detectable? | Behaviour |
|---|---|---|
| Within‑run backward step | Yes (C1) | `CLOCK_UNSAFE`, gate suspended; recovery = restart |
| Rollback below last committed `:now` | Yes (C2) | `CLOCK_UNSAFE`, gate suspended |
| Idle‑window rollback at/above high‑water (C3) | **No** | Undetected, but every affected lease was already invalidated at startup |
| Crash / restart / worker replacement | n/a | Startup invalidation + rebaseline |
| Host reboot | n/a | Same as restart |
| Backup restore / DB file replacement | n/a (continuity not established) | Startup invalidates pre‑restore leases, then rebaselines |
| Transaction rollback | Consistent | High‑water and the authorisation it accompanied revert together |
| Fresh DB | n/a | Bootstrap only when admissions empty and no clock row (`CLOCK_BASELINE_BOOTSTRAP`) |

## 3. Unknowable by construction (stated, not solved)

- True elapsed downtime.
- Whether an external effect ran during downtime (`UNKNOWN`, reconcile).
- Whether a rollback occurred inside an idle window (C3).

**External trust assumption required to keep leases across a restart:** authenticated time or a hardware
monotonic counter with a sound persistence mapping. The baseline has neither (§23.6 option b).

## 4. Section → requirement → AC → test

| Requirement | Sections | AC | Test |
|---|---|---|---|
| Startup invalidation before any claim/gate CAS | §9.1.4, §9.1.1 | AC‑mcp‑115 | T‑INT‑101 |
| Atomic rebaseline + audit + V136 limit | §9.1.4 | AC‑mcp‑116 | T‑INT‑102 |
| C1 within‑run detection | §9.1.1, §9.1.4 | AC‑mcp‑113 | T‑INT‑89 |
| C2 / `CLOCK_UNSAFE` zero‑row rejection | §9.1.1, §9.1.4 | AC‑mcp‑93/95 | T‑INT‑87 |
| Undetectable case documented | §9.1.4 | AC‑mcp‑116 | T‑INT‑102 |

## 5. Vectors

| Vector | Case | Expected |
|---|---|---|
| V135 | Startup with a live pre‑restart claim | Invalidated then rebaselined; no lease usable |
| V136 | Idle‑window rollback 10:00 → 10:05 → 10:03, restart | **Not detected**; lease already invalidated by V135 |
| V128–V134 | C9.3 counter semantics | Unchanged |

## 6. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.2-spec.md` | **6,033** | **428,082** |
| `KYAWFORGE_v1.3.2_CHANGELOG.md` | **79** | **5,115** |
| `KYAWFORGE_v1.3.2_TRACEABILITY.md` | **127** | **6,947** |
| `KYAWFORGE_v1.3.2_RISKS.md` | **113** | **7,947** |

| Metric | v1.3.1 | v1.3.2 |
|---|---|---|
| ACs / mapped | 317 / 317 | **319 / 319** |
| Tests defined / referenced | 240 / 240 | **242 / 242** |
| AC‑linked / NON‑AC | 224 / 16 | **226 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 131 | **131** |
| Risks | R‑01…R‑31 | **R‑01…R‑31** |
| Threats / diagrams | TH‑57 / 6 | **TH‑57 / 6** |
| Vectors | V1–V134 | **V1–V136** (gap V71–V82) |

**Counting method:** UTF‑8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF‑8.

## 7. Checks run (documentation only)

| Area | Result |
|---|---|
| Remote HEAD verified as `8d8fe87`, v1.3.1 in ancestry | PASS |
| C1–C3 stated with proofs/limits; C3 marked undetectable | PASS |
| Reviewer's 10:00/10:05/10:03 walkthrough present and concludes "not detected" | PASS |
| No statement claims high‑water proves continuity | PASS |
| Run‑scoped rule ordering (invalidate → rebaseline → then claims/gate) | PASS |
| Recovery is a restart; no privileged/manual rebaseline path | PASS |
| Trust‑source requirement stated for the alternative | PASS |
| R‑31 rewritten, still OPEN; 31 IDs in §18 and §19.6 | PASS |
| AC‑mcp‑115/116 + T‑INT‑101/102 mapped; V135/V136 defined | PASS |
| C9.3 counters, A–G, W1/W2, V128–V134, AC‑mcp‑113/114, T‑INT‑99/100, T‑SEC‑80 | PASS (unchanged) |
| R‑30 metric semantics and D1–D3 / P1 / T1–T3 retained | PASS |
| PM Decision 20 wording and §19.6 risk record retained | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion documents agree with the spec | PASS |

**Total: 91 / 91 documentation checks passed.**

## 8. Checks NOT run

- No clock‑step test, restore/rebuild drill, crash injection, benchmark, or startup‑ordering execution.
- No implementation of `kf_clock_guard`, the startup rule, telemetry, reports or CI.
- No lint, type check, build, dependency install.
- No PM or reviewer approval, M0 closure, M1 authorisation.

## 9. Unresolved (deliberately open)

TBD‑32 (guard value/profile), TBD‑34 (report schema), TBD‑35 (classifier), TBD‑36 (telemetry),
**TBD‑37 (clock‑guard/startup‑rule tooling)**; PM decisions **21–26** (26 ratifies the run‑scoped rule or selects
an alternative); R‑01…R‑31 acceptance; TBD‑31.
