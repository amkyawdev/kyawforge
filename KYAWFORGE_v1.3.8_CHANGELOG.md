# KyawForge v1.3.8-spec — Changelog

**Base:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.7-spec.md` (commit `c04eddb`)
**Result:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.8-spec.md`
**Trigger:** review of v1.3.7 — §6 emptiness contradiction, §19.6 stale register header/status, risks companion title
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Scope:** Documentation only, editorial. No implementation, build, CI, restore drill, anchor test, ledger reconciliation, benchmark, crash injection, or product test was performed.

---

## 1. §9.1.5 §6 — bootstrap eligibility unified on the §3.2 pristine rule

v1.3.7's §6 still said "a missing, unreadable or corrupt anchor on any **non-empty** database ⇒ QUARANTINE" and
defined its own emptiness test ("no admissions, no run rows"), while §3.2 and canonical rows 1–2 permit bootstrap on
an *initialised-but-empty* database that is pristine. "Non-empty" was never defined and could be read as "the file
exists".

Now §6 defers entirely to §3.2:

| Case | Result |
|---|---|
| anchor absent + database **file absent** | `BOOTSTRAP_NEW` (row 1) |
| anchor absent + file present, baseline schema, **no** identity row, **no** run metadata, **zero** operational rows | `BOOTSTRAP_NEW` (row 2) |
| anchor absent + any identity / run / admission / claim / lease / audit / idempotency / outbox / tombstone row, or unknown or newer `schema_epoch` | `QUARANTINE` (row 3) |
| anchor unreadable / checksum-invalid / unwritable | `QUARANTINE`, never bootstrap (row 4) |

"Non-empty" is no longer a rule of its own: the document uses **"not pristine"** as the single negation of §3.2. A
database file that merely exists with the baseline schema and no operational rows **is** pristine; deleting an anchor
cannot make a non-pristine database pristine, so it cannot bypass the check; and §4.6 still forbids recreating an
anchor silently.

## 2. §19.6 — risk register header and status column

- Header range corrected: **R-01…R-32** (it had said R-01…R-31).
- Status column renamed from "Status at v1.3.1" to **"Status at v1.3.8"**.
- Every one of the 32 rows remains `OPEN — not PM-accepted`; no risk is accepted or downgraded.

## 3. Companion title

`KYAWFORGE_v1.3.7_RISKS.md` carried the title "v1.3.6-spec". The v1.3.8 companion titles and document lines now read
v1.3.8, and its history note points at v1.3.7.

## 4. No semantic change

No state-table row, boot branch, AC, test, vector, risk or invariant changed. Counts are therefore unchanged:
**328 ACs**, **252 tests** (236 AC-linked + 16 non-AC), V1–V158, R-01…R-32.

## 5. Canonical metrics (recomputed from the committed file)

- Method: UTF-8 → CRLF/CR→LF → `len(splitlines())`; bytes = `len(text.encode('utf-8'))`.
- Spec: **6,467 logical lines**, **480,646 bytes**.
- 0 duplicate/undefined/orphaned definitions; 132 `KF_ERR_*`; TH-57; 6 diagrams.

## 6. Status

`PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending.
TBD-32/34/35/36/37/38 OPEN; PM decisions 21–27 `PM_DECISION_REQUIRED`; R-01…R-32 all `OPEN`; no approval, M0
closure or M1 authorisation claimed.
