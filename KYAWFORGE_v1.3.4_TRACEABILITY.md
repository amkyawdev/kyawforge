# KyawForge v1.3.4-spec — Traceability (restore anchor, H2 completeness)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.4-spec.md`
**Baseline:** v1.3.3 at `2c2fc99`; main HEAD at request time `a49c9e6` (README-only)
**Trigger:** independent review of v1.3.3 — findings A–D
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor durability test, peer reconciliation, runtime or product test ran.**

---

## 1. Finding → requirement → AC → test → vector

| Finding | Requirement | AC | Test | Vector |
|---|---|---|---|---|
| **A** full-directory restore | Trust anchor outside every supported rollback domain; anchor ahead ⇒ quarantine; no auto-create | AC-mcp-118 | T-INT-106 | V141, V142 |
| **A** boot protocol | Counter/run-id classification with crash windows; `clean_shutdown` not evidence | AC-mcp-118 | T-INT-106 | V142 |
| **B** H2 completeness | Signed hash-chained contiguous ledger; recovered tombstones; no re-dispatch of lost rows | AC-mcp-120 | T-INT-107 | V143, V144 |
| **B** release gating | Anchor consistency + chain-verified ledger + every outcome resolved | AC-mcp-119 | T-INT-105 | V143 |
| **C** contradiction | Decision made only by the anchor counter; absent/false/unknown evidence cannot yield `NORMAL` | AC-mcp-118 | T-INT-106 | V139, V142 |
| **D** safety vs policy | Fail-closed behaviour normative; anchor/unanchored/release authority are PM decision 27 | AC-mcp-117 | T-INT-103 | — |

## 2. Boot decision table (normative)

| Observation | Result |
|---|---|
| anchor absent / unreadable / unwritable | `QUARANTINE` |
| `A.db_uuid ≠ D.db_uuid` | `QUARANTINE` |
| `A.run_counter > D.run_counter` | `QUARANTINE` (restore detected) |
| counters equal, `last_run_id` equal | continue |
| counters equal, ids differ | retry the boot |
| `A.run_counter < D.run_counter` | complete the anchor write |
| `clean_shutdown` flag | ignored — not evidence |

## 3. H2 protocol summary

| Step | Requirement |
|---|---|
| Ledger | signed, hash-chained, per-peer monotonic `{seq, sent_at, profile_id, endpoint, method, body_hash, response_status, admission_id?}` |
| Checkpoint | `{peer_id, seq, chain_hash}` per peer, durable |
| Completeness | contiguous seqs + chain verifies to the signed head; assertion ≠ proof |
| Lost entry | recovered tombstone `UNKNOWN` + dedup active 90 days ⇒ re-delivery 202 without dispatch |
| Known entry | target evidence by the stored immutable effect key |
| Requeue | only `DENIED` + target-enforced idempotency + key known + never dispatched |
| Unresolved / gap / untrusted peer | stay quarantined; no timeout |

## 4. Threat model — both database and local fence rolled back

- With the anchor **outside** the data directory: the anchor counter is ahead of the restored database ⇒ restore
  detected ⇒ quarantine. This is the supported configuration.
- With the anchor **inside** the rolled-back set: detection is **impossible** from local state. The specification
  says so, declares the configuration unsupported, and the operator must perform out-of-band authoritative
  reconciliation before service can resume.
- An adversary with write access to both the database and the anchor can forge continuity; that is outside the
  same-OS-user integrity threat model and is stated rather than hidden.

## 5. Counts (reproducible, from the committed file)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.4-spec.md` | **6,254** | **452,717** |
| `KYAWFORGE_v1.3.4_CHANGELOG.md` | **84** | **5,588** |
| `KYAWFORGE_v1.3.4_TRACEABILITY.md` | **109** | **6,087** |
| `KYAWFORGE_v1.3.4_RISKS.md` | **117** | **7,622** |

| Metric | v1.3.3 | v1.3.4 |
|---|---|---|
| ACs / mapped | 322 / 322 | **323 / 323** |
| Tests defined / referenced | 245 / 245 | **247 / 247** |
| AC-linked / NON-AC | 229 / 16 | **231 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks | R-01…R-32 | **R-01…R-32** |
| Vectors | V1–V140 | **V1–V144** (gap V71–V82) |
| Threats / diagrams | TH-57 / 6 | **TH-57 / 6** |

**Method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 6. Checks run (documentation only)

| Area | Result |
|---|---|
| Remote HEAD verified (`a49c9e6`); v1.3.3 ancestry present | PASS |
| Anchor outside rollback domain; full-directory limit stated as impossible to detect, config unsupported | PASS |
| Anchor authority/monotonicity/durability/availability/loss/backup rules | PASS |
| Boot classification + crash windows + no auto-create | PASS |
| `clean_shutdown` removed as evidence; AC-118/table/tests/vectors agree | PASS |
| H2 ledger completeness, tombstones, untrusted-peer hold, no re-dispatch | PASS |
| Requeue restricted to known key + target idempotency + never dispatched | PASS |
| Safety normative vs policy PM-only separation in §9.1.5 and §23.7 | PASS |
| AC-mcp-118/119 rewritten, AC-mcp-120 added; T-INT-106/107 mapped; V141–V144 defined | PASS |
| R-32 updated, still `OPEN`; 32 IDs in §18 and §19.6 | PASS |
| Preserved: C9.3 counters/A–G, V128–V140, AC-113…119, T-INT-99…105, T-SEC-80, C8/C7/C6/C9, R-30 semantics, C1–C3 | PASS |
| Decision 20 names v1.3.4; no stale current-version pointer | PASS |
| Sections 0–25, fences, tables, headings | PASS |
| Companion documents agree with the spec | PASS |

**Total: 76 / 76 documentation checks passed.**

## 7. Checks NOT run

- No restore drill, anchor durability test, power-loss test, peer-ledger reconciliation, or crash injection.
- No implementation of the anchor, `restore_state`, ledger, tombstones or CI.
- No lint, type check, build, dependency install.
- No PM or reviewer approval, M0 closure, M1 authorisation.

## 8. Unresolved (deliberately open)

TBD-32 (guard profile), TBD-34 (report schema), TBD-35 (classifier), TBD-36 (telemetry), TBD-37 (clock tooling),
TBD-38 (restore anchor/reconciliation tooling); PM decisions 21–27; R-01…R-32; TBD-31.
