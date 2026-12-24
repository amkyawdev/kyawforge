# KyawForge v1.2.0-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.0-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Note:** Nothing is implemented or tested. All modules are `PLANNED`; no component is `STUBBED` or
`VERIFIED`.

---

## 1. Residual risks (R-01 … R-21)

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter bypasses the egress broker | Medium | High | Strong mode; allowlist; review |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail; `BEST_EFFORT` |
| R-03 | User approves without reading | Medium | High | Binding tuple + preview + short TTL |
| R-04 | `node:sqlite` minor-version change | Medium | Medium | Runtime pin; isolated driver |
| R-05 | Weak vault passphrase | Medium | High | scrypt; recovery code |
| R-06 | Stolen Android device | Low | High | Short-lived certs; revocation |
| R-07 | Termux mistaken for strong sandbox | Medium | Medium | `BEST_EFFORT`; fail closed |
| R-08 | Perf targets unrealistic on 4 GB | Medium | Low | Report-only baseline |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared impossible; locked mode |
| R-11 | MCP revision drift | Medium | Medium | Negotiated revisions |
| R-12 | Disk not encrypted outside vault | Medium | Medium | Vault encryption; FDE advice |
| R-13 | Windows/macOS isolation and IPC weaker | Medium | Medium | `BEST_EFFORT`; IPC TBD |
| R-14 | State lost restoring old DB backup | Low | High | Pre-restore checks |
| R-15 | Android may lack RFC 9266 exporter | Medium | Medium | Probe; fail closed |
| R-16 | External effect outcome unknown after crash | Medium | High | Outbox; `EXEC_UNKNOWN`; reconciliation |
| R-17 | UI design unvalidated | Medium | Medium | Design-review gate |
| R-18 | Contrast/focus tokens regress | Medium | Medium | Measured table; T-A11Y-07 |
| R-19 | Notification version policy may reject peers | Medium | Low | Profile-scoped flag; exact binding |
| R-20 | Notification profile misconfiguration broadens acceptance | Medium | High | No wildcard; exact binding; validator; expiry |
| R-21 | Notification admission/audit store outage rejects all notifications | Medium | Medium | Fail closed; 503; no unaudited dispatch; alerting |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 | One command per TLS connection increases handshakes | Accepted |
| N-5 | Header mirroring adds a second source of truth | Accepted; divergence rejected |
| N-6 | Reconciliation can block automation | Accepted over duplicates |
| N-7 | Tombstone/outbox rows accumulate | Accepted; bounded |
| N-8 | Approval-wait timeout may frustrate | Accepted; fresh intent/approval |
| N-9 | Design system may not survive real devices/fonts | Accepted; review + device testing |
| N-10 | `NOT_ENFORCEABLE` targets may duplicate after a stale wake-up | Residual; manual reconciliation |
| N-11 | 60 s wait may be shorter than a human decision | Accepted; safe abort |
| N-12 | MCP notification-POST header wording is ambiguous upstream | Labelled ambiguity; local policy; TBD-22 |
| N-13 | Notification profiles add configuration surface | Exact binding, validator, expiry, audit |
| N-14 | Admission store outage rejects notifications | Deliberate fail-closed trade-off (R-21) |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain validation | §10.4.4, §23 #8 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects isolation | TBD | Platform work | §7.6 |
| TBD-05 | Android exporter availability | TBD / R-15 | T-COMPAT-08 | §10.4.3, §10.4.7 |
| TBD-06 | GPT-6 audit of v1.2.0 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision on M0 closure / M1 release | Gate | PM | §19.7 |
| TBD-08 | Performance targets after 3 runs | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix per device | TBD | `media-srt` validation | §7.13 |
| TBD-11 | TPM / OS keychain integration | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` helper | Deferred | D-14 | §9.4 |
| TBD-13 | MCP `2025-11-25` / `2025-03-26` verification | TBD | T-COMPAT-07 | §9.1, §14.4 |
| TBD-14 | Exporter verified only on probe host 24.22.3 | TBD | T-COMPAT-10 | §10.4.7 |
| TBD-15 | B1–B3 mechanisms unimplemented | TBD | M1+ | §1.5, §10.3.1–10.3.3 |
| TBD-16 | B5–B9 mechanisms unimplemented | TBD | M1+ | §8.13, §9.1, §10.3.4, §10.4.7 |
| TBD-17 | UI design review not held | Gate | PM + design reviewer | §24.13 |
| TBD-18 | UI implementation not started | TBD | After design review | §24 |
| TBD-19 | Visual/usability/a11y/localization verification not performed | TBD | Post-implementation | §24.9, §24.15 |
| TBD-20 | B10r2–B13r2 mechanisms unimplemented | TBD | M1+ | §8.13, §9.1, §24.5 |
| TBD-21 | Per-target fencing capability unsurveyed | TBD | Effect-class survey | §8.13 |
| TBD-22 | MCP notification-POST header ambiguity needs official clarification | TBD (normative) | MCP maintainers | §9.1 |
| TBD-23 | C1–C5 mechanisms unimplemented | TBD | M1+ | §8.13, §9.1, §13.4 |
| TBD-24 | Notification profile/pipeline unimplemented | TBD | M1+ | §9.1.1 |
| TBD-25 | Profile approval/revocation workflow unspecified operationally | TBD | PM/ops | §9.1.1 |
| TBD-26 | C7/C8 mechanisms (version-source matrix, durable admission, crash recovery) unimplemented | TBD | M1+ | §9.1.1 |
| TBD-27 | Admission retention/purge job and audit-store sizing unverified | TBD | Ops validation | §9.1.1 |

---

## 3. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Node `exportKeyingMaterial` | Documented; local probe 24.22.3/OpenSSL 3.5.10 | Documented + probe; not verified on 24.24.0 |
| Android RFC 9266 exporter | No documented standard-SDK API found | **Unverified**; fail closed |
| Android TLS 1.3 mTLS | Provider/device dependent | Unverified |
| Termux ARM64 | No cgroups/userns; seccomp not ours | `ISO_PROCESS` `BEST_EFFORT` |
| `node:sqlite` | Stability 1.2 (RC), synchronous | Pinned; isolated driver |
| MCP notification POSTs | Core defines none over Streamable HTTP; 202 semantics | Extension profile only |
| Durable admission | SQLite UoW can commit a row before dispatch | Design only; not implemented |
| External effect fencing | Per-target capability unknown | TBD-21 |
| UI contrast | WCAG 2.2 formula on exact tokens | Computed; not browser-verified |
| UI rendering | No implementation | Not verified |

**Evidence classes:** specification/documentation checks are not tests; a local API probe is not a
product test; computed contrast is not a rendered-UI verification.

---

## 4. Acceptance status

| Item | Status |
|---|---|
| R-01…R-21 accepted by PM | **Not yet** |
| N-1…N-14 acknowledged | Pending |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| Design review | Not held |
