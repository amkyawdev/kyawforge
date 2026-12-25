# KyawForge v1.3.7-spec — Traceability (absent anchor, bootstrap, persistence order)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.7-spec.md`
**Baseline:** v1.3.6 at `2cb11cc`
**Trigger:** independent review of v1.3.6 — three boot blockers
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, runtime or product test ran.**

---

## 1. Requirement → section → AC → test → vector

| Requirement | Section | AC | Test | Vector |
|---|---|---|---|---|
| Absent anchor split: pristine ⇒ bootstrap, else quarantine | §9.1.5 §4 rows 1–3, §3.2 | AC-mcp-118 | T-INT-106 | V155, V156 |
| Unreadable/corrupt/unverifiable anchor never bootstraps | §9.1.5 §4 row 4 | AC-mcp-118 | T-INT-106 | V139, V142 |
| Anchor absent after a database init commit ⇒ quarantine | §9.1.5 §4 row 3, §4.6 | AC-mcp-118 | T-INT-106 | V158 |
| Bootstrap is its own complete protocol, single identity | §9.1.5 §4.2 A, §4.3 | AC-mcp-125 | T-INT-112 | V155 |
| Bootstrap crash before the commit reuses the identity | §9.1.5 rows 11, §4.2 B | AC-mcp-125 | T-INT-112 | V157 |
| Bootstrap crash after the commit only finishes CLEAN | §9.1.5 rows 12, §4.2 C | AC-mcp-125 | T-INT-112 | V158 |
| INTENT before DB transaction, CLEAN after commit | §9.1.5 §3.1 | AC-mcp-121 | T-INT-108 | V146, V151, V152 |
| Normal fresh boot only from a CLEAN exact pair | §9.1.5 row 6, §4.2 D | AC-mcp-121 | T-INT-108 | V146 |
| Pending INTENT immutable; no new run id | §9.1.5 §4.5 | AC-mcp-121 | T-INT-111 | V154 |
| Concurrent boot exits | §9.1.5 row 15 | AC-mcp-121 | T-INT-111 | V154 |

## 2. Bootstrap protocol summary

| Step | Durability |
|---|---|
| boot lock + pristine proof (§3.2) | none written |
| mint one `db_uuid` + one `run_id` (counter 1) | in memory |
| anchor `INTENT {bootstrap=true, db_uuid, completed=null, intent={r,1}}` | **durable before the transaction** |
| DB transaction: schema (if absent), identity, run metadata `(1,r)`, invalidation, rebaseline, `BOOTSTRAP` audit | one commit |
| anchor `CLEAN (db_uuid,1,r)` | **durable after the commit**, then `READY` |

## 3. Canonical table (rows 1–15, mutually exclusive and exhaustive)

| # | Anchor | DB | Result |
|---|---|---|---|
| 1 | absent | file absent | `BOOTSTRAP_NEW` |
| 2 | absent | pristine | `BOOTSTRAP_NEW` |
| 3 | absent | not pristine | `QUARANTINE` |
| 4 | unreadable/corrupt/unwritable | any | `QUARANTINE` |
| 5 | different `db_uuid` | any (incl. absent) | `QUARANTINE` |
| 6 | CLEAN `(k,q)` | `(k,q)` | `BOOT_FRESH` |
| 7 | CLEAN `(k,q)` | anything else | `QUARANTINE` |
| 8 | INTENT `{(k,q),(r,k+1)}` | `(k,q)` | `RECOVERY_PRE_DB_COMMIT` |
| 9 | INTENT `{(k,q),(r,k+1)}` | `(k+1,r)` | `RECOVERY_POST_DB_COMMIT` |
| 10 | INTENT `{(k,q),(r,k+1)}` | other | `QUARANTINE` |
| 11 | INTENT bootstrap `{r,1}` | absent/pristine | `RECOVERY_BOOTSTRAP_PRE_COMMIT` |
| 12 | INTENT bootstrap `{r,1}` | `(db_uuid,1,r)` | `RECOVERY_BOOTSTRAP_POST_COMMIT` |
| 13 | INTENT bootstrap `{r,1}` | other | `QUARANTINE` |
| 14 | any | counter decrease/skip | `QUARANTINE` |
| 15 | any | lock not acquired | exit |

## 4. Canonical metrics (recomputed from the committed files)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.7-spec.md` | **6,448** | **478,426** |
| `KYAWFORGE_v1.3.7_CHANGELOG.md` | **72** | **4,494** |
| `KYAWFORGE_v1.3.7_TRACEABILITY.md` | **182** | **7,121** |
| `KYAWFORGE_v1.3.7_RISKS.md` | **120** | **8,349** |

| Metric | v1.3.6 | v1.3.7 |
|---|---|---|
| AC definition rows / unique IDs | 327 / 327 | **328 / 328** |
| ACs mapped to ≥1 test | 327 / 327 | **328 / 328** |
| Test definition rows / unique IDs | 251 / 251 | **252 / 252** |
| AC-linked / NON-AC | 235 / 16 | **236 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats / vectors / diagrams | 32 / 57 / 154 / 6 | **32 / 57 / 158 / 6** |
| Sections | 0–25 | **0–25** |

**Method.** Definitions are rows whose first cell is the ID; prose mentions are never counted. Lines: UTF-8 →
CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 5. Documentation checks actually executed

Command: `python3 /tmp/kf/v137.py` (reads only the four committed files). Result: **92/92**.

1. spec version v1.3.7
2. supersedes v1.3.6
3. patch record §22.29
4. status line
5. decision 20 names v1.3.7
6. no stale current version
7. M0 row ratifies v1.3.7
8. seven PM decisions
9. R-32 in spec and risks
10. 19.6 lists 32 risks
11. 19.6 entries all OPEN
12. risk acceptance empty
13. table has 15 rows
14. rows mutually exclusive wording
15. row1 absent file
16. row2 absent pristine
17. row3 absent non-pristine
18. row4 unreadable never bootstrap
19. bootstrap rows 11-12
20. pristine definition section
21. pristine requires no identity/run/ops rows
22. absent vs initialised distinguished
23. unprovable distinction quarantines
24. §4.6 absent anchor after init
25. no silent anchor recreation
26. bootstrap branch A
27. bootstrap mint single identity
28. bootstrap pre-commit recovery
29. bootstrap post-commit recovery
30. bootstrap never fresh fallthrough
31. BS_COMMIT defined
32. NORMAL_COMMIT defined
33. every path terminates
34. no dangling FRESH label
35. commit asserts prior pair only normal
36. §3.1 ordering normative
37. INTENT before DB txn
38. commit only after intent durable
39. CLEAN after commit
40. no blanket after-commit claim
41. prohibitions block
42. AC-118 rewritten
43. AC-121 rewritten
44. AC-125 added
45. T-INT-106 rewritten
46. T-INT-108 rewritten
47. T-INT-112 added
48. V155-V158
49. V128-V154 preserved
50. C9.3 glossary
51. invariant 1
52. invariant sum
53. A-G values intact
54. W1/W2 separation
55. stale-worker attempted CAS
56. AC-mcp-113..125 present
57. T-INT-99..112 present
58. T-SEC-80 present
59. C8-A.3 gate predicate
60. C8-A.4 token rotation
61. C8-B dedup index
62. C7 matrix
63. C9 rules A-H
64. R-30 D/P/T classes
65. C1-C3 clock analysis
66. run-scoped lease rule
67. §9.1.6 ledger intact
68. permanent tombstones intact
69. 328 unique AC definitions
70. 252 unique test definitions
71. vector definitions unique
72. no undefined test refs
73. no unmapped AC
74. 132 KF_ERR codes
75. TH max 57
76. R max 32
77. V max 158
78. 6 diagrams
79. sections 0-25
80. balanced fences
81. spec 6,448 lines
82. spec 478,426 bytes
83. changelog counts in traceability
84. changelog status line
85. risks counts in traceability
86. risks status line
87. changelog canonical numbers
88. changelog counts
89. risks 32 rows
90. risks decisions 21-27
91. risks TBD-38
92. risks bootstrap row

**Not executed:** any runtime, product/unit/integration test, restore drill, secure-anchor durability or power-loss
test, ledger reconciliation, crash injection, benchmark, CI run, build or dependency install.

## 6. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. No approval, M0 closure or M1
authorisation is claimed.
