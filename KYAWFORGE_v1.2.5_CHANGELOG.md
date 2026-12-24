# KyawForge v1.2.5-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.4-spec.md` (commit `17dbb3b`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.5-spec.md`
**Trigger:** GPT-6 audit of v1.2.4 → C9.1 (T-INT-94 wording regression) and C9.2 (17 unclassified non-AC tests)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, assets, or M1 work. No product test was run.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C9.1** T-INT-94 said "exactly one attempt begins", implying a guarantee that C9 and AC-mcp-105/106 deny | §14.2–§14.3, §22.17 | Test retitled and scoped to the normal path; crash/restart/scan cases kept separate; V121 scoped |
| **C9.2** 17 test definitions had no AC reference and no explicit class | §14.2–§14.9, §22.17 | One genuine AC mapping (T-SEC-20 → AC-bridge-19); 16 explicit non-AC verification obligations with source, threat/risk/decision, method, evidence |
| Regression | §8.13, §9.1, §13.4, §19, §22.17 | C1–C9 re-audited; C8-A.3, C8-A.4, C8-B, C7, C6, C5 preserved |

No historical artifact (v1.1.0 … v1.2.4) was modified or deleted. The four v1.2.5 files are new.

---

## 2. C9.1 — test wording regression

**Before (v1.2.4):** `T-INT-94 | Gate commit authorizes one attempt; exactly one attempt begins | AC-mcp-105, AC-mcp-106`.

The title asserted that an invocation always begins, which contradicts the C9 model (a crash after the
gate commit yields zero invocations) and the ACs it claims to prove.

**After (v1.2.5):** `T-INT-94 | Normal path: after a successful gate commit, the worker begins one
handler invocation attempt | AC-mcp-105, AC-mcp-106 — normal path only (no crash)`.

The four distinct behaviours stay as separate tests, so no case is folded into the happy path:

| Test | Scope |
|---|---|
| T-INT-94 | Normal path only: one attempt begins after a successful commit |
| T-INT-95 | Crash after the commit, before the call: zero attempts, `DISPATCHED`→`UNKNOWN`, no retry |
| T-INT-96 | Crash during the handler, or completion commit failure: one begun attempt, `UNKNOWN`, no retry |
| T-INT-97 | Restart/recovery finds `DISPATCHED`: no re-invocation |
| T-INT-98 (new) | Repeated and concurrent recovery scans on `DISPATCHED`: no second invocation |

**Vector scoping.** V121 is now "Normal path only (no crash) … Not a guarantee that an attempt always
occurs". **Full-document audit** found no other test title, assertion, vector, AC, prose, summary, or
table cell that implies a successful gate commit guarantees an invocation. The remaining mentions of
"guarantee" are negations ("does not guarantee", "the guarantee is at-most-once attempt").

---

## 3. C9.2 — non-AC verification classified

**The 17 unclassified tests in v1.2.4:**

`T-INT-01`, `T-INT-06`, `T-SEC-14`, `T-SEC-20`, `T-COMPAT-01`, `T-COMPAT-02`, `T-COMPAT-03`,
`T-COMPAT-04`, `T-COMPAT-05`, `T-COMPAT-06`, `T-COMPAT-07`, `T-COMPAT-09`, `T-PERF-01`, `T-PERF-02`,
`T-PERF-03`, `T-PERF-04`, `T-PERF-05`.

**Genuine AC mapping (1).** `T-SEC-20` (certificate-only binding rejected as a session binding) is
mapped to **AC-bridge-19**, which states the same requirement: "With no genuine session binding,
`mutate`/`destructive` are rejected (`KF_ERR_CB_UNAVAILABLE`); no certificate-only path exists." No
other new AC mapping was invented.

**Non-AC verification (16).** The remaining tests verify obligations that no acceptance criterion
expresses. They are labelled in the definition tables with `**NON-AC (<CLASS>)**` and fully specified
in §14.9:

| Class | Tests | Count |
|---|---|---|
| `ARCH` (architecture/integration invariant) | T-INT-01, T-INT-06 | 2 |
| `THREAT` (threat/risk control) | T-SEC-14 | 1 |
| `COMPAT` (compatibility cell) | T-COMPAT-01, 02, 03, 04, 05, 06, 07, 09 | 8 |
| `PERF` (performance measurement, §15 report-only) | T-PERF-01, 02, 03, 04, 05 | 5 |
| **Total non-AC** | | **16** |

Each §14.9 row carries source section, threat/risk/decision, verification method, and expected
evidence — for example `T-COMPAT-01 → §3.1, D-01/D-02, R-04 → matrix run on 24.15.0/24.24.0/26.15.1
→ per-cell pass/fail with runtime and kernel versions`.

**Two-class rule (§14.8).** Every defined test belongs to exactly one class; dual classification and
missing classification are both forbidden; reclassification requires updating §14.9 and the
traceability document in the same revision. Counts at v1.2.5: **237 total = 221 AC-linked + 16
non-AC**. Non-AC evidence is release-blocking like a failing test (§14.7).

---

## 4. Regression C1–C9

| Finding | Result |
|---|---|
| C1 | TH-34 DB-only; TH-36 external residual; TH-54/55/56 intact |
| C2 | Restart order/precedence/CAS unchanged |
| C3 | MCP normative vs local notification policy separated |
| C4 | Single error-precedence order unchanged |
| C5 | Counts/refs recomputed; 0 duplicate, 0 undefined, 0 unmapped |
| C6 | Validation and audit-before-dispatch fail-closed unchanged |
| C7 | Header/`_meta` consistency matrix unchanged |
| C8-A.3 | Live-lease dispatch CAS, `BEGIN IMMEDIATE`, `:now` after lock, zero-row stop, no expiry revival |
| C8-A.4 | Fresh `claim_token`, `claim_epoch+1`, immutable `effect_idempotency_key`/`admission_id` |
| C8-B | Atomic dedup, 5-minute window, duplicate 202/no second dispatch, pruning |
| C9 | At-most-once invocation attempt, possible zero invocations, `UNKNOWN` + reconciliation, no retry after `DISPATCHED`, no exactly-once external effect — unchanged by this patch |

---

## 5. Document integrity

- Method: UTF-8 decode → CRLF/CR → LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,255 logical lines**, **357,888 bytes**.
- Totals: **315 ACs**, **237 tests**, 315/315 AC-mapped, **221 AC-linked tests**, **16 non-AC
  verification tests** (221 + 16 = 237), 0 duplicate definitions, 0 undefined test references, 0
  unreferenced tests; 131 error codes; TH-01…TH-56; R-01…R-29; 6 diagrams.

---

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`.
v1.2.4 remains `REQUEST_CHANGES` (C9.1/C9.2); history is not rewritten. No approval, M0 closure, or M1
authorization is claimed. No implementation, build, or product test was performed.
