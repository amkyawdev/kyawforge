# KyawForge v1.1.8-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.7-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.8-spec.md`
**Trigger:** GPT-6 audit of v1.1.7 → `REQUEST_CHANGES` (C1–C5)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C1** TH-34 scope | §13.4, §8.13, §10.5, §14.3, §20 | Remove false `ENFORCED` claim for external effects; scope to DB writes; keep TH-36 residual |
| **C2** Restart/TTL/waiter | §8.13, §10.5, §13.4, §14.2–14.4, §20 | Deterministic boot recovery, precedence, boot CAS, races, no post-expiry consumption |
| **C3** Notification headers | §9.1, §9.7, §14.3–14.4, §20, §21, §25 | Normative text vs ambiguity vs local policy; interop flag |
| **C4** Error precedence | §9.1, §9.7, §14.3, §20 | One local ordering consistent with V19/V21/V22 |
| **C5** Document integrity | §0.3, §6, §10.4.7, §15.3, §16, §19.1, §24.1; companion files | Stale refs corrected; counting method; totals reconciled |

---

## 2. C1 — TH-34 stale-dispatcher threat model

- TH-34 is now: *"Stale dispatcher commits a second **database** result/state write after losing
  ownership"*, with enforcement **`ENFORCED` (DB writes only)** and residual risk explicitly
  pointing to TH-36. It no longer implies that `lease_epoch` fences external effects.
- TH-36 remains the external-effect risk: `TARGET_ENFORCED` targets can reject duplicate tokens;
  `NOT_ENFORCEABLE` targets are marked `UNAVAILABLE` for this control and require no auto-retry,
  `EXEC_UNKNOWN` → `EXEC_RECONCILIATION_REQUIRED`, and a human decision.
- AC-exec-43 added and mapped to T-SEC-45; no document text claims a DB lease fences an arbitrary
  target.

## 3. C2 — Restart, approval TTL, and waiter timeout

Boot recovery for `EXEC_WAITING_APPROVAL` is now deterministic. One recovery UoW checks, in order:

1. cancellation recorded;
2. intent expired;
3. approval terminal/denied/revoked/consumed;
4. approval TTL elapsed;
5. waiter deadline (`accepted_at + 60 s`) elapsed;
6. context binding mismatch;
7. otherwise remain waiting.

**Which deadline wins:** the approval TTL check runs before the waiter deadline, so if both elapsed
the approval becomes `EXPIRED` and the execution aborts with `APPROVAL_EXPIRED`; intent expiry wins
over both. No approval can be consumed after its own expiry or after terminalization. Waiter timeout
still does **not** silently expire the approval; the `SUPERSEDED` policy remains explicit and
separate from `EXPIRED`.

**Boot CAS:** `UPDATE executions ... WHERE state='EXEC_WAITING_APPROVAL'`; zero rows means another
actor won, and recovery skips without revival. Restart-vs-approval, cancellation-vs-approval, and
timeout-vs-approval races each have exactly one winner; duplicate/replayed approvals cannot revive a
terminal execution.

AC-exec-44…49 and T-INT-57…60, T-SEC-53 added.

## 4. C3 — MCP notification/POST header normativity

- The normative sentence is quoted: "Every POST request to the MCP endpoint MUST include an
  `MCP-Protocol-Version` header." The revision does **not** separately address notification POSTs.
  The HTTP reading and the JSON-RPC reading differ; this is labelled an **ambiguity in the revision**.
- KyawForge's requirement on notification POSTs is now explicitly **local policy**, not normative.
  Default: reject a missing version with 400 `-32020`. Compatibility impact is stated, and
  `allow_unversioned_notifications` (default `false`) accepts and logs such a POST with **no**
  header/body validation.
- `Mcp-Method`, `Mcp-Name`, and `Mcp-Param-{Name}` remain JSON-RPC **request** fields; notifications
  are exempt (normative).
- AC-mcp-23, AC-mcp-31, AC-mcp-32 added/updated; tests T-SEC-54/55.

## 5. C4 — Error precedence consistency

Single local order, used everywhere:

1. `Origin` (403)
2. `MCP-Protocol-Version` presence/syntax (`-32020`)
3. unsupported version (`-32022`)
4. `Mcp-Method` (`-32020`)
5. `Mcp-Name` (`-32020`)
6. `Mcp-Param-*` (`-32020`)
7. body schema

Version is checked before method headers because it selects the header contract. V19 (unsupported
version + missing `Mcp-Method` → `-32022`) is now consistent with the prose. V21 (missing version +
unsupported claim → `-32020`) and V22 (unsupported + missing method + bad param → `-32022`) added.
AC-mcp-33 and T-SEC-52 added.

## 6. C5 — Document integrity

- Stale current-state references corrected: §0.3, §6 tree, §10.4.7 (was v1.1.5), §15.3 report-only
  (was v1.1.4), §16 milestone (was v1.1.4), §19.1 baseline, §24.1 TUI (was v1.1.6).
- Historical references are retained and labelled as historical (§22.6–§22.10, audit checklist).
- **Line-count method defined:** logical lines via `str.splitlines()`; a trailing LF does not add an
  empty line. The v1.1.7 traceability's 4,274 came from `split("\n")`, which counts an extra empty
  element; the correct count was 4,273.
- Totals reconciled across files: **235 ACs**, **175 tests**, **235/235 mapped**, 0 undefined,
  0 duplicate, 0 test-only ACs.

## 7. Carry-forward

F1–F4, B1–B4, B5–B9, B10–B13 (r1/r2) remain in force. COR-06 vault, COR-07 consent, local-first/
CPU-first, default-deny, human approval, durable intent vs ephemeral proof, RFC 9266 exporter,
fail-closed, offline queue, tombstones/resync, and no-blind-retry are preserved.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
