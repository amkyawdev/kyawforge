# KyawForge v1.3.5-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.4-spec.md` (commit `cb29b99`; main HEAD at request time `4f45ca4`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.5-spec.md`
**Trigger:** independent review of v1.3.4 — findings A (boot retry), B (ledger completeness), C (event identity), D (tombstone retention)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, CI, restore drill, anchor test, peer reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. A — boot state machine re-derived

v1.3.4 allowed `A.run_counter == D.run_counter` with a different `last_run_id` to be treated as an interrupted boot and
retried — which can misclassify a **restored snapshot** as a crash and let a retry authorise processing.

| State | Action |
|---|---|
| anchor absent / unreadable / checksum-invalid / unwritable | `QUARANTINE` (no auto-create) |
| `A.db_uuid ≠ D.db_uuid` | `QUARANTINE` |
| CLEAN `(k, q)` and DB `(k, q)` | proceed |
| CLEAN `(k, q)` and DB anything else — including equal counters with a **different** run id | `QUARANTINE` |
| INTENT `{r, k+1}` and DB `(k, q)` | resume **the same intent** `r` (no processing until the anchor is CLEAN) |
| INTENT `{r, k+1}` and DB `(k+1, r)` | finish the anchor, then proceed |
| INTENT with any unmatched pair | `QUARANTINE` |
| counter decreases or skips | `QUARANTINE` |

Boot is two-phase: write `INTENT`, commit the database (run id + §9.1.4 invalidation/rebaseline), then mark CLEAN.
Cross-artifact atomicity is impossible, so **only** those two partial states are tolerated. A mismatch is never read
as a crash. A retry completes a boot whose intent is already durable; it never authorises processing by itself.
Concurrent boots are excluded by a boot lock. **If the anchor is rolled back with the database, detection is
impossible from those artifacts** and the configuration is unsupported.

## 2. B — completeness that is actually argued

A signed chain proves integrity/order of the records presented, not that every outbound attempt was recorded. v1.3.5
therefore adds **both** halves:

1. **Local pre-send intent** — one transaction allocates the per-peer `seq` (in-transaction, so aborts consume none),
   generates/reuses the immutable `event_id`, and writes the ledger row `PENDING` **before** the send; the outcome
   (2xx / non-2xx / timeout / reset / `AMBIGUOUS`) is written afterwards. A crash before, during or after the send is
   resolved only by asking the peer by `event_id`; unresolvable ⇒ quarantine; no speculative re-send.
2. **Peer chain anchored outside the database** — a checkpoint `{peer_id, seq_head, chain_hash, daemon_signature}`
   stored **in the out-of-rollback anchor**, so neither side can silently rewind past it. Verification requires a
   contiguous chain from the checkpoint to the peer's signed head; gaps, truncation, forks/equivocation, stale or
   unsigned heads, unauthenticated/revoked keys keep quarantine.

**Threat model stated:** under an honest-but-crash-prone peer with a rollback-resistant daemon anchor, the anchored
chain proves no omission before the anchored head. It proves nothing after that head, and nothing against a
**Byzantine** peer; then no completeness is claimed and the daemon stays quarantined pending out-of-band evidence.

## 3. C — mandatory identity

`event_id` (128-bit CSPRNG, generated at admission, persisted before any send) is mandatory on every safety-critical
record, together with the immutable `effect_idempotency_key`, the canonical payload binding
`(profile_id, endpoint, method, canonical_payload_hash)` and the source identity `(peer_id, device key)`. Inventory
dedup scope is `(peer_id, profile_id, endpoint, method, event_id)`. **A payload hash is never an identity**: two
legitimate identical notifications are two events. The C8-B time-bounded payload dedup remains a duplicate-suppression
policy, never an inventory identity. Missing or conflicting identity is fail-closed.

## 4. D — tombstones are permanent

"dedup active 90 days" contradicted "a lost effect can never be dispatched again". Recovered tombstones are now
**permanent**: a dedup key must not expire while any backup, replay source, peer retry, delayed queue or restored
snapshot could reintroduce the event. A bounded horizon would require enforceable controls and tests, which do not
exist. Compaction/archival may remove payloads but never the tombstone key.

## 5. Coverage added

AC-mcp-121 (boot state machine), AC-mcp-122 (outbound intent/ambiguous resolution), AC-mcp-123 (mandatory identity),
AC-mcp-124 (completeness threat model); AC-mcp-120 rewritten for the anchored ledger and permanent tombstones;
T-INT-108/109/110; V145–V150; updated R-32, §21 and §23.7.

## 6. Preserved

C9.3 counters/A–G, W1/W2, DB-vs-telemetry split (D1–D3 / P1 / T1–T3), C1–C3, run-scoped leases, AC-mcp-113…119,
T-INT-99…107, T-SEC-80, V128–V144, C8-A.3, C8-A.4, C8-B, C7, C6, C9, decision-20 wording (now v1.3.5).

## 7. Canonical metrics (recomputed from the committed file)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,304 logical lines**, **461,302 bytes**.
- **327 ACs**, **327/327 mapped**, **250 tests**, **234 AC-linked + 16 non-AC**, 0 duplicate/undefined/orphaned;
  **132 `KF_ERR_*`**; TH-57; **R-01…R-32**; V1–V150 (gap V71–V82); 6 diagrams.

## 8. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0 closure
or M1 authorisation claimed.
