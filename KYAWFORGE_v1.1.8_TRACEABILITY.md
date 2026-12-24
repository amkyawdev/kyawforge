# KyawForge v1.1.8-spec — C1–C5 Traceability Matrix

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.8-spec.md`
**Audit:** GPT-6 audit of v1.1.7 → `REQUEST_CHANGES` (C1–C5)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation; no visual verification.**

---

## 1. Finding → section → AC → test

| Finding | Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|---|
| C1 | TH-34 scoped to DB writes only | §13.4, §8.13 | AC-exec-43 | T-SEC-45 |
| C1 | No false `ENFORCED` claim for external effects | §13.4, §10.5, §20 | AC-exec-24, AC-exec-43 | T-SEC-45 |
| C1 | External stale-worker residual tracked separately | §13.4 (TH-36) | AC-exec-27, AC-exec-28 | T-SEC-46, T-INT-49 |
| C2 | Boot recovery checks all conditions in order | §8.13 | AC-exec-44 | T-INT-57 |
| C2 | Deterministic precedence when deadlines overlap | §8.13 | AC-exec-45 | T-INT-57, T-INT-58 |
| C2 | No consumption after expiry/terminalization | §8.13 | AC-exec-46 | T-SEC-53 |
| C2 | Boot CAS and zero-row skip | §8.13 | AC-exec-47 | T-INT-59 |
| C2 | Restart-vs-approval race | §8.13 | AC-exec-48 | T-INT-59 |
| C2 | Cancellation/duplicate approval no revival | §8.13 | AC-exec-49 | T-INT-60 |
| C3 | Normative text and ambiguity recorded | §9.1 | AC-mcp-23 | T-SEC-54 |
| C3 | Notification version requirement is local policy | §9.1, §21 | AC-mcp-31 | T-SEC-54 |
| C3 | Interop flag behavior | §9.1, §21 | AC-mcp-32 | T-SEC-55 |
| C3 | Request-field headers exempt on notifications | §9.1 | AC-mcp-24, AC-mcp-25 | T-SEC-48 |
| C4 | Single precedence order | §9.1 | AC-mcp-27, AC-mcp-33 | T-SEC-51, T-SEC-52 |
| C4 | V19/V21/V22 consistent | §9.1 | AC-mcp-33 | T-SEC-52 |
| C5 | Stale current-state references corrected | §0.3, §6, §10.4.7, §15.3, §16, §19.1, §24.1 | — | Document audit |
| C5 | Line-count method and totals | companion files | — | Document audit |

---

## 2. Counts (machine-verifiable)

| Metric | Value |
|---|---|
| Spec logical lines | **4,353** |
| Spec bytes | **274,741** |
| `AC-*` criteria | **235** |
| Mapped to ≥1 `T-*` | **235 / 235 (100%)** |
| `T-*` IDs referenced | **175** |
| `T-*` IDs defined | **175** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **118** |
| Threat rows | **TH-01…TH-39** |
| Risks | **R-01…R-19** |
| Mermaid diagrams | **6** |

**Counting method.** Logical lines are counted with `len(text.splitlines())`. A trailing LF does not
add an empty line. Do **not** use `len(text.split("\n"))`, which counts one extra empty element when
the file ends with a newline; that produced the erroneous 4,274 in the v1.1.7 traceability (correct:
4,273).

**Mapping method.** Extract every `AC-*`; every table row beginning with `T-` contributes the `AC-*`
IDs it names; the set difference must be empty. Defined tests are rows matching `| T-… |`; the list of
defined IDs must equal the set of referenced IDs and contain no duplicates.

---

## 3. Checks run (documentation only)

| Check | Result |
|---|---|
| Version v1.1.8, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| No approval claim | PASS |
| C1: TH-34 DB-only, no external `ENFORCED` claim | PASS |
| C2: restart order, precedence, boot CAS, races | PASS |
| C3: ambiguity labelled, local policy, interop flag | PASS |
| C4: order, V19/V21/V22, test | PASS |
| C5: stale refs absent; R-19 ranges; §22.10 | PASS |
| Mermaid validity, fences, tables, headings, sections 0–25 | PASS |
| Reference resolution, R/TH/COR preservation | PASS |
| 235/235 AC mapping; 0 duplicate/undefined | PASS |

**Total: 69 / 69 checks.**

## 4. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No API probe in this revision.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
