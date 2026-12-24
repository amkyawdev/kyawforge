# KyawForge v1.2.7-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.6-spec.md` (commit `96fe4a3`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.7-spec.md`
**Trigger:** GPT-6 follow-up — C9.3 counter semantics and A–G values accepted; one stale-worker gate wording precision outstanding
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Scope:** Wording precision only. No implementation, source, scaffolding, dependencies, CI, deployment, assets, or M1 work. No product test, build, or runtime validation was performed.

---

## 1. Finding and exact modified sections

| Finding | Sections modified | Reason |
|---|---|---|
| **C9.3-w** "Stale worker **opens** the gate" / "Gate CAS affects 0 rows" could be read as a successful gate open or commit | §9.1.1 (RACE-1…RACE-3, crash rows 5 and 10), §14.2–§14.3 (V100, V111, V112, V113, V119, V131), §22.19 | Terminology now states an **attempted, rejected zero-row CAS** with no gate commit and no handler invocation |
| Regression | §9.1.1, §14.2–§14.9, §22.19 | No counter value, structure, glossary rule, equation, AC, test or vector ID changed |

No historical artifact (v1.1.0 … v1.2.6) was modified or deleted. The four v1.2.7 files are new.

---

## 2. C9.3-w — exact before / after

| Location | v1.2.6 | v1.2.7 |
|---|---|---|
| Crash row 5 (scenario C) | "Old worker wakes after replacement claim … Gate CAS affects 0 rows; … no handler" | "Old worker wakes after replacement claim **and attempts the dispatch-gate CAS** … **Zero rows affected, no gate commit, no handler invocation**; every stale write also affects 0 rows" |
| V131 | "Stale W1 wakes and **opens the gate** \| W1: `0 → 0`; 0 rows \| No handler …" | "Stale W1 wakes and **attempts the dispatch-gate CAS** \| W1: `0 → 0`; **zero rows affected; no gate commit** \| No handler invocation; W2's counters unchanged" |
| RACE-1 | "Stale worker **opens** the gate after its lease expired" | "Stale worker **attempts** the dispatch-gate CAS after its lease expired"; winner cell: "**zero rows affected, no gate commit**" |
| RACE-2 / RACE-3 | "stale worker's gate"; "Gate matches no row" | "stale worker's gate **attempt**"; "the attempted gate CAS matches no row (**zero rows, no gate commit**)" |
| V100 / V111 / V113 / V119 | "`DISPATCHED` CAS 0 rows"; "Gate affects 0 rows"; "Gate 0 rows" | "the attempted CAS affects **zero rows** (no gate commit)" |
| Crash row 10 (scenario G) | "Gate CAS zero rows (…)" | "**Attempted gate CAS affects zero rows** (…)"; action adds "no gate commit" |

Consistent terminology applied everywhere a stale worker meets the gate: **attempts the dispatch-gate CAS → zero rows affected → no gate commit → no handler invocation → counters `0 → 0`**.

---

## 3. What did NOT change

- **Counter glossary and equations** (§9.1.1): per-worker/per-admission/per-`claim_epoch` deltas; `invocation_attempts ≤ gate_commits ≤ 1`; `Σ_w gate_commits ≤ 1`; `1 → 0` valid; claims/reclaims/scans excluded.
- **A–G values and W1/W2 separation** (14-row crash table): A `0 → 0`; B original `0 → 0`; B/C replacement `1 → 1`; C stale `0 → 0`; D `1 → 1`; E `1 → 0`; F `1 → 1`; G `0 → 0`.
- **Vectors V128–V134** unchanged; only V100/V111/V112/V113/V119/V131 wording tightened.
- **AC-mcp-113 / AC-mcp-114**, **T-INT-99/100**, **T-SEC-80** unchanged.
- **317 ACs, 240 tests, 224 AC-linked + 16 non-AC**; no ID added, removed, or renumbered.
- C1–C9.2 invariants, including C8-A.3 live-lease CAS, C8-A.4 token rotation, C8-B dedup, C7 header/`_meta`, C6 fail-closed, C9 at-most-once attempt.

---

## 4. Document integrity

- Method: UTF-8 decode → CRLF/CR → LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,320 logical lines**, **366,813 bytes**.
- Totals: **317 ACs**, **240 tests**, 317/317 AC-mapped, **224 AC-linked** + **16 non-AC**, 0 duplicate
  definitions, 0 undefined references, 0 orphaned tests; 131 error codes; TH-01…TH-57; R-01…R-30; 6 diagrams.

---

## 5. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`.
v1.2.6 C9.3 semantics are recorded as accepted by the GPT-6 follow-up; the v1.2.7 wording precision is
new and unapproved. No PM approval, GPT-6 approval, M0 closure, or M1 authorization is claimed.
