# KyawForge v1.1.7-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.6-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.7-spec.md`
**Trigger:** GPT-6 audit of v1.1.6 → `REQUEST_CHANGES` (B10–B13, round 2)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

> The PM re-used labels B10–B13 for this round. §22.8 records the v1.1.6 round; this file and §22.9
> mark round-2 findings as `r2`.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **B10r2** Outbox/external effects | §7.2, §8.13, §10.3, §13.4, §14.2–14.4, §20, §21 | Effect-boundary fencing, stale-worker race, crash/race ACs |
| **B11r2** Approval/execution | §1.5, §8.13, §10.3, §10.3.1, §10.5, §13.4, §14.2–14.4, §20, §21 | Two timers, waiting transitions, reservation timing |
| **B12r2** MCP headers | §9.1, §9.7, §14.2–14.4, §20, §21, §25 | Request/notification scope, invalid annotations, precedence, vectors |
| **B13r2** UI/UX/accessibility | §24.2–24.5, §24.11, §24.14–24.15, §18 (R-18), §19 | Measured contrast, screens, permission/plugin states |

---

## 2. B10r2 — SQLite versus external effects

- Removed the remaining atomic-effect claims: COR-03, `AC-bridge-04`, and the §10.3 duplicate-delivery
  sentence now say **database records** only.
- §8.13 restates the DB boundary: one authorization UoW persists approval CAS, nonce, sequence,
  idempotency, execution, outbox, and audit, then **commits before dispatch**. The external effect
  runs outside SQLite and its outcome is persisted later.
- **The stale-dispatcher race is closed honestly.** `lease_epoch` fences **database writes only**.
  A paused worker can resume, pass a local ownership preflight, and still perform an external
  effect; preflight is check-then-act (TOCTOU) and cannot eliminate pause-after-check.
- Effect-boundary protocol: each outbox row stores a 128-bit `effect_token` and a `fence_class`.
  - `TARGET_ENFORCED`: the target rejects duplicates/stale tokens (atomic no-replace rename, unique
    Git ref, transactional write, idempotency key). Retry allowed.
  - `NOT_ENFORCEABLE`: no automatic retry after `EXEC_EFFECT_STARTED`; lease expiry → `EXEC_UNKNOWN`
    → reconciliation.
- Worker termination on lease loss is best effort (5 s grace); failure still leaves `EXEC_UNKNOWN`.
- At-most-once vs retry tradeoff table added. No exactly-once external claim.
- New ACs AC-exec-24…32 and planned tests T-INT-47…52, T-SEC-45/46, T-UNIT-17, all marked NOT RUN.

## 3. B11r2 — Approval versus execution

- Two state machines, two namespaces; `PENDING` is approval-only; execution uses
  `EXEC_WAITING_APPROVAL`.
- **Two timers reconciled:** 5 min approval TTL governs the approval record; 60 s execution wait
  governs `EXEC_WAITING_APPROVAL`. Waiter timeout aborts the execution and does **not** expire the
  approval; a separate explicit policy marks it `SUPERSEDED` (`EXECUTION_ABORTED_WAIT_TIMEOUT`).
  Approval TTL expiry moves the approval to `EXPIRED` and aborts a waiting execution.
- Entry transaction persists the durable accepted intent and an idempotency **reservation**; no
  nonce, sequence, or approval is consumed there.
- Waiting transition table and reservation/consumption timing table added (nonce/sequence/approval
  only at `EXEC_AUTHORIZED`; idempotency RESERVED → COMMITTED/RELEASED).
- Late approval, approval after cancellation, restart, reconnect, expired intent, duplicate
  decision, and context mismatch are defined.
- New ACs AC-exec-33…42 and tests T-INT-53…56, T-SEC-47, T-UNIT-18, NOT RUN.

## 4. B12r2 — MCP 2026-07-28 headers

- Re-audited against the raw 2026-07-28 MDX and changelog.
- **Scope corrected:** `MCP-Protocol-Version` on every HTTP POST (including notification POSTs);
  `Mcp-Method` only on JSON-RPC requests; `Mcp-Name` only for `tools/call`, `resources/read`,
  `prompts/get`; `Mcp-Param-{Name}` only for `tools/call` with declared non-null values.
  Notifications MUST NOT be rejected for lacking request headers.
- **Invalid `x-mcp-header`:** the tool definition is invalid; a Streamable HTTP client MUST exclude
  it from `tools/list`, SHOULD log it, and MUST NOT hide valid tools. stdio clients MAY ignore.
- **Precedence** for simultaneous failures is labelled **local policy**, not MCP normative.
- Added vectors V1–V20 (request vs notification, annotations, null/absent, encoding, duplicates,
  undeclared, malformed sentinel, simultaneous failures) and source URLs.
- New ACs AC-mcp-23…30 and tests T-SEC-48…51, T-COMPAT-12, T-UNIT-19, NOT RUN.

## 5. B13r2 — UI/UX and accessibility

- Direction preserved: premium futuristic, clean/minimal; Nero/deep navy; restrained blue/teal;
  optional light theme; Inter/Manrope, Noto Sans Myanmar, JetBrains Mono.
- **Measured contrast replaces assertions.** Exact dark and light token pairs with ratios computed
  by the WCAG 2.2 formula. Key results:
  - dark primary button `#FFFFFF` on `#1F6FEB` = **4.63:1**
  - dark focus inner `#0A0E14` on `#1F6FEB` = **4.17:1**; outer `#A5D6FF` on `#0A0E14` = **12.58:1**;
    outer on button = **3.01:1**
  - light primary `#FFFFFF` on `#0B63CE` = **5.69:1**; focus inner **5.69:1**, outer **7.58:1**
  - strong borders ≥ **3.26:1** (light) and **3.41:1** (dark raised)
- The v1.1.6 failures are recorded: blue button reported **3.21:1** (independent recomputation
  **3.75:1**) and focus/button **1.48:1**. Both fail; tokens replaced. Dual focus ring specified.
- Added PC screen responsibilities, Android screens, CLI first-class responsibilities, plugin/
  capability management, safe previews, permission states, and long-Burmese/200% requirements.
- New ACs AC-ui-19…24 and tests T-UX-11…13, T-A11Y-07/08, NOT RUN.

## 6. Whole-document integrity

- Version bookkeeping updated to v1.1.7; stale v1.1.4 self-references corrected.
- Historical sections retained and labelled (`§22.7`, `§22.8`), not rewritten.
- New R-18 (contrast regression) and ranges R-01…R-18.
- AC/test totals reconciled: **225 ACs**, **167 tests**, **225/225 mapped**, 0 orphan/undefined IDs.
- 118 error codes, TH-01…TH-39, R-01…R-18, 6 Mermaid diagrams.

## 7. Carry-forward

F1–F4, B1–B4, B5–B9, and B10–B13 round 1 are preserved. COR-06 vault, COR-07 consent, local-first/
CPU-first, default-deny, human approval, durable intent vs ephemeral proof, RFC 9266 exporter,
fail-closed, offline queue, tombstones/resync, and no-blind-retry remain in force.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
