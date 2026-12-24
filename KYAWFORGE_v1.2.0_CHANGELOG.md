# KyawForge v1.2.0-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.9-spec.md`
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.0-spec.md`
**Trigger:** GPT-6 independent review of v1.1.9 → `REQUEST_CHANGES` (C7–C8)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, or M1 work.

---

## 1. Findings and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C7** Header/`_meta` version consistency | §9.1.1, §9.7, §14.3, §20 | Define two version sources, normative request equality vs local notification policy, full state matrix, no coercion |
| **C8** Admission audit before dispatch | §9.1.1, §9.7, §13.4, §14.2–14.4, §20, §21 | Durable admission row before handler, fail-closed 503, separate completion, crash recovery, dedup, audit content |
| Regression | §8.13, §9.1, §13.4, §19, §22 | C1–C6 re-verified |

---

## 2. C7 — Version source consistency

Two version sources exist: HTTP `MCP-Protocol-Version` and body
`_meta["io.modelcontextprotocol/protocolVersion"]`.

- **Normative (requests):** the header is required and must equal the body `_meta` value; mismatch is
  `-32020`, unsupported is `-32022`, missing body version fails the comparison.
- **Local policy (notifications):** the revision defines no client-to-server notifications over
  Streamable HTTP, so it defines no notification consistency rule. KyawForge's matrix is explicitly
  local policy.

Matrix (flag off / flag on + profile):

| Header | `_meta` | Flag off | Flag on |
|---|---|---|---|
| Absent | Absent | 400 `-32020` | Accept (`ABSENT_BOTH`) |
| Absent | Supported | 400 `-32020` | Accept (`HEADER_ABSENT_META_SUPPORTED`) |
| Absent | Unsupported | 400 `-32022` | 400 `-32022` |
| Absent | Malformed | 400 `-32020` | 400 `-32020` |
| Supported | Absent | Accept (`META_ABSENT`) | Accept |
| Supported | Same | Accept (`MATCH`) | Accept |
| Supported | Different | 400 `-32020` | 400 `-32020` |
| Supported | Malformed | 400 `-32020` | 400 `-32020` |
| Unsupported / malformed / duplicate | Any | `-32022` / `-32020` | same |

No "newest wins" and no coercion; values compare exactly. Vectors V48–V60; AC-mcp-48…54;
T-SEC-67…70, T-SEC-72.

## 3. C8 — Durable admission before dispatch

- After validation steps 1–11, one DB UoW inserts a `notification_admissions` row and commits
  **before** the handler runs. Commit failure → **503**, no dispatch, no partial state.
- Record: `admission_id`, exact peer/profile/endpoint, method, C7 `version_state`, body hash,
  dedup key, state, timestamps, outcome reason. No raw params, bodies, tokens, or secrets.
- States: `ADMITTED → DISPATCHED → SUCCEEDED | FAILED | UNKNOWN`; `UNKNOWN →
  RECONCILIATION_REQUIRED`.
- Crash before admission: no row, client may retry. Crash after admission before dispatch:
  re-dispatch at most once if the method is idempotent and observable, else `UNKNOWN`. Crash during
  or after dispatch: `UNKNOWN`, no automatic retry. Handler failure: `FAILED`, no retry.
- Duplicate within the 5-minute dedup window: 202 with the existing `admission_id`, no new row and
  no dispatch; after the window a new admission is created.
- Retention 90 days; audit rows contain identifiers and hashes only.
- Pipeline extended from 13 to 15 steps: admission commit (12), dispatch (13), completion (14),
  response (15).
- Vectors V61–V70; AC-mcp-55…64; T-INT-61…65, T-SEC-71/73; TH-43…46; R-21.

## 4. Regression C1–C6

| Finding | Result |
|---|---|
| C1 TH-34 DB-only | Preserved; external risk remains TH-36 |
| C2 restart/TTL/waiter | Preserved; deterministic boot order and CAS |
| C3 notification normativity | Preserved; further narrowed by C6 |
| C4 precedence | Preserved; one order, V19/V21/V22 |
| C5 integrity | Stale current refs updated to v1.2.0; historical refs labelled |
| C6 no bypass | Preserved; profile-scoped admission, all checks always run |

## 5. Repository cleanup (Part B)

Inventory at the reviewed baseline: **32 tracked files**, **0 untracked**, **0 ignored**,
**0 exact-duplicate contents**, no scratch/backup/log/build/cache artifacts.

| Category | Found | Action |
|---|---|---|
| Temporary/scratch files | 0 | None |
| Editor backups | 0 | None |
| Transient logs | 0 | None |
| Generated build/cache | 0 | None |
| Exact duplicate files | 0 | None |
| Abandoned drafts | 0 | None |
| Versioned specs v1.1.1–v1.1.9 + companion reviews | 31 | **Preserved** as audit trail |
| `README.md` | 1 | Preserved |

**No files were deleted.** Nothing met the disposable criteria, and every file is either a versioned
specification/review artifact, the audit trail, or project documentation. No uncertain candidate was
deleted; none required PM review.

## 6. Document integrity

- Line-count method: UTF-8 decode, CRLF/CR→LF, `len(splitlines())`; trailing LF adds no line; bytes
  are raw UTF-8 length.
- Totals: **266 ACs**, **198 tests**, 266/266 mapped, 0 duplicates, 0 undefined, 0 test-only;
  125 error codes; TH-01…TH-46; R-01…R-21; 6 diagrams.
- Spec: **4,688 logical lines**, **298,588 bytes**.

## 7. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `REQUEST_CHANGES` / `PENDING`.
No approval claimed. No implementation or product test performed.
