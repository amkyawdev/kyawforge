# KyawForge v1.2.8-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.8-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Note:** Nothing is implemented or tested. R-01…R-30 are unchanged from v1.2.7. This revision adds no
risk and closes no TBD; it prepares four PM decisions.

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
| R-23 | Stale recovery worker duplicates a non-idempotent effect | Medium | High | Epoch fencing; no auto-retry; UNKNOWN. **PM accept-or-mitigate still open; reclaim frequency depends on decision 21** |
| R-24 | Expired claim cannot be reclaimed, stalling notifications | Low | Medium | Reclaim CAS; else UNKNOWN and alert |
| R-25 | Target ignores `effect_idempotency_key` | Medium | High | Reclaim only for target-enforced contracts; **PM accept-or-mitigate still open** |
| R-26 | Expired claim passes the gate (stale timestamp / second clock) | Medium | High | Live-lease predicate with guard; **guard unvalidated — TBD-32 OPEN, decision §23.1** |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable |
| R-28 | Zero-invocation outcome misreported as success | Medium | High | `UNKNOWN` + counters separate; **report format TBD-34 OPEN, decision §23.2** |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | Low | Medium | Two-class rule §14.8 / §14.9; **checker TBD-35 OPEN, decision §23.3** |
| R-30 | Counters read as cumulative; `1 → 1` copied where no gate commit | Medium | High | Delta glossary and split rows; **telemetry schema TBD-36 OPEN, decision §23.4** |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-22 | As recorded through v1.2.6 | Unchanged |
| N-23 | "Stale worker opens the gate" phrasing could imply success | Fixed in v1.2.7; unchanged here |
| N-24 | A proposed schema in the spec could be mistaken for an adopted requirement | Every schema block is labelled PROPOSED with its decision pointer; §23 records PM_DECISION_REQUIRED |
| N-25 | The 250 ms guard default could be read as measured | §9.1.1 and §21 label it an unvalidated candidate default; TBD-32 OPEN |
| N-26 | Measurement protocols can be mistaken for executed benchmarks | §15.6 states no run has been executed and no value is validated |
| N-27 | A larger guard silently raises reclaim pressure on idempotency-limited targets | §23.4 dependency check; reclaim rate must be reported in §15.6 runs |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location | Status |
|---|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain | §10.4.4 | OPEN |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 | OPEN |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work | §7.2, §9.3 | OPEN |
| TBD-04 | Windows/macOS Job Objects | TBD | Platform work | §7.6 | OPEN |
| TBD-05 | Android exporter availability | TBD / R-15 | T-COMPAT-08 | §10.4.3 | OPEN |
| TBD-06 | GPT-6 audit of v1.2.8 | Gate | GPT-6 | §0.1.1, §19.7 | OPEN |
| TBD-07 | PM decision on M0/M1 | Gate | PM | §19.7 | OPEN |
| TBD-08 | Performance targets | TBD | D-12 | §15.3 | OPEN |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 | OPEN |
| TBD-10 | `ffmpeg` codec matrix | TBD | `media-srt` | §7.13 | OPEN |
| TBD-11 | TPM/keychain | Deferred | D-10 | §7.8 | OPEN |
| TBD-12 | Native `openat2` | Deferred | D-14 | §9.4 | OPEN |
| TBD-13 | MCP 2025-11-25/2025-03-26 verification | TBD | T-COMPAT-07 | §9.1 | OPEN |
| TBD-14 | Exporter verified only on probe host | TBD | T-COMPAT-10 | §10.4.7 | OPEN |
| TBD-15 | B1–B3 unimplemented | TBD | M1+ | §1.5, §10.3.1 | OPEN |
| TBD-16 | B5–B9 unimplemented | TBD | M1+ | §8.13, §9.1 | OPEN |
| TBD-17 | UI design review | Gate | PM + reviewer | §24.13 | OPEN |
| TBD-18 | UI implementation | TBD | After review | §24 | OPEN |
| TBD-19 | Visual/a11y verification | TBD | Post-impl | §24.9 | OPEN |
| TBD-20 | B10r2–B13r2 unimplemented | TBD | M1+ | §8.13, §9.1 | OPEN |
| TBD-21 | Per-target fencing survey | TBD | Effect-class survey | §8.13 | OPEN |
| TBD-22 | Upstream notification-header ambiguity | TBD (normative) | MCP maintainers | §9.1 | OPEN |
| TBD-23 | C1–C5 unimplemented | TBD | M1+ | §8.13, §9.1 | OPEN |
| TBD-24 | Notification profile/pipeline unimplemented | TBD | M1+ | §9.1.1 | OPEN |
| TBD-25 | Profile approval/revocation workflow | TBD | PM/ops | §9.1.1 | OPEN |
| TBD-26 | C7/C8 mechanisms unimplemented | TBD | M1+ | §9.1.1 | OPEN |
| TBD-27 | Admission retention/purge sizing | TBD | Ops | §9.1.1 | OPEN |
| TBD-28 | C8-A claim/fencing and C8-B dedup unimplemented | TBD | M1+ | §9.1.1 | OPEN |
| TBD-29 | SQLite busy/lease timing tuning | TBD | Performance validation | §8.5, §9.1.1 | OPEN |
| TBD-30 | Reclaim path and immutable effect-key implementation unverified | TBD | M1+ | §9.1.1 | OPEN |
| TBD-31 | Target-side idempotency/fencing survey | TBD | Effect-class survey | §9.1.1 | OPEN (prerequisite for decision 21 tuning) |
| TBD-32 | `claim_lease_guard_ms` value and derivation | **PM decision** | §15.6 evidence + PM | §9.1.1, §15.6, §23.1 | **OPEN — decision 21** |
| TBD-33 | C8-A.3 live-lease gate and C8-A.4 token rotation unimplemented | TBD | M1+ | §8.13, §9.1.1 | OPEN |
| TBD-34 | Invocation-accounting report schema | **PM decision** | Schema review + PM | §9.1.2, §23.2 | **OPEN — decision 22** |
| TBD-35 | Test-classification checker | **PM decision** | Extractor + fixtures + PM | §14.10, §23.3 | **OPEN — decision 23** |
| TBD-36 | Counter telemetry schema | **PM decision** | Schema review + PM | §9.1.3, §23.4 | **OPEN — decision 24** |

---

## 3. PM decision status (this revision)

| Decision | Question | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation + profile table | (a) measured p99.9+margin, (b) interim static | **PM_DECISION_REQUIRED** |
| 22 | Adopt `kf.invocation_accounting/v1` + retention/key rules | (a) DB-derived | **PM_DECISION_REQUIRED** |
| 23 | Adopt `kf.test_classification/v1` + checker | (a) spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Adopt `kf.counter_event/v1` + degraded mode | (a) stream, (b) fallback | **PM_DECISION_REQUIRED** |

No decision is taken in this document. Recommendation is advisory only.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Lease-guard measurement | Protocol defined (§15.6) | **Not executed** |
| Invocation accounting | Schema defined (§9.1.2) | Proposed only |
| Classification checker | Contract defined (§14.10) | Not built; no CI |
| Counter telemetry | Schema defined (§9.1.3) | Proposed only |
| Node exporter | Documented; probe 24.22.3 | Not verified on 24.24.0 |
| Android exporter | No standard-SDK API found | Unverified; fail closed |
| Termux ARM64 | No cgroups/userns | `ISO_PROCESS` `BEST_EFFORT` |
| `node:sqlite` | Stability 1.2 (RC), synchronous | Pinned |
| MCP notifications | Core defines none over HTTP; 202 | Extension only |
| Effect idempotency | 128-bit key + target contract | Design only; target support unverified |
| UI contrast | WCAG 2.2 computed | Not browser-verified |

**Evidence classes:** a specification, a protocol or a schema is not a measurement; a documentation
check is not a test; a computed contrast ratio is not a rendered-UI verification.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| R-01…R-30 accepted by PM | **Not yet** (unchanged) |
| N-1…N-27 acknowledged | Pending |
| TBD-32 / TBD-34 / TBD-35 / TBD-36 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| Design review | Not held |
| Guard profile ratified | No |
| Accounting schema adopted | No |
| Classifier adopted | No |
| Telemetry schema adopted | No |
