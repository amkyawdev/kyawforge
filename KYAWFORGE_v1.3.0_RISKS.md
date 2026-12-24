# KyawForge v1.3.0-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.0-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Note:** Nothing is implemented or tested. R-01…R-30 keep their IDs; R-26 and R-30 mitigation text was
corrected. No TBD is closed.

---

## 1. Residual risks (R-01 … R-30)

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter bypasses egress broker | Medium | High | Strong mode; allowlist |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail; `BEST_EFFORT` |
| R-03 | User approves without reading | Medium | High | Binding + preview + TTL |
| R-04 | `node:sqlite` minor change | Medium | Medium | Pin; isolated driver |
| R-05 | Weak vault passphrase | Medium | High | scrypt; recovery code |
| R-06 | Stolen Android device | Low | High | Short certs; revocation |
| R-07 | Termux mistaken for sandbox | Medium | Medium | `BEST_EFFORT`; fail closed |
| R-08 | Perf targets unrealistic | Medium | Low | Report-only |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared; locked mode |
| R-11 | MCP revision drift | Medium | Medium | Negotiated revisions |
| R-12 | Disk not encrypted | Medium | Medium | Vault encryption; FDE |
| R-13 | Windows/macOS isolation weaker | Medium | Medium | `BEST_EFFORT`; IPC TBD |
| R-14 | State lost restoring backup | Low | High | Pre-restore checks |
| R-15 | Android lacks exporter | Medium | Medium | Probe; fail closed |
| R-16 | External effect unknown after crash | Medium | High | Outbox; UNKNOWN; reconciliation |
| R-17 | UI design unvalidated | Medium | Medium | Design-review gate |
| R-18 | Contrast tokens regress | Medium | Medium | Measured table; T-A11Y-07 |
| R-19 | Notification version policy rejects peers | Medium | Low | Profile-scoped flag |
| R-20 | Notification profile misconfiguration | Medium | High | Exact binding; validator |
| R-21 | Admission store outage rejects notifications | Medium | Medium | Fail closed; 503 |
| R-22 | Concurrent duplicate admission double-dispatch | Medium | High | Atomic tx + partial unique index |
| R-23 | Stale recovery worker duplicates a non-idempotent effect | Medium | High | Epoch fencing; no auto-retry; UNKNOWN. **PM accept-or-mitigate open; reclaim rate depends on decision 21** |
| R-24 | Expired claim cannot be reclaimed, stalling notifications | Low | Medium | Reclaim CAS; else UNKNOWN and alert |
| R-25 | Target ignores `effect_idempotency_key` | Medium | High | Reclaim only for target-enforced contracts; **PM accept-or-mitigate open** |
| R-26 | Expired claim passes the gate (stale timestamp / second clock / undersized guard / **backward clock step**) | Medium | High | Guarded interval `P − S`; **regression extends apparent liveness and is fail-closed** (gate CAS suspended until `:now ≥ now_high_water`); guard value unvalidated — **TBD-32 OPEN, decision §23.1** |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable |
| R-28 | Zero-invocation outcome misreported as success | Medium | High | `UNKNOWN`; `gate_commits` DB-derived; `invocation_attempts` null when unobserved; **report schema TBD-34 OPEN, decision §23.2** |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | Low | Medium | Two-class rule §14.8/§14.9; **checker TBD-35 OPEN, decision §23.3** |
| R-30 | Counters read as cumulative; telemetry mistaken for authorization state; best-effort events treated as authoritative | Medium | High | D1–D3 (DB) / P1 (protocol) / T1–T3 (telemetry-observed) separation; per-metric coverage; `null` ≠ `0`; **schema TBD-36 OPEN, decisions §23.4 / §23.5** |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-29 | As recorded through v1.2.9 | Unchanged |
| N-30 | A backward clock step was previously described as "safe"; an operator could trust an over-long lease | Corrected: regression extends apparent liveness and is fail-closed (rule 8) |
| N-31 | Per-epoch worker attribution is limited by the single current-owner row fields | `gate_commits` authoritative at `(admission, epoch)`; worker view `UNKNOWN`/`PARTIAL` for superseded epochs unless telemetry corroborates |
| N-32 | Best-effort telemetry cannot prove the invocation inequality | P1 remains normative; T1 is `NOT_EVALUATED` when events are missing, never claimed as verified |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location | Status |
|---|---|---|---|---|---|
| TBD-01 … TBD-30 | As recorded through v1.2.9 | various | — | — | OPEN (unchanged) |
| TBD-31 | Target-side idempotency/fencing survey | TBD | Effect-class survey | §9.1.1 | OPEN (prerequisite for decision 21 tuning) |
| TBD-32 | `claim_lease_guard_ms` value and derivation | **PM decision** | §15.6 `t_guard` evidence + PM | §9.1.1, §15.6, §23.1 | **OPEN — decision 21** |
| TBD-33 | C8-A.3/A.4 mechanisms unimplemented | TBD | M1+ | §8.13, §9.1.1 | OPEN |
| TBD-34 | Invocation-accounting report schema (coverage semantics) | **PM decision** | Schema review + PM | §9.1.2, §23.2 | **OPEN — decision 22** |
| TBD-35 | Test-classification checker | **PM decision** | Extractor + fixtures + PM | §14.10, §23.3 | **OPEN — decision 23** |
| TBD-36 | Counter telemetry schema, emission point, invariant classes | **PM decision** | Schema review + PM | §9.1.3, §23.4, §23.5 | **OPEN — decisions 24 / 25** |

---

## 3. PM decision status

| Decision | Question | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation + profile table (`t_guard = P − S`) | measured max/p99.9 profile, static interim | **PM_DECISION_REQUIRED** |
| 22 | Adopt `kf.invocation_accounting/v1` incl. per-metric coverage | DB-derived | **PM_DECISION_REQUIRED** |
| 23 | Adopt `kf.test_classification/v1` + checker | spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Adopt `kf.counter_event/v1` (post-transaction emission) + degraded mode | stream + row fallback | **PM_DECISION_REQUIRED** |
| 25 | Authoritative per-gate-attempt audit | (b) audit row in the successful gate transaction, else (a) | **PM_DECISION_REQUIRED** |

No decision is taken in this document.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Lease-guard measurement | Protocol for `t_guard = P − S` (§15.6) | **Not executed** |
| Clock-regression handling | Rule 8 design only | **Not tested** |
| Invocation accounting | Schema with coverage (§9.1.2) | Proposed only |
| Classification checker | Contract (§14.10) | Not built; no CI |
| Counter telemetry | Schema + D/P/T classes (§9.1.3) | Proposed only |
| Node exporter | Documented; probe 24.22.3 | Not verified on 24.24.0 |
| Android exporter | No standard-SDK API found | Unverified; fail closed |
| Termux ARM64 | No cgroups/userns | `ISO_PROCESS` `BEST_EFFORT` |
| `node:sqlite` | Stability 1.2 (RC), synchronous | Pinned |
| MCP notifications | Core defines none over HTTP; 202 | Extension only |
| Effect idempotency | 128-bit key + target contract | Design only |
| UI contrast | WCAG 2.2 computed | Not browser-verified |

**Evidence classes:** a protocol, schema or invariant table is not a measurement; a documentation check is
not a test.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| R-01…R-30 accepted by PM | **Not yet** |
| N-1…N-32 acknowledged | Pending |
| TBD-32 / 34 / 35 / 36 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| Guard profile ratified | No |
| Accounting schema adopted | No |
| Classifier adopted | No |
| Telemetry schema adopted | No |
| Per-attempt authoritative audit adopted | No |
