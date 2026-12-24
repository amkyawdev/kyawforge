# KyawForge v1.2.6-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.5-spec.md` (commit `1692b17`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.6-spec.md`
**Trigger:** GPT-6 audit of v1.2.5 → C9.3 (crash-window counters reported `1 → 1` where no `DISPATCHED` gate commit occurred)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Scope:** Specification only. No implementation, source, scaffolding, dependencies, CI, deployment, assets, or M1 work. No product test was run.

---

## 1. Finding and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C9.3** Counter column copied `1 → 1` into rows with no successful gate commit; counter scope undefined | §9.1.1, §9.7, §13.4, §14.2–§14.3, §18, §21, §22.18 | Counter glossary + invariants; crash table rebuilt with subjects and split rows; vectors aligned; V128–V134 added |
| Regression | §8.13, §9.1, §13.4, §19, §22.18 | C1–C9.2 re-audited |

No historical artifact (v1.1.0 … v1.2.5) was modified or deleted. The four v1.2.6 files are new.

---

## 2. C9.3 — counter semantics

### 2.1 Normative glossary (§9.1.1)

All values are **per-worker, per-admission, per-`claim_epoch` deltas** — never lifetime totals, never
another worker's activity.

| Counter | Increments iff | Never increments for |
|---|---|---|
| `gate_commits(w,a,e)` | worker `w`'s `CLAIMED → DISPATCHED` CAS on `a`/`e` affects exactly one row | claim, reclaim, renewal, expiry CAS, recovery scan, stale wake-up, zero-row/failed CAS |
| `invocation_attempts(w,a,e)` | that worker's handler call actually begins | a gate commit alone, a call that never started, a completion write, another worker's call |
| `external_effects(a)` | the target completed an effect | anything unprovable (`UNKNOWN`) |

Invariants: `invocation_attempts ≤ gate_commits ≤ 1`; gate commit does not imply an invocation;
`1 → 0` is valid; failed/zero-row/no gate is `0 → 0`; claims/reclaims/scans are separate counters;
`Σ_w gate_commits ≤ 1` per admission.

### 2.2 Corrected crash-window table (14 rows, explicit subject)

| # | Scenario | Subject | Gate commits → invocation attempts |
|---|---|---|---|
| 1 | Before any claim | none | 0 → 0 |
| 2 | **A** claim commit, crash before the gate | W1/E1 | **0 → 0** |
| 3 | **B** lease expires, reclaim succeeds | W1/E1 (original) | **0 → 0** (reclaim ≠ gate commit) |
| 4 | **B** replacement worker gates and begins the call | W2/E2 | **1 → 1** |
| 5 | **C** old worker wakes after replacement claim | W1/E1 (stale) | **0 → 0** |
| 6 | **C** replacement worker gates and begins the call | W2/E2 | **1 → 1** |
| 7 | **D** normal path | W1/E1 | **1 → 1** |
| 8 | **E** crash after gate commit, before the call | W1/E1 | **1 → 0** |
| 9 | **F** crash during handler / completion failure | W1/E1 | **1 → 1** |
| 10 | **G** gate CAS zero rows | W1/E1 | **0 → 0** |
| 11 | Lock wait; lease expires before the CAS | W1/E1 | **0 → 0** |
| 12 | Renewal after expiry | W1/E1 | **0 → 0** |
| 13 | `SQLITE_BUSY`/commit failure | W1/E1 | **0 → 0** |
| 14 | Two recovery workers race for one expired claim | W2 vs W3 | **0 → 0** (both) |

The old `1 → 1` values on claim-commit, reclaim, and stale-wake rows are gone. Two-worker scenarios
are split; a replacement worker's counts are never merged into a stale worker's row.

### 2.3 Vectors and tests

- Aligned: V89 (`1 → 0`), V90/V91 (`1 → 1`), V93 ("one gate commit by the new owner"), V99/V100
  (stale/loser `0 → 0`), V106/V107 (`0 → 0`), V111–V114, V117, V119.
- Added: **V128–V134** for A–G, worker splits, and the equation audit.
- Added: **AC-mcp-113** (delta definitions + invariant), **AC-mcp-114** (non-gate events excluded;
  separate per-worker rows; vector outcomes), **T-INT-99** (per-worker deltas A–G), **T-INT-100**
  (old vs replacement rows; reclaim is not a gate commit), **T-SEC-80** (V128–V134 + invariants).

---

## 3. Regression C1–C9.2

| Finding | Result |
|---|---|
| C1–C5 | Invariants, restart order, normative/local split, precedence, references unchanged |
| C6 | Validation and audit-before-dispatch fail-closed unchanged |
| C7 | Header/`_meta` matrix unchanged |
| C8-A.3 | Live-lease dispatch CAS, `BEGIN IMMEDIATE`, `:now` after lock, zero-row stop, no expiry revival |
| C8-A.4 | Fresh `claim_token`, `claim_epoch+1`, immutable `effect_idempotency_key`/`admission_id` |
| C8-B | Atomic dedup, 5-minute window, duplicate 202/no second dispatch, pruning |
| C9 / C9.1 / C9.2 | At-most-once attempt model unchanged; T-INT-94 still normal-path-scoped; T-INT-95…98 retained; 16 non-AC tests still classified; no exactly-once external effect |

---

## 4. Document integrity

- Method: UTF-8 decode → CRLF/CR → LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,312 logical lines**, **364,963 bytes**.
- Totals: **317 ACs**, **240 tests**, 317/317 AC-mapped, **224 AC-linked** + **16 non-AC**
  (= 240), 0 duplicate definitions, 0 undefined references, 0 orphaned tests; 131 error codes;
  TH-01…TH-57; R-01…R-30; 6 diagrams.

---

## 5. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`.
v1.2.5 remains `REQUEST_CHANGES` (C9.3); history is not rewritten. No approval, M0 closure, or M1
authorization is claimed. No implementation, build, or product test was performed.
