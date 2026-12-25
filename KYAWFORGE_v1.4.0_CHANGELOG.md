# KyawForge v1.4.0-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.9-spec.md` (commit `46f36413606a313be08bf298f503ea8a309fb96a`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.0-spec.md`
**Trigger:** blocker repair — an absent database file could bypass the §9.1.5 §3.3 out-of-database inspection; N-55 used an unqualified top-level section reference
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only. No implementation, build, dependency installation, CI run, restore drill, anchor test, ledger reconciliation, crash injection, benchmark, or product test was performed.

---

## 1. Blocker 1 — absent database must not bypass out-of-database state

v1.3.9 §4.3 asserted:

```text
assert database is absent or pristine
```

That OR condition allowed a `DB_ABSENT` file to reach `BOOTSTRAP_NEW` without the §9.1.5 §3.3 inspection, even
though vault material, an update/recovery journal, a backup marker, an exported reconciliation file, or another
durable KyawForge store could exist outside SQLite. The canonical rows 1–3 and §6 could also be read as treating
file absence as sufficient.

v1.4.0 replaces the OR with a conjunction:

**PRISTINE ⇔ `DB_SIDE_PRISTINE` ∧ `EXT_CLEAR` ∧ `PROVEN`**

- `DB_SIDE_PRISTINE` is exactly one of:
  - `DB_ABSENT` — the database file does not exist; or
  - `DB_BASELINE_EMPTY` — baseline `schema_epoch`, complete schema, passing `integrity_check`, no `db_uuid`/run
    metadata, and **zero rows in every one of the 16 inventory stores**, in every state.
- `EXT_CLEAR` requires the complete §9.1.5 §3.3 inspection to prove every O1–O8 location is inspectable and
  `ABSENT`. This is mandatory **even when the database file is absent**.
- `PROVEN` means every required table/page and every external location can be inspected. Any missing table,
  unreadable page, unknown/newer schema, or uninspectable location is `UNPROVEN` and treated as **not pristine**.

`DB_ABSENT` satisfies only the DB-side half. It is **never** sufficient. An absent database file with vault
material, an update/recovery journal, a backup marker, an exported reconciliation file, other durable state, or any
unknown/unreadable location is classified by **row 3 `QUARANTINE`**, never row 1.

### 1.1 Out-of-database manifest (closed)

| # | Location | Any `PRESENT` or `UNKNOWN` means |
|---|---|---|
| O1 | trust anchor (all configured backends) | present anchor ⇒ rows 6–13, never bootstrap; unknown/unreadable ⇒ row 4 |
| O2 | vault ciphertext/header and key directory | `EXT_PRESENT` |
| O3 | wrapped `MK`, recovery blob or passphrase-derived key material | `EXT_PRESENT` |
| O4 | update journal, staging tree, `current`/`previous` state | `EXT_PRESENT` |
| O5 | recovery/rotation journal | `EXT_PRESENT` |
| O6 | backup marker, manifest or lock | `EXT_PRESENT` |
| O7 | exported reconciliation file or evidence | `EXT_PRESENT` |
| O8 | any other deployment-declared durable operational state | `EXT_PRESENT`; an undeclared location is not silently ignored |

The inspection returns exactly `EXT_CLEAR`, `EXT_PRESENT`, or `EXT_UNPROVEN`. The last two are not pristine and
force `QUARANTINE`.

### 1.2 Pseudocode and branch termination

§4.3 now defines:

- `A := read_anchor()`
- `D := inspect_database_state()` → `DB_ABSENT | DB_BASELINE_EMPTY | DB_NONPRISTINE | DB_UNPROVEN`
- `E := inspect_external_state(allow_anchor=ABSENT)` → `EXT_CLEAR | EXT_PRESENT | EXT_UNPROVEN`
- `DB_SIDE_OK`, `EXT_OK`, `PRISTINE`
- explicit `BOOTSTRAP_NEW` guard: `if not PRISTINE: QUARANTINE`
- `BS_COMMIT` re-inspection `D2`/`E2` under the boot lock; any failure rolls back and returns `STOPPED`

Every label is defined and every branch terminates in `READY` or `STOPPED`. `NORMAL_COMMIT` is unreachable from a
bootstrap row; `BS_COMMIT` is unreachable from a CLEAN row. INTENT remains durable before the database transaction,
and CLEAN remains durable only after the exact matching commit.

### 1.3 Reconciled artifacts

| Artifact | Change |
|---|---|
| §9.1.5 §3.2 | Two-part predicate, enumerated inspection results, 16-store inventory retained |
| §9.1.5 §3.3 | Closed O1–O8 manifest, tri-state result, explicit "file absence is not a bypass" |
| §9.1.5 §4 rows 1–3 | Row 1/2 require `EXT_CLEAR`; row 3 covers `DB_ABSENT` with external state |
| §9.1.5 §4.1–§4.6 | Exceptions, branch A, pseudocode, lock order, anchor-absent rule aligned |
| §9.1.5 §6 | Bootstrap eligibility is the conjunction, not "either file absent or empty" |
| AC-mcp-118/121/125 | Both halves required; absent-DB external-state cases added |
| T-INT-106/112/113 | Updated; T-INT-114/115 added |
| Vectors | V155/V156/V159/V163 updated; V164–V168 added |
| Threat model | TH-58 added |
| R-32 / N-55 / N-61 | R-32 mitigation updated; N-55 qualified; N-61 added |
| §21 | Trust-anchor default requires both halves |

## 2. Blocker 2 — fully qualified pristine references

- Risks N-55 now reads **§9.1.5 §3.2** and **§9.1.5 §3.3**; it no longer says bare `§3.2`.
- Every bootstrap/pristine/non-pristine/inventory reference in the four v1.4.0 documents resolves to
  **§9.1.5 §3.2** or **§9.1.5 §3.3**.
- Historical patch records in the v1.4.0 spec (§22.29–§22.31) are annotated or qualified so they cannot be read as
  an alternate rule. The v1.3.9 files themselves are unchanged.
- Intentional top-level references retained:
  - top-level **§3.2** for `node:sqlite` accuracy / COR-11 (T-COMPAT-02, COR-11);
  - top-level **§3.3** for the platform support matrix (T-COMPAT-03).
- The reproducible audit is in `KYAWFORGE_v1.4.0_TRACEABILITY.md` §3.

## 3. Coverage

- ACs: **328** (unchanged; AC-mcp-118/121/125 extended, no new AC ID)
- Tests: **253 → 255** (**239** AC-linked + **16** non-AC)
- Vectors: **163 → 168** (V164–V168)
- Threats: **57 → 58** (TH-58)
- Risks: **32** (R-01…R-32, all `OPEN — not PM-accepted`; no new risk ID)
- New tests: **T-INT-114** (absent DB, no external state) and **T-INT-115** (absent DB, external state or
  uninspectable location)

## 4. Canonical metrics (recomputed from the committed files)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,634 logical lines**, **502,875 bytes**.
- 328 ACs, 255 tests (239 AC-linked + 16 non-AC), 0 duplicate/undefined/orphaned, 132 `KF_ERR_*`, TH-58,
  R-01…R-32, V1–V168, 6 diagrams.

## 5. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
