# KyawForge v1.1.6-spec — B10–B13 Traceability Matrix

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.6-spec.md`
**Audit:** GPT-6 audit of v1.1.5 → `REQUEST_CHANGES` (B10–B13)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. No test executed; no UI implemented or visually verified.

---

## 1. Finding → section → AC → test

| Finding | Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|---|
| B10 | Approval consumed with durable authorization/dispatch intent, not the effect | §1.5, §8.13, §10.3.1 | AC-exec-10, AC-exec-15 | T-INT-39, T-SEC-35 |
| B10 | Authorization UoW commits before any external effect | §8.13, §10.3 | AC-exec-10, AC-exec-11 | T-INT-39, T-SEC-32 |
| B10 | No SQLite transaction contains an external effect | §8.4, §8.13 | AC-exec-11 | T-INT-39, T-SEC-32 |
| B10 | Dispatcher lease + fencing; stale owner rejected | §8.13 | AC-exec-12 | T-INT-40, T-SEC-36, T-UNIT-16 |
| B10 | Result persisted in a separate transaction | §8.13 | AC-exec-13 | T-INT-41 |
| B10 | Crash/lease/restart/reconciliation | §8.13 | AC-exec-02, AC-exec-03, AC-exec-04, AC-exec-06 | T-INT-37, T-INT-38 |
| B10 | Operator recovery, new approval for uncertain retry | §8.13 | AC-exec-14 | T-SEC-37 |
| B10 | No blind retry; no exactly-once external claim | §8.13 | AC-exec-05, AC-exec-07 | T-SEC-33 |
| B10 | Contradiction removal in approval/nonce text, ACs, threats | §1.5, §10.3.1, §10.3.3, §10.5, §13.4 | AC-daemon-06, AC-bridge-30 | T-INT-39 |
| B11 | `EXEC_WAITING_APPROVAL` replaces execution `PENDING` | §8.13, §10.3, §10.3.1 | AC-exec-16 | T-INT-42, T-UNIT-15 |
| B11 | 60 s bound and timeout abort | §8.13 | AC-exec-17 | T-INT-42, T-INT-43 |
| B11 | Late approval cannot revive | §8.13, §10.3.1 | AC-exec-18 | T-INT-43 |
| B11 | Denial/expiry/cancellation abort | §8.13 | AC-exec-19, AC-exec-21 | T-INT-42, T-INT-44 |
| B11 | Reconnect resumes without a second execution | §8.13 | AC-exec-20 | T-INT-44 |
| B11 | Terminal immutability; namespaces never compared | §8.13, §1.5 | AC-exec-22, AC-exec-23 | T-UNIT-15, T-SEC-38 |
| B12 | `MCP-Protocol-Version` required and body-consistent | §9.1 | AC-mcp-09, AC-mcp-14 | T-SEC-29 |
| B12 | `Mcp-Method` on all requests; `Mcp-Name` only for three methods | §9.1 | AC-mcp-10, AC-mcp-11 | T-SEC-29, T-COMPAT-11 |
| B12 | `Mcp-Param` only for present, non-null values | §9.1 | AC-mcp-17, AC-mcp-18 | T-SEC-41, T-SEC-40 |
| B12 | Encoding: non-ASCII, control, whitespace, sentinel; type conversion | §9.1 | AC-mcp-12, AC-mcp-19 | T-SEC-42, T-UNIT-14 |
| B12 | Decode before compare; mismatch rejected | §9.1 | AC-mcp-20 | T-SEC-43 |
| B12 | Integer numeric comparison | §9.1 | AC-mcp-21 | T-SEC-44 |
| B12 | Normative vs KyawForge strict; older revisions | §9.1 | AC-mcp-22, AC-mcp-15, AC-mcp-16 | T-COMPAT-11, T-SEC-31 |
| B13 | Surfaces and desktop/Android IA | §24.1–§24.4 | AC-ui-01, AC-ui-02, AC-ui-03, AC-ui-04 | T-UX-01, T-UX-09 |
| B13 | Design tokens, typography, mixed script | §24.5 | AC-ui-05, AC-ui-06 | T-UX-02, T-UX-03, T-A11Y-01, T-A11Y-06 |
| B13 | Components, labels, motion | §24.6, §24.7 | AC-ui-07, AC-ui-08, AC-ui-09 | T-UX-04, T-UX-05, T-A11Y-03, T-A11Y-05 |
| B13 | Responsive, touch, safe areas | §24.8 | AC-ui-10 | T-UX-06, T-RESP-01, T-RESP-02, T-RESP-03 |
| B13 | Accessibility | §24.9 | AC-ui-11, AC-ui-12 | T-A11Y-01…T-A11Y-06 |
| B13 | UI security and approval preview | §24.10 | AC-ui-13, AC-ui-14 | T-SEC-39 |
| B13 | Truthful status | §24.10, §24.11 | AC-ui-15 | T-UX-08 |
| B13 | UX state matrix | §24.11 | AC-ui-16 | T-UX-07 |
| B13 | Versioned Core API and isolation | §24.12 | AC-ui-17 | T-INT-45, T-INT-46 |
| B13 | Design-review gate | §24.13 | AC-ui-18 | T-UX-10 |

---

## 2. Updated artefacts

| Artefact | Section | Change |
|---|---|---|
| Approval machine | §1.5 | Consumption tied to authorization UoW; no effect wording |
| Execution machine | §8.13 | 11 states incl. `EXEC_WAITING_APPROVAL`; fencing; operator recovery |
| Nonce/approval text | §10.3.1, §10.3.3 | Authorization UoW only; effect excluded |
| MCP header contract | §9.1 | Applicability, presence matrix, encoding, numeric compare, citations |
| UI architecture | §24 (new) | 15 subsections, 18 ACs, 22 tests |
| Error taxonomy | §20 | +5 codes (115 total) |
| Threat model | §13.4 | TH-33…TH-35 |
| Acceptance criteria | §8.13, §9.7, §10.5, §24.14 | AC-exec-10…23, AC-mcp-17…22, AC-ui-01…18 |
| Test matrix | §14.2–14.4, §24.15 | T-INT-39…46, T-SEC-40…44, T-UNIT-15/16, T-UX, T-A11Y, T-RESP |
| Compatibility | §14.4 | T-COMPAT-11 |
| Risks | §18 | R-17 |
| References | §25 | RFC 9110; exact MCP source paths and SEP-2243 |
| Changelog | §22.8 | B10–B13 |

---

## 3. Coverage

| Metric | Value |
|---|---|
| `AC-*` criteria | 192 |
| Mapped to ≥1 `T-*` | **192 (100%)** |
| Test IDs | 141 |
| Test-only AC references | 0 |
| Dangling `§` references | 0 |
| Mermaid diagrams | 6 (2 flowcharts, 1 sequence, 3 state machines) |
| `KF_ERR_*` codes | 115 |
| Modules `PLANNED` | 13/13 (+ §24 `PLANNED`) |

---

## 4. Checks performed

Documentation-only checks on the authored Markdown: version/verdict/M0/M1; contradiction scans
(`same UoW as the effect`, `effect commits in the same UoW`, `effect UoW`, execution `PENDING`);
Mermaid validity; table consistency; heading uniqueness; section coverage 0–25; reference
resolution; R-01…R-17; TH-01…TH-35; B10–B13 content assertions; 100% AC mapping.

**Total: 52/52 checks.**

## 5. Checks NOT performed

- No product, unit, integration, security, performance, or UI test was executed.
- No visual, usability, accessibility, or localization verification was performed.
- No API probe was run in this revision; the Node exporter probe from v1.1.5 remains environment
  evidence only, and the pinned 24.24.0 runtime and Android were not probed.
- No GPT-6 approval, M0 closure, or M1 approval is claimed.
