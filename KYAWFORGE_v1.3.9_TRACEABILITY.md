# KyawForge v1.3.9-spec — Traceability (pristine inventory, reference audit)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.9-spec.md`
**Baseline:** v1.3.8 at `775eab3`
**Trigger:** independent review of v1.3.8 — two blockers
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, runtime or product test ran.**

---

## 1. Blocker → requirement → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| Pristine = zero rows in all 16 durable stores | §9.1.5 §3.2 | AC-mcp-118, AC-mcp-125 | T-INT-106, T-INT-113 | V159 |
| `outbound_events` `PENDING` blocks bootstrap | §9.1.5 §3.2 row 12 | AC-mcp-118 | T-INT-113 | V160 |
| `AMBIGUOUS` / peer seq / checkpoint blocks bootstrap | §9.1.5 §3.2 rows 12–13 | AC-mcp-118 | T-INT-113 | V161 |
| Any other durable operational record blocks bootstrap | §9.1.5 §3.2 rows 1–11, 14–16 | AC-mcp-118 | T-INT-113 | V162 |
| Out-of-database state blocks bootstrap | §9.1.5 §3.3 | AC-mcp-125 | T-INT-113 | V163 |
| `UNPROVEN` inventory ⇒ not pristine | §9.1.5 §3.2 item 5 | AC-mcp-118 | T-INT-106 | V156, V159 |
| Every bootstrap reference qualified `§9.1.5 §3.2` | §0.1.1, §4, §6, §21, §22.30 | AC-mcp-121 | T-INT-108 | — |

## 2. Authoritative inventory (16 stores)

Admissions; notification profiles; `kf_runtime`; `kf_clock_guard`; `executions`/`outbox`/`effect_attempts`; approvals;
device registry; `daemon_nonce`; per-device sequence state; idempotency records/reservations; tombstones;
`outbound_events` (any state incl. `PENDING`/`AMBIGUOUS`); `peer_seq_allocations`; peer reconciliation/inventory
records; memory-engine tables; audit records. §3.3 adds: anchor, vault material, update/recovery journal, backup
marker, exported reconciliation.

## 3. `§3.2` reference audit

| Occurrence class | Count | Disposition |
|---|---|---|
| Nested pristine references | 12 | rewritten to **§9.1.5 §3.2** |
| Top-level `node:sqlite` §3.2 (T-COMPAT-02 ×2, COR-11) | 3 | deliberately unchanged |
| §9.1.5 §3.2 heading and its "top-level §3.2" disclaimer | 1 | unchanged |

The checker asserts that every line containing `§3.2` either also contains `§9.1.5 §3.2` or is one of those
top-level contexts, so no ambiguous bootstrap reference remains.

## 4. Canonical metrics (recomputed from the committed files)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.9-spec.md` | **6,526** | **489,102** |
| `KYAWFORGE_v1.3.9_CHANGELOG.md` | **67** | **3,981** |
| `KYAWFORGE_v1.3.9_TRACEABILITY.md` | **170** | **6,292** |
| `KYAWFORGE_v1.3.9_RISKS.md` | **123** | **8,908** |

| Metric | v1.3.8 | v1.3.9 |
|---|---|---|
| AC definition rows / unique IDs | 328 / 328 | **328 / 328** |
| ACs mapped to ≥1 test | 328 / 328 | **328 / 328** |
| Test definition rows / unique IDs | 252 / 252 | **253 / 253** |
| AC-linked / NON-AC | 236 / 16 | **237 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats / vectors / diagrams | 32 / 57 / 158 / 6 | **32 / 57 / 163 / 6** |
| Sections | 0–25 | **0–25** |

**Method.** Definitions are rows whose first cell is the ID; prose mentions never count. Lines: UTF-8 →
CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 5. Documentation checks actually executed

Command: `python3 /tmp/kf/v139.py` (reads only the four committed files). Result: **94/94**.

1. spec version v1.3.9
2. supersedes v1.3.8
3. patch record §22.31
4. status line
5. decision 20 names v1.3.9
6. no stale current version
7. M0 row ratifies v1.3.9
8. seven PM decisions
9. 19.6 32 rows
10. 19.6 all OPEN
11. 19.6 header R-32
12. risk acceptance empty
13. §3.2 authoritative inventory heading
14. inventory 16 rows
15. inventory lists notification_admissions
16. inventory lists kf_runtime
17. inventory lists kf_clock_guard
18. inventory lists executions
19. inventory lists outbox
20. inventory lists effect_attempts
21. inventory lists daemon_nonce
22. inventory lists outbound_events
23. inventory lists peer_seq_allocations
24. inventory lists peer reconciliation
25. inventory lists tombstones
26. inventory lists audit records
27. inventory covers PENDING/AMBIGUOUS
28. inventory every state
29. PRISTINE predicate defined
30. UNPROVEN treated as not pristine
31. §3.3 out-of-database check
32. out-of-DB lists vault/journal/backup
33. one empty table not sufficient
34. row 2 cites inventory
35. §6 cites inventory
36. §6 names ledger PENDING
37. §6 names peer seq
38. pseudocode cites inventory
39. no ambiguous §3.2 reference
40. canonical table 15 rows
41. bootstrap branches
42. pseudocode labels
43. ordering §3.1
44. no dangling FRESH
45. §4.6 present
46. AC-118 inventory
47. AC-121 inventory
48. AC-125 inventory
49. V159-V163
50. T-INT-113
51. V128-V158 preserved
52. C9.3 glossary
53. invariant 1
54. invariant sum
55. A-G values intact
56. W1/W2 separation
57. AC-mcp-113..125 present
58. T-INT-99..113 present
59. T-SEC-80 present
60. C8-A.3 gate predicate
61. C8-A.4 rotation
62. C8-B dedup index
63. C7 matrix
64. C9 rules A-H
65. R-30 D/P/T
66. C1-C3 clock
67. run-scoped lease
68. §9.1.6 intact
69. permanent tombstones
70. 328 unique AC definitions
71. 253 unique test definitions
72. vector definitions unique
73. no undefined test refs
74. no unmapped AC
75. 132 KF_ERR codes
76. TH max 57
77. R max 32
78. V max 163
79. 6 diagrams
80. sections 0-25
81. balanced fences
82. spec 6,526 lines
83. spec 489,102 bytes
84. changelog counts in traceability
85. changelog status line
86. risks counts in traceability
87. risks status line
88. changelog numbers
89. changelog counts
90. risks 32 rows
91. risks decisions 21-27
92. risks TBD-38
93. risks inventory note
94. risks N-59/N-60

**Not executed:** any runtime, product/unit/integration test, restore drill, secure-anchor durability or power-loss
test, ledger reconciliation, crash injection, benchmark, CI run, build or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. No approval, M0 closure or M1
authorisation is claimed.
