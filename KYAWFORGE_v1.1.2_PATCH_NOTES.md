# KyawForge v1.1.2-spec — M0-Close Patch Notes

**Base document:** KYAWFORGE_FINAL_ARCHITECTURE v1.1.1-spec
**Result document:** KYAWFORGE_FINAL_ARCHITECTURE v1.1.2-spec
**Action ref:** GEMINI → GPT-6 TRANSMISSION (via PM), `APPLY_PATCH_FOR_M0_CLOSE`, 2026-12-24
**Scope:** Documentation only. No code, packages, scaffolding, CI runs, or deployment. Every module
remains `PLANNED`.

This file contains the changelog and the full text of every section changed by the patch. Unchanged
sections are intentionally omitted.

---

## 1. Changelog

| # | Condition | Change applied | Sections |
|---|---|---|---|
| C1 | ffmpeg vs. "no Rust/Python" contradiction; Windows/macOS IPC status | `ffmpeg` is now stated as an optional **OS binary**, explicitly not a TypeScript/Rust/Python module or package dependency, never bundled or installed, with fail-closed behaviour when absent. Windows/macOS IPC peer-credential check marked `TBD (R-13)` in both the module text and the platform matrix. | §0.3, §7.2, §7.13, §9.3, §17 (D-05) |
| C2 | Dependency graph did not show the L2 → L0 edge | Added `MS --> C` (`mcp-servers → contracts`) to the Mermaid graph and stated the L2 → L0 rule next to the layering rules, so T-INT-01 checks exactly what §5.1 declares. | §5.1, §5.2 |
| C3 | Channel binding was hand-waved | Replaced with a three-tier specification: RFC 5705 exporter (Tier 1), RFC 5929 `tls-server-end-point` (Tier 2), none (Tier 3), plus a per-command-class fail-closed table and a new terminal error `KF_ERR_CB_UNAVAILABLE`. | §10.4.3, §20, §21 |
| C4 | Android API levels left blank | Recorded `minSdk` **26 (tentative)** and `targetSdk` **TBC on device**, in the compatibility matrix and in the PM decision list. | §10.4.4, §23 #8 |
| C5 | Architect verdict not recorded | Added §0.1.1 Review record with verdict `CONDITIONAL_PASS`, conditions C1–C5, disposition, M0 status, and a provenance note; updated the owners table, §19.7 sign-off, the M0 milestone row, and §23 #20. | §0.1, §0.1.1, §16 (M0), §19.7, §23 #20 |

### 1.1 Notes on correctness

- **C3 API claim is verified, not assumed.** `tls.TLSSocket.prototype.exportKeyingMaterial` exists in
  the Node 24 baseline (`typeof` = `function`, arity 3). The document does not claim the Android TLS
  stack exposes an equivalent exporter; Tier 2/3 and the fail-closed table cover that case.
- **C5 does not fabricate an approval.** The relay did not include GPT-6's own verdict text. The
  record states `CONDITIONAL_PASS` as the **PM-relayed** verdict and carries a provenance note. M0 is
  closable once the PM confirms the verdict text.
- **No new security claim** was added without an enforcement mechanism and a stated platform
  limitation.

### 1.2 Version bookkeeping

- Header version → `v1.1.2-spec`; `Supersedes: v1.1.1-spec (and v1.1.0-spec)`.
- Added `Patch: v1.1.2 — M0-close patch (conditions C1–C5); see §22.4`.
- Updated remaining "v1.1.1" self-references (non-goals heading, monorepo tree entry, §15 report-only
  statement, §16 milestone note, §19.1 baseline confirmation, §22.3 status).
- Historical references retained deliberately: `Supersedes` line, §22.1 "v1.1.1 resolution" table, and
  the "produced for v1.1.1 or v1.1.2" status sentence.

---

## 2. Updated Sections

### 2.1 §0.1 Owners (changed row) and new §0.1.1

> | Chief Architect | GPT-6 (**conditional pass**, §0.1.1) | Architecture coherence, invariant enforcement, correction resolution |
>
> Chief Architect review is recorded as a **conditional pass** in §0.1.1. M0 is closable once the PM
> confirms that verdict (§19.7). See §19 (PM approval checklist) and §23 (decisions requiring human
> approval).
>
> #### 0.1.1 Review record
>
> | Field | Value |
> |---|---|
> | Review ref | GEMINI → GPT-6 TRANSMISSION (via PM), `APPLY_PATCH_FOR_M0_CLOSE`, 2026-12-24 |
> | Reviewer | Gemini (Research & Review) |
> | Architect verdict | `CONDITIONAL_PASS` |
> | Conditions | C1 ffmpeg is an optional OS binary, Windows/macOS IPC `TBD (R-13)`; C2 add `mcp-servers → contracts` edge; C3 concrete TLS channel binding with fail-closed policy; C4 record Android `minSdk` 26 / `targetSdk` TBC; C5 record this verdict |
> | Disposition | C1–C5 applied in v1.1.2-spec (§22.4) |
> | M0 status | **Closable**, subject to PM confirmation of the verdict text (§19.7) |
> | Provenance note | GPT-6's own verdict text was not attached to the relay. What is recorded here is the PM-relayed conditional pass and the conditions applied; it is not presented as an independently verified approval. |

### 2.2 §0.3 Non-goals, item 4 (replaced)

> 4. **No Rust/Python default modules.** The monorepo stays TypeScript. Native helpers, if ever
>    required, are a separately approved decision (see D-14 in §17) and are not part of this baseline.
>    Optional **OS binaries** — notably `ffmpeg` — are external tools, not language modules or package
>    dependencies: KyawForge does not bundle, install, or link them, and tools that need them fail
>    closed when they are absent (§7.13).

### 2.3 §5.1 Layering rules (appended sentence)

> Rules: dependencies point **downward only**; `contracts` imports nothing; no package may import
> `core-daemon`; `memory-engine` is the only package allowed to touch `node:sqlite` (via its driver
> adapter); `CLI` never imports daemon internals. `mcp-servers/*` (L2) consumes only L0 `contracts`
> and L1 `observability`; that L2 → L0 edge is drawn explicitly in §5.2 so the layer check (T-INT-01)
> matches this table.

### 2.4 §5.2 Dependency graph (full updated block)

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

> The graph is acyclic because every edge increases layer index and no edge is declared from a lower
> to a higher layer. CI MUST run a dependency-cycle check over `package.json` `dependencies` and fail
> the build on any edge that violates §5.1 or introduces a cycle (`T-INT-01`). This is a static
> check; it is specified, not implemented.

### 2.5 §7.2 `core-daemon` — IPC bullet (replaced)

> - **IPC:** Unix domain socket with `0600` perms; peer UID checked via `SO_PEERCRED` (Linux) —
>   `ENFORCED` on Linux; the Windows/macOS equivalent is `TBD (R-13)`.

### 2.6 §7.13 Bundled MCP servers — table row and new paragraph

> | `media-srt` | probe, extract-audio, transcode, srt read/write | `ffmpeg` is an optional **OS binary** (not a TS/Rust/Python module); not bundled; absent → fail closed; no network |
>
> **`ffmpeg` is not a runtime dependency.** It is an optional operating-system binary invoked as a
> child process. No package-manager step installs it, it is not vendored, and it is not a
> TypeScript/Rust/Python module. If it is absent or lacks a required codec, dependent tools return a
> typed failure (`UNAVAILABLE` for the capability, `KF_ERR_TOOL_FAILED` for execution) instead of
> degrading silently.

### 2.7 §9.3 Platform capability matrix — added row

> | Local IPC peer-credential check (`SO_PEERCRED`) | `ENFORCED` | `ENFORCED` | N/A | `TBD (R-13)` |

### 2.8 §10.4.3 Channel binding (full replacement)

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
> **Tier 3 — none.**
> - `cb_tier = "none"`; the command is authenticated by Ed25519 plus TLS only.
>
> **Fail-closed policy (binding).**
>
> | Command class | Tier 1 | Tier 2 | Tier 3 |
> |---|---|---|---|
> | `destructive` | Allow | Allow | **Reject** (`KF_ERR_CB_UNAVAILABLE`) |
> | `mutate` | Allow | Allow | Reject by default; allowed only with policy `allow_no_channel_binding=true` (audited) |
> | `read` | Allow | Allow | Allowed; tier recorded in audit |
>
> - Any mismatch is `KF_ERR_CHANNEL_BINDING` and the command is rejected.
> - Platform limitation, stated plainly: exporter availability is stack-dependent. Node exposes it;
>   the Android TLS provider may not surface an RFC 5705 exporter through the standard SDK, in which
>   case the device uses Tier 2 or Tier 3 and the tier is recorded. Tier 1 is never assumed.

### 2.9 §10.4.4 Compatibility matrix — API-level row (replaced)

> | API level | `minSdk` **26 (tentative)** through `targetSdk` **TBC on device** (see §23 #8) |

### 2.10 §17 Decision log — D-05 (replaced)

> | D-05 | TypeScript-only monorepo; no Rust/Python by default | Keeps the toolchain simple; native helpers require a separate decision (D-14); optional OS binaries such as `ffmpeg` are external tools, not modules (C1) | `PROPOSED` |

### 2.11 §19.7 Sign-off (replaced)

> - [x] Research & Review (Gemini) accuracy review recorded (TRANSMISSION, 2026-12-24; C1–C5).
> - [x] Chief Architect (GPT-6) verdict recorded as **`CONDITIONAL_PASS`** (§0.1.1).
> - [x] Conditions C1–C5 applied in v1.1.2-spec (§22.4).
> - [ ] PM confirmation of the GPT-6 verdict text (required for **unconditional** M0 close; the relay
>       did not attach GPT-6's own verdict text).
> - [ ] PM signature and date: ______________________

### 2.12 §20 Appendix A — added error code

> | `KF_ERR_CB_UNAVAILABLE` | terminal | Channel binding required at this tier but unavailable on the platform/session. |

### 2.13 §21 Appendix B — added defaults

> | Bridge | Channel-binding exporter label / length | `EXPORTER-kyawforge-cb-v1` / 32 bytes |
> | Bridge | `allow_no_channel_binding` | `false` |

### 2.14 §22.4 new subsection

> ### 22.4 Patch v1.1.2 (M0 close)
>
> | # | Change | Sections |
> |---|---|---|
> | C1 | `ffmpeg` declared an optional OS binary (not a TS/Rust/Python module or package dependency); absence fails closed. Windows/macOS IPC peer-credential marked `TBD (R-13)`. | §0.3, §7.2, §7.13, §9.3, §17 (D-05) |
> | C2 | `mcp-servers → contracts` (L2 → L0) edge added; the L2 → L0 rule is stated so T-INT-01 matches §5.1. | §5.1, §5.2 |
> | C3 | Channel binding made concrete: RFC 5705 exporter (Tier 1), RFC 5929 cert binding (Tier 2), none (Tier 3), with per-command-class fail-closed policy and `KF_ERR_CB_UNAVAILABLE`. | §10.4.3, §20, §21 |
> | C4 | Android `minSdk` 26 (tentative) and `targetSdk` TBC-on-device recorded. | §10.4.4, §23 #8 |
> | C5 | Chief Architect verdict recorded as `CONDITIONAL_PASS`, with conditions and provenance note. | §0.1, §0.1.1, §19.7 |

### 2.15 §23 Decisions requiring PM approval — rows #8 and #20 (replaced)

> | 8 | Android `minSdk`/`targetSdk` | `minSdk` **26 (tentative)** / `targetSdk` TBC | Confirm `minSdk` 26; set `targetSdk` after device survey | M8 |
>
> | 20 | Chief Architect review (GPT-6) | `CONDITIONAL_PASS` recorded (§0.1.1) | PM confirms verdict text, then M0 closes | M0 |

### 2.16 §16 Milestones — M0 row (replaced)

> | **M0** | Ratify v1.1.2-spec | This document circulated | Chief Architect conditional pass recorded (§0.1.1) with C1–C5 applied; PM confirms verdict and signs §19; all COR-01…COR-12 accepted; no open blocker in §18 |

---

## 3. M0 Closure Status

| Condition | Status |
|---|---|
| C1 ffmpeg / IPC | Applied |
| C2 graph edge | Applied |
| C3 channel binding | Applied (Node exporter verified) |
| C4 Android API levels | Applied (minSdk 26 tentative; targetSdk TBC) |
| C5 verdict recorded | Applied as `CONDITIONAL_PASS` |

**Remaining PM action:** confirm the GPT-6 verdict text. The relay carried the review conditions but
not GPT-6's own verdict sentence, so the recorded verdict is explicitly marked as PM-relayed. Once
confirmed, M0 closes.

## 4. Validation Performed

- Mermaid: 2 blocks, subgraphs balanced (5/5), fences balanced (6 markers).
- Tables: all table blocks column-consistent (0 issues).
- Headings: 151 headings, no duplicate numbers.
- Version references: all `v1.1.1` occurrences are either the `Supersedes` line, the historical
  §22.1 correction table, or an intentional "v1.1.1 or v1.1.2" status sentence.
- No implementation code, no dependency installation, no repository scaffolding.

## 5. Not Changed

Unchanged from v1.1.1: all module statuses (`PLANNED`), the twelve COR resolutions, DB worker design,
vault/consent model, update trust model, threat model, test matrix, and the report-only performance
baseline.
