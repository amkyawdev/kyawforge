# KyawForge v1.2.9-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.8-spec.md` (commit `1c7b9ab`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.2.9-spec.md`
**Trigger:** GPT-6 review of v1.2.8 — two blockers: R-26 guard interval, R-30 telemetry durability conflict
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions pending
**Scope:** Documentation only. No implementation, build, dependency install, CI run, runtime validation, benchmark, crash injection, or product test was performed.

---

## 1. Blockers and exact changes

| Blocker | Correction | Sections |
|---|---|---|
| **R-26** Guard was measured over `S0 → P`, i.e. it included the pre-sample lock wait | Guarded interval is now **`P − S`**; lock wait `L − S0` is explicitly excluded with the safety argument; clock/boundary/fail-closed rules restated; measurement matrix measures `t_guard` only | §9.1.1, §15.6, §21, §23.1, §22.21 |
| **R-30** `GATE_ATTEMPT` was placed inside the gate transaction while telemetry failure must not affect authorization | Explicit authoritative-vs-best-effort split; telemetry emitted only after the transaction returns; attempts are not authoritative; `gate_commits` derived from rows; missing events ⇒ `null`/`partial`; invariants split A1–A3 / T1–T3; new decision 25 | §9.1.2, §9.1.3, §21, §23.4, §23.5, §22.21 |

---

## 2. R-26 — corrected timing model

| Point | Meaning |
|---|---|
| `S0` | `BEGIN IMMEDIATE` issued |
| `L` | write lock acquired |
| `S` | `:now` sampled — only after `L`, once per transaction |
| `C` | gate CAS complete |
| `P` | `COMMIT` durable |

| Interval | Symbol | In the guard? |
|---|---|---|
| Lock wait | `t_wait = L − S0` | **No** — a long wait reduces remaining lease at `S`; the CAS then returns 0 rows, which is safe |
| Decision | `t_decision = C − S` | Yes |
| Commit | `t_commit = P − C` | Yes |
| **Guarded** | **`t_guard = P − S`** | **Yes — the only interval** |

Correctness statement now in the spec: `t_guard ≤ guard` ⇒ a lease accepted at `S` is still unexpired at
`P`; `t_guard > guard` ⇒ an expired lease can be durably recorded as `DISPATCHED` (the R-26 defect).
Adding `t_wait` would over-state the requirement, because the sample happens after the wait.

Boundaries unchanged: live iff `expiry > :now + guard`; `<=` is expired; equality fails closed;
`0 ≤ guard ≤ lease_ms/4`; out-of-range config rejected (`KF_ERR_MCP_CONFIG`), no silent clamp.

Measurement: metric is `t_guard`; ≥10,000 nominal and ≥1,000 contended gate commits per platform;
report n/p50/p90/p99/p99.9/**max**, busy retries and reclaim rate; target list and SQLite profile fixed;
selection candidate `guard ≥ max(max(t_guard), p99.9 + 3×MAD)`, rejected above `lease_ms/4`; no profile →
static `lease_ms/8` + `UNVERIFIED`. **No value is selected; 250 ms remains an unvalidated candidate default;
TBD-32 stays OPEN.**

---

## 3. R-30 — authoritative vs best-effort

| Layer | Content | In the gate transaction? | Failure behaviour |
|---|---|---|---|
| Authoritative transactional state | `CLAIMED → DISPATCHED` row update, `dispatch_started_at`, admission/audit record required before dispatch | **Yes** | Rollback ⇒ 0 rows ⇒ no dispatch (fail closed) |
| Best-effort telemetry | `kf.counter_event/v1` events | **No** — emitted after the transaction returns | Never rolls back or blocks; gap recorded; reports `partial` |

Consequences now stated normatively:

- A gate attempt is **not** an authoritative fact; a crash between `S` and the emitter can leave no record.
- `gate_commits` is derived from the row, not the stream; the stream only corroborates.
- `gate_attempts` is telemetry-only and `null` when incomplete — never `0`.
- `invocation_attempts` requires `INVOCATION_START`; absent ⇒ `null`/`UNKNOWN`, never inferred from a commit.
- `external_effects` stays `UNKNOWN` without target confirmation — never inferred from an invocation.
- Invariants split: A1–A3 authoritative (row state, `Σ_w gate_commits ≤ 1`, token/epoch completion), T1–T3
  telemetry-only and reported `NOT_EVALUATED` when the window is incomplete (never `PASS`).
- A missing `GATE_ATTEMPT`/`GATE_REJECTED` pair is never read as "no attempt"; no claim that the stream
  records every attempt.
- Storage failure: bounded queue, `TELEMETRY_GAP` on overflow; never authorizes a rejected operation and
  never creates an undocumented authorization failure.

**New decision 25 (§23.5):** if the PM requires durable per-attempt audit, options are (a) best-effort only,
(b) authoritative audit row inside the successful gate transaction, (c) authoritative for every attempt
including rejects. Recommended (b) if a durable trail is required. `PM_DECISION_REQUIRED`.

---

## 4. Preserved (verified)

C9.3 glossary and equations, A–G values with W1/W2 separation and stale-worker `0 → 0` wording, V128–V134,
AC-mcp-113/114, T-INT-99/100, T-SEC-80, C8-A.3 live-lease CAS, C8-A.4 token rotation, C8-B dedup, C7
matrix, C6 fail-closed, C9 at-most-once handler invocation attempt; no counter meaning, equation, vector,
AC, test or error code changed.

## 5. Document integrity

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.
- Spec: **5,754 logical lines**, **400,069 bytes**.
- Totals unchanged: **317 ACs**, **317/317 mapped**, **240 tests**, **224 AC-linked + 16 non-AC**,
  0 duplicate/undefined/orphaned; 131 `KF_ERR_*`; TH-57; R-01…R-30; 6 diagrams.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM decisions 21–25 pending.
No TBD closed, no benchmark or operational evidence claimed, no PM/GPT-6 approval, no M0 closure, no M1
authorization.
