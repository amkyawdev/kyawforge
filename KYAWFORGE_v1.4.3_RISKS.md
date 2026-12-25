# KyawForge v1.4.3-spec — Remaining Risks, TBDs, and Feasibility Notes

**Document:** `KYAWFORGE_FINAL_ARCHITECTURE_v1.4.3-spec.md`
**Status:** `PATCH_READY_FOR_GPT6_REVIEW` — **M0 OPEN**, **M1 ON HOLD**, PM approval pending
**Note:** Nothing is implemented or tested. Register is **R-01…R-32**, every entry `OPEN — not PM-accepted`. No TBD
is closed and no risk is downgraded.

---

## 1. Residual risks (R-01 … R-32) — all OPEN

| ID | Risk | L | I | Mitigation / status | PM acceptance |
|---|---|---|---|---|---|
| R-01 | In-process adapter bypasses egress broker | M | H | Strong mode; allowlist | `OPEN` (recommended) |
| R-02 | TOCTOU/symlink escape without `openat2` | M | H | Canonical jail; `BEST_EFFORT` | `OPEN` (recommended) |
| R-03 | User approves without reading | M | H | Binding + preview + TTL | `OPEN` |
| R-04 | `node:sqlite` minor change | M | M | Pin; isolated driver | `OPEN` |
| R-05 | Weak vault passphrase | M | H | scrypt; recovery code | `OPEN` |
| R-06 | Stolen Android device | L | H | Short certs; revocation | `OPEN` |
| R-07 | Termux mistaken for sandbox | M | M | `BEST_EFFORT`; fail closed | `OPEN` |
| R-08 | Perf targets unrealistic | M | L | Report-only | `OPEN` |
| R-09 | Update root-key compromise | L | C | Offline root; two-tier | `OPEN` (recommended) |
| R-10 | Unattended vault unlock impossible | H | M | Declared; locked mode | `OPEN` |
| R-11 | MCP revision drift | M | M | Negotiated revisions | `OPEN` |
| R-12 | Disk not encrypted | M | M | Vault encryption; FDE | `OPEN` |
| R-13 | Windows/macOS isolation weaker | M | M | `BEST_EFFORT`; IPC TBD | `OPEN` |
| R-14 | State lost restoring backup | L | H | Watermark check; **R-32 shows it cannot prove freshness** | `OPEN` |
| R-15 | Android lacks exporter | M | M | Probe; fail closed | `OPEN` |
| R-16 | External effect unknown after crash | M | H | Outbox; UNKNOWN; reconciliation | `OPEN` |
| R-17 | UI design unvalidated | M | M | Design-review gate | `OPEN` |
| R-18 | Contrast tokens regress | M | M | Measured table; T-A11Y-07 | `OPEN` |
| R-19 | Notification version policy rejects peers | M | L | Profile-scoped flag | `OPEN` |
| R-20 | Notification profile misconfiguration | M | H | Exact binding; validator | `OPEN` |
| R-21 | Admission store outage rejects notifications | M | M | Fail closed; 503 | `OPEN` |
| R-22 | Concurrent duplicate admission double-dispatch | M | H | Atomic tx + partial unique index | `OPEN` |
| R-23 | Stale recovery worker duplicates a non-idempotent effect | M | H | Epoch fencing; no auto-retry; UNKNOWN | `OPEN` |
| R-24 | Expired claim cannot be reclaimed | L | M | Reclaim CAS; else UNKNOWN and alert | `OPEN` |
| R-25 | Target ignores `effect_idempotency_key` | M | H | Reclaim only for target-enforced contracts | `OPEN` |
| R-26 | Expired claim passes the gate (stale/backward clock, undersized guard) | M | H | `P − S` guard; C1/C2 detection; run-scoped leases | `OPEN` |
| R-27 | A retry reuses an old `claim_token` | L | H | Token never reused; epoch incremented | `OPEN` |
| R-28 | Zero-invocation outcome misreported as success | M | H | `UNKNOWN`; DB-derived `gate_commits`; null when unobserved | `OPEN` |
| R-29 | Coverage reporting conflates AC-linked and non-AC tests | L | M | Two-class rule; checker TBD-35 | `OPEN` |
| R-30 | Counters read as cumulative; telemetry treated as authoritative | M | H | D1–D3 / P1 / T1–T3; per-metric coverage | `OPEN` |
| R-31 | Idle-window clock rollback above the high-water is undetectable | M | H | C3 documented; run-scoped leases | `OPEN` |
| R-32 | A restore resurrects a pre-snapshot `ADMITTED` row whose effect ran and drops post-snapshot admissions; a full-directory restore can roll back local continuity evidence | M | Critical | Canonical boot table (§9.1.5 §4, rows 1–15) with **`DB_SIDE_PRISTINE` (§9.1.5 §3.2) AND `EXT_CLEAR` (§9.1.5 §3.3)**; a `DB_ABSENT` file is never sufficient and any O1–O8 location PRESENT/UNKNOWN is row 3 `QUARANTINE` (TH-58, V164–V168). SQLite never creates the canonical file: `DB_ABSENT` uses INTENT-bound B1/B2/B3 staging S0–S4/P1–P4 with exclusive create, one transaction, exact `dev`/`ino` identity receipt, both source/destination directory fsyncs and atomic no-replace publish; `DB_BASELINE_EMPTY` uses direct mode; CLEAN carries an authenticated cleanup record so post-CLEAN cleanup is idempotent and foreign artifacts quarantine; missing lease, missing identity receipt, replaced inode, receipt mismatch, foreign empty DB and zero-byte/partial/malformed canonical are row 13 (TH-59/TH-60/TH-61, V169–V192). Two normal INTENT recovery branches, two bootstrap recovery branches and one fresh branch; bootstrap mints exactly one identity and reuses it on recovery; intent can never be replaced or a run id generated while pending; out-of-rollback anchor; pre-send intent + anchored peer chain for H2; mandatory `event_id`; permanent tombstones. **Residual: DB+anchor rollback is undetectable (unsupported configuration); a Byzantine peer cannot be proven complete; unanchored deployments have no detection; manual reconciliation remains; staging primitives, directory durability, receipt-key handling and filesystem durability unverified on some platforms; PM decision §23.7; TBD-38; status OPEN** | `OPEN` |

### 1.1 Residual notes

| Note | Description | Disposition |
|---|---|---|
| N-4 … N-51 | As recorded through v1.3.8 | Unchanged |
| N-55 | Absent anchor is bootstrap-eligible only when **§9.1.5 §3.2** DB-side pristine **and §9.1.5 §3.3** external-state inspection both pass; emptiness of one table is not proof | Normative |
| N-56 | An interrupted bootstrap is never a new bootstrap; the recorded identity is reused or the daemon quarantines | Normative |
| N-57 | A de/initialised database whose anchor is missing is quarantined, never re-anchored silently | Normative (§4.6) |
| N-58 | Bootstrap eligibility is the §9.1.5 §3.2 pristine rule only; "non-empty" is never a separate test | Normative (§9.1.5 §6) |
| N-59 | A single `PENDING` or `AMBIGUOUS` outbound-ledger row, peer seq/checkpoint row, tombstone or any other inventory store row blocks bootstrap | Normative (§9.1.5 §3.2) |
| N-60 | Unreadable inventory (missing required table, unknown schema, unreadable page) is `UNPROVEN` and treated as not pristine | Normative (§9.1.5 §3.2) |
| N-61 | An absent database file is never proof of pristine; every §9.1.5 §3.3 location must be positively inspected and `ABSENT`; any PRESENT/UNKNOWN ⇒ `QUARANTINE`, never `BOOTSTRAP_NEW` | Normative (§9.1.5 §3.2–§9.1.5 §3.3) |
| N-62 | SQLite may create a missing DB file on read-write open before `BEGIN IMMEDIATE`; the canonical path is inspected read-only and never opened read-write before the bootstrap transaction commits | Normative (§9.1.5 §3.2, §9.1.5 §4.7) |
| N-63 | `DB_ABSENT` bootstrap uses INTENT-bound B1/B2/B3 staging and atomic no-replace publish; B2 is written before the staging DB and B3 binds its exact `dev`/`ino` before SQLite opens it; `DB_BASELINE_EMPTY` uses direct mode; a zero-byte/partial/malformed canonical file is never adopted | Normative (§9.1.5 §3.3, §9.1.5 §4.7) |
| N-64 | Staging requires exclusive create, no-follow open, no-replace publish, destination and source directory fsync and reliable `dev`/`ino`; unsupported platforms are `BOOTSTRAP_UNAVAILABLE`/`QUARANTINE`, not a fallback to SQLite create or replacing rename | Normative (§9.1.5 §4.7) |
| N-65 | A missing B2 with an existing B1 or staging DB is `FOREIGN/UNPROVEN`; a new lease is never created around an existing staging directory or DB | Normative (§9.1.5 §3.3, §9.1.5 §4.7) |
| N-66 | B3 binds the staging DB `dev`/`ino`; missing B3 with an existing DB, B3 without a DB, replaced inode, MAC/field mismatch, foreign empty DB and canonical inode ≠ B3 are `QUARANTINE`; unkeyed `record_hash` is not ownership authentication | Normative (§9.1.5 §3, §9.1.5 §3.3, §9.1.5 §4.7) |
| N-67 | Publish fsyncs both the destination parent and source staging directory before CLEAN; no CLEAN before both fsyncs and canonical inode/identity verification; failure is `PUBLISH_OR_DIRECTORY_FSYNC_FAILED`/`QUARANTINE` | Normative (§9.1.5 §4.4, §9.1.5 §4.7) |
| N-68 | CLEAN carries an authenticated cleanup record; row 6 permits no artifacts or a matching subset and cleans idempotently, row 7 quarantines foreign/mismatched artifacts; a crash during authorized cleanup is resumed from CLEAN, not quarantined solely for the crash | Normative (§9.1.5 §3, §9.1.5 §4 rows 6/7, §9.1.5 §4.7) |
| N-52 | The anchor-ahead exception is exactly one recorded INTENT pair, not a general rule | Normative; no third exception |
| N-53 | A crashed pre-commit boot is completed once; a post-commit crash never repeats database work | Normative (branches A/B) |
| N-54 | Mis-set `run_counter` beyond +1 or a decrease is a quarantine condition | Normative (row 10) |

---

## 2. TBD items

| ID | Item | Type | Blocked on | Status |
|---|---|---|---|---|
| TBD-01 … TBD-30 | As recorded through v1.2.9 | various | — | OPEN |
| TBD-31 | Target-side idempotency/fencing survey | TBD | Effect-class survey | OPEN |
| TBD-32 | `claim_lease_guard_ms` value/profile | **PM decision 21** | measured evidence + PM | **OPEN** |
| TBD-33 | C8-A.3/A.4 mechanisms unimplemented | TBD | M1+ | OPEN |
| TBD-34 | Invocation-accounting report schema | **PM decision 22** | review + PM | **OPEN** |
| TBD-35 | Test-classification checker | **PM decision 23** | extractor + PM | **OPEN** |
| TBD-36 | Counter telemetry schema | **PM decision 24** | review + PM | **OPEN** |
| TBD-37 | Clock-guard and startup-invalidation tooling | **PM decision 26** | §23.6 + PM | **OPEN** |
| TBD-38 | Trust anchor, outbound ledger, boot tooling and reconciliation | **PM decision 27** | §23.7 + PM | **OPEN** |

---

## 3. PM decision status

| # | Decision | Recommendation | Status |
|---|---|---|---|
| 21 | Lease-guard value/derivation | measured profile, static interim | **PM_DECISION_REQUIRED** |
| 22 | Accounting report schema | DB-derived with per-metric coverage | **PM_DECISION_REQUIRED** |
| 23 | Classification checker | spec-derived manifest | **PM_DECISION_REQUIRED** |
| 24 | Telemetry schema | post-transaction stream + row fallback | **PM_DECISION_REQUIRED** |
| 25 | Authoritative per-gate-attempt audit | (b) audit row in the successful gate transaction | **PM_DECISION_REQUIRED** |
| 26 | Clock-continuity policy | run-scoped leases | **PM_DECISION_REQUIRED** |
| 27 | Restore policy: anchor type, ledger deployment, unanchored mode, release authority | (a) OS secure storage anchor; (e) unanchored only as an accepted residual | **PM_DECISION_REQUIRED** |

No decision is taken here; recommendations are advice only.

---

## 4. Feasibility notes

| Area | Evidence | Status |
|---|---|---|
| Boot state machine / anchor | Design only (§9.1.5), including absent-DB + §9.1.5 §3.3 (V164–V168), SQLite staging/publish (V169–V177), receipt identity (V178–V184) and publish durability/CLEAN cleanup (V185–V192) | **Not implemented, not tested** |
| Outbound ledger / anchored peer head | Design only (§9.1.6) | Not implemented |
| Permanent tombstones | Design only | Capacity impact unmeasured |
| Restore quarantine / reconciliation | Design only | Not drilled |
| Clock continuity / run-scoped rule | Design only | Not tested |
| Lease-guard measurement | Protocol only (§15.6) | Not executed |
| Accounting / telemetry / classifier | Schemas only | Proposed; no CI |
| Platform/export/UI items | As recorded through v1.3.8 | Unchanged |

**Evidence classes:** a design is not a measurement; a documentation check is not a test.

---

## 5. Acceptance status

| Item | Status |
|---|---|
| Risk register R-01…R-32 | **32 IDs, all `OPEN — not PM-accepted`** |
| §19.6 acceptance record | **Empty — no PM decision recorded** |
| TBD-32 / 34 / 35 / 36 / 37 / 38 | **OPEN — PM_DECISION_REQUIRED** |
| M0 | **OPEN** |
| M1 | **ON HOLD** |
| PM approval | **PENDING** |
| Restore anchor / ledger / bootstrap policy | Not selected (decision 27); only fail-closed behaviour applies; PM Decision 27 / TBD-38 OPEN. Bootstrap filesystem primitives, both-directory durability, CLEAN cleanup and `receipt_key` protection are part of decision 27 |
