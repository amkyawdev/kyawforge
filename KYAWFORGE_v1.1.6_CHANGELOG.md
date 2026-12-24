# KyawForge v1.1.6-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.5-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.6-spec.md`
**Trigger:** GPT-6 audit of v1.1.5 → `REQUEST_CHANGES` (B10–B13)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No source, dependencies, scaffolding, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **B10** SQLite vs external effects | §1.5, §8.4, §8.13, §10.3, §10.3.1, §10.3.3, §10.5, §13.4, §14.2–14.4, §20, §21 | Approval consumed with durable authorization/dispatch intent, never with the effect; commit before effect; fencing; separate result transaction; operator recovery |
| **B11** Approval vs execution states | §1.5, §8.13, §10.3, §10.3.1, §10.5, §13.4, §14.2–14.4, §20, §21 | `EXEC_WAITING_APPROVAL` replaces execution `PENDING`; 60 s bound, late approval, cancellation, reconnect, terminal immutability |
| **B12** MCP header precision | §9.1, §9.7, §14.2–14.4, §20, §21, §25 | Exact applicability, `Mcp-Param` null/absent matrix, full encoding rules, numeric integer comparison, normative vs strict, citations |
| **B13** Product UI/UX | §24 (new), §14.7, §18 (R-17), §19 | Surfaces, desktop/Android IA, design system, components, motion, responsive, accessibility, UI security, UX states, contracts, design-review gate, ACs/tests |

---

## 2. B10 — SQLite versus external effects

The contradiction is removed everywhere. §1.5, §10.3.1, and §10.3.3 no longer say the effect is in
the approval UoW.

**Correct model:**
1. One **authorization UoW** atomically validates and consumes the approval (CAS), consumes the
   nonce, advances the sequence, records idempotency, creates `executions` + `outbox`, and writes
   authorization/audit. **It commits before any external effect.**
2. The dispatcher claims the outbox row with a durable lease and a monotonic `lease_epoch` (fencing),
   moves to `EXEC_DISPATCHING`, then `EXEC_EFFECT_STARTED`.
3. Filesystem/process/network/`ffmpeg`/device effects run **outside** SQLite.
4. The result is persisted in a **separate transaction**, guarded by the same epoch.
5. Crash windows, lease expiry, restart, stale-owner rejection (`KF_ERR_LEASE_FENCED`),
   reconciliation, and operator recovery (`kyawforge exec reconcile`) are defined.
6. Uncertain outcomes become `EXEC_UNKNOWN` / `EXEC_RECONCILIATION_REQUIRED`; no blind retry and no
   exactly-once external claim.

Approval is consumed with the durable authorization/dispatch intent, never with the effect.

## 3. B11 — Approval versus execution states

- Execution `PENDING` is gone. A command awaiting approval is `EXEC_WAITING_APPROVAL`.
- Durable accepted intent fields are persisted at `EXEC_ACCEPTED` (`command_id`, `intent_hash`,
  device/daemon/task/tool/args hash, `approval_ref`, `expires_at`, `client_seq`,
  `idempotency_key`).
- Wait is bounded to 60 s or the approval's `expires_at`. Timeout aborts the execution and supersedes
  the approval; a late approval cannot revive it (`KF_ERR_APPROVAL_LATE`).
- Denial, expiry, cancellation, or timeout → `EXEC_ABORTED`.
- Reconnect with the same `command_id` resumes waiting without a second execution.
- Cancellation is honored before dispatch; after `EXEC_EFFECT_STARTED` it is refused and reconciled.
- `EXEC_SUCCEEDED`, `EXEC_FAILED`, `EXEC_ABORTED` are terminal and immutable.
- Approval and execution namespaces are never compared.

## 4. B12 — MCP 2026-07-28 headers

Checked against the raw specification source
(`docs/specification/2026-07-28/basic/transports/streamable-http.mdx`) and changelog:

- `MCP-Protocol-Version`: every POST; must equal `_meta`; mismatch → 400 `-32020`; unsupported →
  400 `-32022`.
- `Mcp-Method`: all requests.
- `Mcp-Name`: `tools/call`, `resources/read`, `prompts/get` only.
- `Mcp-Param-{Name}`: only when the annotated parameter is present and non-null. Null or absent →
  header omitted and not expected; header without a body value, or body value without header →
  `-32020`.
- Encoding: values may contain only visible ASCII, space, and HT. Non-ASCII, control characters, or
  leading/trailing whitespace require `=?base64?<base64>?=`; sentinel-looking plain values are also
  encoded; markers are lowercase and exact; servers decode before comparison.
- Type conversion: string as-is, integer decimal, boolean lowercase.
- Integer comparison SHOULD be numeric (`42.0` equals `42`).
- Case: header names case-insensitive; values case-sensitive.
- Intermediaries forward unrecognized `Mcp-Param-*`.
- Normative rules are separated from KyawForge's stricter duplicate/undeclared rejection.
- Older revisions: `2025-06-18`/`2025-11-25` do not define these headers; `2025-03-26` does not
  define `MCP-Protocol-Version`. No cross-revision mixing.

## 5. B13 — Product UI/UX architecture

New §24 defines:

- **Surfaces:** PC Desktop Control Center, Android Compose companion, first-class CLI, optional TUI
  explicitly out of scope.
- **Desktop IA:** eight areas with purpose, objects, actions, and empty states.
- **Android IA:** Chat, Activity, Approvals, Device, Settings, with an exact approval preview.
- **Design system:** dark Nero/deep-navy palette, restrained electric blue/teal, optional light theme;
  Inter/Manrope, Noto Sans Myanmar, JetBrains Mono; weights, sizes, line heights, mixed-script
  fallback; 4 px spacing scale, 8 px grid, radii, elevation, icons.
- **Components and interaction:** button hierarchy, visible labels, states, inputs, menus, dialogs,
  badges, empty/loading/error.
- **Motion:** 120–240 ms, purposeful, reduced-motion support, no distracting 3D.
- **Responsive:** four breakpoints, touch targets, safe areas, keyboard, offline states.
- **Accessibility:** WCAG 2.2 AA targets, 200% scaling, semantic labels, screen readers, focus,
  localization, Myanmar font fallback.
- **UI security:** cannot bypass Core policy; approval preview fields; truthful status; masked
  secrets; visible audit.
- **UX states:** daemon, model, execution, network, approval.
- **Contracts:** versioned Core API; UI failure cannot stop the daemon; CLI remains usable.
- **Design-review gate** before implementation.
- **18 acceptance criteria** and **22 test IDs** (`T-UX`, `T-A11Y`, `T-RESP`, `T-SEC-39`,
  `T-INT-45/46`).

## 6. Carry-forward

| Prior | Status |
|---|---|
| F1 RFC 9266 exporter, fail-closed | Preserved |
| F2 durable intent vs ephemeral proof | Preserved |
| F3 MCP stateless 2026-07-28 | Preserved and extended (B12) |
| F4 consistency/tests | Preserved; coverage now 192/192 |
| B1 approval race, B2 sequence, B3 nonce | Preserved; B10 corrected the effect-UoW wording |
| B5 connection lifecycle, B6 headers, B7 outbox, B8 replay, B9 namespaces | Preserved and refined |
| COR-06 vault / COR-07 consent | Unchanged |
| Local-first/CPU-first, TypeScript/Node, Kotlin/Compose, MCP+CLI, Termux ARM64 | Unchanged |

## 7. Version bookkeeping

- Header `v1.1.6-spec`; supersedes `v1.1.5-spec` (and v1.1.4 … v1.1.0).
- Patch line: `v1.1.6 — GPT-6 audit corrections B10–B13; see §22.8`.
- Review state `REQUEST_CHANGES` / `PENDING`; `PATCH_READY_FOR_GPT6_REVIEW`; **M0 OPEN**, **M1 ON HOLD**.
- No GPT-6 approval claimed. No test executed. No UI implemented or visually verified.
