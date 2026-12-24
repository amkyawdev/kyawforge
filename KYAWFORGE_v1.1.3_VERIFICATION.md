# KyawForge v1.1.3-spec — Verification, Risks/TBD, and References

**Document under test:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.3-spec.md`
**Gate:** commit only if document consistency checks pass
**Result:** **33 / 33 PASS** — commit authorized (documentation only)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 NOT CLOSED**

---

## 1. Patch Verification Checklist (finding → section → acceptance test)

| Finding | Requirement | Section | Acceptance test(s) | Verified in document |
|---|---|---|---|---|
| F1 | Binding uses RFC 9266 `tls-exporter` with fixed label/context/length | §10.4.3 | T-SEC-20, AC-bridge-19 | PASS |
| F1 | `tls-server-end-point` is not a session binding and is rejected | §10.4.3, §10.4.6 | T-SEC-20, AC-bridge-19 | PASS |
| F1 | `mutate`/`destructive` fail closed without genuine binding | §10.4.3, §10.5 | T-SEC-15, AC-bridge-19 | PASS |
| F1 | Degraded read-only mode is opt-in, audited, in `doctor`, never for mutate/destructive | §10.4.3, §21, AC-bridge-20 | T-SEC-16, AC-bridge-20 | PASS |
| F1 | No platform support assumed; Node probe labelled as a probe | §10.4.3, §24 | — (evidence classification) | PASS |
| F2 | Durable intent separated from per-connection proof | §1.8, §10.2 | T-UNIT-09 | PASS |
| F2 | Signature covers intent, target, expiry, approval, payload hash, sequence, idempotency | §10.2 | AC-bridge-18 | PASS |
| F2 | Queue never stores exporter/session/proof | §10.2 | AC-bridge-15, T-INT-15 | PASS |
| F2 | Reconnect creates fresh exporter + fresh proof binding intent hash | §10.3 | AC-bridge-16, T-INT-15 | PASS |
| F2 | Replay into another session rejected | §10.3 | AC-bridge-17, T-INT-17 | PASS |
| F2 | Altered queued intent rejected | §10.3 | AC-bridge-18, T-INT-16 | PASS |
| F2 | Atomic ordering: seq + idempotency + approval + effect + audit | §10.3 | AC-bridge-22/23, T-SEC-18/19 | PASS |
| F2 | Expired queued intent needs new approval/intent/signature | §10.2, §10.3 | AC-bridge-21, T-SEC-17 | PASS |
| F3 | Revision history includes `2025-11-25` | §9.1 | T-COMPAT-06 | PASS |
| F3 | `2026-07-28` is stateless: no session, no `Mcp-Session-Id`, no `initialize` | §9.1 | AC-bridge-24, AC-mcp-07, T-INT-18 | PASS |
| F3 | Protocol session vs transport connection vs application record separated | §9.1, §9.5 | AC-mcp-07 | PASS |
| F3 | Revision-keyed lifecycle and cancellation | §9.1, §9.5, §9.6 | AC-mcp-08, T-COMPAT-07 | PASS |
| F3 | Unsupported revision fails closed | §9.1 | AC-mcp-07 | PASS |
| F4 | Contracts, interfaces, diagram, trust boundary updated | §1.8, §4.1, §7.1/7.2/7.7/7.12, §13.3 | Consistency checks | PASS |
| F4 | Error taxonomy, defaults, risks, gates updated | §20, §21, §18, §14.7 | Consistency checks | PASS |
| F4 | Acceptance tests added for all nine required cases | §10.5, §14.2–14.4 | See §2 | PASS |

### 1.1 The nine required acceptance cases

| Required case | Test ID | Document location |
|---|---|---|
| Offline queue reconnect with fresh exporter | T-INT-15 / AC-bridge-16 | §14.2, §10.5 |
| Altered queued command rejection | T-INT-16 / AC-bridge-18 | §14.2, §10.5 |
| Replay into a different TLS session rejection | T-INT-17 / AC-bridge-17 | §14.2, §10.5 |
| Exporter unavailable | T-SEC-15 / AC-bridge-19 | §14.3, §10.5 |
| Expired queued command | T-SEC-17 / AC-bridge-21 | §14.3, §10.5 |
| Duplicate idempotency | T-SEC-18 / AC-bridge-22 | §14.3, §10.5 |
| Approval consumed exactly once | T-SEC-19 / AC-bridge-23 | §14.3, §10.5 |
| Read-only degraded mode boundaries | T-SEC-16 / AC-bridge-20 | §14.3, §10.5 |
| MCP revision negotiation and session semantics | T-COMPAT-07 / AC-mcp-07, AC-mcp-08 | §14.4, §9.7 |

**Important:** these are **defined, not executed**. No acceptance test has been run; every module
remains `PLANNED`.

---

## 2. Document Consistency Check

| Check | Result | Detail |
|---|---|---|
| Version is `v1.1.3-spec` | PASS | |
| Review state `PATCH_READY_FOR_GPT6_REVIEW` | PASS | |
| Verdict `REQUEST_CHANGES` | PASS | |
| No approval claim | PASS | 0 occurrences |
| Mermaid balanced | PASS | 3 diagrams (context, dependency, sequence) |
| Fences balanced / only Mermaid | PASS | 8 markers |
| Tables column-consistent | PASS | 0 mismatches |
| Heading numbers unique | PASS | 0 duplicates |
| Sections 0–24 present | PASS | |
| All `§` references resolve | PASS | 0 dangling |
| COR-01…COR-12 | PASS | |
| INV-01…INV-10 | PASS | |
| R-01…R-15 | PASS | |
| TH-01…TH-22 | PASS | |
| COR-06 Secret Vault preserved | PASS | §11.1 unchanged |
| COR-07 Cloud Consent preserved | PASS | §11.2 unchanged |
| Error codes | PASS | 96 distinct |
| RFC 9266 + correct label | PASS | |
| `SessionProof` + signature coverage | PASS | |
| Exporter never persisted | PASS | |
| `tls-server-end-point` rejected | PASS | |
| No silent downgrade | PASS | |
| `2025-11-25` present; `2026-07-28` stateless | PASS | |
| `server/discover` present | PASS | |
| Android `minSdk` 26 / `targetSdk` TBD | PASS | |
| `MS --> C` edge | PASS | |
| ffmpeg external OS executable | PASS | |
| Modules `PLANNED` | PASS | 13 |

**Totals:** 2,944 lines · 25,032 words · 169,469 bytes · 33/33 checks.

---

## 3. Remaining Risks and TBD Items

| ID | Item | Type | Blocked on | Location |
|---|---|---|---|---|
| TBD-01 | Android `targetSdk` | TBD | Device/toolchain validation | §10.4.4, §23 #8 |
| TBD-02 | `minSdk` 26 confirmation | TBD | Device survey | §10.4.4 |
| TBD-03 | Windows/macOS IPC peer-credential | TBD | Platform work (R-13) | §7.2, §9.3 |
| TBD-04 | Windows/macOS Job Objects isolation | TBD | Platform work (R-13) | §7.6 |
| TBD-05 | Android exporter availability per device | TBD / R-15 | T-COMPAT-08 | §10.4.3, §10.4.4 |
| TBD-06 | GPT-6 full-document audit of v1.1.3 | Gate | GPT-6 | §0.1.1, §19.7 |
| TBD-07 | PM decision that M0 may close | Gate | PM | §19.7 |
| TBD-08 | Performance targets after 3 runs | TBD | D-12 | §15.3 |
| TBD-09 | Windows/macOS support level | TBD | Decision #18 | §23 |
| TBD-10 | `ffmpeg` codec matrix per device | TBD | `media-srt` validation | §7.13 |
| TBD-11 | TPM / OS keychain integration | Deferred | D-10 | §7.8 |
| TBD-12 | Native `openat2` helper | Deferred | D-14 | §9.4 |
| TBD-13 | MCP `2025-11-25` and `2025-03-26` implementation verification | TBD | T-COMPAT-07 | §9.1, §14.4 |
| TBD-14 | Node exporter verified only on the probe host (24.22.3), not the pinned 24.24.0 | TBD | CI/T-COMPAT-01 | §10.4.3 |
| R-15 | Android TLS stack may lack RFC 9266 exporter, disabling LAN `mutate`/`destructive` | Risk | Runtime probe | §18 |

---

## 4. Authoritative References Used

| Reference | Used for | Evidence class |
|---|---|---|
| RFC 8446 §7.5 (TLS 1.3 Exporters) | Exporter construction | Specification verification |
| RFC 9266 (Channel Bindings for TLS 1.3) | `tls-exporter`, label `EXPORTER-Channel-Binding`, zero-length context, 32 bytes, TLS-version/renegotiation conditions | Specification verification |
| RFC 5705 (Keying Material Exporters) | Exporter interface for TLS ≤ 1.2 | Specification verification |
| RFC 5929 (Channel Bindings for TLS) | `tls-server-end-point` semantics (not session binding) | Specification verification |
| RFC 7627 (Extended Master Secret) | TLS < 1.3 exporter condition | Specification verification |
| Node.js v24 `tls` docs (`tlsSocket.exportKeyingMaterial`) | API name, arguments, OpenSSL delegation | Documentation verification |
| OpenSSL `SSL_export_keying_material` | Semantics behind the Node API | Documentation verification |
| MCP `2026-07-28` changelog + Streamable HTTP page | Stateless model, session removal, `server/discover`, `subscriptions/listen`, MRTR, `ping` removal, protocol-version header | Specification verification |
| MCP `2025-11-25` transports + changelog | Session model, `MCP-Protocol-Version`, Origin 403 | Specification verification |
| MCP `2025-06-18` transports | `MCP-Protocol-Version` after init, session model | Specification verification |
| MCP `2025-03-26` transports | Streamable HTTP introduction, sessions, GET stream, resumability | Specification verification |
| MCP `2024-11-05` transports | HTTP+SSE legacy transport | Specification verification |
| Local Node TLS probe | 32-byte exporter, endpoint agreement, cross-session difference | **Local API probe only** |

### 4.1 Evidence classification

| Class | Meaning | What was done |
|---|---|---|
| Specification verification | Text compared against the authoritative source | RFCs and MCP pages checked |
| Documentation verification | API surface checked in vendor docs | Node/OpenSSL docs checked |
| Local API probe | Ran a small local experiment | TLS 1.3 exporter on Node 24.22.3 / OpenSSL 3.5.10 |
| Product/CI test | Executed test suite against the implementation | **None — nothing is implemented** |

No external test suite was run. No implementation verification is claimed.

---

## 5. Commit Gate

All 33 document consistency checks pass, the contradiction review is clean (TLS 1.3-only policy,
no certificate-binding acceptance, no exporter persistence, no session on `2026-07-28`), and the
evidence classes are labelled. **Commit authorized for documentation only.**

**Final status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 NOT CLOSED**.
