# KyawForge v1.1.5-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.5-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Note:** Nothing here is implemented or tested. All modules are `PLANNED`; no component is
`STUBBED` or `VERIFIED`.

---

## 1. Residual risks (R-01 … R-16)

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter bypasses the egress broker | Medium | High | Strong mode where available; static allowlist; review. Residual on Termux. |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail + re-check; `BEST_EFFORT`; native helper deferred (D-14). |
| R-03 | User approves a destructive action without reading it | Medium | High | Binding tuple + preview + short TTL + single use. Not eliminable. |
| R-04 | `node:sqlite` API changes in a minor release | Medium | Medium | Runtime pin; isolated driver; compatibility tests. |
| R-05 | Weak vault passphrase | Medium | High | scrypt; no oracle; recovery code. User-dependent. |
| R-06 | Stolen Android device with valid keys | Low | High | Short-lived certs; revocation; optional biometric gate. |
| R-07 | Termux mistaken for a strong sandbox | Medium | Medium | `BEST_EFFORT` labels; `doctor`; fail closed for strict plugins. |
| R-08 | Performance targets unrealistic on 4 GB devices | Medium | Low | Report-only baseline (D-12). |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier; revocation; out-of-band rotation. |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared impossible; operator secret at start; locked mode. |
| R-11 | MCP ecosystem revision drift | Medium | Medium | Negotiated revisions; reject unknown; no invented support. |
| R-12 | Disk not encrypted outside the vault | Medium | Medium | Vault encrypts secrets; recommend FDE; perms `BEST_EFFORT`. |
| R-13 | Windows/macOS isolation and IPC weaker/unspecified | Medium | Medium | `BEST_EFFORT`; IPC `TBD`; fail closed for strict plugins. |
| R-14 | Sequence/approval state lost by restoring an old DB backup | Low | High | Pre-restore watermark check; regression detection; resync/re-pair. |
| R-15 | Android TLS stack may not expose an RFC 9266 exporter | Medium | Medium | Runtime probe; fail closed; `doctor`; USB/loopback. |
| R-16 | External effect outcome may be unknown after a crash | Medium | High | Durable execution/outbox; `EXEC_UNKNOWN`; reconciliation; no blind retry; at-most-once external semantics. |

### 1.1 Residual notes from B5–B9 (no new ID assigned)

| Note | Description | Disposition |
|---|---|---|
| N-4 | One command per TLS connection increases connection churn (handshake per command) | Accepted: stronger replay resistance; cost is a TLS handshake per command on a paired LAN/USB link |
| N-5 | Header mirroring adds bytes per request and a second source of truth | Accepted: server rejects divergence (`-32020`); mirrors are routing aids, never authority |
| N-6 | `EXEC_RECONCILIATION_REQUIRED` can block automation until a human decides | Accepted: preferred over silent duplicate effects |
| N-7 | Tombstone and outbox rows accumulate (90-day retention) | Accepted: bounded; storage small relative to history |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain validation | §10.4.4, §23 #8 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work (R-13) | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects isolation | TBD | Platform work (R-13) | §7.6 |
| TBD-05 | Android exporter availability per device | TBD / R-15 | T-COMPAT-08 | §10.4.3, §10.4.7 |
| TBD-06 | GPT-6 full-document audit of v1.1.5 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision that M0 may close; M1 release from hold | Gate | PM | §19.7 |
| TBD-08 | Performance targets after 3 runs | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix per device | TBD | `media-srt` validation | §7.13 |
| TBD-11 | TPM / OS keychain integration | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` helper | Deferred | D-14 | §9.4 |
| TBD-13 | MCP `2025-11-25` / `2025-03-26` implementation verification | TBD | T-COMPAT-07 | §9.1, §14.4 |
| TBD-14 | Exporter verified only on probe host (24.22.3), not pinned 24.24.0 | TBD | T-COMPAT-10 | §10.4.7 |
| TBD-15 | B1–B3 mechanisms unimplemented and untested | TBD | M1+ implementation | §1.5, §10.3.1–10.3.3 |
| TBD-16 | B5–B9 mechanisms (connection lifecycle, headers, outbox, replay, namespaces) unimplemented and untested | TBD | M1+ implementation | §8.13, §9.1, §10.3.4, §10.4.7 |

---

## 3. Runtime/device feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Node.js 24 `exportKeyingMaterial` | Documented (added v13.10/v12.17); local probe Node 24.22.3 / OpenSSL 3.5.10: 32-byte exporter, equal on both ends, different per connection | Documented + local probe; **not** verified on 24.24.0 |
| Android RFC 9266 exporter | No documented standard-SDK API found in reviewed sources | **Unverified**; runtime probe required; fail closed if absent |
| Android TLS 1.3 mTLS | Platform/provider dependent | Unverified per device (T-COMPAT-05/08) |
| Termux ARM64 | No cgroups, no user namespaces, seccomp not ours | `ISO_PROCESS` `BEST_EFFORT` only |
| `node:sqlite` | Stability 1.2 (Release candidate), synchronous only | Pinned; isolated driver; no async wrapper |
| MCP headers | Checked against 2026-07-28 spec/changelog | `Mcp-Method`/`Mcp-Name` introduced in 2026-07-28 (SEP-2243); `-32020`/`-32022` confirmed |
| External effects | SQLite cannot roll them back | Outbox/reconciliation design; at-most-once external |

**Evidence classes.** Specification/documentation checks are not tests. A local API probe is not a
product test. No component is `STUBBED` or `VERIFIED`.

---

## 4. Risk acceptance status

| Item | Status |
|---|---|
| R-01…R-16 accepted by PM | **Not yet** — §19.6 remains unchecked |
| N-1…N-7 acknowledged | Pending PM acknowledgment |
| M0 closure | **Open** |
| M1 | **ON HOLD** |
