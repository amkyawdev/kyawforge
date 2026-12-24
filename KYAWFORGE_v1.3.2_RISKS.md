# KyawForge v1.3.2-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.2-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Note:** Nothing is implemented or tested. Register is **R-01…R-31**, every entry `OPEN — not PM-accepted`.
No TBD is closed.

---

## 1. Residual risks (R-01 … R-31) — all OPEN, PM acceptance only

| ID | Risk | Likelihood | Impact | Mitigation / status | PM acceptance |
|---|---|---|---|---|---|
| R-01 | In-process adapter bypasses egress broker | Medium | High | Strong mode; allowlist | `OPEN` (recommended) |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail; `BEST_EFFORT` | `OPEN` (recommended) |
| R-03 | User approves without reading | Medium | High | Binding + preview + TTL | `OPEN` |
| R-04 | `node:sqlite` minor change | Medium | Medium | Pin; isolated driver | `OPEN` |
| R-05 | Weak vault passphrase | Medium | High | scrypt; recovery code | `OPEN` |
| R-06 | Stolen Android device | Low | High | Short certs; revocation | `OPEN` |
| R-07 | Termux mistaken for sandbox | Medium | Medium | `BEST_EFFORT`; fail closed | `OPEN` |
| R-08 | Perf targets unrealistic | Medium | Low | Report-only | `OPEN` |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier | `OPEN` (recommended) |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared; locked mode | `OPEN` |
| R-11 | MCP revision drift | Medium | Medium | Negotiated revisions | `OPEN` |
| R-12 | Disk not encrypted | Medium | Medium | Vault encryption; FDE | `OPEN` |
| R-13 | Windows/macOS isolation weaker | Medium | Medium | `BEST_EFFORT`; IPC TBD | `OPEN` |
| R-14 | State lost restoring backup | Low | High | Pre-restore watermark check | `OPEN` |
| R-15 | Android lacks exporter | Medium | Medium | Probe; fail closed | `OPEN` |
| R-16 | External effect unknown after crash | Medium | High | Outbox; UNKNOWN; reconciliation | `OPEN` |
| R-17 | UI design unvalidated | Medium | Medium | Design-review gate | `OPEN` |
| R-18 | Contrast tokens regress | Medium | Medium | Measured table; T-A11Y-07 | `OPEN` |
| R-19 | Notification version policy rejects peers | Medium | Low | Profile-scoped flag | `OPEN` |
| R-20 | Notification profile misconfiguration | Medium | High | Exact binding; validator | `OPEN` |
| R-21 | Admission store outage rejects notifications | Medium | Medium | Fail closed; 503 | `OPEN` |
| R-22 | Concurrent duplicate admission double-dispatch | Medium | High | Atomic tx + partial unique index | `OPEN` |
| R-23 | Stale recovery worker duplicates a non-idempotent effect | Medium | High | Epoch fencing; no auto-retry; UNKNOWN | `OPEN` |
| R-24 | Expired claim cannot be reclaimed, stalling notifications | Low | Medium | Reclaim CAS; else UNKNOWN and alert | `OPEN` |
| R-25 | Target ignores `effect_idempotency_key` | Medium | High | Reclaim only for target-enforced contracts | `OPEN` |
| R-26 | Expired claim passes the gate (stale timestamp / second clock / undersized guard / backward clock step) | Medium | High | Guarded interval `P − S`; within-run detection (C1), rollback-below-high-water detection (C2); lease safety does not rely on cross-restart continuity because of the run-scoped rule | `OPEN` |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable | `OPEN` |
| R-28 | Zero-invocation outcome misreported as success | Medium | High | `UNKNOWN`; DB-derived `gate_commits`; `invocation_attempts` null when unobserved | `OPEN` |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | Low | Medium | Two-class rule §14.8/§14.9; checker TBD-35 | `OPEN` |
| R-30 | Counters read as cumulative; best-effort telemetry treated as authoritative | Medium | High | D1–D3 / P1 / T1–T3 separation; per-metric coverage; `null` ≠ `0` | `OPEN` |
| R-31 | An idle-window wall-clock rollback at or above the persisted high-water is undetectable from persisted state; a surviving pre-restart lease could be resurrected after it expired in real time | Medium | High | C3 documented as undetectable; run-scoped lease rule invalidates every pre-restart claim before rebaselining (AC-mcp-115/116), so no lease can be resurrected; rule is draft normative and awaits PM ratification (§23.6); implementation TBD-37 | `OPEN` |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-35 | As recorded through v1.3.1 | Unchanged |
| N-36 | Elapsed downtime is unknowable from persisted state | Not needed for lease safety; UX only |
| N-37 | A restart now abandons in-flight claims (liveness cost of the run-scoped rule) | PM ratifies the trade in §23.6 |
| N-38 | A rollback inside an idle window is undetectable (C3) | Documented; neutralised only by invalidating pre-restart leases |
| N-39 | Preserving leases across restart would need authenticated time or a trusted monotonic counter | Not available in the baseline; §23.6 option (b) |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Status |
|---|---|---|---|---|
| TBD-01 … TBD-30 | As recorded through v1.2.9 | various | — | OPEN |
| TBD-31 | Target-side idempotency/fencing survey | TBD | Effect-class survey | OPEN |
| TBD-32 | `claim_lease_guard_ms` value and per-platform profile | **PM decision 21** | §15.6 evidence + PM | **OPEN** |
| TBD-33 | C8-A.3/A.4 mechanisms unimplemented | TBD | M1+ | OPEN |
| TBD-34 | Invocation-accounting report schema | **PM decision 22** | review + PM | **OPEN** |
| TBD-35 | Test-classification checker | **PM decision 23** | extractor + fixtures + PM | **OPEN** |
| TBD-36 | Counter telemetry schema / emission point / classes | **PM decision 24** | review + PM | **OPEN** |
| TBD-37 | `kf_clock_guard` + startup invalidation/rebaseline tooling | **PM decision 26** | §23.6 + PM | **OPEN** |

---

## 3. PM decision status

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation + profile (TBD-32) | measured profile, static interim | **PM_DECISION_REQUIRED** |
| 22 | Adopt `kf.invocation_accounting/v1` with per-metric coverage (TBD-34) | DB-derived | **PM_DECISION_REQUIRED** |
| 23 | Adopt `kf.test_classification/v1` + checker (TBD-35) | spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Adopt `kf.counter_event/v1` post-transaction emission (TBD-36) | stream + row fallback | **PM_DECISION_REQUIRED** |
| 25 | Authoritative per-gate-attempt audit | (b) audit row in the successful gate transaction, else (a) | **PM_DECISION_REQUIRED** |
| 26 | Clock-continuity policy: run-scoped leases vs trusted time vs v1.3.1 semantics | (a) run-scoped leases with startup invalidation | **PM_DECISION_REQUIRED** |

No decision is taken here; recommendations are advice only.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Clock continuity / startup rule | Design only (§9.1.4) | **Not implemented, not tested** |
| Restore / reboot behaviour | Design only | Not drilled |
| Lease-guard measurement | Protocol only (§15.6) | Not executed |
| Invocation accounting / telemetry / classifier | Schemas/contract only | Proposed; no CI |
| Effect idempotency | 128-bit key + target contract | Design only |
| Node/Android exporter, Termux, `node:sqlite`, MCP revisions, UI contrast | As recorded through v1.3.1 | Unchanged |

**Evidence classes:** a design or protocol is not a measurement; a documentation check is not a test.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| Risk register R-01…R-31 | **31 IDs, all `OPEN — not PM-accepted`** |
| §19.6 acceptance record | **Empty — no PM decision recorded** |
| TBD-32 / 34 / 35 / 36 / 37 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| PM approval | **PENDING** |
| Run-scoped lease rule | Draft normative; ratification pending (decision 26) |
