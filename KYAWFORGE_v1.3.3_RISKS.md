# KyawForge v1.3.3-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Note:** Nothing is implemented or tested. Register is **R-01…R-32**, every entry `OPEN — not PM-accepted`.
No TBD is closed.

---

## 1. Residual risks (R-01 … R-32) — all OPEN, PM acceptance only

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
| R-14 | State lost restoring backup | Low | High | Watermark check; **see R-32 — the watermark cannot prove freshness** | `OPEN` |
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
| R-26 | Expired claim passes the gate (stale timestamp / second clock / undersized guard / backward clock step) | Medium | High | Guarded interval `P − S`; C1/C2 detection; run-scoped leases remove reliance on cross-restart continuity | `OPEN` |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable | `OPEN` |
| R-28 | Zero-invocation outcome misreported as success | Medium | High | `UNKNOWN`; DB-derived `gate_commits`; `invocation_attempts` null when unobserved | `OPEN` |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | Low | Medium | Two-class rule §14.8/§14.9; checker TBD-35 | `OPEN` |
| R-30 | Counters read as cumulative; best-effort telemetry treated as authoritative | Medium | High | D1–D3 / P1 / T1–T3 separation; per-metric coverage; `null` ≠ `0` | `OPEN` |
| R-31 | Idle-window wall-clock rollback at or above the persisted high-water is undetectable; a surviving pre-restart lease could be resurrected | Medium | High | C3 documented; run-scoped lease rule invalidates every pre-restart claim before rebaselining | `OPEN` |
| R-32 | A backup restore resurrects a pre-snapshot `ADMITTED` row whose effect already ran, and drops post-snapshot admissions/effects | Medium | Critical | Restore declared unsupported as recovery; `RESTORE_QUARANTINE` blocks admission/claim/dispatch/completion; optional out-of-database fence; PM/operator-authorized reconciliation required. **Residual: undetectable without the fence; manual work proportional to un-reconciled admissions; PM decision §23.7; TBD-38** | `OPEN` |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-39 | As recorded through v1.3.2 | Unchanged |
| N-40 | A restore cannot be detected from database-local state | Stated; freshness must come from outside the rollback domain |
| N-41 | The continuity fence is defeated by a full-directory restore | Stated; quarantine + reconciliation is the fallback |
| N-42 | Post-restore service is withheld indefinitely without evidence | Intended: at-most-once over availability |
| N-43 | Restore costs manual work proportional to un-reconciled admissions | Intended; PM ratifies in decision 27 |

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
| TBD-37 | Clock-guard and startup-invalidation tooling | **PM decision 26** | §23.6 + PM | **OPEN** |
| TBD-38 | Restore fence + reconciliation tooling | **PM decision 27** | §23.7 + PM | **OPEN** |

---

## 3. PM decision status

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation + profile (TBD-32) | measured-profile derivation, static interim | **PM_DECISION_REQUIRED** |
| 22 | Adopt `kf.invocation_accounting/v1` with per-metric coverage (TBD-34) | DB-derived | **PM_DECISION_REQUIRED** |
| 23 | Adopt `kf.test_classification/v1` + checker (TBD-35) | spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Adopt `kf.counter_event/v1` post-transaction emission (TBD-36) | stream + row fallback | **PM_DECISION_REQUIRED** |
| 25 | Authoritative per-gate-attempt audit | (b) audit row in the successful gate transaction, else (a) | **PM_DECISION_REQUIRED** |
| 26 | Clock-continuity policy: run-scoped leases vs trusted time vs v1.3.1 semantics | (a) run-scoped leases with startup invalidation | **PM_DECISION_REQUIRED** |
| 27 | Restore policy: fence + quarantine authority + reconciliation | (a) quarantine plus optional external fence, PM-authorized release | **PM_DECISION_REQUIRED** |

No decision is taken here; recommendations are advice only.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Restore quarantine / fence / reconciliation | Design only (§9.1.5) | **Not implemented, not tested** |
| Clock continuity / run-scoped rule | Design only (§9.1.4) | Not tested |
| Lease-guard measurement | Protocol only (§15.6) | Not executed |
| Invocation accounting / telemetry / classifier | Schemas only | Proposed; no CI |
| Effect idempotency | 128-bit key + target contract | Design only |
| Node/Android exporter, Termux, `node:sqlite`, MCP revisions, UI contrast | As recorded through v1.3.2 | Unchanged |

**Evidence classes:** a design or protocol is not a measurement; a documentation check is not a test.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| Risk register R-01…R-32 | **32 IDs, all `OPEN — not PM-accepted`** |
| §19.6 acceptance record | **Empty — no PM decision recorded** |
| TBD-32 / 34 / 35 / 36 / 37 / 38 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| PM approval | **PENDING** |
| Restore policy | Draft normative; fence deployment and release authority pending decision 27 |
