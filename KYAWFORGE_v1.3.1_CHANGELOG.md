# KyawForge v1.3.1-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.0-spec.md` (merged at `3891c57`, docs commit `2c8d968`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.1-spec.md`
**Trigger:** GPT-6 review of v1.3.0 — three findings (A: R-26 recovery contract; B: stale PM Decision 20; C: incomplete risk-acceptance checklist)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI run, runtime validation, benchmark, crash injection, or product test was performed.

---

## 1. Findings and corrections (one consolidated revision)

| # | Finding | Correction | Sections |
|---|---|---|---|
| **A** | R-26 high-water binding had no storage, scope, restart/restore or recovery contract | New §9.1.4: `kf_clock_guard` single row, DB scope, transactional advance-before-CAS, rollback consistency, restart/replacement/restore/bootstrap table, and a **proposed** rebaseline with mandatory claim invalidation. Authority = PM decision §23.6; tooling = TBD-37. Fail-closed wherever continuity is unproven | §9.1.1, §9.1.4, §15.6, §21, §23.6 |
| **B** | PM Decision 20 still referenced v1.2.7/v1.2.8 and implied reviewer authority | Decision 20 rewritten: reviewers record findings only; current package is v1.3.1; documentation review is not PM acceptance. §0.1 adds an explicit "review authority only" statement | §0.1, §23 (#20) |
| **C** | §19.6 accepted "R-01…R-25", omitting R-26…R-30 | §19.6 enumerates **every** ID in the §18 register — R-01…**R-31** — each `OPEN — not PM-accepted`, PM-only authority; §18 gains R-31 (rebaseline misuse); §23 #19 reworded as advice | §18, §19.6, §23 (#19) |

No historical file was modified. No TBD closed. No risk accepted.

## 2. R-26 — high-water binding and recovery contract (§9.1.4)

| Aspect | Specification |
|---|---|
| Storage | One row, `kf_clock_guard` (`now_high_water`, `updated_at`, `rebaseline_count`, `schema_epoch`), in the primary DB |
| Scope | Database-wide (all DB-worker transactions). Not host-global, not per-process, not per-worker; a second host writing the file is unsupported |
| Update | Every write transaction that samples `:now` first runs `UPDATE … SET now_high_water=:now WHERE now_high_water<:now`; if `:now` is strictly behind, the transaction rolls back and the gate CAS reports zero rows with `CLOCK_UNSAFE` |
| Atomicity | The advance and the authorisation it accompanies commit together, so the value is monotone with respect to **committed** decisions; a rollback cannot hide a regression already used to authorise |
| Restart / replacement | Persisted; loaded on first use; no in-memory state; monotonic counters never compared with it |
| Restore | Reverts with the backup ⇒ **continuity not established**; R-14 pre-restore watermark check required; otherwise fail-closed until authorised recovery |
| Rollback | Reverts with its transaction, which also reverts that transaction's authorisation — consistent by construction |
| Fresh DB | Bootstrap only when admissions are empty **and** no clock row exists (`CLOCK_BASELINE_BOOTSTRAP` audit); any other missing row is fail-closed |
| High-water ahead of `:now` | Dispatch blocks (liveness only); no automatic fast-forward |
| Recovery (proposed) | Only when `CLOCK_UNSAFE`; every live claim invalidated first (`CLAIMED`→expired, `DISPATCHED`→`UNKNOWN`, audited); baseline + `rebaseline_count+1` + authorisation reference in one transaction; invalidated IDs recorded |

Guard selection is unchanged and still unresolved: 250 ms is an unvalidated candidate default; **TBD-32 OPEN**.

## 3. B — governance text

- §23 #20 now reads: "Architecture review status (reviewers: GPT-6 / OpenHands) — reviewers record findings only; they cannot approve architecture, accept risk, close M0, or authorise M1. Current package: **v1.3.1-spec** … PM reviews v1.3.1 and decides; **documentation review is not PM acceptance**."
- §0.1 adds: "**Review authority only.** … cannot approve the architecture, accept a risk, close M0, or authorise M1. Those are PM-only acts."
- §19.7 lists the v1.3.0 review and the pending v1.3.1 review, plus pending PM decisions 21–26 and the pending PM risk record.

## 4. C — risk-acceptance reconciliation

- Authoritative register: §18, **R-01…R-31** (31 IDs).
- §19.6 lists all 31 with `OPEN — not PM-accepted` and "PM" as the only acceptance authority (R-01/R-02/R-09 note the §23 recommendation explicitly as advice only).
- §23 #19 range updated to R-01…R-31 and its recommendation marked "nothing accepted".
- New **R-31**: a rebaseline run without invalidating live claims, or without authorisation, would silently extend lease authorisation — mitigated only by the §9.1.4 procedure, whose authority is still PM decision §23.6.

## 5. Preserved (verified)

C9.3 glossary/equations, A–G values, W1/W2 separation, stale-worker attempted-CAS wording, V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80, C8-A.3, C8-A.4, C8-B, C7, C6, C9; R-30 metric distinctions unchanged (`gate_commits` DB-derived with per-metric coverage; `gate_attempts` telemetry-only; `invocation_attempts` null when unobserved; D1–D3 / P1 / T1–T3 classes).

## 6. Document integrity

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,996 logical lines**, **421,851 bytes**.
- Counts unchanged: **317 ACs**, **317/317 mapped**, **240 tests**, **224 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned; 131 `KF_ERR_*`; TH-57; **R-01…R-31**; 6 diagrams.

## 7. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37 OPEN; PM decisions 21–26 `PM_DECISION_REQUIRED`. No risk accepted, no TBD closed, no approval claimed, no M0 closure, no M1 authorisation.
