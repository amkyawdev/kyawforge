# KyawForge v1.1.9-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.8-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.9-spec.md`
**Trigger:** GPT-6 full audit of v1.1.8 → `REQUEST_CHANGES` (C6) + full regression
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C6** Notification POST validation bypass | §9.1, §9.1.1 (new), §9.7, §13.4, §14.2–14.4, §20, §21, §25 | Replace blanket bypass with profile-scoped admission; full fail-closed pipeline |
| **Regression** C1–C5 | §8.13, §9.1, §13.4, §19, §22 | Re-verified and preserved |

---

## 2. C6 — Notification POST validation bypass

**Removed.** The v1.1.8 statement that `allow_unversioned_notifications=true` "performs no header/body
validation" is gone, along with every equivalent blanket-bypass sentence (AC-mcp-32, §21 defaults,
R-19, historical C3 note).

**Upstream facts (checked against the cited 2026-07-28 source).**
- The revision states: "This revision of the core protocol defines no client-to-server
  _notifications_ over Streamable HTTP." `notifications/cancelled` is stdio-only.
- Transport mechanics: an accepted notification POST returns **202 Accepted with no body**; a
  rejected one returns an HTTP error and MAY include a JSON-RPC error without `id`.
- The "every POST request" version-header sentence does not separately clarify notification POST
  scope; KyawForge records this ambiguity and does not invent a normative requirement.

**Three layers, never conflated.**

| Layer | May local policy relax it? |
|---|---|
| Normative MCP 2026-07-28 (POST-only, Origin, 202, no client responses, `-32020`/`-32022`) | No |
| KyawForge local interoperability (notification version presence, extension methods) | Only via an explicit scoped profile |
| KyawForge security invariants (TLS/mTLS, peer authz, limits, parsing, classification, allowlist, schema, rate/replay, audit) | Never |

**Flag redesign.** `allow_unversioned_notifications` (default `false`) now means only: permit the
**absence** of `MCP-Protocol-Version` for a notification POST matching an exact
`notification_profile` and allowlisted peer and endpoint. It relaxes nothing else.

**Profile record:** `profile_id`, exact `peer_id` (no wildcard), exact `endpoint`, `methods[]`,
`allow_missing_version`, `max_body_bytes`, `rate_limit`, `issued_at`, `expires_at`, `revoked_at`,
`approved_by`. Configuration validation rejects wildcard/empty peer, empty method list, privileged
methods, missing expiry, and any global flag.

**Accepted notification class:** JSON-RPC 2.0 with `jsonrpc:"2.0"`, non-empty `method`, **no `id`**,
valid params, method allowlisted. A body with `id` is a request and is never exempt. Arbitrary JSON
is never classified as a notification.

**Privileged methods are forbidden** in notification context (write, exec, device, network,
model-invoke, approval-consuming) and are refused at config validation.

**Version states:** absent / supported / unsupported / malformed / duplicate / conflicting. Malformed
or unsupported values are **never** treated as absent; only a matching profile may allow absence.

**Fail-closed pipeline (13 steps):** TLS/mTLS + auth + peer authorization → POST + Origin →
content type + body limit → header syntax/duplicates → version classification/local policy → JSON
parse → JSON-RPC envelope → request/notification classification → method allowlist → params →
rate/replay → dispatch → audit/response (202 no body). Classification never skips an earlier check.

**Errors:** peer not allowlisted 403; profile disabled `-32600`; malformed JSON `-32700`; envelope
or `id` `-32600`; method `-32601`; privileged 403; params `-32602`; version malformed `-32020`;
unsupported `-32022`; body 413/415; rate 429. External messages are generic; audit carries
peer/profile/endpoint/method/version state/decision/reason/body hash/timestamp.

**Vectors V23–V47** cover flag on/off, peer/endpoint/profile expiry/revocation, version states,
malformed JSON, request-with-id, envelope/method/params, privileged method, Origin, content type,
body size, rate limit, replay, unauthenticated peer, and the valid path.

**New IDs:** AC-mcp-34…47; T-SEC-56…66; TH-40…42; `KF_ERR_NOTIFICATION_PROFILE`,
`KF_ERR_NOTIFICATION_METHOD`, `KF_ERR_PEER_NOT_ALLOWLISTED`, `KF_ERR_VERSION_STATE`; R-20.

## 3. Full regression — C1–C5

| Finding | Result in v1.1.9 |
|---|---|
| C1 TH-34 scope | TH-34 is DB-writes-only; external risk remains TH-36 with `TARGET_ENFORCED`/`NOT_ENFORCEABLE`, no false `ENFORCED` |
| C2 restart/TTL/waiter | Boot order, precedence, CAS, races, no post-expiry consumption preserved |
| C3 notification normativity | Preserved and further narrowed by C6; ambiguity still labelled |
| C4 precedence | Origin → version presence → version support → method headers; V19/V21/V22 consistent |
| C5 integrity | Stale current-state refs corrected to v1.1.9; historical refs labelled; counts reconciled |

## 4. Document integrity

- Stale current-state references corrected: §0.3, §6, §10.4.7, §15.3, §16, §19.1, §24.1.
- Historical references retained and labelled (§22.6–§22.11, audit checklist).
- **Line-count method:** decode UTF-8, normalize CRLF/CR to LF, count `len(splitlines())`; a trailing
  LF does not add a line; bytes are the raw UTF-8 length.
- Totals: **249 ACs**, **186 tests**, 249/249 mapped, 0 duplicates, 0 undefined, 0 test-only ACs;
  122 error codes; TH-01…TH-42; R-01…R-20; 6 diagrams.

## 5. Carry-forward

F1–F4, B1–B4, B5–B9, B10–B13, C1–C5 preserved. COR-06 vault, COR-07 consent, local-first/CPU-first,
default-deny, human approval, durable intent vs ephemeral proof, RFC 9266 exporter, fail-closed,
offline queue, tombstones/resync, no blind retry remain in force.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
