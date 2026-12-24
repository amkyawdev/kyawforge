# KyawForge v1.1.5-spec — B5–B9 Correction Traceability Matrix

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.5-spec.md`
**Audit:** GPT-6 full-document audit of v1.1.4 → `REQUEST_CHANGES` (B5–B9)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document consistency only. **No test was executed.** No component is `STUBBED` or `VERIFIED`.

---

## 1. Finding → section → AC → test

| Finding | Requirement | Section(s) | AC IDs | T IDs |
|---|---|---|---|---|
| B5 | One authentication per TLS connection | §10.4.7 | AC-bridge-34, AC-bridge-38 | T-INT-33 |
| B5 | Exporter derived once, memory-only, connection-scoped | §10.4.3, §10.4.7 | AC-bridge-35 | T-SEC-28, T-INT-34 |
| B5 | Reconnect always fresh (handshake/nonce/exporter/proof) | §10.3, §10.4.7 | AC-bridge-36 | T-INT-34 |
| B5 | Authorization after verification; no effect before commit | §10.3, §10.4.7, §8.13 | AC-bridge-37 | T-INT-33, T-INT-37 |
| B5 | Fail closed for mutate/destructive | §10.4.3, §10.4.6 | AC-bridge-39 | T-SEC-28, T-SEC-15 |
| B5 | Node documented+probe vs Android unverified | §10.4.7, §24 | AC-bridge-40 | T-COMPAT-08, T-COMPAT-10 |
| B6 | `MCP-Protocol-Version` required and body-consistent | §9.1, §9.5 | AC-mcp-09, AC-mcp-14 | T-SEC-29 |
| B6 | `Mcp-Method` on all requests | §9.1 | AC-mcp-10 | T-SEC-29 |
| B6 | `Mcp-Name` only for the three methods | §9.1 | AC-mcp-11 | T-SEC-29, T-COMPAT-09 |
| B6 | Sentinel encoding `=?base64?…?=` | §9.1 | AC-mcp-12 | T-SEC-30, T-UNIT-14 |
| B6 | Duplicate/undeclared `Mcp-Param-*` rejected | §9.1 | AC-mcp-13 | T-SEC-29, T-UNIT-14 |
| B6 | Older revisions and no cross-revision mixing | §9.1 | AC-mcp-15, AC-mcp-16 | T-SEC-31, T-COMPAT-09 |
| B7 | DB UoW cannot roll back external effects | §8.4, §8.13 | AC-exec-01, AC-exec-07 | T-SEC-32 |
| B7 | Durable execution/outbox with leases | §8.13 | AC-exec-02, AC-exec-06 | T-INT-37, T-UNIT-12 |
| B7 | Crash after effect start → unknown, no auto-retry | §8.13 | AC-exec-03 | T-INT-37, T-SEC-33 |
| B7 | Reconciliation and escalation | §8.13 | AC-exec-04, AC-exec-08 | T-INT-38 |
| B7 | Non-idempotent uncertain → reconcile/new approval | §8.13 | AC-exec-05 | T-SEC-33 |
| B7 | States never use approval `PENDING` | §8.13, §1.5 | AC-exec-09 | T-UNIT-12 |
| B8 | Separate first-execution vs replay paths | §10.3, §10.3.4 | AC-bridge-41 | T-INT-35, T-UNIT-13 |
| B8 | Conflict on same key/different payload | §10.3.4 | AC-bridge-42 | T-UNIT-13 |
| B8 | In-flight duplicate handling | §10.3.4 | AC-bridge-43 | T-INT-36 |
| B8 | Concurrent same-key/nonce single winner | §10.3.3, §10.3.4 | AC-bridge-44 | T-INT-35, T-INT-21 |
| B9 | Approval vs execution namespaces | §1.5, §8.13 | AC-daemon-08 | T-SEC-34, T-UNIT-12 |
| B9 | Execution outcome never mutates terminal approval | §10.3.1, §8.13 | AC-daemon-09 | T-SEC-34 |
| B9 | Write-once binding, no revival | §1.5, §10.3.1 | AC-daemon-07, AC-bridge-33 | T-SEC-21, T-UNIT-10 |

---

## 2. Updated matrices and schemas (where they live)

| Artefact | Section | What changed |
|---|---|---|
| Approval state machine | §1.5 | Added `stateDiagram-v2`; namespace rule |
| Execution state machine | §8.13 | Ten `EXEC_*` states; outbox/lease; crash windows |
| Connection state machine | §10.4.7 | Ten `CONN_*` phases; one-command rule |
| Schemas | §8.13, §10.3.4 | `executions`, `outbox`, `effect_attempts`; uniqueness/CAS table |
| Error taxonomy | §20 | 7 new codes (110 distinct) |
| Threat model | §13.4 | TH-27…TH-32 |
| Acceptance criteria | §8.13, §9.7, §10.5 | AC-exec-01…09, AC-mcp-09…16, AC-bridge-34…44, AC-daemon-08/09 |
| Test matrix | §14.2–14.4 | T-UNIT-12…14, T-INT-33…38, T-SEC-28…34, T-COMPAT-09/10 |
| Compatibility matrix | §10.4.7, §14.4 | Node documented+probe vs Android unverified; per-revision headers |
| Residual risks | §18 | R-16 added; ranges R-01…R-16 |
| Changelog | §22.7 | B5–B9 |

---

## 3. Coverage

| Metric | Value |
|---|---|
| `AC-*` criteria defined | 154 |
| Criteria mapped to ≥1 `T-*` | **154 (100%)** |
| Test IDs defined | 98 |
| Test-only (undefined) AC references | 0 |
| Dangling `§` references | 0 |
| Mermaid blocks | 6 (2 flowcharts, 1 sequence, 3 state diagrams) |
| Distinct `KF_ERR_*` codes | 110 |
| Modules `PLANNED` | 13/13 |

---

## 4. Validation performed

Documentation-only checks, run locally on the authored Markdown:

| Check | Result |
|---|---|
| Version, verdict, M0 OPEN, M1 ON HOLD | PASS |
| No approval claim / no "NOT CLOSED" residue | PASS |
| Mermaid kinds valid and balanced; fences balanced | PASS (6 diagrams) |
| Tables column-consistent | PASS (0 mismatches) |
| Heading numbers unique; sections 0–24 | PASS |
| All `§` references resolve | PASS (0 dangling) |
| COR-01…12, INV-01…10, R-01…R-16, TH-01…TH-32 present | PASS |
| RFC 9266, `EXPORTER-Channel-Binding`, fail-closed preserved | PASS |
| MCP stateless `2026-07-28` semantics preserved | PASS |
| B5/B6/B7/B8/B9 content assertions | PASS |
| 100% AC↔test mapping | PASS (154/154) |

**Total: 49/49 checks.**

## 5. Validation NOT performed

- No product test, CI run, integration test, or security test was executed.
- No implementation exists; all modules are `PLANNED`.
- The Node exporter probe (Node 24.22.3 / OpenSSL 3.5.10) is environment evidence only; the pinned
  runtime 24.24.0 was not probed, and Android was not probed.
- No GPT-6 approval and no M0/M1 closure is claimed.
