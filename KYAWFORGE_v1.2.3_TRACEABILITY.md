# KyawForge v1.2.3-spec — C8-A.3/C8-A.4 Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.3-spec.md` (base `c37eff9`, v1.2.2-spec)
**Audit:** GPT-6 audit of v1.2.2 → C8-A.3 (expired-lease dispatch gate), C8-A.4 (V93 token contradiction)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, verdict `PENDING`
**Evidence:** documentation checks only. **No test executed; no implementation exists.**

---

## 1. C8-A.3 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Gate requires live lease (`claim_lease_expires_at > :now + :guard_ms`) plus identity predicates | §9.1.1, §9.7 | AC-mcp-93, AC-mcp-81 | T-INT-87, T-INT-79 |
| Single authoritative `:now`, read after `BEGIN IMMEDIATE`, one value per transaction | §9.1.1, §21 | AC-mcp-94 | T-INT-89 |
| Zero rows = no handler, no effect, no state change; worker stale; `KF_ERR_CLAIM_LEASE_EXPIRED` | §9.1.1, §20 | AC-mcp-95 | T-INT-87 |
| Gate/reclaim mutual exclusion; ≤1 dispatch per admission per epoch | §9.1.1, §13.4 | AC-mcp-96 | T-INT-88 |
| Expiry while waiting for the write lock; busy retry re-reads `:now` | §9.1.1, §8.5 | AC-mcp-97 | T-INT-89 |
| Renewal cannot revive an expired lease; stale owner cannot renew | §9.1.1 | AC-mcp-98 | T-INT-90 |
| Renewal/gate serialization; renewal after `DISPATCHED` is not lease loss; completion not lease-gated | §9.1.1 | AC-mcp-99 | T-INT-90, T-INT-91 |
| No auto retry after `DISPATCHED`; no exactly-once external claim | §9.1.1, §8.13 | AC-mcp-100 | T-INT-91 |
| Guard default/bounds; bounded read-to-commit window stated honestly | §9.1.1, §21 | AC-mcp-103 | T-INT-89 |
| Recovery scans use a fresh `:now` per row transaction | §9.1.1 | AC-mcp-104 | T-INT-86 |
| Outbox effect-start gate aligned with the same rule | §8.13 | AC-exec-50 | T-INT-93 |
| Threat coverage TH-49/TH-54 | §13.4 | AC-mcp-93, AC-mcp-95 | T-INT-87 |
| New vectors V111–V120 | §9.1.1 | AC-mcp-102 | T-SEC-78 |

## 2. C8-A.4 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Retry uses new `claim_token` + `claim_epoch+1`, reuses immutable `effect_idempotency_key` | §9.1.1, §21 | AC-mcp-101 | T-INT-92 |
| No retry reuses an old `claim_token`; `admission_id` immutable | §9.1.1, §13.4 | AC-mcp-101 | T-INT-92 |
| V93 corrected; V101 retained as the stable-key vector | §9.1.1 | AC-mcp-102 | T-SEC-78 |
| Identity table and narrative references aligned | §9.1.1 | AC-mcp-78, AC-mcp-82 | T-INT-77, T-INT-80 |
| Threat coverage TH-55 | §13.4 | AC-mcp-101 | T-INT-92 |

## 3. Vector coverage

| Case | Vector | Test |
|---|---|---|
| Corrected retry identity (new token, same effect key) | V93, V117 | T-INT-92, T-SEC-78 |
| Stale gate rejection after expiry | V111 | T-INT-87 |
| Stale worker versus recovery reclaim | V112 | T-INT-88 |
| Stale worker after new claim committed | V113 | T-INT-88 |
| Expiry while waiting for the write lock | V114 | T-INT-89 |
| Renewal after expiry / stale-owner renewal | V115, V116 | T-INT-90 |
| Renewal after `DISPATCHED`; no post-dispatch retry | V118, V104 | T-INT-91 |
| `NO_IDEMPOTENCY` expiry at the gate | V119 | T-SEC-78 |
| Second gate attempt by the same owner | V120 | T-INT-88 |
| Stable effect key across retries (unchanged) | V101 | T-INT-80 |

## 4. Counts (reproducible)

| Metric | v1.2.2 | v1.2.3 |
|---|---|---|
| Spec logical lines | 4,946 | **5,125** |
| Spec bytes (UTF-8) | 320,173 | **340,169** |
| `AC-*` criteria | 294 | **307** |
| Mapped to ≥1 `T-*` | 294 / 294 | **307 / 307 (100%)** |
| `T-*` defined | 223 | **231** |
| `T-*` referenced | 223 | **231** |
| Duplicate test definitions | 0 | **0** |
| Undefined test references | 0 | **0** |
| AC references without an AC definition | 0 | **0** |
| `KF_ERR_*` codes | 130 | **131** |
| Threats / risks | TH-53 / R-25 | **TH-55 / R-27** |
| Diagrams | 6 | **6** |

**Line method:** UTF-8 decode → CRLF/CR normalized to LF → `len(splitlines())`; a trailing LF adds no
line; bytes are raw UTF-8.

**Mapping method:** extract every `AC-*` row and every `T-*` row; each `T-` row contributes its AC IDs;
`AC − mapped` and `T referenced − T defined` are both empty; definition duplicates counted per ID.

**New IDs introduced (no reuse, no renumbering):** AC-mcp-93…104, AC-exec-50, T-INT-87…93, T-SEC-78,
V111…120, TH-54, TH-55, R-26, R-27, `KF_ERR_CLAIM_LEASE_EXPIRED`.

---

## 5. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.2.3, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| Gate predicate contains the live-lease term plus identity predicates | PASS |
| Single `:now`, read after lock, one value per transaction, re-read on retry | PASS |
| Zero-row semantics: no handler, no effect, stale-worker stop | PASS |
| Five dispatch races; gate/reclaim mutual exclusion | PASS |
| Renewal: no revival, no stale renewal, post-dispatch no-op, completion not lease-gated | PASS |
| No automatic retry after `DISPATCHED`; no exactly-once claim | PASS |
| V93 corrected; identity rotation in tables, vectors, ACs, tests | PASS |
| §8.13 outbox gate aligned; AC-exec-50 | PASS |
| TH-54/TH-55, R-26/R-27, `KF_ERR_CLAIM_LEASE_EXPIRED`, §21 defaults | PASS |
| C1–C8 regression (including C8-B dedup/index/window/pruning) | PASS |
| 307/307 AC coverage; 0 duplicate/undefined/unreferenced | PASS |
| Mermaid, fences, tables, headings, sections 0–25 | PASS |
| Companion document counts agree with the spec | PASS |

**Total: 69 / 69 documentation checks passed** — the reproducible suite behind these rows, plus the
ID integrity, count, fence, heading, and companion-document consistency checks.

## 6. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No SQLite concurrency, lock-timing, or clock-skew measurement.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No lint, type check, build, CI run, or dependency install (no code exists).
- No GPT-6 approval, M0 closure, or M1 authorization claimed.

## 7. Recorded notes and boundaries (no behaviour invented)

1. **Guard value.** `claim_lease_guard_ms = 250` is a new tunable with bounds 0 … `lease_ms/4`;
   its final value needs performance validation (TBD-32). The specification defines semantics, not a
   measured optimum.
2. **Residual window.** Read-to-commit latency is bounded, not removed. The document does not claim an
   expired lease can never be dispatched, only that the gate cannot pass without the read-to-commit
   interval exceeding the guard.
3. **Vector numbering gap.** V71–V82 were never defined in v1.1.x–v1.2.2. The gap is preserved; no ID
   was reassigned.
4. **Unimplemented by design.** C8-A.3/A.4 mechanisms are specification only (TBD-33).
