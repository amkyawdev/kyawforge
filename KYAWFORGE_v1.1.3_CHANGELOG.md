# KyawForge v1.1.3-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.2-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.3-spec.md`
**Trigger:** GPT-6 technical audit of v1.1.2 → `REQUEST_CHANGES` (findings F1–F4)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 NOT CLOSED**; verdict remains `REQUEST_CHANGES` / `PENDING`
**Scope:** Documentation only. No code, dependencies, scaffolding, or source changes. All modules `PLANNED`.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **F1** Channel binding not standards-accurate; certificate binding treated as session binding | §10.4.3 (full replacement), §10.4.6, §20, §21, §22.4 (C3 note) | Replaced with RFC 9266 `tls-exporter`; `tls-server-end-point` explicitly rejected; fail-closed policy; corrected defaults and error taxonomy |
| **F2** Offline queue conflated with session proof | §1.8, §10.2, §10.3, §10.5, §13.4, §14.2, §14.3 | Split `CommandIntent` (durable) from `SessionProof` (ephemeral); reconnect rebinding; tamper/replay/expiry/duplicate/approval semantics; new acceptance criteria and tests |
| **F3** MCP revision/session accuracy | §9.1, §9.5, §9.6, §9.7, §14.4 | Added `2025-11-25`; recorded `2026-07-28` as stateless; separated protocol session, transport connection, application record; revision-keyed lifecycle and cancellation |
| **F4** Consistency and tests | §4.1, §7.1, §7.2, §7.7, §7.12, §13.3, §14.2–14.4, §20, §21, §24 | Updated contracts, interfaces, diagram, trust boundary, threat model, errors, defaults, test matrix, references |

---

## 2. F1 — TLS channel binding (RFC 9266)

**Before (v1.1.2):** a three-tier model where RFC 5929 `tls-server-end-point` certificate binding was
accepted as a fallback for `mutate`, and Tier 3 (no binding) was accepted for `read`.

**After (v1.1.3):**
- Binding type is **`tls-exporter`** (RFC 9266), with the RFC-fixed inputs:
  label `EXPORTER-Channel-Binding`, zero-length context, 32 bytes.
- TLS 1.3 is required for the bridge; TLS 1.2 + EMS is mentioned only to explain RFC scope and is
  not accepted.
- `tls-server-end-point` **MUST NOT** be accepted as channel binding and **MUST NOT** authorize
  `mutate`/`destructive`.
- `mutate`/`destructive` **always fail closed** without a genuine session binding
  (`KF_ERR_CB_UNAVAILABLE`); there is no certificate-only or TLS-only downgrade.
- `read` may use an explicit, audited `allow_tls_only_reads=true` (default `false`), surfaced by
  `doctor`, and never for `mutate`/`destructive`.
- Evidence is labelled: a **local API probe** on Node 24.22.3 / OpenSSL 3.5.10 (32-byte exporter,
  equal on both ends, different across sessions) — not a product test, not CI, and not Android
  verification.

## 3. F2 — Durable intent vs per-session proof

**Before:** a single `CommandEnvelope` carried both the signed command and a "channel binding"
value, and the offline queue could hold a session-derived value.

**After:**
- `CommandIntent` (durable, queued): `intent_version`, `command_id`, `device_id`, `daemon_id`,
  `command_class`, `tool_id`, `args_canonical`, `payload_sha256`, `approval_ref`, `client_seq`,
  `idempotency_key`, `issued_at`, `expires_at`, `nonce`, `signature`. The signature MUST cover all of
  these.
- `SessionProof` (ephemeral, never queued or persisted): `command_id`, `intent_hash`, `cb_type`,
  `exporter`, `daemon_nonce`, `daemon_id`, `device_id`, `proof_issued_at`, `signature`.
- Reconnect flow: fresh TLS 1.3 session → fresh `daemon_nonce` (60 s) → both compute the exporter →
  device signs `SessionProof` → daemon verifies signature, `intent_hash`, exporter (constant time),
  nonce, expiry, sequence, idempotency, approval → one atomic UoW.
- The queue MUST NOT store an exporter, session identifier, or proof.
- Expired queued intent requires fresh approval + new intent + new signature + new idempotency key.
- New failure semantics: `KF_ERR_INTENT_TAMPERED`, `KF_ERR_SESSION_PROOF`.

## 4. F3 — MCP revisions and session semantics

**Before:** two revisions listed (`2025-06-18`, `2026-07-28`), and `2026-07-28` was described
ambiguously as "session semantics are revision-specific".

**After — verified revision history:**

| Revision | Transport | Lifecycle / session |
|---|---|---|
| `2024-11-05` | stdio; HTTP+SSE | `initialize` |
| `2025-03-26` | stdio; Streamable HTTP introduced | `initialize`; `Mcp-Session-Id`; GET stream; resumability |
| `2025-06-18` | stdio; Streamable HTTP | `initialize`; session; `MCP-Protocol-Version` after init |
| `2025-11-25` | stdio; Streamable HTTP | `initialize`; session; Origin 403 |
| `2026-07-28` | stdio; Streamable HTTP (stateless) | **No `initialize`; no protocol session; `Mcp-Session-Id` removed** |

- `2026-07-28` adds `server/discover`, removes the GET stream, uses `subscriptions/listen` and MRTR,
  and removes `ping`. Cancellation on HTTP is stream closure, not a notification.
- Three concepts are separated: MCP protocol session, transport connection, and KyawForge
  application connection record.
- Revision-keyed adapters; unknown revision → `KF_ERR_MCP_VERSION_UNSUPPORTED`; semantics mismatch →
  `KF_ERR_MCP_REVISION_SEMANTICS`.

## 5. F4 — Consistency

- Contracts: `CommandEnvelope` replaced by `CommandIntent` + `SessionProof`; `verifySessionProof`
  added.
- Module interfaces updated: `core-daemon`, `bridge-protocol`, `android-bridge`.
- Architecture diagram edge now reads "Streamable HTTP + mTLS + RFC 9266 tls-exporter proof".
- Trust boundary TB-3 and threat model updated; new TH-19…TH-22.
- Error taxonomy +3 codes (96 total); defaults corrected; R-15 added; release gates extended.
- New §24 Appendix C — authoritative references; TOC updated.

## 6. Preservation

| Item | Status |
|---|---|
| COR-06 Secret Vault (§11.1) | Unchanged |
| COR-07 Cloud Consent (§11.2) | Unchanged |
| INV-01…INV-10 | Unchanged |
| TH-01…TH-18, TB-1…TB-6 | Preserved (TH-04 extended; TH-19…22 added) |
| AC-* prior criteria | Preserved (new criteria appended) |
| D-01…D-15 | Preserved |
| R-01…R-14 | Preserved (R-15 added) |
| Module status | 100% `PLANNED` |

## 7. Version bookkeeping

- Header: `v1.1.3-spec`, supersedes `v1.1.2-spec` (and v1.1.1, v1.1.0).
- Patch line: `v1.1.3 — GPT-6 audit corrections F1–F4; see §22.5`.
- Review state: `REQUEST_CHANGES` / `PENDING`; `PATCH_READY_FOR_GPT6_REVIEW`; M0 **NOT CLOSED**.
