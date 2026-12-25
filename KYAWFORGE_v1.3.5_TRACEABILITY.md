# KyawForge v1.3.5-spec — Traceability (boot state machine, ledger, identity, tombstones)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.5-spec.md`
**Baseline:** v1.3.4 at `cb29b99`; main HEAD at request time `4f45ca4` (README-only)
**Trigger:** independent review of v1.3.4 — findings A–D
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, runtime or product test ran.**

---

## 1. Finding → requirement → AC → test → vector

| Finding | Requirement | AC | Test | Vector |
|---|---|---|---|---|
| **A** boot retry misclassification | Exact-pair state machine; durable INTENT; mismatch never read as a crash | AC-mcp-121 | T-INT-108 | V145, V146 |
| **A** rollback limits | DB+anchor rollback undetectable; unsupported without an independent witness | AC-mcp-118, AC-mcp-121 | T-INT-106, T-INT-108 | V147 |
| **B** completeness | Pre-send intent + peer chain anchored outside the DB; honest-vs-Byzantine split | AC-mcp-120, AC-mcp-122, AC-mcp-124 | T-INT-107, T-INT-109, T-INT-110 | V148, V150 |
| **C** identity | Mandatory `event_id`; dedup scope includes it; payload hash never identity | AC-mcp-123 | T-INT-110 | V149 |
| **D** tombstones | Permanent; no expiry while any replay source can reintroduce the event | AC-mcp-120 | T-INT-107 | V143 |
| **E** metrics | One canonical count/list; definitions distinguished from references | — | — | — |

## 2. Boot state machine (normative)

| Anchor | Database | Result |
|---|---|---|
| absent / unreadable / checksum-invalid / unwritable | any | `QUARANTINE` (no auto-create) |
| different `db_uuid` | — | `QUARANTINE` |
| CLEAN `(k, q)` | `(k, q)` | proceed |
| CLEAN `(k, q)` | anything else, including `(k, r≠q)` | `QUARANTINE` |
| INTENT `{r, k+1}` | `(k, q)` | resume the same intent `r` |
| INTENT `{r, k+1}` | `(k+1, r)` | complete the anchor, then proceed |
| INTENT | any unmatched pair | `QUARANTINE` |
| counter decreases or skips | — | `QUARANTINE` |

Ordering: INTENT → database commit (run id + §9.1.4) → anchor CLEAN → processing. Only the two enumerated partial
states are tolerated; everything else quarantines. Boot lock excludes concurrency.

## 3. Outbound ledger and completeness

| Step | Requirement |
|---|---|
| Intent | One transaction: `seq` + immutable `event_id` + `state=PENDING` **before** the send |
| Send | Outside any transaction |
| Outcome | `2xx` / non-2xx / timeout / reset / `AMBIGUOUS`, written afterwards |
| Ambiguity | Resolved only by the peer's ledger keyed on `event_id`; unresolvable ⇒ quarantine |
| Anchor | `{peer_id, seq_head, chain_hash, daemon_signature}` stored **outside the database** |
| Verification | Contiguous chain from the anchored checkpoint to the signed head; gaps, truncation, fork, stale or unsigned head, revoked key ⇒ quarantine |
| Requeue | Only with target-proved absence + target-enforced identical key + proof the event was never dispatched |
| Limitation | Nothing is proven after the anchored head, and nothing against a Byzantine peer |

## 4. Identity and tombstones

Mandatory immutable `event_id`; immutable `effect_idempotency_key`; canonical payload binding
`(profile_id, endpoint, method, canonical_payload_hash)`; source identity `(peer_id, device key)`; inventory dedup
scope `(peer_id, profile_id, endpoint, method, event_id)`. Two identical payloads are two events. Recovered
tombstones are **permanent**; compaction/archival may drop payloads but never the tombstone key.

## 5. Canonical metrics manifest (recomputed from the committed files)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.5-spec.md` | **6,304** | **461,302** |
| `KYAWFORGE_v1.3.5_CHANGELOG.md` | **89** | **5,783** |
| `KYAWFORGE_v1.3.5_TRACEABILITY.md` | **184** | **7,911** |
| `KYAWFORGE_v1.3.5_RISKS.md` | **118** | **7,856** |

| Metric | v1.3.4 | v1.3.5 |
|---|---|---|
| AC definition rows / unique IDs | 323 / 323 | **327 / 327** |
| ACs mapped to ≥1 test | 323 / 323 | **327 / 327** |
| Test definition rows / unique IDs | 247 / 247 | **250 / 250** |
| AC-linked / NON-AC tests | 231 / 16 | **234 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` codes | 132 | **132** |
| Risks / threats / vectors / diagrams | 32 / 57 / 150 / 6 | **32 / 57 / 150 / 6** |
| Sections | 0–25 | **0–25** |

**Method:** UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8. **Definitions** are rows whose first cell
is the ID; **references** are mentions elsewhere and are never counted as definitions.

**v1.3.4 discrepancy resolved.** v1.3.4's traceability stated 76/76 while the run that produced the commit reported
77/77: one check (the companion-count comparison) was added to the harness after the document text was frozen, so
the two numbers came from different harness revisions. For v1.3.5 **one** harness produces both the number and the
list below; the count is the length of that list and nothing else is quoted.

## 6. Documentation checks actually executed

Command: `python3 /tmp/kf/v135.py` (reads only the four committed files). Result: **87/87**.

1. spec version v1.3.5
2. supersedes v1.3.4
3. patch record §22.27
4. status line PATCH_READY + M0 OPEN + M1 ON HOLD
5. decision 20 names v1.3.5
6. no stale current version
7. M0 row ratifies v1.3.5
8. seven PM decisions
9. R-32 in spec and risks
10. 19.6 lists 32 risks
11. all 19.6 entries OPEN
12. risk acceptance empty in risks doc
13. §9.1.5 present
14. anchor has phase/intent
15. exact-pair classification
16. different run id handled
17. INTENT resume only
18. no inference from mismatch
19. no auto-create
20. boot lock
21. monotonicity rule
22. atomicity limit stated
23. DB+anchor rollback undetectable
24. operator recovery + no timeout
25. quarantine blocks processing
26. §9.1.6 present
27. chain does not prove completeness
28. pre-send intent ordering
29. in-transaction seq
30. ambiguous outcomes enumerated
31. anchored checkpoint outside DB
32. fork/equivocation
33. stale head
34. key rotation/revocation
35. pagination/retention
36. honest vs Byzantine split
37. unprovable history stays quarantined
38. requeue conditions
39. duplicate delivery 202 no dispatch
40. mandatory event_id
41. dedup scope includes event_id
42. payload hash never identity
43. identical payloads distinct
44. conflicting identity fail-closed
45. permanent tombstones
46. no 90-day tombstone constant
47. §23.7 tombstone note
48. C9.3 glossary
49. invariant 1
50. invariant sum
51. A-G values intact
52. W1/W2 separation
53. stale-worker attempted CAS
54. vectors V128-V150 present
55. AC-mcp-113..124 present
56. T-INT-99..110 present
57. T-SEC-80 present
58. C8-A.3 gate predicate
59. C8-A.4 token rotation
60. C8-B dedup index
61. C7 matrix
62. C9 rules A-H
63. R-30 D/P/T classes
64. C1-C3 clock analysis
65. run-scoped lease rule present
66. 327 unique AC definitions
67. 250 unique test definitions
68. no undefined test references
69. no unmapped AC
70. 132 KF_ERR codes
71. TH max 57
72. R max 32
73. V max 150
74. 6 diagrams
75. sections 0-25
76. balanced fences
77. spec line count
78. spec byte count
79. changelog counts appear in traceability
80. changelog status line
81. risks counts appear in traceability
82. risks status line
83. changelog canonical numbers
84. changelog AC/test counts
85. risks doc 32 rows
86. risks doc decisions 21-27
87. risks doc TBD-38

**Not executed:** any runtime, unit/integration product test, restore drill, anchor durability/power-loss test,
peer-ledger reconciliation, crash injection, benchmark, CI run, build, or dependency install.

## 7. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. No approval, M0 closure or M1
authorisation is claimed.
