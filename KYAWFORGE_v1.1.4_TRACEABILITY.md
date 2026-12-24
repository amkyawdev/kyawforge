# KyawForge v1.1.4-spec — Correction Traceability Matrix

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.4-spec.md`
**Audit:** GPT-6 security review of v1.1.3 → `REQUEST_CHANGES` (B1–B4)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**; no approval claimed
**Evidence:** document consistency only. **No test was executed.**

---

## 1. Matrix — finding → section → acceptance test

| # | Requirement | Section(s) | Acceptance test(s) | Document status |
|---|---|---|---|---|
| B1.1 | Explicit approval state transitions | §1.5 (states + transition table) | T-UNIT-10, AC-daemon-07 | Applied |
| B1.2 | Bind approval to command, device, daemon, task, tool, args hash, intent hash, ref, expiry | §1.5 (binding table), §10.2 (`task_id` added) | T-UNIT-10, AC-daemon-07 | Applied |
| B1.3 | Prevent pending approval context drift | §1.5 (write-once + `SUPERSEDED`), §10.3.1 | T-SEC-21, AC-daemon-07 | Applied |
| B1.4 | Atomic single-use consumption with the effect | §1.5 (CAS SQL), §8.4, §10.3.1 | T-INT-19, AC-daemon-06 | Applied |
| B1.5 | Expired/mismatched approvals never revived | §1.5 (terminal immutability), §10.3.1 | AC-bridge-33, T-UNIT-10 | Applied |
| B2.1 | Expired intent rejected without advancing the watermark | §10.3.2 (step 1) | T-SEC-24, AC-bridge-25 | Applied |
| B2.2 | Authenticated resync or explicit skip/tombstone | §10.3.2 (A + B) | T-INT-20, AC-bridge-26/28 | Applied |
| B2.3 | Prevent unauthorized watermark advancement | §10.3.2 (only three paths) | T-SEC-22, AC-bridge-27 | Applied |
| B2.4 | Deterministic recovery bound | §10.3.2 (`NEEDS_REPAIR`) | AC-bridge-29 | Applied |
| B3.1 | Nonce consumption in the same atomic UoW | §10.3.3, §8.4, §10.3 step 7 | T-INT-21, AC-bridge-30 | Applied |
| B3.2 | Concurrent replay behaviour | §10.3.3 (CAS + unique key) | T-INT-21, AC-bridge-31/32 | Applied |
| B4.1 | Update stale v1.1.2 references | §0.3, §6, §15, §16, §19.1, §22.3 | Consistency audit | Applied |
| B4.2 | R-15 in all residual-risk ranges and PM records | §19.6, §22.2, §23 #19 | Consistency audit | Applied |
| B4.3 | Verify cross-references and AC↔test mapping | §14.8, test matrix | 124/124 AC mapped, 0 dangling | Applied |

---

## 2. Updated acceptance tests

### 2.1 New and changed criteria

| Criterion | Statement | Test(s) |
|---|---|---|
| AC-daemon-06 | 10k concurrent submissions for one approval produce exactly one effect and 9,999 rejections | T-INT-19 |
| AC-daemon-07 | Any binding-tuple mismatch is rejected; a `PENDING` approval cannot be re-bound | T-SEC-21, T-UNIT-10 |
| AC-bridge-25 | Expired intent rejection returns `last_acked_seq`, watermark unchanged | T-SEC-24 |
| AC-bridge-26 | Signed tombstone advances watermark atomically with immutable tombstones | T-INT-20 |
| AC-bridge-27 | Forged/unsigned tombstone or resync ack rejected | T-SEC-22 |
| AC-bridge-28 | Resync advances at most `max_advance`, never beyond `last_acked_seq` | T-INT-20 |
| AC-bridge-29 | After 3 attempts/5 min → `NEEDS_REPAIR`, watermark unchanged | T-INT-20 |
| AC-bridge-30 | Nonce consumption commits with sequence, idempotency, approval, effect, audit | T-INT-20, T-INT-21 |
| AC-bridge-31 | Two concurrent same-nonce proofs: exactly one commits | T-INT-21 |
| AC-bridge-32 | Nonce replay after commit rejected, no effect | T-SEC-23 |
| AC-bridge-33 | Terminal approval cannot be revived or re-bound | T-SEC-21, T-UNIT-10 |

### 2.2 New grouped suites (close prior mapping gaps)

| Test | Scope |
|---|---|
| T-INT-22 | Android companion boundary (AC-android-01…04) |
| T-INT-23 | CLI boundary (AC-cli-01…03) |
| T-INT-24 | Bridge offline queue, ordering, pairing fallbacks (AC-bridge-03…16) |
| T-INT-25 | Update lifecycle and recovery (AC-update-02…11) |
| T-INT-26 | Vault lifecycle, rotation, recovery, key loss (AC-vault-01…11) |
| T-INT-27 | Memory/DB schema, pragmas, crash safety (AC-memory-01/02/05, AC-db-04) |
| T-INT-28 | Inference queue bounds and cancellation (AC-inference-01…04) |
| T-INT-29 | MCP host transport/limits/revision semantics (AC-mcphost-02/03/05, AC-mcp-01/02/03/06/08) |
| T-INT-30 | Bundled MCP servers (AC-mcpsrv-01…04) |
| T-INT-31 | Observability redaction and audit (AC-obs-02/03) |
| T-INT-32 | Daemon policy and same-UID IPC (AC-daemon-02) |
| T-SEC-25 | Consent fail-closed, scrubbing-is-not-consent (AC-consent-04/05) |
| T-SEC-26 | Contracts validation, unknown-field rejection (AC-contracts-01/04) |
| T-SEC-27 | Sandbox/isolation negative controls (AC-sandbox-03/04, AC-iso-02/03) |
| T-UNIT-10 | Approval transition table and terminal immutability |
| T-UNIT-11 | Tombstone/resync canonical bytes and domain separation |
| T-INT-19 | Approval compare-and-set race (10k) |
| T-INT-20 | Expired intent → tombstone/resync recovery |
| T-INT-21 | Concurrent same-nonce proofs |
| T-SEC-21 | Approval context drift rejected |
| T-SEC-22 | Forged tombstone/resync rejected |
| T-SEC-23 | Nonce replay after commit rejected |
| T-SEC-24 | Expired intent does not advance the watermark |

### 2.3 Coverage result

| Metric | Value |
|---|---|
| `AC-*` criteria defined | 124 |
| Criteria mapped to ≥1 test | **124 (100%)** |
| Test IDs defined | 83 |
| Dangling test references | 0 |
| Dangling `§` references | 0 |

---

## 3. Document consistency audit

| Check | Result |
|---|---|
| Version `v1.1.4-spec` | PASS |
| Verdict `REQUEST_CHANGES` / `PENDING`; `PATCH_READY_FOR_GPT6_REVIEW` | PASS |
| M0 **OPEN**; no "NOT CLOSED" residue | PASS |
| No approval claim | PASS |
| Mermaid balanced | PASS (3 diagrams) |
| Fences balanced; only Mermaid fenced blocks | PASS |
| Tables column-consistent | PASS (0 mismatches) |
| Heading numbers unique | PASS |
| Sections 0–24 present | PASS |
| COR-01…12, INV-01…10, R-01…R-15, TH-01…TH-26 | PASS |
| COR-06 vault / COR-07 consent preserved | PASS |
| RFC 9266 + `EXPORTER-Channel-Binding` preserved | PASS |
| No certificate-only/TLS-only downgrade | PASS |
| MCP stateless `2026-07-28` semantics preserved | PASS |
| Error codes | 103 distinct |
| Modules `PLANNED` | 13/13 |
| Overall | **37/37 checks** |

---

## 4. What was not done

- No implementation code, no dependencies, no source changes.
- No test executed; no CI run; no external verification.
- No GPT-6 approval and no M0 closure claimed.
