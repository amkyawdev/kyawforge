# KyawForge v1.2.6-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.6-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Note:** Nothing is implemented or tested. All modules are `PLANNED`; no component is `STUBBED` or
`VERIFIED`. v1.2.6 adds R-30; R-01…R-29 are unchanged from v1.2.5.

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
| R-23 | Stale recovery worker duplicates a non-idempotent effect | Medium | High | Epoch fencing; no auto-retry; UNKNOWN |
| R-24 | Expired claim cannot be reclaimed, stalling notifications | Low | Medium | Reclaim CAS; else UNKNOWN and alert |
| R-25 | Target ignores `effect_idempotency_key`, allowing duplicate effects on retry | Medium | High | Reclaim only for target-enforced idempotent contracts; no exactly-once claim |
| R-26 | Expired claim passes the dispatch gate because expiry used a stale timestamp or a second clock | Medium | High | One `:now` per transaction after `BEGIN IMMEDIATE`; live-lease predicate with guard |
| R-27 | A retry reuses an old `claim_token` | Low | High | Token never reused; epoch incremented; effect key immutable |
| R-28 | A zero-invocation outcome after the gate commit is misreported as success | Medium | High | `DISPATCHED` without completion becomes `UNKNOWN`; counters separate; reconciliation |
| R-29 | Coverage reporting conflates AC-linked tests with non-AC verification | Low | Medium | Two-class rule (§14.8), §14.9 obligation table, explicit counts; dual/missing classification forbidden |
| R-30 | Crash-window counters are read as cumulative, or `1 → 1` is copied into rows with no gate commit, overstating invocations in telemetry or audits | Medium | High | Per-worker/per-epoch delta glossary with invariants (§9.1.1); crash table rebuilt with subjects and split rows; V128–V134; telemetry implementation unverified (TBD-36) |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 | One command per TLS connection increases handshakes | Accepted |
| N-5 | Header mirroring adds a second source of truth | Accepted; divergence rejected |
| N-6 | Reconciliation can block automation | Accepted over duplicates |
| N-7 | Tombstone/outbox rows accumulate | Accepted; bounded |
| N-8 | Approval-wait timeout may frustrate | Accepted |
| N-9 | Design system may not survive real devices | Accepted; review + device tests |
| N-10 | `NOT_ENFORCEABLE` targets may duplicate after stale wake-up | Residual; reconciliation |
| N-11 | 60 s wait may be shorter than a decision | Accepted; safe abort |
| N-12 | Upstream notification-header ambiguity | Labelled; TBD-22 |
| N-13 | Notification profiles add config surface | Exact binding; validator |
| N-14 | Admission store outage rejects notifications | Deliberate fail-closed (R-21) |
| N-15 | Stale recovery worker can duplicate a non-idempotent effect | Residual; exactly-once not promised (R-23) |
| N-16 | Reclaim depends on target-enforced idempotency | Conservative: no idempotency → UNKNOWN (R-25) |
| N-17 | The read-to-commit interval can still exceed the lease guard | Residual and stated (R-26) |
| N-18 | Token rotation adds per-attempt bookkeeping | Accepted (R-27) |
| N-19 | A committed gate can end with zero handler invocations | Documented: `UNKNOWN` + reconciliation (R-28) |
| N-20 | Non-AC verification evidence can be skipped because it is not an AC | Explicit class + release gate (§14.7–§14.9); R-29 |
| N-21 | Compatibility/performance cells may be reported without runtime/device context | §14.9 evidence column requires per-cell context |
| N-22 | Counter values are easy to misread as cumulative totals | Glossary states delta scope, invariants and per-subject rows; R-30 |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain | §10.4.4 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects | TBD | Platform work | §7.6 |
| TBD-05 | Android exporter availability | TBD / R-15 | T-COMPAT-08 | §10.4.3 |
| TBD-06 | GPT-6 audit of v1.2.6 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision on M0/M1 | Gate | PM | §19.7 |
| TBD-08 | Performance targets | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix | TBD | `media-srt` | §7.13 |
| TBD-11 | TPM/keychain | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` | Deferred | D-14 | §9.4 |
| TBD-13 | MCP 2025-11-25/2025-03-26 verification | TBD | T-COMPAT-07 | §9.1 |
| TBD-14 | Exporter verified only on probe host | TBD | T-COMPAT-10 | §10.4.7 |
| TBD-15 | B1–B3 unimplemented | TBD | M1+ | §1.5, §10.3.1 |
| TBD-16 | B5–B9 unimplemented | TBD | M1+ | §8.13, §9.1 |
| TBD-17 | UI design review | Gate | PM + reviewer | §24.13 |
| TBD-18 | UI implementation | TBD | After review | §24 |
| TBD-19 | Visual/a11y verification | TBD | Post-impl | §24.9 |
| TBD-20 | B10r2–B13r2 unimplemented | TBD | M1+ | §8.13, §9.1 |
| TBD-21 | Per-target fencing survey | TBD | Effect-class survey | §8.13 |
| TBD-22 | Upstream notification-header ambiguity | TBD (normative) | MCP maintainers | §9.1 |
| TBD-23 | C1–C5 unimplemented | TBD | M1+ | §8.13, §9.1 |
| TBD-24 | Notification profile/pipeline unimplemented | TBD | M1+ | §9.1.1 |
| TBD-25 | Profile approval/revocation workflow | TBD | PM/ops | §9.1.1 |
| TBD-26 | C7/C8 mechanisms unimplemented | TBD | M1+ | §9.1.1 |
| TBD-27 | Admission retention/purge sizing | TBD | Ops | §9.1.1 |
| TBD-28 | C8-A claim/fencing and C8-B dedup unimplemented | TBD | M1+ | §9.1.1 |
| TBD-29 | SQLite busy/lease timing tuning | TBD | Performance validation | §8.5, §9.1.1 |
| TBD-30 | Reclaim path and immutable effect-key implementation unverified | TBD | M1+ | §9.1.1 |
| TBD-31 | Target-side idempotency/fencing support survey | TBD | Effect-class survey | §9.1.1 |
| TBD-32 | `claim_lease_guard_ms` final value | TBD | Performance validation | §9.1.1, §21 |
| TBD-33 | C8-A.3 live-lease gate and C8-A.4 token rotation unimplemented | TBD | M1+ | §8.13, §9.1.1 |
| TBD-34 | C9 invocation-accounting report format | TBD | Ops/observability | §9.1.1, §21 |
| TBD-35 | Machine-checkable enforcement of the two-class test rule | TBD | M1+ tooling | §14.8–§14.9 |
| TBD-36 | Telemetry/audit schema that emits `gate_commits`, `invocation_attempts`, `external_effects` as per-worker/per-epoch deltas | TBD | Ops/observability + M1+ | §9.1.1, §21 |

---

## 3. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Node exporter | Documented; probe 24.22.3 | Not verified on 24.24.0 |
| Android exporter | No standard-SDK API found | Unverified; fail closed |
| Termux ARM64 | No cgroups/userns | `ISO_PROCESS` `BEST_EFFORT` |
| `node:sqlite` | Stability 1.2 (RC), synchronous | Pinned |
| MCP notifications | Core defines none over HTTP; 202 | Extension only |
| Reclaim CAS | SQLite `BEGIN IMMEDIATE` + affected-row check | Design only |
| Live-lease gate | `BEGIN IMMEDIATE` + `:now` after lock + guard | Design only |
| Invocation accounting | Durable state + process-local control flow | Design only; crash outcome cannot be atomic |
| Counter deltas | Specification rule + vectors | Design only; telemetry TBD-36 |
| Effect idempotency | 128-bit key + target contract | Design only; target support unverified |
| UI contrast | WCAG 2.2 computed | Not browser-verified |

**Evidence classes:** specification/documentation checks are not tests; a local API probe is not a
product test; computed contrast is not a rendered-UI verification.

---

## 4. Acceptance status

| Item | Status |
|---|---|
| R-01…R-29 accepted by PM | **Not yet** |
| R-30 acknowledged | Pending |
| N-1…N-22 acknowledged | Pending |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| Design review | Not held |
| Guard value ratified (TBD-32) | Not ratified |
| Invocation-accounting format (TBD-34) | Not defined |
| Counter telemetry schema (TBD-36) | Not defined |
| Two-class CI classifier (TBD-35) | Not built |
