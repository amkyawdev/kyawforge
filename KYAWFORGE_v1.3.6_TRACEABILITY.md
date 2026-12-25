# KyawForge v1.3.6-spec — Traceability (canonical boot table, intent preservation)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.6-spec.md`
**Baseline:** v1.3.5 at `91db674`
**Trigger:** independent review of v1.3.5 — AC-118 contradiction; INTENT/run-id ambiguity
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, runtime or product test ran.**

---

## 1. Requirement → section → AC → test → vector → risk

| Requirement | Section | AC | Test | Vector | Risk |
|---|---|---|---|---|---|
| One canonical classification table | §9.1.5 §4 | AC-mcp-118 | T-INT-106 | V139, V141, V142, V145 | R-32 |
| Only rows 5/6 may proceed when anchor/DB counters differ | §9.1.5 §4.1 | AC-mcp-118, AC-mcp-121 | T-INT-108 | V151, V152 | R-32 |
| PRE_DB_COMMIT reuses the persisted intent and runs the pending transaction once | §9.1.5 §4.2 A | AC-mcp-121 | T-INT-108 | V151 | R-32 |
| POST_DB_COMMIT performs no database mutation | §9.1.5 §4.2 B | AC-mcp-121 | T-INT-108 | V152 | R-32 |
| BOOT_FRESH only from a CLEAN exact pair | §9.1.5 §4.2 C | AC-mcp-121 | T-INT-108 | V146 | R-32 |
| No intent replacement / new run id while INTENT pending | §9.1.5 §4.5 | AC-mcp-121 | T-INT-111 | V154 | R-32 |
| Concurrent boot exits without state change | §9.1.5 §4 row 11 | AC-mcp-121 | T-INT-111 | V154 | R-32 |
| Wrong run id / wrong counter quarantines | §9.1.5 §4 rows 4, 7 | AC-mcp-118 | T-INT-106 | V153 | R-32 |
| DB+anchor rollback undetectable | §9.1.5 §8 | AC-mcp-118 | T-INT-106 | V147 | R-32 |

## 2. Canonical table (normative, reproduced for review)

| # | Anchor | Database | Result |
|---|---|---|---|
| 1 | absent / unreadable / corrupt / unwritable | any | `QUARANTINE` |
| 2 | different `db_uuid` | — | `QUARANTINE` |
| 3 | CLEAN `(k,q)` | `(k,q)` | `BOOT_FRESH` |
| 4 | CLEAN `(k,q)` | anything else | `QUARANTINE` |
| 5 | INTENT `{(k,q),(r,k+1)}` | `(k,q)` | `PRE_DB_COMMIT` |
| 6 | INTENT `{(k,q),(r,k+1)}` | `(k+1,r)` | `POST_DB_COMMIT` |
| 7 | INTENT `{(k,q),(r,k+1)}` | other | `QUARANTINE` |
| 8 | absent | empty DB | `BOOTSTRAP` |
| 9 | absent | non-empty DB | `QUARANTINE` |
| 10 | any | counter decrease/skip | `QUARANTINE` |
| 11 | any | lock not acquired | exit |

Exception scope: anchor-ahead only in row 5, database-ahead only in row 6, both with an exact INTENT and matching
completed+intent pairs.

## 3. Atomicity and crash boundaries

| Boundary | State | Next boot |
|---|---|---|
| after anchor INTENT | row 5 | PRE_DB_COMMIT, database written once |
| during/after database commit | row 6 | POST_DB_COMMIT, no database work |
| during anchor CLEAN write | row 6 (atomic write fails whole) | POST_DB_COMMIT again, idempotent |
| before INTENT | row 3 | BOOT_FRESH |
| any unmatched pair | row 4/7 | `QUARANTINE` |

## 4. Canonical metrics (recomputed from the committed files)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.6-spec.md` | **6,371** | **469,096** |
| `KYAWFORGE_v1.3.6_CHANGELOG.md` | **69** | **4,294** |
| `KYAWFORGE_v1.3.6_TRACEABILITY.md` | **180** | **6,845** |
| `KYAWFORGE_v1.3.6_RISKS.md` | **117** | **7,827** |

| Metric | v1.3.5 | v1.3.6 |
|---|---|---|
| AC definition rows / unique IDs | 327 / 327 | **327 / 327** |
| ACs mapped to ≥1 test | 327 / 327 | **327 / 327** |
| Test definition rows / unique IDs | 250 / 250 | **251 / 251** |
| AC-linked / NON-AC | 234 / 16 | **235 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats / vectors / diagrams | 32 / 57 / 150 / 6 | **32 / 57 / 154 / 6** |
| Sections | 0–25 | **0–25** |

**Method.** Definitions are rows whose first cell is the ID (`^| AC-…|`, `^| T-…|`, `^| V…|`, `^| R-…|`,
`^| TH-…|`); references inside prose, AC "Proves" cells and tables are **not** definitions. Lines: UTF-8 →
CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.

## 5. Documentation checks actually executed

Command: `python3 /tmp/kf/v136.py` (reads only the four committed files). Result: **91/91**.

1. spec version v1.3.6
2. supersedes v1.3.5
3. patch record §22.28
4. status line PATCH_READY + M0 OPEN + M1 ON HOLD
5. decision 20 names v1.3.6
6. no stale current version
7. M0 row ratifies v1.3.6
8. seven PM decisions
9. R-32 present in spec and risks
10. 19.6 lists 32 risks
11. 19.6 entries all OPEN
12. risk acceptance empty in risks doc
13. canonical table heading
14. canonical table 11 rows
15. row 5 PRE_DB_COMMIT
16. row 6 POST_DB_COMMIT
17. row 3 BOOT_FRESH
18. single exception stated
19. anchor-ahead only row 5
20. db-ahead only row 6
21. no third exception
22. pseudocode present
23. branch A reuses intent
24. branch B no DB mutation
25. branch C run id after CLEAN
26. prohibitions listed
27. lock order stated
28. checksum on anchor write
29. no processing before CLEAN
30. DB+anchor undetectable
31. no auto-create
32. row 11 concurrent boot
33. row 10 monotonic
34. bootstrap row
35. AC-118 canonical table
36. AC-118 exception
37. AC-121 branches
38. AC-121 no new run id while pending
39. AC-121 concurrency/idempotent
40. T-INT-106 updated
41. T-INT-108 branches
42. T-INT-111 present
43. V151 PRE recovery
44. V152 POST recovery
45. V153 wrong pair
46. V154 concurrency
47. V145 kept
48. V128-V144 untouched
49. C9.3 glossary
50. invariant 1
51. invariant sum
52. A-G values intact
53. W1/W2 separation
54. stale-worker attempted CAS
55. AC-mcp-113..124 present
56. T-INT-99..111 present
57. T-SEC-80 present
58. C8-A.3 gate predicate
59. C8-A.4 token rotation
60. C8-B dedup index
61. C7 matrix
62. C9 rules A-H
63. R-30 D/P/T classes
64. C1-C3 clock analysis
65. run-scoped lease rule
66. §9.1.6 ledger intact
67. permanent tombstones intact
68. 327 unique AC definitions
69. 251 unique test definitions
70. vector definitions unique and V151-V154 present
71. no undefined test refs
72. no unmapped AC
73. 132 KF_ERR codes
74. TH max 57
75. R max 32
76. V max 154
77. 6 diagrams
78. sections 0-25
79. balanced fences
80. spec 6,371 lines
81. spec 469,096 bytes
82. changelog counts in traceability
83. changelog status line
84. risks counts in traceability
85. risks status line
86. changelog canonical numbers
87. changelog counts
88. risks 32 rows
89. risks decisions 21-27
90. risks TBD-38
91. risks R-32 canonical table

**Not executed:** any runtime, product/unit/integration test, restore drill, anchor durability/power-loss test,
peer-ledger reconciliation, crash injection, benchmark, CI run, build or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. No approval, M0 closure or M1
authorisation is claimed.
