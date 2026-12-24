# KyawForge v1.2.9-spec — Traceability (R-26 interval, R-30 durability split)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.9-spec.md` (base `1c7b9ab`, v1.2.8-spec)
**Trigger:** GPT-6 review of v1.2.8 — two blockers
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Evidence:** documentation checks only. **No benchmark, runtime, crash-injection or product test ran.**

---

## 1. R-26 — timing definitions and cross-references

| Element | Value in v1.2.9 | Where |
|---|---|---|
| `S0` | `BEGIN IMMEDIATE` issued | §15.6 |
| `L` | write lock acquired | §15.6 |
| `S` | `:now` sampled (after `L`, once per transaction, immediately before CAS) | §15.6, §9.1.1 |
| `C` | CAS complete, `sqlite3_changes()` known | §15.6 |
| `P` | `COMMIT` durable (`synchronous=FULL`) | §15.6 |
| `t_wait` | `L − S0` — **excluded** from the guard | §15.6 |
| `t_guard` | `P − S` — **the only guarded interval** | §15.6, §9.1.1, §21 |
| Boundary | live `expiry > :now + guard`; `<=` expired; equality fails closed | §9.1.1, §15.6 |
| Bounds | `0 ≤ guard ≤ lease_ms/4`; out-of-range ⇒ `KF_ERR_MCP_CONFIG` | §9.1.1, §15.6 |
| Metric measured | `t_guard` only (never `t_wait`, never `S0 → P`) | §15.6, §23.1 |
| Selection candidate | `guard ≥ max(max(t_guard), p99.9 + 3×MAD)`; reject above cap | §15.6, §23.1 |
| No profile | static `lease_ms/8`, platform `UNVERIFIED` | §9.1.1, §15.6 |
| Status | **TBD-32 OPEN**, guard 250 ms = unvalidated candidate default | §9.1.1, §21, §23.1 |

Correctness chain: predicate evaluated at `S` with `:now`; durability at `P`; therefore `t_guard ≤ guard`
implies the accepted lease is unexpired at `P`, and `t_guard > guard` is exactly the R-26 defect. Lock wait
cannot invalidate the predicate because it precedes the sample.

## 2. R-30 — authoritative vs best-effort

| Layer | Contents | Atomic with CAS | Failure effect |
|---|---|---|---|
| Authoritative | row transition (`CLAIMED→DISPATCHED`, `dispatch_started_at`), admission/audit record required before dispatch | Yes | rollback, 0 rows, no dispatch |
| Best-effort | `kf.counter_event/v1` events | No (post-transaction) | no effect on authorization; `partial` |

| Quantity | Source of truth | If telemetry incomplete |
|---|---|---|
| `gate_commits` | authoritative row (`dispatch_started_at IS NOT NULL`) | still exact (row-derived) |
| `gate_attempts` | telemetry only | `null`, never `0` |
| `invocation_attempts` | `INVOCATION_START` event | `null`/`UNKNOWN`, never inferred |
| `external_effects` | target confirmation | `UNKNOWN` |

| Invariant | Basis | When incomplete |
|---|---|---|
| A1 ≤1 `DISPATCHED` per admission/epoch; `Σ_w gate_commits ≤ 1` | row | always evaluated |
| A2 completion needs current token/epoch and `DISPATCHED` | row | always evaluated |
| A3 `invocation_attempts ≤ gate_commits ≤ 1` per worker/epoch | events over authoritative commits | holds by construction; unknown values not counted |
| T1 `count(INVOCATION_START) ≤ count(GATE_COMMIT) ≤ 1` | complete telemetry | `NOT_EVALUATED` |
| T2/T3 orphan events | complete telemetry | `NOT_EVALUATED` |

Decision dependency: §23.4 (schema adoption) and §23.5 (authoritative per-attempt audit) are both
`PM_DECISION_REQUIRED`; TBD-36 OPEN.

## 3. Non-regression anchors (verified in the committed text)

| Anchor | Status |
|---|---|
| C9.3 glossary and equations (`invocation_attempts ≤ gate_commits ≤ 1`, `Σ_w ≤ 1`, `1 → 0` valid) | Present, unchanged |
| A–G values (0→0, 0→0, 1→1, 0→0, 1→1, 1→1, 1→0, 0→0) and W1/W2 separation | Present, unchanged |
| Stale-worker wording (attempts, zero rows, no gate commit, no handler) | Present, unchanged |
| V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80 | Present, unchanged |
| C8-A.3, C8-A.4, C8-B, C7, C6, C9 | Present, unchanged |
| No AC / test / vector / error code added or renumbered | Confirmed |

## 4. Counts (reproducible)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.9-spec.md` | **5,754** | **400,069** |
| `KYAWFORGE_v1.2.9_CHANGELOG.md` | **97** | **5,744** |
| `KYAWFORGE_v1.2.9_TRACEABILITY.md` | **124** | **6,555** |
| `KYAWFORGE_v1.2.9_RISKS.md` | **114** | **7,537** |

| Metric | v1.2.8 | v1.2.9 |
|---|---|---|
| ACs | 317 | **317** |
| ACs mapped | 317/317 | **317/317** |
| Tests defined / referenced | 240 / 240 | **240 / 240** |
| AC-linked | 224 | **224** |
| NON-AC | 16 | **16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` codes | 131 | **131** |
| Threats / risks | TH-57 / R-30 | **TH-57 / R-30** |
| Vectors | V1–V134 (gap V71–V82) | **V1–V134 (gap V71–V82)** |
| Diagrams | 6 | **6** |

**Counting method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8; the same script
reproduces v1.2.2 … v1.2.8 published values.

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.9; M0 OPEN; M1 ON HOLD; decisions pending | PASS |
| `S0/L/S/C/P` timeline present; `t_wait` excluded with argument | PASS |
| Guarded interval stated as `P − S` in §9.1.1, §15.6, §21, §23.1 | PASS |
| No `t_total` / `S0 → P` guard definition remains | PASS |
| Measurement metric restricted to `t_guard`; max + p99.9 + reject-above-cap | PASS |
| Authoritative vs best-effort table present; telemetry post-transaction | PASS |
| Attempts non-authoritative; `gate_commits` row-derived | PASS |
| Missing telemetry ⇒ `null`/`partial`, never `0` | PASS |
| Invariants split A1–A3 / T1–T3; `NOT_EVALUATED` when incomplete | PASS |
| Decision 25 present with three options and PM_DECISION_REQUIRED | PASS |
| No TBD closed; no benchmark or operational evidence claimed | PASS |
| C9.3, A–G, vectors, ACs, tests, error codes unchanged | PASS |
| Sections 0–25, fences, tables, headings; cross-references resolve | PASS |
| Companion documents agree with the full spec | PASS |

**Total: 78 / 78 documentation checks passed.**

## 6. Checks NOT run

- No lease-latency benchmark, contention run, clock-step test, crash injection.
- No telemetry/report/checker implementation; no CI job exists.
- No lint, type check, build, dependency install (no code exists).
- No PM or GPT-6 approval, M0 closure, M1 authorization.

## 7. Unresolved (deliberately open)

TBD-32 (guard value/profile), TBD-34 (report schema), TBD-35 (classifier), TBD-36 (telemetry schema),
TBD-31 (per-target survey), plus PM decisions 21–25 and R-23/R-25 acceptance.
