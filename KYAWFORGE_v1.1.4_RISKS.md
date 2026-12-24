# KyawForge v1.1.4-spec — Remaining Risks and TBD Items

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.4-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**
**Note:** All items below are unresolved by design or deferred by a recorded decision. Nothing here
is implemented or tested.

---

## 1. Residual risks (R-01 … R-15)

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter bypasses the egress broker | Medium | High | Strong mode where available; static allowlist; review. Residual on Termux. |
| R-02 | TOCTOU/symlink escape without `openat2` | Medium | High | Canonical jail + re-check; `BEST_EFFORT`; native helper deferred (D-14). |
| R-03 | User approves a destructive action without reading it | Medium | High | Binding tuple + preview + short TTL + single use. Not eliminable. |
| R-04 | `node:sqlite` API changes in a minor release | Medium | Medium | Runtime pin; isolated driver; compatibility tests. |
| R-05 | Weak vault passphrase | Medium | High | scrypt; no oracle; recovery code. User-dependent. |
| R-06 | Stolen Android device with valid keys | Low | High | Short-lived certs; daemon-side revocation; optional biometric gate. |
| R-07 | Termux mistaken for a strong sandbox | Medium | Medium | `BEST_EFFORT` labels; `doctor`; fail closed for strict plugins. |
| R-08 | Performance targets unrealistic on 4 GB devices | Medium | Low | Report-only baseline (D-12). |
| R-09 | Update root-key compromise | Low | Critical | Offline root; two-tier; revocation; out-of-band rotation. |
| R-10 | Unattended vault unlock impossible | High | Medium | Declared impossible; operator secret at start; locked mode. |
| R-11 | MCP ecosystem revision drift | Medium | Medium | Negotiated revisions; reject unknown; no invented support. |
| R-12 | Disk not encrypted outside the vault | Medium | Medium | Vault encrypts secrets; recommend FDE; perms `BEST_EFFORT`. |
| R-13 | Windows/macOS isolation and IPC weaker/unspecified | Medium | Medium | `BEST_EFFORT`; IPC `TBD`; fail closed for strict plugins. |
| R-14 | Sequence/approval state lost by restoring an old DB backup | Low | High | Pre-restore watermark check; regression detection; resync/re-pair. |
| R-15 | Android TLS stack may not expose RFC 9266 exporter, disabling LAN `mutate`/`destructive` | Medium | Medium | Runtime probe; fail closed (`KF_ERR_CB_UNAVAILABLE`); `doctor`; USB/loopback. |

### 1.1 Residual notes from B1–B3 (no new risk ID assigned)

| Note | Description | Disposition |
|---|---|---|
| N-1 | A compromised device identity key can sign a tombstone and authorize skipping its own sequences (TH-25 residual) | Accepted by design: tombstone authority is exactly the device's authority; revocation and re-pair bound the window |
| N-2 | Repeated resync failure forces `NEEDS_REPAIR` and re-pairing (operational friction) | Accepted: prevents silent watermark advance; `doctor` must explain the remedy |
| N-3 | Tombstone rows accumulate for 90 days | Accepted: bounded retention; storage cost is small relative to message history |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain validation | §10.4.4, §23 #8 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work (R-13) | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects isolation | TBD | Platform work (R-13) | §7.6 |
| TBD-05 | Android exporter availability per device | TBD / R-15 | T-COMPAT-08 | §10.4.3, §10.4.4 |
| TBD-06 | GPT-6 full-document audit of v1.1.4 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision that M0 may close | Gate | PM | §19.7 |
| TBD-08 | Performance targets after 3 runs | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix per device | TBD | `media-srt` validation | §7.13 |
| TBD-11 | TPM / OS keychain integration | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` helper | Deferred | D-14 | §9.4 |
| TBD-13 | MCP `2025-11-25` / `2025-03-26` implementation verification | TBD | T-COMPAT-07 | §9.1, §14.4 |
| TBD-14 | Exporter verified only on probe host (Node 24.22.3), not pinned 24.24.0 | TBD | T-COMPAT-01 | §10.4.3 |
| TBD-15 | B1–B3 mechanisms (approval CAS, tombstone/resync, nonce CAS) are specified but not implemented and not tested | TBD | M1+ implementation | §1.5, §10.3.1–10.3.3 |

---

## 3. Risk acceptance status

| Item | Status |
|---|---|
| R-01…R-15 accepted by PM | **Not yet** — checklist §19.6 remains unchecked |
| N-1…N-3 acknowledged | Pending PM acknowledgment |
| M0 closure | **Open** — GPT-6 audit and PM sign-off outstanding |
