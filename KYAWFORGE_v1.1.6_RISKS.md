# KyawForge v1.1.6-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.6-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Note:** Nothing is implemented or tested. All modules are `PLANNED`; no component is `STUBBED` or
`VERIFIED`.

---

## 1. Residual risks (R-01 … R-17)

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter bypasses the egress broker | Medium | High | Strong mode where available; allowlist; review |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail + re-check; `BEST_EFFORT` |
| R-03 | User approves without reading | Medium | High | Binding tuple + preview + short TTL + single use |
| R-04 | `node:sqlite` API change in a minor release | Medium | Medium | Runtime pin; isolated driver |
| R-05 | Weak vault passphrase | Medium | High | scrypt; no oracle; recovery code |
| R-06 | Stolen Android device with valid keys | Low | High | Short-lived certs; revocation; biometric gate |
| R-07 | Termux mistaken for a strong sandbox | Medium | Medium | `BEST_EFFORT` labels; fail closed |
| R-08 | Performance targets unrealistic on 4 GB | Medium | Low | Report-only baseline (D-12) |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier; revocation |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared impossible; locked mode |
| R-11 | MCP revision drift | Medium | Medium | Negotiated revisions; reject unknown |
| R-12 | Disk not encrypted outside vault | Medium | Medium | Vault encryption; recommend FDE |
| R-13 | Windows/macOS isolation and IPC weaker/unspecified | Medium | Medium | `BEST_EFFORT`; IPC `TBD` |
| R-14 | State lost by restoring an old DB backup | Low | High | Pre-restore checks; resync/re-pair |
| R-15 | Android may lack RFC 9266 exporter | Medium | Medium | Runtime probe; fail closed |
| R-16 | External effect outcome unknown after crash | Medium | High | Outbox; `EXEC_UNKNOWN`; reconciliation; no blind retry |
| R-17 | UI/UX design unvalidated (accessibility, localization, approval-preview usability) | Medium | Medium | Design-review gate (§24.13); measurable ACs; no implementation before review |

### 1.1 Residual notes (no new ID)

| Note | Description | Disposition |
|---|---|---|
| N-4 | One command per TLS connection increases handshakes | Accepted for replay resistance |
| N-5 | Header mirroring adds a second source of truth | Accepted; server rejects divergence |
| N-6 | Reconciliation can block automation | Accepted over silent duplicate effects |
| N-7 | Tombstone/outbox rows accumulate | Accepted; bounded retention |
| N-8 | Approval-wait timeout may frustrate slow users | Accepted; new intent/approval is the safe path |
| N-9 | Design system may not survive contact with real devices/fonts | Accepted; design-review gate and device testing are required before implementation |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain validation | §10.4.4, §23 #8 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work (R-13) | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects isolation | TBD | Platform work (R-13) | §7.6 |
| TBD-05 | Android exporter availability per device | TBD / R-15 | T-COMPAT-08 | §10.4.3, §10.4.7 |
| TBD-06 | GPT-6 full-document audit of v1.1.6 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision that M0 may close; M1 release from hold | Gate | PM | §19.7 |
| TBD-08 | Performance targets after 3 runs | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix per device | TBD | `media-srt` validation | §7.13 |
| TBD-11 | TPM / OS keychain integration | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` helper | Deferred | D-14 | §9.4 |
| TBD-13 | MCP `2025-11-25` / `2025-03-26` implementation verification | TBD | T-COMPAT-07 | §9.1, §14.4 |
| TBD-14 | Exporter verified only on probe host (24.22.3), not pinned 24.24.0 | TBD | T-COMPAT-10 | §10.4.7 |
| TBD-15 | B1–B3 mechanisms unimplemented/untested | TBD | M1+ implementation | §1.5, §10.3.1–10.3.3 |
| TBD-16 | B5–B9 mechanisms unimplemented/untested | TBD | M1+ implementation | §8.13, §9.1, §10.3.4, §10.4.7 |
| TBD-17 | UI design review (§24.13) not yet held | Gate | PM + design reviewer | §24.13 |
| TBD-18 | UI implementation not started | TBD | After design review | §24 |
| TBD-19 | Visual, usability, accessibility, and localization verification not performed | TBD | Post-implementation | §24.9, §24.15 |

---

## 3. Runtime/device feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Node `exportKeyingMaterial` | Documented; local probe on 24.22.3/OpenSSL 3.5.10 (32-byte, endpoint-equal, per-connection-different) | Documented + probe; **not** verified on 24.24.0 |
| Android RFC 9266 exporter | No documented standard-SDK API found | **Unverified**; fail closed |
| Android TLS 1.3 mTLS | Provider/device dependent | Unverified per device |
| Termux ARM64 | No cgroups, no user namespaces, seccomp not ours | `ISO_PROCESS` `BEST_EFFORT` |
| `node:sqlite` | Stability 1.2 (RC), synchronous only | Pinned; isolated driver |
| MCP headers | Checked against raw 2026-07-28 MDX + changelog | `Mcp-Method`/`Mcp-Name` introduced in 2026-07-28 (SEP-2243); `-32020`/`-32022` |
| External effects | SQLite cannot roll them back | Outbox/reconciliation; at-most-once |
| UI | No implementation; no visual verification | `PLANNED`; design-review gate required |

**Evidence classes:** specification/documentation checks are not tests; a local API probe is not a
product test; no UI has been visually verified.

---

## 4. Risk acceptance status

| Item | Status |
|---|---|
| R-01…R-17 accepted by PM | **Not yet** — §19.6 unchecked |
| N-1…N-9 acknowledged | Pending PM acknowledgment |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| Design review (TBD-17) | Not held |
