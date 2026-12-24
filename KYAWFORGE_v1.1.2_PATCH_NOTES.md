# KyawForge v1.1.2-spec — Review Patch Notes (rev 2)

**Base:** KYAWFORGE_FINAL_ARCHITECTURE v1.1.1-spec
**Result:** KYAWFORGE_FINAL_ARCHITECTURE v1.1.2-spec (rev 2)
**Mission:** GEMINI → GPT-6 TRANSMISSION (via PM), `APPLY_PATCH_FOR_M0_CLOSE`
**Review state:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 NOT CLOSED**
**Scope:** Documentation only. No code, no dependencies, no scaffolding. All modules `PLANNED`.

This file lists the changelog with exact modified sections and the resulting text. Unchanged
sections are omitted.

---

## 1. Changelog (exact modified sections)

| # | Patch | Exact sections modified | Nature of change |
|---|---|---|---|
| C1 | ffmpeg is an optional external OS executable; Windows/macOS IPC limitation | §0.3 (item 4), §7.2 (IPC bullet), §7.13 (table row + new paragraph), §9.3 (new matrix row), §17 (D-05), §18 (R-13) | Reworded; no architecture decision changed |
| C2 | `mcp-servers → contracts` edge | §5.1 (rules sentence), §5.2 (Mermaid graph) | Added edge `MS --> C`; L2→L0 rule stated |
| C3 | Concrete channel binding; fail closed; no silent downgrade | §10.4.3 (full replacement), §20 (new error code), §21 (defaults) | Tightened policy; Tier 3 no longer accepted by default |
| C4 | Android SDK levels | §10.4.4 (API-level row), §23 (#8) | `minSdk` 26 tentative; `targetSdk` TBD |
| C5 | Chief Architect verdict state | §0.1 (owners row + paragraph), §0.1.1 (review record), §16 (M0 row), §19.7 (sign-off), §23 (#20), §22.4 | Corrected from an earlier conditional-pass entry to `REQUEST_CHANGES` / `PENDING`; no approval claimed |

### 1.1 Preservation check

| Preserved | Evidence |
|---|---|
| Architecture decisions | D-01…D-15 intact; only D-05 rationale extended |
| COR-06 Secret Vault | §11.1 unchanged |
| COR-07 Cloud Consent | §11.2 unchanged |
| Security invariants | INV-01…INV-10 unchanged |
| Threat model | TH-01…TH-18, TB-1…TB-6 unchanged |
| Acceptance criteria | AC-* unchanged |
| Error taxonomy | All prior codes intact; one added (`KF_ERR_CB_UNAVAILABLE`) |
| Unresolved risks | R-01…R-14 intact; R-13 text extended |

---

## 2. Updated Sections (resulting text)

### 2.1 §0.1 Owners row and paragraph

> | Chief Architect | GPT-6 (**REQUEST_CHANGES / PENDING audit**, §0.1.1) | Architecture coherence, invariant enforcement, correction resolution |
>
> Chief Architect review is **not complete**. §0.1.1 records the current state as `REQUEST_CHANGES`
> with the full-document audit still `PENDING`. **M0 is not closed**, and no GPT-6 approval is claimed
> anywhere in this document. See §19 (PM approval checklist) and §23 (decisions requiring human
> approval).

### 2.2 §0.1.1 Review record (full replacement)

> | Field | Value |
> |---|---|
> | Review ref | GEMINI → GPT-6 TRANSMISSION (via PM), `APPLY_PATCH_FOR_M0_CLOSE`, 2026-12-24 |
> | Reviewer | Gemini (Research & Review) |
> | Architect verdict | `REQUEST_CHANGES` (not approved) |
> | Review state | `PENDING` — the full-document audit by GPT-6 has not been performed |
> | Conditions | C1 ffmpeg is an optional external OS executable, Windows/macOS IPC under R-13; C2 add `mcp-servers → contracts` edge; C3 fail-closed channel binding with no silent TLS-only downgrade; C4 `minSdk` 26 tentative, `targetSdk` TBD; C5 record the verdict state accurately |
> | Disposition | C1–C5 applied in v1.1.2 rev 2 (§22.4); resubmitted for GPT-6 full-document audit |
> | M0 status | **NOT CLOSED** — requires the GPT-6 audit result and PM sign-off |
> | Provenance note | No GPT-6 approval exists. No GPT-6 verdict text was attached to the relay. This record states the review state as `REQUEST_CHANGES` / `PENDING` and does not assert, imply, or predict approval. |

### 2.3 §0.3 Non-goals, item 4

> 4. **No Rust/Python default modules.** The monorepo stays TypeScript. Native helpers, if ever
>    required, are a separately approved decision (see D-14 in §17) and are not part of this baseline.
>    Optional **external OS executables** — notably `ffmpeg` — are **not** TypeScript, Rust, or Python
>    runtime dependencies: KyawForge does not bundle, install, link, or vendor them, and tools that
>    need them fail closed when they are absent (§7.13).

### 2.4 §5.1 Layering rules (appended)

> … `CLI` never imports daemon internals. `mcp-servers/*` (L2) consumes only L0 `contracts`
> and L1 `observability`; that L2 → L0 edge is drawn explicitly in §5.2 so the layer check (T-INT-01)
> matches this table.

### 2.5 §5.2 Dependency graph (full block)

```mermaid
flowchart BT
  C["contracts (L0)"]
  O["observability (L1)"]
  SV["secret-vault (L2)"]
  PS["plugin-sandbox (L2)"]
  BP["bridge-protocol (L2)"]
  IA["inference-adapters (L2)"]
  ME["memory-engine (L2)"]
  UM["update-manager (L2)"]
  MS["mcp-servers fs/git/sqlite-eval/media-srt (L2)"]
  MH["mcp-host (L3)"]
  CD["core-daemon (L4)"]
  CLI["CLI (L5)"]
  AND["android-bridge (L5)"]

  O --> C
  SV --> O
  PS --> O
  BP --> O
  IA --> O
  ME --> O
  UM --> O
  MS --> C
  MS --> O
  MH --> PS
  MH --> SV
  MH --> O
  CD --> ME
  CD --> IA
  CD --> MH
  CD --> SV
  CD --> BP
  CD --> UM
  CD --> O
  CLI --> O
  AND --> C
```

### 2.6 §7.2 `core-daemon` — IPC bullet

> - **IPC:** Unix domain socket with `0600` perms; peer UID checked via `SO_PEERCRED` (Linux) —
>   `ENFORCED` on Linux; the Windows/macOS equivalent is `TBD (R-13)`.

### 2.7 §7.13 MCP servers — table row and paragraph

> | `media-srt` | probe, extract-audio, transcode, srt read/write | `ffmpeg` is an optional **external OS executable** (not a TypeScript, Rust, or Python runtime dependency); not bundled; absent → fail closed; no network |
>
> **`ffmpeg` is not a runtime dependency.** It is an optional **external OS executable** invoked as a
> child process. No package-manager step installs it, it is not vendored, and it is not a TypeScript,
> Rust, or Python runtime dependency. If it is absent or lacks a required codec, dependent tools
> return a typed failure (`UNAVAILABLE` for the capability, `KF_ERR_TOOL_FAILED` for execution)
> instead of degrading silently. Windows/macOS availability and IPC peer-credential behaviour remain
> tracked under R-13.

### 2.8 §9.3 Platform capability matrix — added row

> | Local IPC peer-credential check (`SO_PEERCRED`) | `ENFORCED` | `ENFORCED` | N/A | `TBD (R-13)` |

### 2.9 §10.4.3 Channel binding (full replacement)

> #### 10.4.3 Channel binding — concrete check and fail-closed policy
>
> Channel binding ties a signed command to one TLS session so a command captured from a different
> session cannot be replayed into it. Three tiers are defined, and the daemon records which tier a
> device used.
>
> **Tier 1 — RFC 5705 exporter (preferred).**
> - Label `EXPORTER-kyawforge-cb-v1`; length 32 bytes; context
>   `SHA-256(daemon_id || device_id || tls_session_id)`.
> - Node.js: `tls.TLSSocket.prototype.exportKeyingMaterial(length, label, context)` — present in the
>   Node 24 baseline (verified, not assumed).
> - The command carries `channel_binding = base64(SHA-256(exporter_bytes))` and `cb_tier = "exporter"`.
> - The daemon computes the exporter on its own side of the same session and compares in constant time.
>
> **Tier 2 — RFC 5929 `tls-server-end-point` (fallback).**
> - `channel_binding = base64(SHA-256(server_certificate_DER))`; `cb_tier = "cert"`.
> - This binds to the pinned server certificate, not to session keying material, so it does **not**
>   prevent replay while that certificate remains valid. It is accepted only because the certificate
>   itself is pinned (§10.4.5).
>
> **Tier 3 — none (not accepted by default).**
> - `cb_tier = "none"` means the command is authenticated by Ed25519 plus TLS only, with no binding to
>   the session. It is **not** an accepted mode unless the operator explicitly enables the audited
>   degraded policy described below.
>
> **Fail-closed policy (binding).** Channel binding is **required** for every command class. If a
> binding cannot be established at Tier 1 or Tier 2, the command is rejected with
> `KF_ERR_CB_UNAVAILABLE`. The daemon **never silently downgrades** to TLS-only authentication.
>
> | Command class | Tier 1 | Tier 2 | Tier 3 (none) |
> |---|---|---|---|
> | `destructive` | Allow | Allow | **Always reject** — no override exists |
> | `mutate` | Allow | Allow | Reject (`KF_ERR_CB_UNAVAILABLE`) |
> | `read` | Allow | Allow | Reject (`KF_ERR_CB_UNAVAILABLE`) unless the explicit, audited policy `allow_tls_only_reads=true` is set (default `false`) |
>
> - The only non-silent exception is `allow_tls_only_reads`: opt-in, logged as an audit event on every
>   use, surfaced by `doctor`, and **never** applicable to `mutate` or `destructive`.
> - Any mismatch in any tier is `KF_ERR_CHANNEL_BINDING` and the command is rejected.
> - Platform limitation, stated plainly: exporter availability is stack-dependent. Node exposes it;
>   the Android TLS provider may not surface an RFC 5705 exporter through the standard SDK, in which
>   case the device uses Tier 2 or fails closed. Tier 1 is never assumed.

### 2.10 §10.4.4 API-level row

> | API level | `minSdk` **26 (tentative)** through `targetSdk` **TBD pending device/toolchain validation** (see §23 #8) |

### 2.11 §17 D-05

> | D-05 | TypeScript-only monorepo; no Rust/Python by default | Keeps the toolchain simple; native helpers require a separate decision (D-14); optional OS binaries such as `ffmpeg` are external tools, not modules (C1) | `PROPOSED` |

### 2.12 §18 R-13

> | R-13 | Windows/macOS isolation is weaker than Linux, and the Windows/macOS local IPC peer-credential mechanism is unspecified | Medium | Medium | `BEST_EFFORT` labels; fail closed for strict plugins; IPC peer-credential `TBD`; platform support marked planned. |

### 2.13 §19.7 Sign-off

> - [x] Research & Review (Gemini) accuracy review recorded (TRANSMISSION, 2026-12-24; C1–C5).
> - [x] Chief Architect (GPT-6) review state recorded as **`REQUEST_CHANGES` / `PENDING`** (§0.1.1).
> - [x] Conditions C1–C5 applied in v1.1.2 rev 2 (§22.4).
> - [ ] GPT-6 full-document audit result recorded (currently **`PENDING`**).
> - [ ] PM confirmation that M0 may close.
> - [ ] PM signature and date: ______________________

### 2.14 §21 Appendix B — defaults

> | Bridge | `allow_tls_only_reads` | `false` (audited; never for `mutate`/`destructive`) |

### 2.15 §22.4 Patch table

> ### 22.4 Patch v1.1.2 rev 2 (review patch)
>
> | # | Change | Sections |
> |---|---|---|
> | C1 | `ffmpeg` declared an optional **external OS executable** (not a TypeScript, Rust, or Python runtime dependency); absence fails closed. Windows/macOS IPC peer-credential tracked under R-13. | §0.3, §7.2, §7.13, §9.3, §17 (D-05), §18 (R-13) |
> | C2 | `mcp-servers → contracts` (L2 → L0) edge added; the L2 → L0 rule is stated so T-INT-01 matches §5.1. | §5.1, §5.2 |
> | C3 | Channel binding required for all command classes: RFC 5705 exporter (Tier 1), RFC 5929 cert binding (Tier 2); Tier 3 rejected with `KF_ERR_CB_UNAVAILABLE`; no silent TLS-only downgrade; audited `allow_tls_only_reads` exception for reads only. | §10.4.3, §20, §21 |
> | C4 | Android `minSdk` 26 (tentative); `targetSdk` TBD pending device/toolchain validation. | §10.4.4, §23 #8 |
> | C5 | Chief Architect review state recorded as `REQUEST_CHANGES` / `PENDING` full-document audit; no approval claimed. | §0.1, §0.1.1, §16 (M0), §19.7, §23 #20 |

### 2.16 §23 rows #8 and #20

> | 8 | Android `minSdk`/`targetSdk` | `minSdk` **26 (tentative)** / `targetSdk` **TBD** | Confirm `minSdk` 26; determine `targetSdk` after device/toolchain validation | M8 |
>
> | 20 | Chief Architect review (GPT-6) | `REQUEST_CHANGES` / `PENDING` recorded (§0.1.1) | GPT-6 full-document audit; PM decides whether M0 may close | M0 |

### 2.17 §16 M0 row

> | **M0** | Ratify v1.1.2-spec | This document circulated | **NOT CLOSED.** Requires the GPT-6 full-document audit (currently `PENDING`), PM sign-off in §19, all COR-01…COR-12 accepted, and no open blocker in §18 |

---

## 3. Status

`PATCH_READY_FOR_GPT6_REVIEW`. M0 is **not** closed. No approval is claimed.
