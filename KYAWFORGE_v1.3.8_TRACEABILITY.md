# KyawForge v1.3.8-spec — Traceability (bootstrap eligibility, register consistency)

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.8-spec.md`
**Baseline:** v1.3.7 at `c04eddb`
**Trigger:** review of v1.3.7 — three editorial defects
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Evidence:** documentation checks only. **No restore drill, anchor test, ledger reconciliation, runtime or product test ran.**

---

## 1. Defect → correction → verification

| Defect | Correction | Section | Verified by |
|---|---|---|---|
| §6 used an undefined "non-empty database" rule that contradicted §3.2/row 2 | §6 defers to §3.2 only; "not pristine" is the single negation; initialised-but-empty with baseline schema is bootstrap-eligible; unreadable anchor never bootstraps | §9.1.5 §6 | checker `§6 pristine-only` + `no "non-empty" rule` |
| §19.6 header said R-01…R-31 and column "Status at v1.3.1" | Header **R-01…R-32**; column **Status at v1.3.8**; all 32 rows `OPEN` | §19.6 | checker `19.6 header R-32` + `19.6 status column` + row count 32 |
| v1.3.7 risks companion title said v1.3.6-spec | Title and document line corrected to v1.3.8 | `KYAWFORGE_v1.3.8_RISKS.md` | checker `risks title` |

## 2. Bootstrap eligibility (single rule)

| Anchor | Database | Result |
|---|---|---|
| absent | file absent | `BOOTSTRAP_NEW` |
| absent | file present, baseline `schema_epoch`, no identity, no run metadata, zero operational rows | `BOOTSTRAP_NEW` |
| absent | any identity/run/operational row or unknown/newer schema | `QUARANTINE` |
| unreadable / checksum-invalid / unwritable | any | `QUARANTINE` |

The word "non-empty" is not a normative term in this revision; §3.2 and §6 use "pristine" and "not pristine" only.

## 3. Canonical metrics (recomputed from the committed files)

| Document | Logical lines | UTF-8 bytes |
|---|---|---|
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.8-spec.md` | **6,467** | **480,646** |
| `KYAWFORGE_v1.3.8_CHANGELOG.md` | **58** | **3,175** |
| `KYAWFORGE_v1.3.8_TRACEABILITY.md` | **143** | **5,324** |
| `KYAWFORGE_v1.3.8_RISKS.md` | **121** | **8,478** |

| Metric | v1.3.7 | v1.3.8 |
|---|---|---|
| AC definition rows / unique IDs | 328 / 328 | **328 / 328** |
| ACs mapped to ≥1 test | 328 / 328 | **328 / 328** |
| Test definition rows / unique IDs | 252 / 252 | **252 / 252** |
| AC-linked / NON-AC | 236 / 16 | **236 / 16** |
| Duplicate / undefined / orphaned | 0 / 0 / 0 | **0 / 0 / 0** |
| `KF_ERR_*` | 132 | **132** |
| Risks / threats / vectors / diagrams | 32 / 57 / 158 / 6 | **32 / 57 / 158 / 6** |
| Sections | 0–25 | **0–25** |

**Method.** Definitions are rows whose first cell is the ID; prose mentions never count. Lines: UTF-8 →
CRLF/CR→LF → `len(splitlines())`; bytes = raw UTF-8.

## 4. Documentation checks actually executed

Command: `python3 /tmp/kf/v138.py` (reads only the four committed files). Result: **79/79**.

1. spec version v1.3.8
2. supersedes v1.3.7
3. patch record §22.30
4. status line
5. decision 20 names v1.3.8
6. no stale current version
7. M0 row ratifies v1.3.8
8. seven PM decisions
9. risk register 32 rows
10. 19.6 entries all OPEN
11. §6 heading renamed
12. §6 defers to §3.2
13. §6 no own emptiness test
14. §6 defines not-pristine as negation
15. §6 initialised-but-empty is pristine
16. §6 unreadable never bootstrap
17. §6 no normative "non-empty database" rule
18. §6 keeps no auto-create
19. §6 references §4.6
20. §3.2 pristine definition present
21. canonical row 2 bootstrap
22. canonical row 3 quarantine
23. 19.6 header R-32
24. 19.6 status column current
25. no stale 19.6 column
26. risks title v1.3.8
27. risks document line v1.3.8
28. risks no v1.3.6 title
29. canonical table 15 rows
30. bootstrap branch
31. bootstrap recovery branches
32. pseudocode labels
33. ordering §3.1
34. no dangling FRESH
35. §4.6 absent anchor after init
36. C9.3 glossary
37. invariant 1
38. invariant sum
39. A-G values intact
40. W1/W2 separation
41. stale-worker attempted CAS
42. AC-mcp-113..125 present
43. T-INT-99..112 present
44. V128-V158 present
45. T-SEC-80 present
46. C8-A.3 gate predicate
47. C8-A.4 token rotation
48. C8-B dedup index
49. C7 matrix
50. C9 rules A-H
51. R-30 D/P/T classes
52. C1-C3 clock analysis
53. run-scoped lease rule
54. §9.1.6 ledger intact
55. permanent tombstones intact
56. 328 unique AC definitions
57. 252 unique test definitions
58. vector definitions unique
59. no undefined test refs
60. no unmapped AC
61. 132 KF_ERR codes
62. TH max 57
63. R max 32
64. V max 158
65. 6 diagrams
66. sections 0-25
67. balanced fences
68. spec 6,467 lines
69. spec 480,646 bytes
70. changelog counts in traceability
71. changelog status line
72. risks counts in traceability
73. risks status line
74. changelog canonical numbers
75. changelog counts
76. risks 32 rows
77. risks decisions 21-27
78. risks TBD-38
79. risks bootstrap note

**Not executed:** any runtime, product/unit/integration test, restore drill, secure-anchor durability or power-loss
test, ledger reconciliation, crash injection, benchmark, CI run, build or dependency install.

## 5. Unresolved (deliberately open)

TBD-32/34/35/36/37/38; PM decisions 21–27; R-01…R-32 acceptance; TBD-31. No approval, M0 closure or M1
authorisation is claimed.
