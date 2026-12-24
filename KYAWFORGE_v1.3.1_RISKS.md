# KyawForge v1.3.1-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.1-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Note:** Nothing is implemented or tested. The register is **R-01…R-31**; every entry is
`OPEN — not PM-accepted`. No TBD is closed.

---

## 1. Residual risks (R-01 … R-31) — all OPEN, PM acceptance only

| ID | Risk | Likelihood | Impact | Mitigation / status | PM acceptance |
|---|---|---|---|---|---|
| R-01 | In-process adapter bypasses egress broker | Medium | High | Strong mode; allowlist | `OPEN` (recommended, §23 #19) |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail; `BEST_EFFORT` | `OPEN` (recommended, §23 #19) |
| R-03 | User approves without reading | Medium | High | Binding + preview + TTL | `OPEN` |
| R-04 | `node:sqlite` minor change | Medium | Medium | Pin; isolated driver | `OPEN` |
| R-05 | Weak vault passphrase | Medium | High | scrypt; recovery code | `OPEN` |
| R-06 | Stolen Android device | Low | High | Short certs; revocation | `OPEN` |
| R-07 | Termux mistaken for sandbox | Medium | Medium | `BEST_EFFORT`; fail closed | `OPEN` |
| R-08 | Perf targets unrealistic | Medium | Low | Report-only | `OPEN` |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier | `OPEN` (recommended, §23 #19) |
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
| R-26 | Expired claim passes the gate (stale timestamp / second clock / undersized guard / backward clock step) | Medium | High | Guarded interval `P − S`; fail-closed on regression with `now_high_water` (§9.1.4); recovery unauthorised | `OPEN` |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable | `OPEN` |
| R-28 | Zero-invocation outcome misreported as success | Medium | High | `UNKNOWN`; DB-derived `gate_commits`; `invocation_attempts` null when unobserved | `OPEN` |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | Low | Medium | Two-class rule §14.8/§14.9; checker TBD-35 | `OPEN` |
| R-30 | Counters read as cumulative; best-effort telemetry treated as authoritative | Medium | High | D1–D3 / P1 / T1–T3 separation; per-metric coverage; `null` ≠ `0` | `OPEN` |
| R-31 | **Clock high-water rebaseline run without invalidating live claims, or without authorisation, silently extending lease authorisation** | **Medium** | **High** | **§9.1.4 procedure requires invalidation, one-transaction baseline + `rebaseline_count` + authorisation ref, audited IDs; authority PM decision §23.6; tooling TBD-37** | **`OPEN`** |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-32 | As recorded through v1.3.0 | Unchanged |
| N-33 | `now_high_water` continuity cannot be proven after a restore without the documented watermark check | Fail-closed; recovery authorised only via §23.6 |
| N-34 | A rebaseline abandons live work (`CLAIMED`→expired, `DISPATCHED`→`UNKNOWN`) | Intended trade; invalidation precedes the baseline move |
| N-35 | Review completion is not PM acceptance | §0.1 and §23 #20 state reviewer authority explicitly |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Status |
|---|---|---|---|---|
| TBD-01 … TBD-30 | As recorded through v1.2.9 | various | — | OPEN |
| TBD-31 | Target-side idempotency/fencing survey | TBD | Effect-class survey | OPEN |
| TBD-32 | `claim_lease_guard_ms` value and per-platform profile | **PM decision 21** | §15.6 evidence + PM | **OPEN** |
| TBD-33 | C8-A.3/A.4 mechanisms unimplemented | TBD | M1+ | OPEN |
| TBD-34 | Invocation-accounting report schema (per-metric coverage) | **PM decision 22** | review + PM | **OPEN** |
| TBD-35 | Test-classification checker | **PM decision 23** | extractor + fixtures + PM | **OPEN** |
| TBD-36 | Counter telemetry schema / emission point / classes | **PM decision 24** (and 25) | review + PM | **OPEN** |
| **TBD-37** | **`kf_clock_guard` and rebaseline tooling** | **PM decision 26** | §23.6 procedure + PM | **OPEN** |

---

## 3. PM decision status

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation + profile (TBD-32) | measured max/p99.9 profile, static interim | **PM_DECISION_REQUIRED** |
| 22 | Adopt `kf.invocation_accounting/v1` with per-metric coverage (TBD-34) | DB-derived | **PM_DECISION_REQUIRED** |
| 23 | Adopt `kf.test_classification/v1` + checker (TBD-35) | spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Adopt `kf.counter_event/v1` post-transaction emission (TBD-36) | stream + row fallback | **PM_DECISION_REQUIRED** |
| 25 | Authoritative per-gate-attempt audit | (b) audit row in the successful gate transaction, else (a) | **PM_DECISION_REQUIRED** |
| 26 | Clock high-water rebaseline authority/procedure (R-26/R-31, TBD-37) | (a) manual PM-approved rebaseline with claim invalidation | **PM_DECISION_REQUIRED** |

No decision is taken here; recommendations are advice only.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Clock guard / recovery | Design only (§9.1.4) | **Not implemented, not tested** |
| Lease-guard measurement | Protocol only (§15.6) | Not executed |
| Invocation accounting | Schema only (§9.1.2) | Proposed |
| Classification checker | Contract only (§14.10) | Not built; no CI |
| Counter telemetry | Schema only (§9.1.3) | Proposed |
| Effect idempotency | 128-bit key + target contract | Design only |
| Node/Android exporter, Termux, `node:sqlite`, MCP revisions, UI contrast | As recorded in v1.3.0 | Unchanged |

**Evidence classes:** a design, protocol or schema is not a measurement; a documentation check is not a test.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| Risk register R-01…R-31 | **31 IDs, all `OPEN — not PM-accepted`** |
| §19.6 acceptance record | **Empty — no PM decision recorded** |
| R-01/R-02/R-09 | Recommendation only (§23 #19) |
| TBD-32 / 34 / 35 / 36 / 37 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| PM approval | **PENDING** |
| Reviewer approval | Not applicable — reviewers cannot approve |
