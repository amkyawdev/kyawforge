# KyawForge v1.1.5-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.4-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.5-spec.md`
**Trigger:** GPT-6 full-document audit of v1.1.4 → `REQUEST_CHANGES` (B5–B9)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Documentation only. No code, dependencies, scaffolding, CI, or deployment. All modules `PLANNED`.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **B5** Connection lifecycle | §10.3, §10.3.4, §10.4.3, §10.4.6, §10.4.7 (new), §10.5, §13.4, §14.2–14.4, §20, §21 | One authentication per TLS connection; explicit phase table and state diagram; exporter memory-only and connection-scoped; reconnect always fresh; fail closed |
| **B6** MCP header contract | §9.1, §9.5, §9.7, §14.2–14.4, §20, §21 | Exact `MCP-Protocol-Version` / `Mcp-Method` / `Mcp-Name` / `Mcp-Param-{Name}` applicability; `-32020`/`-32022`; sentinel encoding; duplicate/unexpected rejection; older-revision rules |
| **B7** External effects | §8.4, §8.13 (new), §10.3, §10.5, §13.4, §14.2–14.4, §20, §21 | Durable execution/outbox; ten `EXEC_*` states; crash windows; reconciliation; retry policy; no exactly-once external claim |
| **B8** Duplicate replay | §10.3, §10.3.4 (new), §10.5, §14.2–14.4, §20 | Separate first-execution and duplicate-replay paths; no re-consumption; conflict/in-flight rules; uniqueness and CAS predicates |
| **B9** Approval vs execution | §1.5, §8.13, §10.3.1, §10.5, §13.4 | Separate namespaces; `PENDING` is approval-only; all execution states prefixed `EXEC_`; terminal immutability preserved |

---

## 2. B5 — TLS channel-binding connection lifecycle

**Rule.** One TLS connection authenticates exactly one command. The `daemon_nonce`, the RFC 9266
exporter, and the `SessionProof` are single-use per connection.

- Phase table and `stateDiagram-v2`: `CONN_OPEN → CONN_TLS → CONN_CHALLENGE → CONN_PROOF →
  CONN_VERIFIED → CONN_AUTHORIZED → CONN_DISPATCHED → CONN_RESPONSE → CONN_CLOSING → CONN_CLOSED`.
- Exporter derived once after the handshake, held only in memory, discarded at close. Never cached,
  persisted, or moved to another connection.
- After `CONN_VERIFIED` the connection is bound to one `command_id`; a second command is rejected
  with `KF_ERR_CONNECTION_REUSE` and the connection is closed.
- Keep-alive cannot carry a second authenticated command; HTTP/2 multiplexing is not used for
  authenticated commands.
- Reconnect always performs a new handshake, nonce, exporter, and proof.
- Authorization is evaluated only after `CONN_VERIFIED`; no external effect begins before the
  authorization UoW commits.
- `mutate`/`destructive` fail closed if the exporter cannot be produced or verification fails. No
  certificate-only or TLS-only fallback.

**Feasibility, stated precisely**

| Platform | Evidence | Status |
|---|---|---|
| Node.js 24 | `exportKeyingMaterial` documented; local probe (Node 24.22.3 / OpenSSL 3.5.10) gave matching 32-byte exporters that differed per connection | Documented + local probe; **not** verified on pinned 24.24.0 |
| Android | No documented standard-SDK RFC 9266 exporter found in reviewed sources | **Unverified**; runtime probe required; absent → fail closed |

## 3. B6 — MCP 2026-07-28 Streamable HTTP header contract

Checked directly against the 2026-07-28 specification and changelog:

| Header | Source | Applicability |
|---|---|---|
| `MCP-Protocol-Version` | `_meta` version | Every POST; must equal `_meta["io.modelcontextprotocol/protocolVersion"]` |
| `Mcp-Method` | body `method` | All requests |
| `Mcp-Name` | `params.name` / `params.uri` | `tools/call`, `resources/read`, `prompts/get` only |
| `Mcp-Param-{Name}` | `x-mcp-header` | `tools/call` where declared |

- Validation failure → HTTP 400 with JSON-RPC **`-32020` (`HeaderMismatch`)**; unsupported version →
  400 with **`-32022`**; unknown method → 404 with `-32601`.
- Header names case-insensitive; values case-sensitive.
- Sentinel encoding `=?base64?<base64>?=`; plain-ASCII values matching the sentinel must also be
  encoded; servers decode before comparing.
- Duplicate security-relevant headers and undeclared `Mcp-Param-*` are rejected (KyawForge strictness,
  labelled implementation-specific).
- `2025-06-18`/`2025-11-25` do not define `Mcp-Method`/`Mcp-Name`; `2025-03-26` does not define
  `MCP-Protocol-Version`. No cross-revision mixing.

## 4. B7 — SQLite transaction versus external side effects

- §8.4 now states explicitly that a UoW cannot roll back filesystem, process, network, `ffmpeg`, or
  device effects.
- New §8.13 defines the durable execution model: `executions`, `outbox`, `effect_attempts`.
- Ten states: `EXEC_ACCEPTED`, `EXEC_AUTHORIZED`, `EXEC_QUEUED`, `EXEC_DISPATCHING`,
  `EXEC_EFFECT_STARTED`, `EXEC_SUCCEEDED`, `EXEC_FAILED`, `EXEC_UNKNOWN`,
  `EXEC_RECONCILIATION_REQUIRED`, `EXEC_ABORTED`.
- Crash-window table covers before dispatch, after dispatch before effect, during the effect, and
  after the effect before result commit.
- Reconciliation probes (file stat/hash, git state, process exit, media output, device ack);
  undeterminable outcomes escalate to `EXEC_RECONCILIATION_REQUIRED`.
- Retry only when no effect started or failure is definite; non-idempotent uncertain outcomes are
  never blindly retried.
- Claims: exactly-once **database** transitions, at-most-once **external execution per attempt**,
  idempotent **replay**. No exactly-once external side effects.

## 5. B8 — Duplicate replay and atomic consumption

| Path | Trigger | Database | Effect |
|---|---|---|---|
| First execution | no committed idempotency record | nonce + sequence + idempotency + approval CAS + execution/outbox + audit in one UoW | queued once |
| Duplicate replay | same key, same payload hash | none | none; stored result returned |
| Conflict | same key, different hash | none | reject `KF_ERR_IDEMPOTENCY_CONFLICT` |

- In-flight duplicate → `KF_ERR_DUPLICATE_INFLIGHT` with execution state; no second effect.
- Concurrent same nonce → one winner (`KF_ERR_NONCE_REPLAY`); concurrent same key → one insert.
- Uniqueness and compare-and-set predicates listed for idempotency, nonce, sequence, approval,
  execution, and outbox.

## 6. B9 — Approval PENDING semantics

- Approval states remain the seven §1.5 states; **`PENDING` is approval-only**.
- Execution states are a separate namespace and are all prefixed `EXEC_`; no execution state is
  named `PENDING`, and the two are never compared.
- Approval binding stays write-once to command, device, daemon, task, tool, args hash, intent hash,
  ref, and expiry; context drift moves to `SUPERSEDED`; terminal approvals are immutable.

## 7. Carry-forward of earlier findings

| Prior | Status in v1.1.5 |
|---|---|
| F1 RFC 9266 exporter; no certificate-only binding | Preserved (§10.4.3, §10.4.6) |
| F2 durable `CommandIntent` vs ephemeral `SessionProof` | Preserved (§10.2, §10.3) |
| F3 MCP stateless `2026-07-28`; revision-keyed lifecycle | Preserved and extended with headers (§9.1) |
| F4 consistency and tests | Preserved; coverage extended to 154/154 |
| B1 approval race | Preserved (§1.5, §10.3.1) |
| B2 sequence gaps/tombstones | Preserved (§10.3.2) |
| B3 nonce atomicity | Preserved (§10.3.3) |
| B4 consistency/R-15 | Preserved; R-16 added and ranges updated |
| COR-06 vault / COR-07 consent | Unchanged |
| Local-only, CPU-first, TypeScript/Node, Kotlin/Compose, MCP+CLI, Termux ARM64 | Unchanged |

## 8. Version bookkeeping

- Header: `v1.1.5-spec`; supersedes `v1.1.4-spec` (and v1.1.3 … v1.1.0).
- Patch line: `v1.1.5 — GPT-6 full-document audit corrections B5–B9; see §22.7`.
- Review state: `REQUEST_CHANGES` / `PENDING`; `PATCH_READY_FOR_GPT6_REVIEW`; **M0 OPEN**, **M1 ON HOLD**.
- No GPT-6 approval claimed. No test executed.
