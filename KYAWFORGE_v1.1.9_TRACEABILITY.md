# KyawForge v1.1.9-spec — C6 + Regression Traceability

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.9-spec.md`
**Audit:** GPT-6 full audit of v1.1.8 → `REQUEST_CHANGES` (C6)
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**
**Evidence:** document checks only. **No test executed; no implementation; no visual verification.**

---

## 1. C6 → section → AC → test

| Requirement | Sections | AC IDs | T IDs |
|---|---|---|---|
| Separate normative / local / security layers | §9.1 | AC-mcp-34, AC-mcp-35 | T-SEC-56 |
| Record upstream "no client notifications" + 202 semantics | §9.1 | AC-mcp-35 | T-SEC-56 |
| Flag only relaxes version presence, exact peer/endpoint/profile | §9.1, §9.1.1 | AC-mcp-36 | T-SEC-57 |
| Flag never disables mandatory checks | §9.1.1 | AC-mcp-37 | T-SEC-57 |
| Malformed/unsupported version not treated as absent | §9.1.1 | AC-mcp-38, AC-mcp-40 | T-SEC-58 |
| Request with `id` never exempt | §9.1.1 | AC-mcp-39 | T-SEC-59 |
| Profile binding, config validation, expiry, revocation | §9.1.1 | AC-mcp-41 | T-SEC-60 |
| Ordered fail-closed pipeline | §9.1.1 | AC-mcp-42 | T-SEC-61 |
| Notification envelope constraints | §9.1.1 | AC-mcp-43 | T-SEC-62 |
| Privileged methods forbidden | §9.1.1 | AC-mcp-44 | T-SEC-63 |
| 202 no body; error statuses; no internal leakage | §9.1.1 | AC-mcp-45 | T-SEC-64 |
| Audit fields | §9.1.1 | AC-mcp-46 | T-SEC-65 |
| Vectors V23–V47 | §9.1.1 | AC-mcp-47 | T-SEC-66 |

## 2. Regression C1–C5

| Finding | Evidence in v1.1.9 | AC / T |
|---|---|---|
| C1 TH-34 DB-only | TH-34 "ENFORCED (DB writes only)"; TH-36 external residual | AC-exec-43 / T-SEC-45 |
| C2 restart | Boot order, precedence, CAS, races | AC-exec-44…49 / T-INT-57…60, T-SEC-53 |
| C3 normativity | Ambiguity labelled; local policy separated | AC-mcp-23/31/32 / T-SEC-54/55 |
| C4 precedence | One order; V19/V21/V22 | AC-mcp-33 / T-SEC-52 |
| C5 integrity | Stale refs absent; historical labelled | Document audit |

---

## 3. Counts (reproducible)

| Metric | Value |
|---|---|
| Spec logical lines | **4,535** |
| Spec bytes (UTF-8) | **287,164** |
| `AC-*` criteria | **249** |
| Mapped to ≥1 `T-*` | **249 / 249 (100%)** |
| `T-*` referenced | **186** |
| `T-*` defined | **186** |
| Duplicate test definitions | **0** |
| Undefined test references | **0** |
| Test-only AC references | **0** |
| `KF_ERR_*` codes | **122** |
| Threats / risks | **TH-42 / R-20** |
| Diagrams | **6** |

**Line-count method.** Read the file as bytes; decode UTF-8; normalize CRLF and CR to LF; count
`len(text.splitlines())`. A single trailing LF does not add an empty line. Bytes are the raw UTF-8
byte length. Do **not** use `len(text.split("\n"))`, which adds one empty element for a
newline-terminated file.

**Mapping method.** Extract every `AC-*`; every table row beginning with `T-` contributes the AC IDs
it names; the set difference must be empty. Defined tests are rows matching `| T-… |`; the list of
defined IDs must equal the set of referenced IDs with no duplicates.

---

## 4. Checks run (documentation only)

| Area | Result |
|---|---|
| Version v1.1.9, M0 OPEN, M1 ON HOLD, verdict PENDING | PASS |
| No approval claim | PASS |
| C6 no blanket bypass; three layers; 202; flag scope; pipeline; privileged; V23–V47 | PASS |
| C1 TH-34 DB-only; C2 restart; C3 ambiguity; C4 order; C5 stale refs | PASS |
| Mermaid, fences, tables, headings, sections 0–25, reference resolution | PASS |
| R-01…R-20, TH-01…TH-42, COR-06/07 | PASS |
| 249/249 AC mapping; 0 duplicate/undefined | PASS |

**Total: 83 / 83 checks.**

## 5. Checks NOT run

- No unit, integration, security, performance, crash, race, or UI test.
- No screenshot, device, assistive-technology, or automated accessibility run.
- No local API probe in this revision. The v1.1.5 Node exporter probe remains environment evidence
  only and does not verify this revision.
- No GPT-6 approval, M0 closure, or M1 approval claimed.
