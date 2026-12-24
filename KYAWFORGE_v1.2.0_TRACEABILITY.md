# KyawForge v1.2.0-spec — C7/C8 + Regression Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.0-spec.md`
**Audit:** GPT-6 independent review of v1.1.9 → `REQUEST_CHANGES` (C7–C8)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation; no visual verification.**

---

## 1. C7 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Two version sources defined | §9.1.1 | AC-mcp-48 | T-SEC-67 |
| Normative request equality vs local notification policy | §9.1.1 | AC-mcp-48, AC-mcp-53 | T-SEC-67, T-SEC-69 |
| Absent header + absent `_meta` (flag off/on) | §9.1.1 | AC-mcp-49 | T-SEC-67 |
| Absent header + supported/unsupported/malformed `_meta` | §9.1.1 | AC-mcp-50 | T-SEC-68 |
| Header present + `_meta` absent/same/different/malformed | §9.1.1 | AC-mcp-51 | T-SEC-69 |
| Malformed/duplicate/conflicting header | §9.1.1 | AC-mcp-52 | T-SEC-70 |
| No coercion; exact comparison | §9.1.1 | AC-mcp-53 | T-SEC-69 |
| Vectors V48–V60 | §9.1.1 | AC-mcp-54 | T-SEC-72 |

## 2. C8 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Admission committed before dispatch | §9.1.1 | AC-mcp-55 | T-INT-61 |
| Admission failure → 503, no dispatch | §9.1.1 | AC-mcp-56 | T-INT-62 |
| Separate completion; state machine | §9.1.1 | AC-mcp-57 | T-INT-61 |
| Crash after admission before dispatch | §9.1.1 | AC-mcp-58 | T-INT-63 |
| Crash during/after dispatch → UNKNOWN | §9.1.1 | AC-mcp-59 | T-INT-63 |
| Handler failure → FAILED | §9.1.1 | AC-mcp-60 | T-INT-64 |
| Duplicate dedup behavior | §9.1.1 | AC-mcp-61 | T-INT-65 |
| Audit content has no secrets/raw payload | §9.1.1 | AC-mcp-62 | T-SEC-71 |
| Retention and fields | §9.1.1 | AC-mcp-63 | T-SEC-73 |
| Vectors V61–V70 | §9.1.1 | AC-mcp-64 | T-SEC-72 |

## 3. Regression C1–C6

| Finding | Evidence in v1.2.0 |
|---|---|
| C1 | TH-34 DB-writes-only; TH-36 external residual |
| C2 | Boot order, precedence, CAS, no post-expiry consumption |
| C3 | Ambiguity labelled; local policy separate |
| C4 | One precedence order; V19/V21/V22 |
| C5 | Stale current refs updated; historical labelled |
| C6 | No blanket bypass; profile-scoped flag; all checks always run |

---

## 4. Counts (reproducible)

| Metric | Value |
|---|---|
| Spec logical lines | **4,688** |
| Spec bytes (UTF-8) | **298,588** |
| `AC-*` criteria | **266** |
| Mapped to ≥1 `T-*` | **266 / 266 (100%)** |
| `T-*` referenced | **198** |
| `T-*` defined | **198** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **125** |
| Threats / risks | **TH-46 / R-21** |
| Diagrams | **6** |

**Line-count method.** Read bytes; decode UTF-8; normalize CRLF and CR to LF; count
`len(text.splitlines())`. A single trailing LF adds no line. Bytes are the raw UTF-8 length. Do not
use `len(text.split("\n"))` (it adds an empty element for newline-terminated files).

**Mapping method.** Extract every `AC-*`; each table row beginning with `T-` contributes its AC IDs;
set difference must be empty. Defined tests are `| T-… |` rows; defined IDs must equal referenced IDs
with no duplicates.

---

## 5. Repository cleanup record

| Item | Result |
|---|---|
| Tracked files inspected | 32 |
| Untracked / ignored | 0 / 0 |
| Exact duplicate contents | 0 |
| Scratch, backups, logs, build/cache, abandoned drafts | 0 |
| Files deleted | **0** |
| Versioned specs/reviews preserved | 31 |
| `README.md` preserved | 1 |

No file met the disposable criteria. Nothing uncertain was deleted; there are no cleanup candidates
requiring PM review.

---

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.0, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| C7 sources/matrix/no coercion/V48–V60/ACs 48–54 | PASS |
| C8 admission-before-dispatch/503/states/crash/dedup/audit/V61–V70/ACs 55–64 | PASS |
| C1–C6 regression | PASS |
| Mermaid, fences, tables, headings, sections 0–25, refs | PASS |
| R-01…R-21, TH-01…TH-46, COR-06/07 | PASS |
| 266/266 AC mapping; 0 duplicate/undefined | PASS |
| Cleanup inventory (0 deletions) | PASS |

**Total: 99 / 99 checks.**

## 7. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No local API probe in this revision. The v1.1.5 Node exporter probe remains environment evidence
  only.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
