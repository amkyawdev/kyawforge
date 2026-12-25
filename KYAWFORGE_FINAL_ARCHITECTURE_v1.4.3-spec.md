# KyawForge — Final Architecture Specification

**Document ID:** KYAWFORGE_FINAL_ARCHITECTURE
**Version:** v1.4.3-spec
**Status:** DRAFT — ARCHITECTURE SPECIFICATION ONLY
**Supersedes:** v1.4.2-spec (and v1.4.1 … v1.1.0)
**Patch:** v1.4.3 — publish durability now fsyncs both source and destination directories before CLEAN; CLEAN carries an authenticated cleanup record so post-CLEAN staging cleanup is idempotent and foreign artifacts quarantine; no TBD closed; see §22.35
**Review state:** `REQUEST_CHANGES` / `PENDING` — `PATCH_READY_FOR_GPT6_REVIEW`; M0 **OPEN**; M1 **ON HOLD**
**Classification:** Internal / Design Baseline

> **Status statement (binding).** This document is a specification, not a report. Every module is
> **PLANNED**. There is **zero implementation**: no source code, no packages installed, no
> repository scaffolding, no CI execution, no deployment. No statement in this document may be
> read as "implemented", "done", "shipped", "verified in production", or "benchmarked". Where a
> behaviour is described, it is the **required** behaviour that a future implementation must
> satisfy and must prove by the acceptance criteria in §7 and the test matrix in §14.

---

## 0. Document Control

### 0.1 Owners and roles

| Role | Owner | Responsibility |
|---|---|---|
| Product Manager | Aung Myo Kyaw (AmkyawDev) | Scope, priorities, milestone approval, acceptance sign-off, risk acceptance |
| Chief Architect | GPT-6 (**REQUEST_CHANGES / PENDING audit**, §0.1.1) | Architecture coherence, invariant enforcement, correction resolution |
| Research & Review | Gemini | Standards accuracy review, threat-model challenge, test-matrix review |

**Review authority only.** The Chief Architect and the Research & Review roles record findings. They cannot
approve the architecture, accept a risk, close M0, or authorise M1. Those are PM-only acts (§19, §23).

Chief Architect review is **not complete**. §0.1.1 records the current state as `REQUEST_CHANGES` with the
full-document review still `PENDING`. **M0 is open**, and no GPT-6 approval is claimed anywhere in this
document. A completed review would still not be PM acceptance: acceptance, risk decisions, M0 closure and M1
authorisation remain PM-only (§19, §23).

#### 0.1.1 Review record

| Field | Value |
|---|---|
| Review ref | Review of v1.4.2, 2026-12-24: `BS_PUBLISH` fsynced only the destination parent, not both source and destination directory entries; and a CLEAN anchor had no authenticated cleanup record, so a crash after CLEAN before/during cleanup was ambiguous against row 6 and the §4.6 B1/B2/B3 rule. v1.4.3 defines both-directory durability ordering and a CLEAN cleanup record with idempotent recovery; prior reviews F1–F4 … staging lease/identity receipt |
| Reviewer | GPT-6 (Chief Architect); Gemini (Research & Review) |
| Architect verdict | `REQUEST_CHANGES` (not approved) |
| Review state | `PENDING` — the full-document audit of v1.4.3 has not been performed |
| Findings applied | v1.4.3: publish fsyncs the destination parent and the source staging directory before CLEAN; `renameat2` and `link`+`unlink` have explicit ordering and crash recovery. CLEAN now carries an authenticated cleanup record `{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}`. Row 6 permits only no cleanup artifacts or a matching subset and cleans idempotently; foreign/mismatched artifacts are row 7 `QUARANTINE`. A crash during authorized cleanup is retried from CLEAN, never quarantined merely for the crash. v1.4.2 retained: B2-before-DB, B3 identity receipt, missing lease/identity quarantine. Earlier fixes retained: read-only canonical inspection, staging/direct modes, atomic no-replace publish, `DB_SIDE_PRISTINE ∧ EXT_CLEAR ∧ PROVEN`, 16-store inventory, O1–O8, H2 ledger, mandatory `event_id` |
| Disposition | Fail-closed safety is normative in this draft; anchor choice, ledger deployment, bootstrap filesystem capability, directory-durability semantics, receipt-key handling and release authority remain PM decision 27 (§23.7), tooling TBD-38. No TBD closed; documentation review is **not** PM acceptance. PM Decision 27 / TBD-38 remain OPEN / `PM_DECISION_REQUIRED` |
| M0 status | **OPEN** |
| M1 status | **ON HOLD** |
| Provenance note | No GPT-6 approval exists. Local API probes (§10.4.3) are not product tests, CI runs, or external verification. No component is `STUBBED` or `VERIFIED`. |

### 0.2 Scope

KyawForge is a **local-first, CPU-first** AI agent ecosystem delivered as a modular TypeScript
monorepo, a CLI, a long-running local daemon, a set of MCP servers, and a thin Android companion.
This document specifies:

- The package layout, dependency rules, and runtime lock.
- The interfaces, dependencies, security boundaries, and measurable acceptance criteria of every module.
- The canonical policy vocabulary shared by daemon, CLI, Android, and profiles.
- The resolution of the twelve mandatory corrections (COR-01 … COR-12) that block v1.1.0.
- The threat model, test matrix, performance baseline, milestones, decision log, and risks.

### 0.3 Non-goals (explicitly out of scope for v1.4.3-spec)

1. **No implementation.** No code, no scaffolding, no dependency installation, no repo initialization.
2. **No cloud-first or cloud-required path.** Cloud is an opt-in, consent-gated BYOK exception (§11.2).
3. **No GPU-first inference.** CPU is the baseline; GPU acceleration is not specified here.
4. **No Rust/Python default modules.** The monorepo stays TypeScript. Native helpers, if ever
   required, are a separately approved decision (see D-14 in §17) and are not part of this baseline.
   Optional **external OS executables** — notably `ffmpeg` — are **not** TypeScript, Rust, or Python
   runtime dependencies: KyawForge does not bundle, install, link, or vendor them, and tools that
   need them fail closed when they are absent (§7.13).
5. **No `node-gyp` SQLite addons.** Only built-in `node:sqlite` is permitted (§3, INV-03).
6. **No multi-tenant or hosted server mode.** The daemon is single-user, single-host by design.
7. **No plugin marketplace, remote plugin fetch, or auto-install of third-party code.**
8. **No guarantee of strong OS isolation on Termux/Android** (§9.3). Such a claim would be false.
9. **No universal memory ceiling.** Replaced by a reproducible benchmark profile (§15).
10. **No custom cryptography.** Only standard primitives exposed by `node:crypto`, WebCrypto, and
    the platform TLS stack.

### 0.4 How to read this document

**Status legend**

| Label | Meaning |
|---|---|
| `PLANNED` | Specified here; nothing built. Default state of every module in this version. |
| `STUBBED` | A placeholder exists (for example a signature with no behaviour). **No component in this version is `STUBBED`.** |
| `UNVERIFIED` | A claim that depends on a test that has not been run. Must not be presented as fact. |
| `VERIFIED` | Demonstrated by an executed, authorized test against an implementation. **Nothing in this version is `VERIFIED`.** |
| `TBD` | Value or decision deliberately deferred; tracked in §18 or §19. |

Every module is `PLANNED`. A local API probe (§10.4.3) is neither `STUBBED` nor `VERIFIED`; it is
environment evidence only. Documentation checks are described as "checked against the
specification"; they are not tests and do not confer `VERIFIED`.

**Enforcement labels** — every security claim in this document carries exactly one:

| Label | Meaning |
|---|---|
| `ENFORCED` | A mechanism that actively blocks the violation in the specified deployment. |
| `BEST_EFFORT` | Mitigation that reduces but does not eliminate risk (e.g., app-layer path checks without `openat2`). |
| `UNAVAILABLE` | The control cannot be provided on that platform; behaviour must **fail closed**. |
| `N/A` | Not applicable to that platform. |

**Requirement keywords.** MUST, MUST NOT, SHOULD, MAY are used in the RFC 2119 sense. A MUST that
cannot be met on a platform forces **fail-closed** behaviour, never silent degradation.

**Identifier scheme.** `INV-nn` invariants, `COR-nn` mandatory corrections, `TB-n` trust
boundaries, `AC-<module>-nn` acceptance criteria, `T-<class>-nn` tests, `D-nn` decisions, `R-nn` risks.

### 0.5 Table of contents

1. Canonical policy vocabulary
2. Baseline invariants and mandatory-correction resolution index
3. Runtime lock and platform support matrix
4. Architecture overview and trust zones
5. Package dependency graph (acyclic) and layering rules
6. Monorepo tree
7. Module specifications
8. Persistence: DB worker, transactions, SQLite contention, backup, migration
9. MCP transport, plugin isolation, and bundled MCP servers
10. Bridge protocol: pairing, offline queue, ordering/replay, Android cryptography
11. Secret vault and cloud consent
12. Update manager: trust anchors, signatures, anti-rollback, recovery
13. Threat model and trust boundaries
14. Test strategy and matrix
15. Performance baseline (reproducible, report-only)
16. Milestones M0 onward
17. Decision log
18. Unresolved risks
19. PM approval checklist
20. Appendix A — Error taxonomy
21. Appendix B — Canonical default policy values
22. Changes from v1.1.0-spec
23. Decisions requiring human PM approval
24. Product surfaces and UI/UX architecture
25. Appendix C — Authoritative references

---

## 1. Canonical Policy Vocabulary

All components MUST use these exact terms. Aliases are forbidden so that policy cannot drift
between daemon, CLI, Android, and profile files.

### 1.1 Trust tiers

| Term | Definition |
|---|---|
| `T0_LOCAL_TRUSTED` | Code the user installed and runs on their own host (daemon, bundled MCP servers, CLI). |
| `T1_LOCAL_SANDBOXED` | Third-party plugins and any MCP server not shipped by KyawForge, executed under a declared isolation level. |
| `T2_LAN_PAIRED` | The Android companion or another device that completed pairing (§10.1) and holds a valid device identity. |
| `T3_REMOTE_CLOUD` | Any BYOK provider endpoint reached only under a valid consent grant (§11.2). |

### 1.2 Data classes

| Class | Definition | Default egress |
|---|---|---|
| `D0_PUBLIC` | Non-sensitive, already public. | Local-only unless a grant says otherwise. |
| `D1_INTERNAL` | User's non-sensitive project data (paths, code, filenames). | Local-only. |
| `D2_PERSONAL` | User content, prompts, transcripts, media. | Local-only; egress needs a `D2` grant. |
| `D3_SECRET` | Credentials, keys, tokens, vault plaintext. | **Never** egress. No grant can authorize `D3` egress. |

### 1.3 Egress policy

| Term | Definition |
|---|---|
| `LOCAL_ONLY` | Default. No network egress. Adapters must fail if asked to reach the network. |
| `BYOK_CONSENTED` | Egress permitted only through the egress broker, only for a matching, live consent grant. |

### 1.4 Capability names (plugin / MCP tool grants)

`cap.fs.read`, `cap.fs.write`, `cap.fs.delete`, `cap.git.exec`, `cap.proc.spawn`,
`cap.net.connect`, `cap.model.invoke`, `cap.db.read`, `cap.db.write`, `cap.secret.read`,
`cap.media.decode`, `cap.notify`, `cap.sensor.read`.

Grants are **default-deny**. A manifest requests a subset; the host grants an intersection with
the user-approved set. `cap.secret.read` is never grantable to `T1_LOCAL_SANDBOXED`.

### 1.5 Approval states, binding, and transitions

An approval authorizes **one** command context. It is immutable after creation and single-use.

| State | Terminal | Meaning |
|---|---|---|
| `PENDING` | No | Requested; awaiting the user's decision. The bound context is already fixed. |
| `GRANTED` | No | Approved and unused. Consumable only by the exact bound command. |
| `CONSUMED` | Yes | Atomically used exactly once by the durable authorization UoW, before any external effect. |
| `EXPIRED` | Yes | Past `expires_at` without consumption. |
| `DENIED` | Yes | The user refused. |
| `REVOKED` | Yes | Withdrawn by the user or policy before consumption. |
| `SUPERSEDED` | Yes | The bound context would have to change; a new approval is required. |

**Allowed transitions**

| From | To | Guard |
|---|---|---|
| `PENDING` | `GRANTED` | Decision is an approval and `now < expires_at`. |
| `PENDING` | `DENIED` | User refuses. |
| `PENDING` | `EXPIRED` | `now ≥ expires_at`. |
| `PENDING` | `REVOKED` | User or policy withdraws. |
| `PENDING` | `SUPERSEDED` | Bound context would have to change. |
| `GRANTED` | `CONSUMED` | Compare-and-set succeeds inside the authorization UoW. |
| `GRANTED` | `EXPIRED` | `now ≥ expires_at` before consumption. |
| `GRANTED` | `REVOKED` | User or policy withdraws before consumption. |
| `GRANTED` | `SUPERSEDED` | Bound context would have to change. |

No other transition exists. Terminal states are immutable: **a terminal approval is never revived,
re-bound, or re-used**. A new authorization always creates a new `approval_ref`.

```mermaid
stateDiagram-v2
  [*] --> PENDING
  PENDING --> GRANTED: user approves, now < expires_at
  PENDING --> DENIED: user denies
  PENDING --> EXPIRED: now >= expires_at
  PENDING --> REVOKED: withdrawn
  PENDING --> SUPERSEDED: context change
  GRANTED --> CONSUMED: CAS inside authorization UoW
  GRANTED --> EXPIRED: now >= expires_at
  GRANTED --> REVOKED: withdrawn
  GRANTED --> SUPERSEDED: context change
  CONSUMED --> [*]
  DENIED --> [*]
  EXPIRED --> [*]
  REVOKED --> [*]
  SUPERSEDED --> [*]
```

**Namespace rule (B9).** `PENDING` is an **approval-only** label. The command queue/execution record
has its own state machine (§8.13) whose states are all prefixed `EXEC_`; no execution state is
called `PENDING`, and the two namespaces are never compared or conflated. An approval state answers
"may this exact action run?"; an execution state answers "what happened to the attempt?".

**Binding (write-once).** An approval row MUST carry, and MUST match at consumption:

| Field | Purpose |
|---|---|
| `approval_ref` | Unique approval identifier. |
| `command_id` | The exact command. |
| `device_id` | Originating device. |
| `daemon_id` | Target daemon. |
| `task_id` | Task scope. |
| `tool_id` | Tool. |
| `canonical_args_hash` | Exact canonical arguments. |
| `intent_hash` | Exact signed intent. |
| `issued_at`, `expires_at` | Validity window. |
| `state`, `consumed_at`, `consumed_by_uow` | Lifecycle and audit. |
| `decision_signature` | User/device signature over the decision and the bound fields. |

**Atomic consumption.** Consumption is one compare-and-set inside the authorization UoW:

`UPDATE approvals SET state='CONSUMED', consumed_at=?, consumed_by_uow=? WHERE approval_ref=? AND state='GRANTED' AND expires_at>? AND command_id=? AND device_id=? AND daemon_id=? AND task_id=? AND tool_id=? AND canonical_args_hash=? AND intent_hash=?`

Exactly one row MUST be affected. Zero rows is a rejection — `KF_ERR_APPROVAL_CONSUMED`,
`KF_ERR_APPROVAL_EXPIRED`, `KF_ERR_APPROVAL_MISMATCH`, or `KF_ERR_APPROVAL_CONTEXT_DRIFT` depending
on which predicate failed. The same UoW also creates the durable execution and outbox records
(§8.13) and commits **before any external effect starts**. Approval consumption therefore commits
with a durable authorization/dispatch intent, never with the external effect. The effect is executed
later by the dispatcher, outside SQLite (§8.13).

**No context drift.** Bound fields are write-once. A `PENDING` approval cannot be edited to point at
a different command, tool, args, task, intent, or expiry; such an attempt moves it to `SUPERSEDED`
and requires a new approval. This blocks the race where the user approves one action while the
caller swaps in another.

### 1.6 Isolation levels (plugins / MCP servers)

| Level | Meaning |
|---|---|
| `ISO_NONE` | **Supervision only.** Spawn, monitor, restart, kill. No resource or filesystem containment. Not a sandbox. |
| `ISO_PROCESS` | Separate OS process + rlimits + scrubbed environment + fixed cwd + stdout/stderr capture. |
| `ISO_NAMESPACE` | `ISO_PROCESS` plus Linux namespaces, seccomp-BPF, and cgroup v2 limits. Availability-dependent. |

`ISO_NAMESPACE` on Termux is `UNAVAILABLE`; Termux maximum is `ISO_PROCESS` at `BEST_EFFORT`
(§9.3). This document never calls Termux a strong sandbox.

### 1.7 Consent record terms

`ConsentGrant { grant_id, provider, endpoint_host, data_class, scope[], purpose, consent_version,
issued_at, expires_at, revoked_at, granted_by, device_id, signature }`. Evaluation is
**most-restrictive-wins** (§11.2).

### 1.8 Command terms (durable intent vs per-session proof)

| Term | Meaning |
|---|---|
| `CommandIntent` | Durable, device-signed statement of what the user authorized. Survives offline storage and reconnect. |
| `SessionProof` | Ephemeral proof that binds one `CommandIntent` to one live TLS session. Never persisted, never queued. |
| `intent_hash` | `SHA-256` over the canonical `CommandIntent`, excluding its signature. |
| `tls_exporter` | RFC 9266 `tls-exporter` value for the live connection: label `EXPORTER-Channel-Binding`, zero-length context, 32 bytes. |
| `command_class` | `read`, `mutate`, or `destructive`; drives expiry policy and binding requirements. |

### 1.9 Error taxonomy

All errors are typed as `KF_ERR_<DOMAIN>_<CONDITION>` (Appendix A). Adapters MUST NOT surface raw
driver strings as the only signal.

---

## 2. Baseline Invariants and Mandatory-Correction Resolution

### 2.1 Invariants

| ID | Invariant | Primary enforcement | Platform limitation |
|---|---|---|---|
| INV-01 | Local-only is the default; zero cloud egress unless an explicit, scoped, active consent grant permits BYOK. | Single egress broker chokepoint (§11.2) | In-process JS can still `import net`; strong mode uses `ISO_PROCESS` adapter host (`BEST_EFFORT` otherwise) |
| INV-02 | Local inference only via llama.cpp/Ollama over HTTP or IPC; CPU queue bounded and serialized by policy. | Inference queue in `inference-adapters` (§7.3) | Ollama/llama.cpp scheduling is external; we bound only our submissions |
| INV-03 | SQLite uses WAL, `foreign_keys=ON`, `busy_timeout=5000`. No raw copy of a live WAL database. | DB worker pragmas + backup API (§8) | `busy_timeout` does not guarantee zero `SQLITE_BUSY` (§8.4) |
| INV-04 | Local MCP servers use stdio; LAN/remote use Streamable HTTP with explicit version negotiation and Origin validation. Deprecated transports only behind an isolated adapter. | `mcp-host` transport policy (§9.1) | None; protocol-level |
| INV-05 | Filesystem tools prevent TOCTOU, symlink escape, and path-jail violations. | Path-jail resolver + `openat2(RESOLVE_BENEATH)` where available, else app-layer (`BEST_EFFORT`) (§9.4) | Node `fs` does not expose `openat2`; full prevention needs a native helper (not in baseline) |
| INV-06 | Approval is task/tool/args-bound, short-lived, single-use, atomically consumed. | Approval store + atomic consume in DB worker tx (§8.3, §10.3) | None |
| INV-07 | Oversized or invalid JSON is rejected, never silently truncated. | Size-checked streaming JSON-RPC framer (§9.5) | None |
| INV-08 | Android is a thin Kotlin/Compose companion for sensors, notifications, capture, and approval. Heavy compute, filesystem, Git, and media stay on the PC daemon. | Module split (§7.9) | None |
| INV-09 | Default-deny plugin capabilities; secrets never enter logs, audit rows, or child environments. | Capability gate + redaction filter + env scrubbing (§7.6, §11.1) | JS memory zeroization is not guaranteed (§11.1.8) |
| INV-10 | All modules are PLANNED; no document section implies implementation. | This document | — |

### 2.2 Mandatory corrections — resolution index

Every correction is resolved in the cited section. "Resolution" means the requirement is fully
specified with enforcement mechanism and platform limitation; it does **not** mean built.

| ID | Correction | Resolved in | One-line resolution |
|---|---|---|---|
| COR-01 | Synchronous DB APIs must not touch the event loop | §8.1–§8.7 | Dedicated DB worker thread owns `DatabaseSync`; bounded queue; request/response protocol; worker owns all transactions; no async wrapper |
| COR-02 | Separate clock-skew tolerance from command expiry | §10.2 | Distinct `issued_at` skew check (±Δ) vs `expires_at` authorization lifetime; queued commands survive offline until expiry; expired requires re-approval |
| COR-03 | Ordering / replay / idempotency | §10.3 | Per-device FIFO + bounded reorder window; gap policy; atomic persistence of database records (sequence + idempotency + execution/outbox); external effects are not transactional |
| COR-04 | Separate Ed25519 identity from TLS client certs | §10.4 | Two mechanisms, separate keys; compatibility matrix; rotation, pinning, revocation; fail-closed fallback |
| COR-05 | `busy_timeout` ≠ no `SQLITE_BUSY` | §8.4 | Bounded retry/backoff with typed terminal errors; transaction constraints; no-loss tests |
| COR-06 | Vault master-key provisioning and limits | §11.1 | Headless provisioning, AES-256-GCM fallback, key separation, rotation, recovery, backup, key-loss; unattended unlock declared impossible; no zeroization promise |
| COR-07 | Cloud consent record and fail-closed evaluation | §11.2 | Full consent schema; fail closed on missing/expired/revoked/mismatch; most-restrictive-wins; scrubbing ≠ consent |
| COR-08 | Update trust, signatures, anti-rollback | §12 | Out-of-band trust anchor; signature+digest; monotonic epoch; atomic swap; recovery journal; bundle cannot supply its own anchor |
| COR-09 | Distinguish supervision from isolation | §9.2–§9.3 | `ISO_NONE`/`ISO_PROCESS`/`ISO_NAMESPACE`; Linux vs Termux vs Android capability matrix; `--max-old-space-size` is V8 heap only; fail closed |
| COR-10 | MCP protocol accuracy | §9.1 | Checked revision-specific headers; transport separation; Origin validation; limits/timeout/backpressure/cancellation/session; implementation-specific details labelled |
| COR-11 | Runtime accuracy | §3 | `node:sqlite` is Stability 1.2 (Release candidate), synchronous; Node 24 primary, Node 26 conditional |
| COR-12 | Replace universal RSS guarantee | §15 | Reproducible ARM64 Termux low-RAM benchmark profile; report-only baseline |

---

## 3. Runtime Lock and Platform Support Matrix

### 3.1 Runtime lock

| Concern | Decision |
|---|---|
| Primary runtime | **Node.js 24 LTS** ("Krypton"). CI pins **v24.24.0**. Supported window: `>=24.15.0 <25.0.0`. |
| Conditional runtime | **Node.js 26 LTS** ("Lithium"). Upstream ships v26.15.1 as LTS, but KyawForge keeps Node 26 **conditional**: it becomes supported only after the full compatibility matrix (§14.4) passes on Node 26 and the PM signs off (D-01). Until then Node 26 is unsupported, not merely "untested". |
| Language | TypeScript, ESM, `strict` mode. No build-time code generation required for correctness. |
| Package manager | pnpm workspaces (single lockfile, `workspace:*` protocol). |
| SQLite | Built-in **`node:sqlite`** only. No `better-sqlite3`, no `sqlite3`, no `node-gyp`. |
| Crypto | `node:crypto` (Ed25519, scrypt, HKDF, AES-256-GCM) and WebCrypto. No third-party crypto. |
| Android | Kotlin + Jetpack Compose, `minSdk` and `targetSdk` recorded in §10.4.4; no native inference on device. |

### 3.2 `node:sqlite` accuracy statement (COR-11)

- As of Node 24.24.0 and Node 26.15.1, the `node:sqlite` module is documented at **Stability: 1.2 —
  Release candidate**. It is **not** Stability 2 (Stable). The API surface may still change in a
  minor release; therefore:
  - All use of `node:sqlite` is confined to the DB worker and one thin `sqlite-driver` adapter
    inside `memory-engine` (§8.1). No other package may import `node:sqlite`.
  - Upgrading Node is a compatibility event, not a patch. The runtime window is pinned, and the
    driver adapter is the single place a breaking change is absorbed.
- `node:sqlite` exposes **synchronous** APIs (`DatabaseSync`, `StatementSync`) and an online
  backup function (`sqlite.backup(sourceDb, path[, options])`). There is **no asynchronous API**.
  Consequently, any design that "awaits" a query on the event loop is a defect (COR-01, §8.1).
- `node:sqlite` is no longer behind `--experimental-sqlite` (since Node 22.13 / 23.4), but
  "unflagged" does not mean "stable". Both facts are stated to prevent overclaiming.

### 3.3 Platform support matrix

| Capability | Linux (x86_64/ARM64) | Termux (Android) | Android companion | Windows/macOS |
|---|---|---|---|---|
| Daemon + DB worker | Supported | Supported | N/A (companion only) | Supported (planned) |
| `ISO_NAMESPACE` plugin isolation | If kernel + tooling permit (`unshare`/`bwrap`, seccomp, cgroup v2) — `ENFORCED` when available | `UNAVAILABLE` | N/A | `UNAVAILABLE` (no namespaces) |
| `ISO_PROCESS` isolation | `ENFORCED` | `BEST_EFFORT` | N/A | `BEST_EFFORT` (Job Objects not specified) |
| cgroup v2 memory/CPU caps | If delegated — `ENFORCED` | `UNAVAILABLE` | N/A | `UNAVAILABLE` |
| `openat2` path-jail | If kernel ≥ 5.6 — `ENFORCED` | Kernel may lack it — `BEST_EFFORT` | N/A | `BEST_EFFORT` |
| Headless vault unlock | Requires interactive secret at start (§11.1.6) | Same | Same | Same |
| TLS 1.3 client certs | Supported | Supported (client only) | Platform-dependent (§10.4.4) | Supported |

`ENFORCED` in this table always means "enforced by the specified mechanism **when the capability is
present**". When absent, the host MUST report `UNAVAILABLE` and the affected feature MUST fail
closed (§9.3).

---

## 4. Architecture Overview and Trust Zones

### 4.1 System context

```mermaid
flowchart LR
  subgraph Host["User Host (PC) — T0_LOCAL_TRUSTED"]
    CLI["CLI<br/>(thin client)"]
    DAEMON["core-daemon<br/>(policy, orchestration)"]
    DBW["db-worker<br/>(sole DatabaseSync owner)"]
    VAULT["secret-vault"]
    MEM["memory-engine"]
    INF["inference-adapters<br/>(CPU, serialized)"]
    MCPH["mcp-host"]
    SBX["plugin-sandbox"]
    UPD["update-manager"]
    OBS["observability"]
    LLM["llama.cpp / Ollama<br/>(loopback backend)"]
  end

  subgraph LocalServers["Bundled MCP servers — T0, stdio"]
    FS["fs"]
    GIT["git"]
    SQLE["sqlite-eval"]
    MED["media-srt"]
  end

  subgraph ThirdParty["Third-party plugins — T1_LOCAL_SANDBOXED"]
    PLUG["plugin process"]
  end

  subgraph Device["Android companion — T2_LAN_PAIRED"]
    APP["Kotlin/Compose app"]
  end

  subgraph Cloud["BYOK provider — T3_REMOTE_CLOUD"]
    API["OpenAI-compatible API"]
  end

  CLI -->|"local IPC (unix socket)"| DAEMON
  DAEMON --> MEM
  MEM --> DBW
  DAEMON --> INF
  DAEMON --> MCPH
  MCPH -->|"stdio JSON-RPC"| FS
  MCPH -->|"stdio JSON-RPC"| GIT
  MCPH -->|"stdio JSON-RPC"| SQLE
  MCPH -->|"stdio JSON-RPC"| MED
  MCPH --> SBX
  SBX --> PLUG
  DAEMON --> VAULT
  DAEMON --> UPD
  DAEMON --> OBS
  APP -->|"Streamable HTTP + mTLS<br/>+ RFC 9266 tls-exporter proof"| DAEMON
  DAEMON -.->|"egress broker only,<br/>live consent grant required"| API
  INF -->|"HTTP/IPC (loopback only)"| LLM
```

Dotted edges cross a trust boundary and are gated by policy. Solid edges stay within one host or
one explicitly paired device.

### 4.2 Trust zones

| Zone | Contents | Trust | Boundary control |
|---|---|---|---|
| Z0 | CLI process | `T0` | Local IPC with peer credential check (same UID) |
| Z1 | Daemon, DB worker, vault, memory, update-manager | `T0` | Process separation; DB worker is the only SQLite writer |
| Z2 | Bundled MCP servers (stdio) | `T0` | Parent-owned stdio pipes; no network |
| Z3 | Third-party plugins | `T1` | `plugin-sandbox` isolation level; capability grant |
| Z4 | Android companion | `T2` | Pairing, device identity, mTLS, signed commands |
| Z5 | Cloud provider | `T3` | Egress broker + consent grant; `D3` never crosses |

### 4.3 Process and thread topology

- **Daemon main thread:** event loop, policy, orchestration. MUST NOT call `node:sqlite`.
- **DB worker thread:** one per database file; owns `DatabaseSync`; serialized execution (§8).
- **MCP server processes:** one child process per configured server, stdio pipes.
- **Plugin processes:** isolated per `plugin-sandbox` level.
- **Inference client:** async HTTP to localhost; CPU work happens in llama.cpp/Ollama, not here.

---

## 5. Package Dependency Graph (Acyclic) and Layering Rules

### 5.1 Layering

| Layer | Packages | May depend on |
|---|---|---|
| L0 | `contracts` | nothing |
| L1 | `observability` | L0 |
| L2 | `secret-vault`, `plugin-sandbox`, `bridge-protocol`, `inference-adapters`, `memory-engine`, `update-manager`, `mcp-servers/*` | L0–L1 (+ `secret-vault` for `mcp-host` only) |
| L3 | `mcp-host` | L0–L2 (`plugin-sandbox`, `secret-vault`) |
| L4 | `core-daemon` | L0–L3 |
| L5 | `CLI`, `apps/android-bridge` | L0–L1 (`CLI`), L0 (Android schema) |

Rules: dependencies point **downward only**; `contracts` imports nothing; no package may import
`core-daemon`; `memory-engine` is the only package allowed to touch `node:sqlite` (via its driver
adapter); `CLI` never imports daemon internals. `mcp-servers/*` (L2) consumes only L0 `contracts`
and L1 `observability`; that L2 → L0 edge is drawn explicitly in §5.2 so the layer check (T-INT-01)
matches this table.

### 5.2 Dependency graph

```mermaid
flowchart BT
  C["contracts (L0)"]
  O["observability (L1)"]
  SV["secret-vault (L2)"]
  PS["plugin-sandbox (L2)"]
  BP["bridge-protocol (L2)"]
  IA["inference-adapters (L2)"]
  ME["memory-engine (L2)"]
  UM["update-manager (L2)"]
  MS["mcp-servers fs/git/sqlite-eval/media-srt (L2)"]
  MH["mcp-host (L3)"]
  CD["core-daemon (L4)"]
  CLI["CLI (L5)"]
  AND["android-bridge (L5)"]

  O --> C
  SV --> O
  PS --> O
  BP --> O
  IA --> O
  ME --> O
  UM --> O
  MS --> C
  MS --> O
  MH --> PS
  MH --> SV
  MH --> O
  CD --> ME
  CD --> IA
  CD --> MH
  CD --> SV
  CD --> BP
  CD --> UM
  CD --> O
  CLI --> O
  AND --> C
```

### 5.3 Acyclicity proof obligation

The graph is acyclic because every edge increases layer index and no edge is declared from a lower
to a higher layer. CI MUST run a dependency-cycle check over `package.json` `dependencies` and fail
the build on any edge that violates §5.1 or introduces a cycle (`T-INT-01`). This is a static
check; it is specified, not implemented.

---

## 6. Monorepo Tree

```
kyawforge/
├── package.json                     # workspace root, engines.node pin, private
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── README.md
├── LICENSE
├── SECURITY.md
├── AGENTS.md
├── docs/
│   ├── architecture/
│   │   ├── KYAWFORGE_FINAL_ARCHITECTURE_v1.4.3-spec.md   # this document
│   │   ├── adr/                                          # decision records (D-nn)
│   │   └── threat-model.md
│   ├── policy/
│   │   ├── vocabulary.md                                 # §1 canonical terms
│   │   └── defaults.md                                   # Appendix B
│   └── runbooks/
│       ├── vault-provisioning.md
│       ├── update-recovery.md
│       └── db-backup-restore.md
├── packages/
│   ├── contracts/                   # L0: types, schemas, wire formats, error codes
│   │   ├── src/
│   │   │   ├── policy/              # tiers, data classes, capabilities, isolation
│   │   │   ├── wire/                # CommandIntent, SessionProof, Approval, Consent
│   │   │   ├── mcp/                 # JSON-RPC + revision-specific header contracts
│   │   │   └── errors/              # KF_ERR_* taxonomy
│   │   └── test/
│   ├── observability/               # L1: structured logs, redaction, metrics, audit sink
│   │   ├── src/
│   │   └── test/
│   ├── secret-vault/                # L2: AES-256-GCM vault, HKDF subkeys, rotation
│   │   ├── src/
│   │   └── test/
│   ├── plugin-sandbox/              # L2: ISO_NONE/PROCESS/NAMESPACE supervision
│   │   ├── src/
│   │   └── test/
│   ├── bridge-protocol/             # L2: pairing, offline queue, replay, device registry
│   │   ├── src/
│   │   └── test/
│   ├── inference-adapters/          # L2: llama.cpp/Ollama client, bounded CPU queue
│   │   ├── src/
│   │   └── test/
│   ├── memory-engine/               # L2: SQLite schema, DB worker, migrations, backup
│   │   ├── src/
│   │   │   ├── driver/              # ONLY importer of node:sqlite
│   │   │   ├── worker/              # db-worker entrypoint
│   │   │   ├── schema/
│   │   │   └── migration/
│   │   └── test/
│   ├── update-manager/              # L2: trust anchors, verify, anti-rollback, swap
│   │   ├── src/
│   │   └── test/
│   ├── mcp-host/                    # L3: server lifecycle, transport policy, limits
│   │   ├── src/
│   │   └── test/
│   ├── core-daemon/                 # L4: policy engine, orchestration, egress broker
│   │   ├── src/
│   │   │   ├── policy/
│   │   │   ├── egress/
│   │   │   ├── approval/
│   │   │   ├── ipc/                 # local IPC server (CLI + bridge)
│   │   │   └── scheduler/
│   │   └── test/
│   ├── cli/                         # L5: commands, local IPC client, no daemon internals
│   │   ├── src/
│   │   └── test/
│   └── mcp-servers/                 # L2: bundled local servers (stdio)
│       ├── fs/
│       ├── git/
│       ├── sqlite-eval/
│       └── media-srt/
├── apps/
│   └── android-bridge/              # L5: Kotlin/Compose companion
│       ├── app/
│       ├── core-crypto/             # Ed25519 identity + mTLS client cert
│       ├── core-bridge/             # Streamable HTTP client, offline queue
│       └── test/
├── test/
│   ├── integration/
│   ├── security/
│   ├── compatibility/
│   └── performance/
├── fixtures/
│   ├── db/                          # crash-injection, WAL snapshots
│   ├── updates/                     # signed manifests, tampered bundles
│   └── plugins/                     # malicious plugin corpus
└── .github/
    └── workflows/
        ├── ci.yml
        ├── compat.yml
        └── bench.yml
```

Every directory above is a **planned** location. Creating it is a future implementation step, not
part of this deliverable.

---

## 7. Module Specifications

**Template.** Each module records: purpose; status (`PLANNED`); responsibilities; interfaces
(name, direction, input, output, errors); dependencies; security boundary (mechanism + enforcement
label + platform limitation); measurable acceptance criteria; and explicit out-of-scope items.
No module is implemented. Acceptance criteria are the contract a future implementation must prove.

### 7.1 `contracts` (L0)

**Purpose.** Single source of truth for types, wire schemas, policy vocabulary, MCP revision
contracts, and the error taxonomy. Zero runtime dependencies; zero I/O.

**Status:** `PLANNED`.

**Responsibilities**
- Define trust tiers, data classes, capability names, isolation levels, approval states (§1).
- Define wire types: `CommandIntent`, `SessionProof`, `ApprovalRequest`, `ApprovalDecision`, `ConsentGrant`,
  `DeviceRecord`, `UpdateManifest`, `AuditEvent`.
- Define MCP JSON-RPC message shapes and **revision-keyed** header requirements (§9.1).
- Define `KF_ERR_*` codes and their retryability classification.
- Provide canonical (deterministic) serialization rules used for hashing and signing.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `parseCommandIntent` | in | unknown | `CommandIntent` | `KF_ERR_WIRE_INVALID` |
| `verifySessionProof` | in | `SessionProof`, intent, exporter | verdict | `KF_ERR_SESSION_PROOF` |
| `canonicalize` | in | typed object | deterministic bytes | `KF_ERR_WIRE_UNSORTABLE` |
| `parseConsentGrant` | in | unknown | `ConsentGrant` | `KF_ERR_CONSENT_MALFORMED` |
| `mcpRevisionContract` | in | revision string | header/negotiation rules | `KF_ERR_MCP_VERSION_UNSUPPORTED` |
| `errorClass` | in | `KF_ERR_*` | `retryable` / `terminal` / `fatal` | — |

**Dependencies:** none.

**Security boundary.** Validation-only. MUST reject unknown fields on security-relevant records
(`deny_unknown`) to prevent smuggling. Canonicalization MUST be stable across platforms (UTF-8,
sorted keys, explicit number formatting) or signatures become unverifiable.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-contracts-01 | 100% of §1 vocabulary terms present as exported constants; a test fails if any alias string is introduced. |
| AC-contracts-02 | Canonicalization is byte-identical across 10k randomized objects serialized twice and across Node 24/26. |
| AC-contracts-03 | Every `KF_ERR_*` code has exactly one retryability class; a table-driven test covers all codes. |
| AC-contracts-04 | Unknown-field rejection is proven for `CommandIntent`, `SessionProof`, and `ConsentGrant`. |

**Out of scope:** business logic, persistence, network.

---

### 7.2 `core-daemon` (L4)

**Purpose.** Long-running local supervisor that owns policy, orchestration, the approval store,
the egress broker, the local IPC server, and lifecycle of all subsystems.

**Status:** `PLANNED`.

**Responsibilities**
- Load and merge policy from profile + CLI overrides + paired-device grants (**most-restrictive-wins**).
- Accept local IPC from CLI (same-UID peer credential check) and LAN requests from paired devices.
- Own the `EgressBroker`: the only component permitted to initiate outbound network I/O (§11.2).
- Own the `ApprovalStore`: create with a write-once binding, expire, and consume approvals by compare-and-set in the authorization UoW (§1.5, §10.3.1); approval consumption never includes an external effect.
- Route tool calls to `mcp-host`; inference to `inference-adapters`; storage to `memory-engine`.
- Coordinate `update-manager` on startup and on schedule.
- Emit audit events to `observability`.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `handleCliRequest` | in | IPC frame | IPC response | `KF_ERR_IPC_*` |
| `handleDeviceRequest` | in | signed `CommandIntent` + `SessionProof` | ack + result | `KF_ERR_BRIDGE_*`, `KF_ERR_SESSION_PROOF` |
| `requestApproval` | internal | `ApprovalRequest` | `approval_id` | `KF_ERR_APPROVAL_*` |
| `invokeTool` | internal | tool id + args + approval ref | tool result | `KF_ERR_TOOL_*` |
| `egress` | internal | `EgressRequest` | response | `KF_ERR_CONSENT_*` |
| `shutdown` | in | deadline | terminal ack | `KF_ERR_SHUTDOWN_TIMEOUT` |

**Dependencies:** `contracts`, `observability`, `memory-engine`, `inference-adapters`,
`mcp-host`, `secret-vault`, `bridge-protocol`, `update-manager`.

**Security boundary**
- **Egress:** one chokepoint (`EgressBroker`). Mechanism: adapters receive a capability object, not
  a socket. `ENFORCED` architecturally; `BEST_EFFORT` against in-process code that ignores the
  capability. Strong mode (`ISO_PROCESS` adapter host) is `BEST_EFFORT` on Linux, `UNAVAILABLE`
  on Termux. Limitation stated: JavaScript cannot be prevented from `import`ing `node:net` in the
  same process; adapters are therefore treated as `T0` code and the broker is a *policy* boundary,
  not an OS boundary, unless strong mode is enabled.
- **IPC:** Unix domain socket with `0600` perms; peer UID checked via `SO_PEERCRED` (Linux) —
  `ENFORCED` on Linux; the Windows/macOS equivalent is `TBD (R-13)`.
- **Approval binding:** approval is keyed by `(task_id, tool_id, canonical_args_hash)` and consumed
  in the same DB transaction that records the effect (`ENFORCED`, §8.3).

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-daemon-01 | A CLI request from a different UID is rejected 100% of the time (10k attempts). |
| AC-daemon-02 | With `LOCAL_ONLY`, zero outbound sockets are opened across the integration suite (socket-accounting hook). |
| AC-daemon-03 | An approval consumed once cannot authorize a second invocation, including under 1k concurrent duplicates. |
| AC-daemon-04 | Graceful shutdown completes within the deadline (default 10s) or returns `KF_ERR_SHUTDOWN_TIMEOUT`; no partially committed transaction remains. |
| AC-daemon-05 | Policy merge is proven most-restrictive-wins over a 3-source matrix (profile × CLI × device): 100% of 64 combinations correct. |
| AC-daemon-06 | Approval consumption is a compare-and-set inside the authorization UoW: 10k concurrent submissions for one approval produce exactly one authorization and 9,999 rejections; that UoW executes no external effect. |
| AC-daemon-07 | An approval whose binding tuple differs in any field is rejected; a `PENDING` approval cannot be re-bound (context drift → `SUPERSEDED`). |
| AC-daemon-08 | Approval states and execution states are separate namespaces; no execution state is named `PENDING`, and the two are never compared. |
| AC-daemon-09 | An execution failure or `EXEC_UNKNOWN` never mutates a terminal approval; approval consumption remains a one-way transition in its own record. |

**Out of scope:** inference execution, SQLite access (delegated), plugin process control (delegated).

---

### 7.3 `inference-adapters` (L2)

**Purpose.** CPU-first local inference client for llama.cpp/Ollama over HTTP or IPC, with a bounded,
serialized queue. Cloud providers are optional and reachable only through the daemon's egress broker.

**Status:** `PLANNED`.

**Responsibilities**
- Detect local endpoints (llama.cpp server, Ollama) on loopback; never scan the LAN by default.
- Submit generation through a **bounded queue** with configurable concurrency (default 1) and max
  depth (default 8); overflow returns `KF_ERR_INFERENCE_QUEUE_FULL` (never unbounded blocking).
- Enforce per-request timeout and cancellation.
- Stream tokens with backpressure.
- For cloud BYOK, hand the request to `EgressBroker` rather than opening a socket.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `listLocalBackends` | in | — | backend descriptors | — |
| `generate` | in | prompt, params, signal | token stream | `KF_ERR_INFERENCE_*` |
| `cancel` | in | request id | ack | `KF_ERR_INFERENCE_UNKNOWN_ID` |
| `queueStats` | in | — | depth, in-flight | — |

**Dependencies:** `contracts`, `observability`. Cloud path receives a broker capability injected by
`core-daemon`; it does not import `core-daemon`.

**Security boundary**
- Loopback-only by default; non-loopback endpoints require explicit config + consent.
- **CPU serialization:** `ENFORCED` by our queue (we bound what we submit). The backend's own
  threading is external and documented as such.
- Prompt/response redaction for logs is applied by `observability` before emission.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-inference-01 | Queue never exceeds configured depth; the (depth+1)th concurrent submission returns `KF_ERR_INFERENCE_QUEUE_FULL` deterministically. |
| AC-inference-02 | Cancellation releases the queue slot within 100ms of the backend ack. |
| AC-inference-03 | With `LOCAL_ONLY`, a non-loopback endpoint is refused with `KF_ERR_EGRESS_DENIED` before any socket is opened. |
| AC-inference-04 | A slow consumer cannot cause unbounded buffering (bounded by `highWaterMark`). |

**Out of scope:** model download, GPU scheduling, quantization.

---

### 7.4 `memory-engine` (L2)

**Purpose.** Persistence: schema, migrations, the **DB worker**, online backup, and integrity
checks. The only package permitted to import `node:sqlite`, and only inside its driver adapter.

**Status:** `PLANNED`.

**Responsibilities**
- Provide the DB worker entrypoint and the client used by other packages (§8).
- Own schema: conversations, messages, memories, approvals, idempotency records, device sequence
  watermarks, audit index, consent grants, update epochs.
- Run migrations transactionally with `schema_epoch`.
- Provide online backup (`sqlite.backup` or `VACUUM INTO`) and integrity verification.
- Enforce pragmas on every connection: `journal_mode=WAL`, `foreign_keys=ON`, `busy_timeout=5000`.

**Interfaces** (client side; the worker protocol is §8.2)

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `openDb` | in | path, options | DB client handle | `KF_ERR_DB_OPEN` |
| `query` | in | op, params, deadline | rows | `KF_ERR_DB_*` |
| `transaction` | in | batch of ops, mode | commit/rollback result | `KF_ERR_DB_TX_*` |
| `backup` | in | destination | backup descriptor | `KF_ERR_DB_BACKUP` |
| `integrityCheck` | in | — | report | `KF_ERR_DB_CORRUPT` |
| `close` | in | deadline | ack | `KF_ERR_DB_CLOSE` |

**Dependencies:** `contracts`, `observability`.

**Security boundary**
- DB file perms `0600`; directory `0700`.
- Path-jailed to the KyawForge data dir; no arbitrary path open.
- Secrets never stored in plaintext; vault ciphertext only (§11.1).

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-memory-01 | `node:sqlite` appears in exactly one package (`memory-engine`) and one file (driver); a repo-wide import scan fails otherwise. |
| AC-memory-02 | Every connection reports `journal_mode=wal`, `foreign_keys=1`, `busy_timeout=5000` in a startup assertion. |
| AC-memory-03 | Migrations are atomic: a fault injected at every statement leaves `schema_epoch` unchanged or fully advanced, never partial. |
| AC-memory-04 | Backup produces a copy that passes `integrity_check` 100% of the time over 100 randomized runs. |
| AC-memory-05 | No committed data is lost under the crash-injection matrix (§14.2, `T-INT-05`). |

**Out of scope:** vector search algorithm (deferred, D-08), business logic.

---

### 7.5 `mcp-host` (L3)

**Purpose.** Lifecycle and transport manager for MCP servers: spawn stdio servers, connect to
Streamable HTTP endpoints, negotiate protocol version, enforce limits, and enforce transport policy.

**Status:** `PLANNED`.

**Responsibilities**
- Spawn bundled stdio servers as child processes with a scrubbed environment and fixed cwd.
- Connect to LAN/remote servers over Streamable HTTP **only** when policy allows, with explicit
  version negotiation and Origin validation (§9.1).
- Enforce per-request timeout, max message size, concurrency limit, and backpressure.
- Implement cancellation using the MCP cancellation notification.
- Never mix transport contracts: deprecated HTTP+SSE only through an isolated `legacy-sse` adapter.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `registerServer` | in | server config | server handle | `KF_ERR_MCP_CONFIG` |
| `start` / `stop` | in | server id | state | `KF_ERR_MCP_LIFECYCLE` |
| `listTools` | in | server id | tool descriptors | `KF_ERR_MCP_PROTOCOL` |
| `callTool` | in | server id, tool, args, signal | result | `KF_ERR_MCP_*` |
| `cancel` | in | request id | ack | `KF_ERR_MCP_UNKNOWN_ID` |

**Dependencies:** `contracts`, `observability`, `plugin-sandbox`, `secret-vault`.

**Security boundary**
- Transport policy table is `ENFORCED` by construction (separate code paths per transport).
- Origin allowlist for Streamable HTTP is `ENFORCED` (403 on invalid Origin) per §9.1.
- Child environment is scrubbed: no vault secrets, no provider keys (§11.1.7) — `ENFORCED` by
  constructing env from an allowlist.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-mcphost-01 | A stdio server is never contacted over HTTP, and vice versa (transport-separation test). |
| AC-mcphost-02 | A Streamable HTTP request with missing/invalid `MCP-Protocol-Version` is rejected per the negotiated revision. |
| AC-mcphost-03 | An invalid Origin receives 403 and the connection is closed. |
| AC-mcphost-04 | A response exceeding max message size (default 1 MiB) is rejected with `KF_ERR_MCP_OVERSIZE`, not truncated. |
| AC-mcphost-05 | Cancellation stops server work and frees the concurrency slot within 250ms. |

**Out of scope:** tool implementation (servers own it), authorization server implementation.

---

### 7.6 `plugin-sandbox` (L2)

**Purpose.** Supervise plugin processes and, where the platform permits, contain them. Explicitly
distinguishes **supervision** from **OS-enforced isolation**.

**Status:** `PLANNED`.

**Responsibilities**
- Detect available controls at startup and produce a **capability report** (namespaces, seccomp,
  cgroup v2, rlimits, `openat2`).
- Provide `ISO_NONE`, `ISO_PROCESS`, `ISO_NAMESPACE` execution.
- Apply rlimits, scrubbed env, fixed cwd, stdout/stderr capture, restart policy.
- Refuse a plugin whose `required_isolation` exceeds available capability (**fail closed**).

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `probeCapabilities` | in | — | capability report | — |
| `spawn` | in | manifest, isolation level, caps | process handle | `KF_ERR_ISOLATION_UNAVAILABLE` |
| `kill` | in | handle, signal | ack | `KF_ERR_SANDBOX_KILL` |
| `stats` | in | handle | rss, cpu, uptime | `KF_ERR_SANDBOX_UNKNOWN` |

**Dependencies:** `contracts`, `observability`.

**Security boundary** — see §9.2/§9.3 for the full matrix.
- `ISO_PROCESS` rlimits: `ENFORCED` where the OS honours `setrlimit` (Termux limits may be capped
  by Android).
- `ISO_NAMESPACE`: `ENFORCED` only when namespaces/seccomp/cgroups are actually available;
  otherwise `UNAVAILABLE` and spawn is refused for plugins requiring it.
- `--max-old-space-size` is **not** a sandbox control: it caps V8 old-space only, not RSS, not
  native buffers, not child processes. Stated to prevent a false claim.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-sandbox-01 | A plugin requiring `ISO_NAMESPACE` on a host lacking it is refused with `KF_ERR_ISOLATION_UNAVAILABLE` (no silent downgrade). |
| AC-sandbox-02 | Under `ISO_PROCESS`, the child environment contains only allowlisted variables (asserted by dumping env from a probe child). |
| AC-sandbox-03 | An rlimit breach (e.g., `RLIMIT_NOFILE`) terminates or fails the child deterministically, not the daemon. |
| AC-sandbox-04 | The capability report accurately reflects the host: for every claimed control, a negative test proves it is active. |

**Out of scope:** VM isolation, container orchestration, and Windows Job Objects (deferred; see R-13).


---

### 7.7 `bridge-protocol` (L2)

**Purpose.** Wire protocol and state machine for the Android companion: pairing, device identity
verification, signed commands, offline queue semantics, ordering/replay, and idempotency.

**Status:** `PLANNED`.

**Responsibilities**
- Pairing handshake with SAS confirmation (§10.1).
- Verify Ed25519 `CommandIntent` signatures and RFC 9266 `SessionProof` bindings (§10.3, §10.4.3).
- Enforce `expires_at` and clock-skew tolerance separately (§10.2).
- Maintain per-device sequence watermark and idempotency ledger atomically (§10.3).
- Reject sequence regression and gaps beyond the reorder window.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `beginPairing` | in | device public key, capabilities | pairing session + SAS | `KF_ERR_PAIR_*` |
| `completePairing` | in | session, SAS confirm | `DeviceRecord` | `KF_ERR_PAIR_REJECTED` |
| `acceptCommand` | in | `CommandIntent` + `SessionProof` | acceptance + result | `KF_ERR_CMD_*`, `KF_ERR_SEQ_*`, `KF_ERR_SESSION_PROOF` |
| `resync` | in | device id, watermark | replay window | `KF_ERR_SEQ_REGRESSION` |
| `revokeDevice` | in | device id | ack | `KF_ERR_DEVICE_UNKNOWN` |

**Dependencies:** `contracts`, `observability`. Signature verification uses `node:crypto` directly;
vault access is via injected capability, not an import.

**Security boundary**
- Signature check is `ENFORCED` at the daemon edge; unauthenticated frames are dropped before parsing.
- Replay protection is `ENFORCED` by sequence + idempotency persisted in the DB worker transaction.
- Channel binding ties a signed command to the specific TLS session (§10.4.3) — `ENFORCED` when mTLS
  is available; `UNAVAILABLE` fallback refuses LAN (fail closed).

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-bridge-01 | A replayed command (same `idempotency_key`) never produces a second effect; 10k replays yield one effect. |
| AC-bridge-02 | A command with `expires_at` in the past is rejected regardless of skew tolerance. |
| AC-bridge-03 | A sequence gap beyond the window is rejected and does not advance the watermark. |
| AC-bridge-04 | Sequence, idempotency, execution/outbox, and audit commit atomically as database records; the external effect is not part of that transaction and crash injection leaves recoverable state. |

**Out of scope:** UI, push notifications, media capture (Android app owns these).

---

### 7.8 `secret-vault` (L2)

**Purpose.** Encrypted-at-rest secret storage with a master key that is never stored beside the
vault, key separation by purpose, rotation, recovery, and explicit key-loss behaviour.

**Status:** `PLANNED`.

**Responsibilities**
- Provision a 256-bit master key (MK) via interactive passphrase or operator-supplied secret.
- Derive purpose subkeys with HKDF-SHA256 (meta, data, backup, audit).
- Encrypt items with AES-256-GCM (96-bit nonce, 128-bit tag, AAD = item metadata).
- Support passphrase rotation (re-wrap MK) and data-key rotation (re-encrypt).
- Provide recovery via a one-time recovery code; declare key-loss outcome.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `init` | in | passphrase source | vault header + recovery code | `KF_ERR_VAULT_INIT` |
| `unlock` | in | passphrase or recovery code | session handle | `KF_ERR_VAULT_LOCKED` |
| `put` / `get` / `delete` | in | item id, plaintext | — / plaintext | `KF_ERR_VAULT_*` |
| `rotate` | in | new passphrase | re-wrapped header | `KF_ERR_VAULT_ROTATE` |
| `lock` | in | — | ack | — |

**Dependencies:** `contracts`, `observability`.

**Security boundary** — see §11.1. Enforcement is `ENFORCED` at the API boundary; memory
zeroization is `BEST_EFFORT` and explicitly not guaranteed.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-vault-01 | Plaintext MK never appears on disk; a disk scan after init finds zero MK bytes. |
| AC-vault-02 | Every ciphertext uses a unique nonce; a 1M-encryption run shows zero nonce reuse. |
| AC-vault-03 | Tampering with ciphertext, nonce, or AAD fails authentication 100% of the time. |
| AC-vault-04 | Subkeys differ per purpose (pairwise inequality); no key is reused across purposes. |
| AC-vault-05 | Wrong passphrase and wrong recovery code both fail closed without revealing which was wrong. |

**Out of scope:** hardware TPM integration, OS keychain integration (both deferred, D-10).

---

### 7.9 `observability` (L1)

**Purpose.** Structured logging, redaction, metrics, and an append-only audit sink guaranteed free
of secrets and `D3` content.

**Status:** `PLANNED`.

**Responsibilities**
- Emit structured events with stable fields.
- Apply a **redaction filter** before any sink (logs, audit, metrics labels).
- Guarantee that vault plaintext, provider keys, and `D3` values never appear in output.
- Provide audit rows for approvals, egress decisions, updates, and device commands.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `log` | in | level, event, fields | — | — |
| `redact` | in | value/object | redacted copy | — |
| `audit` | in | `AuditEvent` | persisted ref | `KF_ERR_AUDIT_WRITE` |
| `metric` | in | name, value, labels | — | — |

**Dependencies:** `contracts`.

**Security boundary**
- Redaction is `ENFORCED` at the single emission path; direct `console.*` use is banned by lint.
- Audit rows are written via `memory-engine`; they store references and hashes, never secret values.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-obs-01 | A corpus of 10k synthetic secrets (keys, tokens, `D3` samples) produces zero matches in logs/audit/metrics. |
| AC-obs-02 | Direct `console.*` calls fail CI outside `observability`. |
| AC-obs-03 | Audit events are append-only; mutation attempts are rejected. |

**Out of scope:** external telemetry export (never by default).

---

### 7.10 `update-manager` (L2)

**Purpose.** Verify and apply signed updates with anti-rollback, atomic swap, and crash recovery.

**Status:** `PLANNED`.

**Responsibilities**
- Verify Ed25519 manifest signature against a **pre-provisioned trust anchor** (never from the bundle).
- Verify per-artifact SHA-256 and size.
- Enforce monotonic `release_epoch` (anti-rollback).
- Stage, atomically swap, health-check, and commit — or roll back.
- Recover deterministically from an interrupted update via a journal.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `verifyManifest` | in | manifest, trust anchors | verdict | `KF_ERR_UPDATE_SIGNATURE` |
| `stage` | in | verified bundle | staging descriptor | `KF_ERR_UPDATE_STAGE` |
| `apply` | in | staging descriptor | new epoch | `KF_ERR_UPDATE_APPLY` |
| `recover` | in | — | recovered state | `KF_ERR_UPDATE_RECOVER` |
| `rollback` | in | target epoch (signed) | epoch | `KF_ERR_UPDATE_ROLLBACK` |

**Dependencies:** `contracts`, `observability`. Trust anchors are supplied by the installer or
compiled-in public key, not by this package's input bundle.

**Security boundary** — see §12. Signature-before-digest ordering is `ENFORCED`; anti-rollback is
`ENFORCED` by the persisted epoch; atomic swap is `ENFORCED` by rename/symlink semantics on the
same filesystem.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-update-01 | A bundle that supplies its own trust anchor is rejected. |
| AC-update-02 | A tampered artifact (1-byte change) fails digest verification before execution. |
| AC-update-03 | A lower `release_epoch` is rejected unless accompanied by a signed rollback authorization. |
| AC-update-04 | Power loss at every journal state recovers to a bootable, verified version (no partial `current`). |

**Out of scope:** delta/patch updates, CDN distribution.

---

### 7.11 `CLI` (L5)

**Purpose.** Thin command-line client that talks to the daemon over local IPC. No daemon internals,
no direct database access.

**Status:** `PLANNED`.

**Responsibilities**
- Provide commands: `init`, `status`, `chat`, `vault`, `consent`, `device`, `update`, `doctor`.
- Discover the daemon socket, authenticate as same-UID, and stream results.
- Render approval prompts and collect user decisions.
- Never open the database or the network directly.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `main` | in | argv | exit code | `KF_ERR_CLI_*` |
| `connectDaemon` | in | — | IPC client | `KF_ERR_IPC_UNAVAILABLE` |
| `promptApproval` | in | `ApprovalRequest` | decision | `KF_ERR_APPROVAL_ABORTED` |

**Dependencies:** `contracts`, `observability`.

**Security boundary**
- Same-UID IPC only; the CLI cannot bypass daemon policy because it holds no policy authority.
- Approval prompts show the exact tool and canonical args hash; `ENFORCED` display binding.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-cli-01 | The CLI opens zero database handles and zero network sockets (handle accounting). |
| AC-cli-02 | Approval prompts display the canonical args hash that the daemon will verify (byte-identical). |
| AC-cli-03 | A daemon that is down yields a typed error, not a stack trace or hang. |

**Out of scope:** TUI beyond basic prompts, plugin management UI.

---

### 7.12 `apps/android-bridge` (L5)

**Purpose.** Thin Kotlin/Compose companion for device-side sensors, notifications, capture, and
approval. All heavy compute, filesystem, Git, and media work stays on the PC daemon.

**Status:** `PLANNED`.

**Responsibilities**
- Hold the device Ed25519 identity and the separate mTLS client key (§10.4).
- Pair with the daemon via QR + SAS confirmation.
- Queue signed commands while offline; replay on reconnect with sequence/idempotency semantics.
- Present approvals and return signed decisions.
- Use Android notifications for async completion.

**Interfaces**

| Name | Direction | Input | Output | Errors |
|---|---|---|---|---|
| `pair` | in | QR payload | `DeviceRecord` | `KF_ERR_PAIR_*` |
| `enqueueCommand` | in | command draft | `CommandIntent` | `KF_ERR_CMD_*` |
| `flushQueue` | in | — | acks | `KF_ERR_BRIDGE_OFFLINE` |
| `decideApproval` | in | approval id, decision | signed decision | `KF_ERR_APPROVAL_*` |

**Dependencies:** `contracts` (wire schema only). No TypeScript runtime dependency.

**Security boundary** — see §10.4. Keys are generated on-device; private keys never leave the
device; hardware backing is used when present but never assumed.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-android-01 | The app never performs inference, Git, media transcoding, or filesystem access on the PC's behalf. |
| AC-android-02 | A queued command that expires offline is rejected on reconnect and requires fresh approval. |
| AC-android-03 | The app refuses LAN transport when mTLS cannot be established (fail closed), falling back to localhost/ADB only. |
| AC-android-04 | The compatibility matrix (§10.4.4) passes on every declared API level before release. |

**Out of scope:** on-device model execution, background sync daemons beyond the queue.

---

### 7.13 Bundled MCP servers (`mcp-servers/*`, L2)

**Purpose.** Bundled-by-design, local, stdio-only MCP servers. None exists yet; all four are planned.

**Status:** `PLANNED` (all four).

| Server | Tools (planned) | Key security control |
|---|---|---|
| `fs` | read, write, list, stat, move, delete | Path-jail + TOCTOU/symlink defences (§9.4); `cap.fs.*` grants |
| `git` | status, diff, log, commit, branch, checkout | Repo-jail to a declared root; no credential prompts; no network unless `cap.net.connect` |
| `sqlite-eval` | query, schema, explain | Read-only by default; **cannot open the daemon DB**; path-jailed to declared files |
| `media-srt` | probe, extract-audio, transcode, srt read/write | `ffmpeg` is an optional **external OS executable** (not a TypeScript, Rust, or Python runtime dependency); not bundled; absent → fail closed; no network |

**`ffmpeg` is not a runtime dependency.** It is an optional **external OS executable** invoked as a
child process. No package-manager step installs it, it is not vendored, and it is not a TypeScript,
Rust, or Python runtime dependency. If it is absent or lacks a required codec, dependent tools
return a typed failure (`UNAVAILABLE` for the capability, `KF_ERR_TOOL_FAILED` for execution)
instead of degrading silently. Windows/macOS availability and IPC peer-credential behaviour remain
tracked under R-13.

**Interfaces:** standard MCP tool calls over stdio (`tools/list`, `tools/call`) per §9.1; each
server exposes typed argument schemas from `contracts`.

**Dependencies:** `contracts`, `observability`. The `sqlite-eval` server may use `node:sqlite`
**only** for its own user-specified database files, in its own worker thread, never for the daemon
database.

**Security boundary**
- `fs`: path-jail is `ENFORCED` for canonical path prefix checks; symlink escape prevention is
  `BEST_EFFORT` without `openat2` and `ENFORCED` with it (§9.4).
- `git`: `ENFORCED` repo-jail; `BEST_EFFORT` against a malicious hook (hooks run inside the repo).
- `sqlite-eval`: `ENFORCED` DB-ownership rule (opening the daemon DB path is refused).
- `media-srt`: `BEST_EFFORT` on `ffmpeg` sandboxing; `UNAVAILABLE` where `ffmpeg` is absent (fail
  closed for tools that require it).

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-mcpsrv-01 | `fs` rejects 100% of `../` traversal and symlink-escape attempts in the corpus. |
| AC-mcpsrv-02 | `sqlite-eval` refuses to open the daemon database path in 100% of attempts. |
| AC-mcpsrv-03 | Every tool call without the required capability returns `KF_ERR_CAPABILITY_DENIED`. |
| AC-mcpsrv-04 | Each server starts with a scrubbed environment (no secrets). |

**Out of scope:** remote MCP servers (host supports them, but none are bundled).


---

## 8. Persistence: DB Worker, Transactions, Contention, Backup, Migration

This section resolves **COR-01** (synchronous APIs must not touch the event loop) and **COR-05**
(`busy_timeout` does not guarantee zero `SQLITE_BUSY`).

### 8.1 Rationale and single-owner rule

`node:sqlite` exposes only synchronous APIs (`DatabaseSync`, `StatementSync`). There is no
asynchronous variant. Calling them on the daemon event loop would block every timer, socket, and
IPC message for the duration of the statement. Therefore:

- **Rule DB-1 (single owner).** Exactly one thread — the **DB worker** — opens and uses
  `DatabaseSync` for a given database file. The daemon main thread MUST NOT import or call
  `node:sqlite`.
- **Rule DB-2 (single writer).** Exactly one DB worker may hold a writable connection to a given
  database file. Other processes (e.g., the `sqlite-eval` server, external tools) open that file
  **read-only** at most, and never the daemon database at all.
- **Rule DB-3 (no async wrapping).** Synchronous calls MUST NOT be wrapped in a Promise that
  pretends to be non-blocking. The only asynchronous surface is the message channel to the worker.
- **Rule DB-4 (isolation of the driver).** All `node:sqlite` usage lives in
  `memory-engine/src/driver`; a repository import-scan enforces this (AC-memory-01).

### 8.2 Worker lifecycle and topology

| Aspect | Specification |
|---|---|
| Unit | One `worker_threads` Worker per database file (daemon DB, plus an optional separate cache DB). |
| Startup | Main thread spawns worker, sends `ctl:open{path, options}`; worker opens `DatabaseSync`, applies pragmas, runs `quick_check`, reads `schema_epoch`, replies `evt:ready{pragmas, schema_epoch, sqlite_version}`. |
| Ready gate | No request is dispatched before `evt:ready`; the daemon asserts pragma values (AC-memory-02). |
| Fatal handling | `error`/`exit` events mark the worker `DEAD`; pending requests fail with `KF_ERR_DB_WORKER_DEAD`; the supervisor restarts with backoff and replays only requests the caller explicitly retries. |
| Restart budget | Max 3 restarts in 60s; beyond that the daemon enters `DEGRADED_DB` and refuses state-changing operations (fail closed). |
| Threads | Worker runs with a bounded heap; it performs no network and no child-process work. |

### 8.3 Request/response protocol

All messages are structured-clone objects over a `MessagePort`. Large blobs are passed as
transferable `ArrayBuffer`s to avoid copies.

| Message | Direction | Fields | Notes |
|---|---|---|---|
| `ctl:open` | main → worker | `path`, `options` | Once per worker. |
| `ctl:close` | main → worker | `deadline_ms` | Drains then closes. |
| `ctl:drain` | main → worker | `deadline_ms` | Stop accepting, finish in-flight. |
| `req:exec` | main → worker | `id`, `sql`, `params`, `deadline_ms` | Single statement. |
| `req:tx` | main → worker | `id`, `ops[]`, `mode`, `deadline_ms` | Unit of work (§8.4). |
| `req:backup` | main → worker | `id`, `dest`, `method` | §8.9. |
| `req:integrity` | main → worker | `id`, `level` | `quick` or `full`. |
| `res:ok` | worker → main | `id`, `rows`/`changes`/`lastInsertRowid`, `elapsed_ms` | |
| `res:err` | worker → main | `id`, `code`, `sqlite_code`, `message`, `retryable` | Message is sanitized; no bound parameters echoed. |
| `evt:ready` | worker → main | `pragmas`, `schema_epoch`, `sqlite_version` | |
| `evt:log` | worker → main | `level`, `event`, `fields` | Routed through `observability` redaction. |
| `ack:cancel` | worker → main | `id` | Best-effort, see §8.6. |

**Invariants of the protocol**
- Every `req:*` has exactly one terminal `res:*` (or a typed failure when the worker dies).
- `id` is a monotonically increasing integer scoped to the channel; responses may arrive in order
  (the worker executes strictly serially), so ordering is guaranteed per worker.
- No request carries secrets; secrets are resolved in the main thread and passed only as opaque
  handles or as ciphertext, never as plaintext SQL parameters for `D3` material.

### 8.4 Transaction ownership and units of work

**Ownership rule.** Only the DB worker issues `BEGIN`, `COMMIT`, `ROLLBACK`, and `SAVEPOINT`.
Callers never send transaction control statements. A caller submits a **unit of work** (UoW):

| Field | Meaning |
|---|---|
| `ops[]` | Ordered list of statements/operations. |
| `mode` | `read` or `write`. |
| `isolation` | `immediate` for writes (default), `deferred` for reads. |
| `deadline_ms` | End-to-end budget for the whole UoW. |
| `expect` | Optional optimistic concurrency token (row version). |

**Worker behaviour**
1. Validate the UoW against a statement allowlist (no DDL, no `ATTACH`, no `PRAGMA` from callers).
   Migrations are the **only** DDL path and are worker-internal, never caller-supplied.
2. For `write`: `BEGIN IMMEDIATE` (acquires the write lock up front, avoiding upgrade deadlocks and
   `SQLITE_BUSY_SNAPSHOT` on upgrade).
3. Execute ops in order; on any error, `ROLLBACK` the whole UoW and return `res:err`.
4. `COMMIT`; only then return `res:ok`.
5. Savepoints are permitted **only inside** a UoW and only by the worker, never by callers.

**Constraints**
- Max ops per UoW: 1000 (configurable). Max serialized params per UoW: 4 MiB.
- Nested transactions are forbidden. A caller cannot open a transaction and issue separate requests
  inside it; that would break ownership and risk a leaked lock.
- Long read transactions are capped (default 5s) to avoid pinning the WAL and blocking checkpoints.
- An approval consumption, a `daemon_nonce` consumption, an idempotency decision, a device sequence
  advance (or tombstone), the durable execution/outbox row, and the audit event MUST be in the
  **same** UoW so they commit or roll back together (§10.3, §8.13).
- **A UoW cannot roll back an external effect.** Filesystem writes, process launches, network calls,
  `ffmpeg` runs, and device actions are outside SQLite. Rolling back the UoW after such an effect
  does not undo it. External effects are handled by the durable execution/outbox model in §8.13,
  never by pretending the database transaction covers them.

### 8.5 Contention: `busy_timeout` is necessary but not sufficient (COR-05)

`busy_timeout=5000` asks SQLite to retry internally for up to 5 seconds when a lock is held. It does
**not** guarantee that `SQLITE_BUSY`/`SQLITE_LOCKED` never surfaces: a busy handler can time out,
WAL checkpoints and `BEGIN IMMEDIATE` can still conflict with another connection, and
`SQLITE_BUSY_SNAPSHOT` is not resolved by waiting at all (the read snapshot is stale and the
transaction must restart). The design therefore layers explicit retry on top.

**Retry policy (applies inside the worker, per UoW)**

| Parameter | Default |
|---|---|
| Max attempts | 5 |
| Base delay | 25 ms |
| Backoff factor | 2 (exponential) |
| Max delay | 400 ms |
| Jitter | ±20% |
| Total retry budget | Bounded by the UoW `deadline_ms` |

**Error classification**

| SQLite condition | Class | Action |
|---|---|---|
| `SQLITE_BUSY`, `SQLITE_LOCKED` | Retryable | Retry the UoW from the start within budget. |
| `SQLITE_BUSY_SNAPSHOT` | Retryable (restart) | Discard snapshot, restart the **whole** UoW; never continue mid-transaction. |
| `SQLITE_IOERR` | Retryable (limited) | Retry up to 2 times, then terminal `KF_ERR_DB_IO`. |
| `SQLITE_CONSTRAINT` | Terminal | `KF_ERR_DB_CONSTRAINT`; caller must resolve logically. |
| `SQLITE_CORRUPT`, `SQLITE_NOTADB` | Fatal | `KF_ERR_DB_CORRUPT`; enter `DEGRADED_DB`; do not auto-repair. |
| `SQLITE_FULL` | Terminal | `KF_ERR_DB_FULL`; surface to user. |
| `SQLITE_READONLY` | Terminal | `KF_ERR_DB_READONLY`. |
| Budget exhausted | Terminal | `KF_ERR_DB_BUSY` (retryable at the *caller* level, not silently looped). |

**Transaction constraints that reduce contention**
- Writers use `BEGIN IMMEDIATE`, never a deferred write (no lock upgrade).
- Only one writer exists by rule DB-2, so intra-process contention is zero; residual contention is
  from external read-only connections and checkpointing.
- `wal_autocheckpoint` remains enabled; an explicit `wal_checkpoint(PASSIVE)` runs on idle, and
  `TRUNCATE` on graceful shutdown. Checkpoint failures are logged, not fatal.
- The `sqlite-eval` server is read-only and opens its own user files, never the daemon DB.

**No-loss obligation.** The test matrix must prove that under concurrent external writers to a
*separate* test database, and under crash injection, **no committed transaction is lost and no
corruption is introduced** (§14.2, `T-INT-05`, `T-INT-06`).

### 8.6 Cancellation and timeouts (honest limitations)

A synchronous `StatementSync` call cannot be preempted from another thread, and `node:sqlite` does
not document an interrupt API. Therefore cancellation is defined precisely:

| Point | Behaviour |
|---|---|
| Before dequeue | If `deadline_ms` already elapsed, return `KF_ERR_DB_TIMEOUT` without executing. |
| Between ops in a UoW | Check the deadline; if exceeded, `ROLLBACK` and return `KF_ERR_DB_TIMEOUT`. |
| During a single long statement | **Cannot be interrupted in place.** The supervisor enforces a hard ceiling (default 15s); on breach it terminates the worker (`worker.terminate()`), which drops the connection. The in-flight transaction is rolled back by SQLite on next open; the caller receives `KF_ERR_DB_TIMEOUT`. |
| After terminate | Supervisor restarts the worker, runs `quick_check`, and increments a crash counter. |

**Consequences, stated plainly**
- Worker termination is a blunt instrument: it aborts the entire connection, not one statement.
  It is reserved for pathological queries and is counted/alerted.
- Because writes are single-owner and transactional, termination cannot leave a half-applied UoW.
- Callers MUST bound result sets (`LIMIT`) and avoid unbounded scans; the hard ceiling is a safety
  net, not a query planner.

### 8.7 Backpressure

- In-flight requests per worker: **1** (serialized execution).
- Pending queue depth: **256** (configurable).
- A request beyond the queue depth is rejected immediately with `KF_ERR_DB_QUEUE_FULL`; it is never
  silently dropped and never blocks the caller indefinitely.
- The client applies a credit scheme: it may have at most `queue_depth` unacknowledged requests.
- Priority classes: `interactive` (user-facing reads) may not be starved by `maintenance`
  (backups, integrity, vacuum); maintenance runs only when the interactive queue is empty or on a
  dedicated maintenance worker.

### 8.8 Shutdown

Ordered, bounded shutdown:
1. Stop accepting new requests (`ctl:drain`); new requests fail with `KF_ERR_DB_CLOSING`.
2. Await in-flight UoW completion up to `deadline_ms` (default 10s). Each UoW either commits or
   rolls back atomically.
3. If the deadline passes, terminate the worker; SQLite recovers on next open.
4. On clean close: `PRAGMA wal_checkpoint(TRUNCATE)` (best effort), then `db.close()`.
5. Emit `evt:closed`; the daemon proceeds with its own shutdown.

The daemon MUST NOT exit while a UoW is mid-commit; it waits or terminates the worker, and either
outcome leaves a consistent database.

### 8.9 Backup and integrity

**Prohibited:** copying `*.db`, `*.db-wal`, or `*.db-shm` with a file copy while the database is
live. A raw copy of a live WAL database can be torn or miss WAL content.

**Permitted methods (executed by the worker, which owns the connection):**

| Method | Mechanism | Use |
|---|---|---|
| Online backup API | `sqlite.backup(sourceDb, destPath)` | Preferred for live backups; consistent snapshot. |
| `VACUUM INTO 'path'` | SQL statement producing a compact copy | Compaction + backup; requires free space ≈ DB size. |

**Procedure**
1. Write to a temporary destination on the same filesystem.
2. Run `PRAGMA integrity_check` on the **copy** in an ephemeral worker.
3. Only if integrity passes, atomically rename the copy into the backup location and record a
   backup manifest (timestamp, `schema_epoch`, byte size, SHA-256).
4. If integrity fails, delete the copy and return `KF_ERR_DB_BACKUP`.

**Scheduling:** backups run on the maintenance path, not while an interactive UoW is in flight.
Both methods block the worker thread for their duration; this is acceptable because it is the DB
thread, not the event loop, but it delays queries — hence scheduling and size limits.

**Restore:** restore is an offline operation. Stop the daemon, replace the database with a verified
backup, open, run `integrity_check`, then resume. Restoring an older `schema_epoch` requires the
matching migration path (§8.10).

### 8.10 Migrations and schema epoch

- `schema_epoch` is a monotonically increasing integer stored in the database and mirrored in a
  file outside the DB for bootstrapping.
- Migrations are **forward-only**, ordered, and each runs inside a single worker-owned transaction
  that also bumps `schema_epoch`. A failure rolls back the entire migration.
- A pre-migration backup is taken automatically (§8.9) before any epoch-increasing migration.
- **Downgrade rule:** running older code against a newer `schema_epoch` is refused with
  `KF_ERR_DB_SCHEMA_TOO_NEW` unless the operator restores the pre-migration backup. Code rollback
  across a schema change is only safe with that restore; §12.4 makes this explicit.
- Migration compatibility is part of the update manifest (`schema_epoch_min`, `schema_epoch_max`).

### 8.11 Durability and crash safety

| Database | `synchronous` | Rationale |
|---|---|---|
| Daemon primary DB | `FULL` | Holds approvals, idempotency, device sequence, consent grants, update epoch — losing the last commit could break a security invariant. |
| Optional cache DB | `NORMAL` | Rebuildable; a power loss may drop the last commits but cannot corrupt. Documented trade-off. |

- `journal_mode=WAL` and `foreign_keys=ON` are mandatory on every connection.
- Crash safety relies on SQLite's WAL recovery; the worker never manipulates WAL files directly.
- The supervisor treats a worker crash as a recoverable fault only after `quick_check` passes;
  otherwise it enters `DEGRADED_DB` and refuses writes.

### 8.12 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-db-01 | The daemon event loop never blocks on SQLite: a 5s synthetic query on the worker does not delay a 50ms IPC ping (measured). |
| AC-db-02 | Queue overflow returns `KF_ERR_DB_QUEUE_FULL` at exactly depth+1, 100% of runs. |
| AC-db-03 | A UoW that fails at op *k* leaves zero partial effects (verified per op index). |
| AC-db-04 | `SQLITE_BUSY` is retried per policy; after budget, `KF_ERR_DB_BUSY` is returned and no UoW is half-applied. |
| AC-db-05 | Killing the process at 1000 randomized points during writes yields zero corruption (`integrity_check` passes) and zero lost committed UoW. |
| AC-db-06 | Backup + integrity verification succeeds 100/100; a corrupted source yields `KF_ERR_DB_BACKUP`, never a published bad backup. |
| AC-db-07 | Shutdown under load either commits or rolls back every UoW; no lock is left held after restart. |


### 8.13 Durable execution, outbox, and external effects (B7)

**The boundary.** SQLite gives atomic state transitions. It gives **nothing** for filesystem,
process, network, media, or device effects. The design therefore separates:

| Layer | Guarantee |
|---|---|
| Database state transitions (nonce, sequence, idempotency, approval, execution record, outbox, audit) | **Exactly once**, atomic per UoW |
| External effect execution | **At most once** per attempt, best-effort, never rolled back by the database |
| Duplicate command replay | **Idempotent**: stored result returned, no re-execution |

**Execution states**

| State | Meaning |
|---|---|
| `EXEC_ACCEPTED` | Intent durably accepted; authorization not yet committed. |
| `EXEC_WAITING_APPROVAL` | Awaiting a matching approval for at most 60 s; intent is durable. |
| `EXEC_AUTHORIZED` | Approval consumed by CAS, nonce consumed, sequence advanced, execution + outbox committed — before any external effect. |
| `EXEC_QUEUED` | Outbox row committed; awaiting a dispatcher lease. |
| `EXEC_DISPATCHING` | Dispatcher holds a lease and is about to invoke the effect. |
| `EXEC_EFFECT_STARTED` | The external call was initiated; the outcome is not yet known. |
| `EXEC_SUCCEEDED` | External result recorded and verified. |
| `EXEC_FAILED` | Definitive failure recorded (no effect, or a known-bad outcome). |
| `EXEC_UNKNOWN` | Crash, timeout, or ambiguous result; the effect may or may not have happened. |
| `EXEC_RECONCILIATION_REQUIRED` | The outcome cannot be determined automatically; a human must decide. |
| `EXEC_ABORTED` | Rejected, denied, expired, cancelled, or timed out before any external effect. |

```mermaid
stateDiagram-v2
  [*] --> EXEC_ACCEPTED
  EXEC_ACCEPTED --> EXEC_WAITING_APPROVAL: approval not yet granted
  EXEC_ACCEPTED --> EXEC_AUTHORIZED: approval already GRANTED
  EXEC_WAITING_APPROVAL --> EXEC_AUTHORIZED: matching approval within 60 s
  EXEC_WAITING_APPROVAL --> EXEC_ABORTED: denied, expired, cancelled, or timeout
  EXEC_ACCEPTED --> EXEC_ABORTED: rejected
  EXEC_AUTHORIZED --> EXEC_QUEUED: outbox row committed
  EXEC_QUEUED --> EXEC_DISPATCHING: dispatcher lease (CAS)
  EXEC_DISPATCHING --> EXEC_EFFECT_STARTED: immediately before external call
  EXEC_EFFECT_STARTED --> EXEC_SUCCEEDED: result recorded and verified
  EXEC_EFFECT_STARTED --> EXEC_FAILED: definitive failure
  EXEC_EFFECT_STARTED --> EXEC_UNKNOWN: crash, timeout, ambiguous
  EXEC_UNKNOWN --> EXEC_SUCCEEDED: reconciliation proves success
  EXEC_UNKNOWN --> EXEC_FAILED: reconciliation proves failure
  EXEC_UNKNOWN --> EXEC_RECONCILIATION_REQUIRED: cannot determine
  EXEC_RECONCILIATION_REQUIRED --> EXEC_SUCCEEDED: human confirms success
  EXEC_RECONCILIATION_REQUIRED --> EXEC_FAILED: human abandons
  EXEC_SUCCEEDED --> [*]
  EXEC_FAILED --> [*]
  EXEC_ABORTED --> [*]
```

**Tables**

| Table | Key fields | Uniqueness |
|---|---|---|
| `executions` | `execution_id`, `command_id`, `device_id`, `state`, `attempt`, `result_ref`, `updated_at` | `execution_id` PK; unique `command_id` |
| `outbox` | `outbox_id`, `execution_id`, `state`, `lease_id`, `lease_expires_at`, `available_at` | unique `execution_id` |
| `effect_attempts` | `attempt_id`, `execution_id`, `started_at`, `ended_at`, `outcome` | PK `attempt_id`; index `execution_id` |

**Flow**

1. In one UoW: consume nonce, advance sequence (or tombstone), write idempotency record, consume
   approval by compare-and-set, insert `executions` (`EXEC_AUTHORIZED`) and `outbox` (`EXEC_QUEUED`),
   write audit. **No external effect runs inside this UoW.**
2. A single dispatcher claims one outbox row by compare-and-set on
   `(state='EXEC_QUEUED', lease_id IS NULL)`, increments a monotonic `lease_epoch` (fencing token),
   and takes a lease (default 30 s). It moves the row to `EXEC_DISPATCHING`, then writes
   `EXEC_EFFECT_STARTED` and `effect_attempts` **before** invoking the effect. It also persists a
   per-execution `effect_token` and the target's `fence_class` (`TARGET_ENFORCED` or
   `NOT_ENFORCEABLE`). Every later write includes the epoch; a write with a stale epoch is rejected
   with `KF_ERR_LEASE_FENCED`.
3. The effect runs outside any database transaction.
4. The result is recorded in a **separate transaction** from the authorization commit:
   `EXEC_SUCCEEDED` or `EXEC_FAILED`, with `result_ref` and the attempt row, guarded by the same
   fencing epoch.
5. If the process dies or the effect times out, the next dispatcher finds `EXEC_EFFECT_STARTED` with
   an expired lease and moves it to `EXEC_UNKNOWN`, then reconciliation (§ below).

**Crash windows**

| Crash point | Effect happened? | Recovery |
|---|---|---|
| Before dispatch (`EXEC_QUEUED`) | No | Safe to dispatch after restart. |
| After claim, before `EXEC_EFFECT_STARTED` | No | Lease expiry returns it to `EXEC_QUEUED`; safe to retry. |
| After `EXEC_EFFECT_STARTED`, before the call | Unknown | `EXEC_UNKNOWN` → reconcile; do not assume. |
| During the call | Unknown | `EXEC_UNKNOWN` → reconcile. |
| After the effect, before result commit | Yes, but unrecorded | `EXEC_UNKNOWN` → reconcile by observing external state. |

**Reconciliation.** Read-only probes determine the outcome where possible: `stat`/hash of a written
file, `git status`/commit presence, process exit status, media output existence and hash, device ack.
- Determinable success → `EXEC_SUCCEEDED`.
- Determinable failure → `EXEC_FAILED`.
- Not determinable → `EXEC_RECONCILIATION_REQUIRED`; the user must confirm success, abandon, or
  authorize a retry with a **new** `approval_ref`.

**Retry policy**
- Retries are allowed only for operations declared idempotent **and** only while the state is
  `EXEC_QUEUED` (no effect started) or the outcome is known to be a definite failure.
- `EXEC_EFFECT_STARTED`/`EXEC_UNKNOWN` MUST NOT be blindly retried. For non-idempotent effects
  (delete, move, commit, transcode-overwrite, device action) an uncertain outcome requires
  reconciliation or renewed human approval.
- Attempt cap: 3 dispatch attempts per execution; beyond that → `EXEC_RECONCILIATION_REQUIRED`.

**Authorization precedes effect (B10).** The authorization UoW commits approval consumption, nonce,
sequence, idempotency, the execution row, the outbox row, and audit **before** any external effect.
The external effect is executed only by the dispatcher, outside SQLite, and its result is persisted
in a separate transaction. No SQLite transaction contains an external effect, and no external effect
can be rolled back by one.

**Ownership and database fencing (B10).** The outbox is owned by one dispatcher at a time. Each claim
increments `lease_epoch`; the holder presents the epoch on every **database** write. A stale holder
(expired lease, paused process, restarted daemon) is rejected with `KF_ERR_LEASE_FENCED`, so it cannot
commit a result after ownership moved. Lease expiry returns an unstarted row to `EXEC_QUEUED`; an
`EXEC_EFFECT_STARTED` row goes to `EXEC_UNKNOWN`.

**Live-lease predicate at the effect-start gate (C8-A.3 consistency, v1.2.3).** The same rule that
governs the notification dispatch gate (§9.1.1) governs the outbox gate that authorizes an external
effect. The write that moves `EXEC_DISPATCHING → EXEC_EFFECT_STARTED` MUST atomically require
`state='EXEC_DISPATCHING' AND lease_id=:epoch AND lease_expires_at>:now+:guard_ms`, with `:now` read
inside the `BEGIN IMMEDIATE` critical section immediately before the write and re-read after every
`SQLITE_BUSY`/`LOCKED` retry. Exactly one row must be affected; zero rows means the dispatcher is
stale, and it MUST NOT invoke the effect, MUST NOT retry that lease, and MUST NOT write
`EXEC_EFFECT_STARTED`. `EXEC_EFFECT_STARTED` remains the last database state before the effect, and no
path returns a started execution to automatic retry.

**A database lease does NOT fence an external target (B10).** `lease_epoch` is enforced by our own
SQLite writes. A paused worker can resume after its lease expired, pass a local "do I still own the
lease?" preflight, and then perform a filesystem, process, network, `ffmpeg`, or device effect. The
preflight is a check-then-act (TOCTOU) step: a pause between the check and the effect defeats it.
No local preflight and no database lease can eliminate that race.

**Effect-boundary protocol.** Every outbox row records a `fence_class` and a random 128-bit
`effect_token` before dispatch:

| `fence_class` | Meaning | Retry policy |
|---|---|---|
| `TARGET_ENFORCED` | The target itself rejects a duplicate or stale token (for example a filesystem `renameat2(RENAME_NOREPLACE)` with the token in the name, a unique Git ref, a transactional DB write, or a target that honors an idempotency key) | Automatic retry is allowed; a duplicate is rejected by the target (`KF_ERR_EFFECT_DUPLICATE`) |
| `NOT_ENFORCEABLE` | The target cannot prove duplicate rejection (arbitrary process spawn, remote HTTP call, `ffmpeg` transcode, Android device action) | **No automatic retry after `EXEC_EFFECT_STARTED`.** Lease expiry moves the execution to `EXEC_UNKNOWN` and then `EXEC_RECONCILIATION_REQUIRED` |

**Stale-worker handling.** On lease loss the daemon terminates the worker process group (best effort,
grace 5 s) and marks the execution `EXEC_UNKNOWN`. If termination fails, the execution still cannot
be retried automatically; it stays `EXEC_UNKNOWN` until reconciliation. For `NOT_ENFORCEABLE`
targets, a stale worker that wakes up may still perform the effect; that is precisely why the
outcome is `EXEC_UNKNOWN` rather than "failed" or "succeeded", and why a human decides.

**Why not "check lease, then call"?** Because the check and the call are not atomic with respect to
the target. A worker can be paused after the check and resumed after a new owner started. Only a
target that validates a fencing token (or an idempotency key) at the point of effect can exclude
the duplicate. Where the target cannot, the design chooses **at-most-once attempts plus manual
reconciliation** over silent duplication.

**At-most-once versus retry tradeoff**

| Situation | Choice | Consequence |
|---|---|---|
| `TARGET_ENFORCED`, definite pre-effect failure | Retry with the same `effect_token` | Target rejects a duplicate; safe |
| `TARGET_ENFORCED`, uncertain outcome | Retry allowed only if the target can prove no prior application | Requires a real target check |
| `NOT_ENFORCEABLE`, failure before `EXEC_EFFECT_STARTED` | Retry allowed | No effect started |
| `NOT_ENFORCEABLE`, after `EXEC_EFFECT_STARTED` | No automatic retry | `EXEC_UNKNOWN` → reconciliation; may require new approval |
| Any class, `EXEC_RECONCILIATION_REQUIRED` | Human decision | Confirm success, abandon, or authorize a new attempt with a new `approval_ref` |

The document does not claim exactly-once external effects. It claims exactly-once **database**
transitions, at-most-once **external attempts**, and idempotent **command replay**.

**Approval versus execution (B11).** Two separate state machines, two separate namespaces:

| Machine | States |
|---|---|
| Approval | `PENDING`, `GRANTED`, `CONSUMED`, `EXPIRED`, `DENIED`, `REVOKED`, `SUPERSEDED` |
| Execution | `EXEC_ACCEPTED`, `EXEC_WAITING_APPROVAL`, `EXEC_AUTHORIZED`, `EXEC_QUEUED`, `EXEC_DISPATCHING`, `EXEC_EFFECT_STARTED`, `EXEC_SUCCEEDED`, `EXEC_FAILED`, `EXEC_UNKNOWN`, `EXEC_RECONCILIATION_REQUIRED`, `EXEC_ABORTED` |

`PENDING` is an approval label only. The execution waiting state is `EXEC_WAITING_APPROVAL`; the two
namespaces are never compared or substituted.

**Two timers, two entities (B11).** The 60-second wait and the 5-minute approval TTL govern different
records and MUST NOT be conflated:

| Timer | Default | Governs | Does **not** govern |
|---|---|---|---|
| Approval TTL | 5 min | How long the approval record remains valid from issuance | How long an execution waits for it |
| Execution approval wait | 60 s | How long `EXEC_WAITING_APPROVAL` waits | Approval record expiry |

- **Waiter timeout** aborts the execution (`KF_ERR_EXEC_WAIT_TIMEOUT`). It does **not** expire the
  approval. A separate, explicit policy then marks the approval `SUPERSEDED` with reason
  `EXECUTION_ABORTED_WAIT_TIMEOUT`; it is not `EXPIRED`.
- **Approval TTL expiry** moves the approval to `EXPIRED`; a waiting execution aborts with
  `APPROVAL_EXPIRED`.
- A **late approval** (after waiter timeout or cancellation) is `SUPERSEDED` and never consumed;
  the caller receives `KF_ERR_APPROVAL_LATE`.
- An approval arriving after the **intent** expired is `SUPERSEDED`; the execution was already
  aborted.
- A **duplicate decision** for the same `approval_ref` is rejected with `KF_ERR_APPROVAL_STATE` and
  has no effect.
- **Context mismatch** is rejected with `KF_ERR_APPROVAL_CONTEXT_DRIFT`; no revival or rebinding.

**Entry, owner, and resume**

- Entry transaction (`EXEC_ACCEPTED`): insert the execution row with the durable accepted intent
  (`command_id`, `intent_hash`, `device_id`, `daemon_id`, `task_id`, `tool_id`,
  `canonical_args_hash`, `approval_ref`, `expires_at`, `client_seq`, `idempotency_key`), insert the
  idempotency **reservation**, and write the `accepted` audit event. No nonce, sequence, or approval
  is consumed here.
- Owner: the core-daemon is the single writer for both records.
- Wait starts at `accepted_at` and is bounded by 60 s or the approval's `expires_at`, whichever is
  first.
- Reconnect with the same `command_id` reads the existing execution and resumes the wait; it never
  creates a second execution.
- **Restart recovery (deterministic).** On boot, one recovery UoW scans every
  `EXEC_WAITING_APPROVAL` row and applies the checks below in fixed order. The **first** failing
  condition wins; no later condition is evaluated.
  1. Cancellation recorded → `EXEC_ABORTED` (`KF_ERR_EXEC_CANCELLED`); approval `SUPERSEDED`.
  2. Intent expired (`now ≥ intent.expires_at`) → `EXEC_ABORTED` (`INTENT_EXPIRED`); approval
     `SUPERSEDED` if it arrives later.
  3. Approval terminal, denied, revoked, or already consumed → `EXEC_ABORTED`; no consumption.
  4. Approval TTL elapsed (`now ≥ approval.expires_at`) → approval `EXPIRED`; execution
     `EXEC_ABORTED` (`APPROVAL_EXPIRED`).
  5. Waiter deadline elapsed (`now ≥ accepted_at + 60 s`) → execution `EXEC_ABORTED`
     (`KF_ERR_EXEC_WAIT_TIMEOUT`); approval `SUPERSEDED` only under the explicit policy.
  6. Context binding mismatch → `EXEC_ABORTED` (`KF_ERR_APPROVAL_CONTEXT_DRIFT`); approval
     `SUPERSEDED`.
  7. Otherwise → remains `EXEC_WAITING_APPROVAL`.
- **Which deadline wins.** If both the approval TTL and the waiter deadline elapsed, the approval TTL
  check (4) runs first: the approval becomes `EXPIRED` and the execution aborts with
  `APPROVAL_EXPIRED`. If the intent expired, (2) wins over both. No approval can be consumed after
  its own `expires_at` or after the execution was terminalized.
- **Boot CAS.** Recovery uses
  `UPDATE executions SET state=?, reason=? WHERE execution_id=? AND state='EXEC_WAITING_APPROVAL'`.
  Zero rows affected means another actor already terminalized or authorized the execution; recovery
  logs and skips. It never revives a terminal execution.
- **Restart vs approval arrival.** Both paths CAS from `EXEC_WAITING_APPROVAL`. Exactly one wins.
  If authorization wins, recovery sees a non-waiting row and skips. If recovery aborts first, the
  late approval is `SUPERSEDED` and cannot authorize.
- **Cancellation vs approval.** Cancellation CAS first → `EXEC_ABORTED`, approval `SUPERSEDED`;
  authorization CAS first → cancellation is refused because the execution left the waiting state.
- **Timeout vs approval at the boundary.** Both use one clock read inside the same UoW and the same
  CAS predicate (`now < accepted_at + 60 s AND now < approval.expires_at`). The CAS decides; there
  is no "both succeed" outcome.
- **Duplicate or replayed approval.** A second decision for the same `approval_ref` is rejected with
  `KF_ERR_APPROVAL_STATE`; it cannot revive an `EXEC_ABORTED` execution.
- Cancellation before dispatch aborts (`KF_ERR_EXEC_CANCELLED`). After `EXEC_EFFECT_STARTED`
  cancellation is refused and the outcome is reconciled.

**Waiting-state transitions**

| From | To | Guard | Database effects |
|---|---|---|---|
| `EXEC_ACCEPTED` | `EXEC_WAITING_APPROVAL` | No matching `GRANTED` approval yet | Execution updated; audit `waiting_approval` |
| `EXEC_ACCEPTED` | `EXEC_AUTHORIZED` | Matching `GRANTED` approval already valid | Authorization UoW (§8.13 flow) |
| `EXEC_ACCEPTED` | `EXEC_ABORTED` | Invalid or expired intent | Execution terminal; reservation released; audit |
| `EXEC_WAITING_APPROVAL` | `EXEC_AUTHORIZED` | Approval arrives within wait and TTL, binding matches | Authorization UoW |
| `EXEC_WAITING_APPROVAL` | `EXEC_ABORTED` | Denied, revoked, approval expired, timeout, or cancel | Execution terminal; reservation released; approval `SUPERSEDED` where applicable; audit |

**Reservation and consumption timing (B11).** Atomicity applies only to database records.

| Record | `EXEC_ACCEPTED` | `EXEC_WAITING_APPROVAL` | `EXEC_AUTHORIZED` | `EXEC_ABORTED` |
|---|---|---|---|---|
| `daemon_nonce` | not touched | not touched | consumed (CAS) | not consumed |
| Device sequence | not touched | not touched | advanced | not advanced |
| Idempotency record | **RESERVED** (unique key + payload hash) | unchanged | **COMMITTED** | **RELEASED** |
| Approval | not touched | not touched | consumed (CAS) | not consumed; `SUPERSEDED` if late |
| Execution row | created | updated | updated | terminal |
| Outbox row | not created | not created | inserted | not created |
| Audit | `accepted` | `waiting_approval`, timeout/cancel events | `authorized` | `aborted` |

A released idempotency key is terminal: a retry uses a new intent, a new signature, and a new
idempotency key. Same key with a different payload remains `KF_ERR_IDEMPOTENCY_CONFLICT`.

**Terminal execution states:** `EXEC_SUCCEEDED`, `EXEC_FAILED`, `EXEC_ABORTED` are immutable.

**Operator recovery (B10).** `kyawforge exec reconcile <execution_id>` shows the recorded state and
the probes already attempted. It can mark a determinable outcome, or, for an uncertain
non-idempotent effect, request a **new** `approval_ref` for a retry. Every operator action is signed,
authorized, and audited. There is no "force success" path.

**No exactly-once external effects.** The document does not claim exactly-once external side
effects. It claims exactly-once **database** transitions, at-most-once **external execution per
attempt**, and idempotent **command replay**.

**Acceptance criteria**

| ID | Criterion |
|---|---|
| AC-exec-01 | The authorization UoW contains no external call; a fault after commit leaves the effect unstarted. |
| AC-exec-02 | A crash before dispatch results in at most one dispatch attempt per outbox row (never two). |
| AC-exec-03 | A crash after `EXEC_EFFECT_STARTED` yields `EXEC_UNKNOWN`, never an automatic retry. |
| AC-exec-04 | Reconciliation resolves determinable outcomes and escalates the rest to `EXEC_RECONCILIATION_REQUIRED`. |
| AC-exec-05 | Non-idempotent uncertain outcomes require reconciliation or new approval; no blind retry. |
| AC-exec-06 | Dispatcher leases prevent two dispatchers from executing one outbox row. |
| AC-exec-07 | Database transitions are exactly-once; external attempts are at-most-once per attempt. |
| AC-exec-08 | `EXEC_RECONCILIATION_REQUIRED` is visible to the user and blocks silent completion. |
| AC-exec-09 | Execution states never use the approval label `PENDING`. |
| AC-exec-10 | The authorization UoW consumes approval, nonce, sequence, idempotency, execution/outbox, and audit, and commits before any external effect starts. |
| AC-exec-11 | No SQLite transaction contains an external effect; a fault after the authorization commit leaves the effect unstarted and recoverable. |
| AC-exec-12 | Dispatcher claims use a monotonic `lease_epoch`; a stale holder's writes are rejected with `KF_ERR_LEASE_FENCED`. |
| AC-exec-13 | The effect result is persisted in a separate transaction from the authorization commit. |
| AC-exec-14 | Operator recovery is signed, authorized, and audited; retrying an uncertain non-idempotent effect requires a new `approval_ref`. |
| AC-exec-15 | Approval is never consumed by the external effect or by the result transaction. |
| AC-exec-16 | A command awaiting approval uses execution state `EXEC_WAITING_APPROVAL`, never the approval label `PENDING`. |
| AC-exec-17 | The wait is bounded to 60 s; timeout aborts the execution and supersedes the approval. |
| AC-exec-18 | A late approval after timeout does not revive the execution (`KF_ERR_APPROVAL_LATE`). |
| AC-exec-19 | Denial, approval expiry, or cancellation aborts the execution before any effect. |
| AC-exec-20 | Reconnect with the same `command_id` resumes waiting without creating a second execution. |
| AC-exec-21 | Cancellation before dispatch aborts; after `EXEC_EFFECT_STARTED` it is refused and the outcome is reconciled. |
| AC-exec-22 | `EXEC_SUCCEEDED`, `EXEC_FAILED`, and `EXEC_ABORTED` are terminal and immutable. |
| AC-exec-23 | Approval and execution states are never compared or substituted for one another. |
| AC-exec-24 | No document claim states or implies that a SQLite transaction or a DB lease fences an external target. |
| AC-exec-25 | Every outbox row persists `fence_class` and a unique `effect_token` before dispatch. |
| AC-exec-26 | A `TARGET_ENFORCED` target rejects a duplicate `effect_token` (`KF_ERR_EFFECT_DUPLICATE`). |
| AC-exec-27 | A `NOT_ENFORCEABLE` execution that reached `EXEC_EFFECT_STARTED` is never automatically retried. |
| AC-exec-28 | A simulated paused stale worker either has its effect rejected by the target or leaves the execution `EXEC_UNKNOWN`; it never produces silent success. |
| AC-exec-29 | On lease loss the daemon terminates the worker group (best effort) and records `EXEC_UNKNOWN` if termination fails. |
| AC-exec-30 | Duplicate outbox delivery (two claims of one row) is deterministic: one lease holder, one attempt record. |
| AC-exec-31 | Crash before dispatch, during dispatch, after effect before outcome, and during reconciliation each recover deterministically. |
| AC-exec-32 | Reconciliation is the only path from `EXEC_UNKNOWN`/`EXEC_RECONCILIATION_REQUIRED` to a terminal state. |
| AC-exec-33 | The 5 min approval TTL and the 60 s execution wait are documented as governing different records. |
| AC-exec-34 | Waiter timeout aborts the execution without expiring the approval; the approval is `SUPERSEDED` only under the explicit policy. |
| AC-exec-35 | Approval TTL expiry moves the approval to `EXPIRED` and aborts any waiting execution. |
| AC-exec-36 | A late approval after timeout or cancellation is `SUPERSEDED` and never consumed. |
| AC-exec-37 | Restart re-evaluates `EXEC_WAITING_APPROVAL`: inside the window it keeps waiting, outside it aborts. |
| AC-exec-38 | An expired intent aborts the execution and consumes no approval. |
| AC-exec-39 | A duplicate approval decision is rejected (`KF_ERR_APPROVAL_STATE`) with no effect. |
| AC-exec-40 | A context-mismatched approval is rejected (`KF_ERR_APPROVAL_CONTEXT_DRIFT`) and never rebound. |
| AC-exec-41 | Nonce, sequence, and approval are untouched before `EXEC_AUTHORIZED`; idempotency is RESERVED at accept, COMMITTED at authorize, RELEASED at abort. |
| AC-exec-42 | Cancellation aborts before dispatch; after `EXEC_EFFECT_STARTED` it is refused and reconciled. |
| AC-exec-43 | TH-34 is scoped to database result/state writes only; no document claim says `lease_epoch` fences an external effect. |
| AC-exec-44 | Boot recovery checks cancellation, intent expiry, approval terminal state, approval TTL, waiter deadline, and context binding in the documented order. |
| AC-exec-45 | When multiple deadlines elapsed, the documented precedence is deterministic (cancellation > intent expiry > approval terminal > approval TTL > waiter deadline > context), matching the boot-recovery list. |
| AC-exec-46 | No approval is consumed after its own expiry or after the execution was terminalized. |
| AC-exec-47 | Boot CAS affects exactly one waiting row; zero-row outcomes skip without revival. |
| AC-exec-48 | Restart-versus-approval-arrival race has exactly one winner. |
| AC-exec-49 | Cancellation-versus-approval and duplicate-approval races cannot revive a terminal execution. |
| AC-exec-50 | The `EXEC_DISPATCHING → EXEC_EFFECT_STARTED` write atomically requires the current `lease_id`/epoch and a live lease (`lease_expires_at > :now + :guard_ms`); zero rows means no effect is started and the dispatcher treats itself as stale. |

---

## 9. MCP Transport, Plugin Isolation, and Bundled Servers

This section resolves **COR-09** (supervision is not isolation) and **COR-10** (MCP accuracy).

### 9.1 MCP transport policy, revisions, and session semantics (COR-10)

**Checked baseline.** The published MCP specification revisions are `2024-11-05`, `2025-03-26`,
`2025-06-18`, `2025-11-25`, and `2026-07-28` (latest). The statements below are taken from the
official specification and changelog (§25), not inferred. Where a revision does not define a
mechanism, this document does not describe one for it.

**Revision history — transport and lifecycle**

| Revision | Transports | Protocol lifecycle / session | Transport rules that matter here |
|---|---|---|---|
| `2024-11-05` | stdio; HTTP+SSE (deprecated) | `initialize` + `notifications/initialized` | HTTP+SSE streams; superseded by Streamable HTTP |
| `2025-03-26` | stdio; Streamable HTTP (introduced) | `initialize`; optional protocol session via `Mcp-Session-Id` | Single POST endpoint; GET SSE stream; resumability via `Last-Event-ID` |
| `2025-06-18` | stdio; Streamable HTTP | `initialize`; session as above | `MCP-Protocol-Version` required on requests after initialization; Origin must be validated |
| `2025-11-25` | stdio; Streamable HTTP | `initialize`; session as above | Invalid `Origin` → HTTP 403 (clarified); polling SSE |
| `2026-07-28` | stdio; Streamable HTTP (**stateless**) | **No `initialize` handshake; no protocol-level session; `Mcp-Session-Id` removed** | Every POST carries `MCP-Protocol-Version`, which must match `_meta`; `server/discover`; no GET stream; `subscriptions/listen`; MRTR |

**Three distinct concepts — never conflated**

| Concept | What it is | Where it exists |
|---|---|---|
| Protocol lifecycle/session (MCP) | The `initialize` handshake and, in older revisions, a server-assigned session identifier | Only in revisions ≤ `2025-11-25` |
| Transport connection | A TLS connection and/or HTTP request/response, or a stdio pipe | Every revision |
| Application connection record (KyawForge) | Our own record of a paired device and its live connection | KyawForge-specific; **never called an "MCP session"** |

Consequences that MUST hold:
- For `2026-07-28`, the daemon MUST NOT send `initialize`, MUST NOT send or expect `Mcp-Session-Id`,
  and MUST NOT describe its application connection record as a protocol session.
- For revisions ≤ `2025-11-25`, the daemon MAY use that revision's session mechanism exactly as
  defined, and MUST terminate it as defined (for example `DELETE` where the revision defines it).
- A transport connection ending does not imply a protocol session ending, and vice versa.

**Revision-keyed header rules (checked against the specification)**

Source: `docs/specification/2026-07-28/basic/transports/streamable-http.mdx` — sections *Request
Metadata*, *Protocol Version Header*, *Standard Request Headers*, *Schema Extension*, *Value
Encoding*, *Client Behavior*, *Server Behavior for Custom Headers*, *Case Sensitivity*, *Server
Validation*; changelog entries for SEP-2243 (standard request headers + `x-mcp-header`) and the
error-code renumbering (`HeaderMismatch` → `-32020`).

| Header | Source | Applicability | `2025-06-18` | `2025-11-25` | `2026-07-28` |
|---|---|---|---|---|---|
| `MCP-Protocol-Version` | `_meta` protocol version | Every POST | Required after initialization | Required after initialization | Required on every POST; value MUST equal `_meta["io.modelcontextprotocol/protocolVersion"]` |
| `Mcp-Method` | body `method` | All requests | Not defined | Not defined | Required |
| `Mcp-Name` | `params.name` or `params.uri` | `tools/call`, `resources/read`, `prompts/get` only | Not defined | Not defined | Required for those three methods; not applicable elsewhere |
| `Mcp-Param-{Name}` | `x-mcp-header` parameter path | `tools/call` only | Not defined | Not defined | Required **only when** the annotated parameter is present and non-null |
| `Origin` | HTTP | All connections | MUST validate | MUST validate; 403 on invalid | MUST validate; 403 on invalid |
| `Mcp-Session-Id` | — | — | Optional session | Optional session | **Removed**; ignore if received |
| `Last-Event-ID` | — | — | Resumability | Resumability | **Removed**; ignore |

**`Mcp-Param` presence matrix (normative)**

| Body state | Client | Server |
|---|---|---|
| Parameter present with a non-null value | MUST include the header | MUST validate it against the body |
| Parameter present but `null` | MUST omit the header | MUST NOT expect it |
| Parameter absent from `arguments` | MUST omit the header | MUST NOT expect it |
| Header present but value absent/null in body | Non-conforming client | MUST reject (`-32020`) |
| Header absent but value present in body | Non-conforming client | MUST reject (`-32020`) |

**Encoding and type conversion (normative)**

- Type conversion first: `string` as-is; `integer` as a decimal string (for example `42`, `-7`);
  `boolean` as lowercase `true` or `false`.
- A plain header value may contain only visible ASCII `0x21–0x7E`, space `0x20`, and horizontal tab
  `0x09` (RFC 9110). If the value contains **non-ASCII, control characters, or leading/trailing
  whitespace**, the client MUST Base64-encode the UTF-8 representation as
  `=?base64?<base64>?=`.
- The sentinel markers are lowercase and exact. A plain-ASCII value that itself starts with
  `=?base64?` and ends with `?=` MUST also be encoded.
- Servers and intermediaries that inspect these values MUST decode them before comparison.
- This applies to `Mcp-Name` and `Mcp-Param-{Name}`; `Mcp-Method` and `MCP-Protocol-Version` are
  plain values.
- Integer header/body comparison SHOULD be numeric, so `42.0` and `42` compare equal.

**Validation rules (normative)**

- Missing required header, header/body mismatch, invalid characters, or malformed encoding →
  **HTTP 400** with JSON-RPC **`-32020` (`HeaderMismatch`)**.
- Unsupported protocol version → HTTP 400 with **`-32022` (`UnsupportedProtocolVersion`)**.
- Unimplemented method → HTTP 404 with `-32601` (`Method not found`).
- Header **names** are case-insensitive; header **values** (method names, tool names) are
  case-sensitive.
- Intermediate servers that do not recognize an `Mcp-Param-{Name}` header MUST forward it and
  otherwise ignore it; a server that recognizes one MUST reject invalid characters.
- Servers MUST reject divergence between header and body rather than choosing one source of truth.

**`x-mcp-header` schema constraints (normative)**

Non-empty; HTTP token syntax; no control characters; case-insensitively unique within the schema;
primitive parameters only (`integer`, `string`, `boolean`; `number` is not permitted); integers within
the JavaScript safe range; only on statically reachable `properties` paths (no `items`, composition,
conditionals, or `$ref`).

**KyawForge strictness (implementation-specific, labelled — not normative)**

- Duplicate `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`, or `Mcp-Param-*` fields are rejected
  with `-32020` rather than combined.
- An `Mcp-Param-*` header the tool schema does not declare is rejected.
- These rules are stricter than the specification and never relax a normative requirement.

**Scope: requests versus notifications (normative)**

**Normative text, and its ambiguity.** The revision's Protocol Version Header section says:
"Every POST request to the MCP endpoint MUST include an `MCP-Protocol-Version` header." The revision
does **not** separately state notification-POST behavior. On a literal HTTP reading, "every POST
request" includes notification POSTs; on a JSON-RPC reading, "request" excludes notifications. This
is an **ambiguity in the revision**, and KyawForge labels it as such rather than presenting one
reading as normative.

**Three layers — never conflated (C6).**

| Layer | Examples | May KyawForge local policy relax it? |
|---|---|---|
| Normative MCP 2026-07-28 | POST-only endpoint; Origin validation; body is one request or notification; no client-sent responses; `202 Accepted` for an accepted notification; `-32020`/`-32022` for request headers | **No** |
| KyawForge local interoperability | Whether a notification POST must carry `MCP-Protocol-Version`; which extension notification methods are enabled | Only through an explicit, scoped profile (§9.1.1) |
| KyawForge security invariants | TLS/mTLS, peer authorization, body limits, header syntax, JSON parsing, envelope validation, classification, method allowlist, rate/replay, audit | **Never** |

Everything in this subsection that is not quoted normative MCP text is **KyawForge local policy (not normative)**.

**Normative baseline.** The revision's note is explicit: "This revision of the core protocol defines
no client-to-server _notifications_ over Streamable HTTP." The only core client-sent notification,
`notifications/cancelled`, is stdio-only. The transport mechanics are defined: an accepted
notification POST returns **`202 Accepted` with no body**; a rejected one returns an HTTP error and
**MAY** include a JSON-RPC error without `id`. The version-header sentence ("Every POST request to
the MCP endpoint MUST include an `MCP-Protocol-Version` header") does **not** separately clarify
notification POST scope. KyawForge records that ambiguity and does not invent a normative
notification-header requirement.

**Consequence.** Any client-to-server notification over Streamable HTTP in KyawForge is an
**extension profile**, disabled by default. With no profile configured, every notification POST is
rejected. This is not a bypass of anything; it is the absence of an enabled feature.

| Message carried by the POST | `MCP-Protocol-Version` | `Mcp-Method` | `Mcp-Name` | `Mcp-Param-{Name}` |
|---|---|---|---|---|
| JSON-RPC request | Required | Required | Only for `tools/call`, `resources/read`, `prompts/get` | Only for `tools/call` with declared non-null params |
| JSON-RPC notification (extension profile) | Required by local policy unless the allowlisted profile permits omission | Not applicable | Not applicable | Not applicable |
| JSON-RPC response (client→server) | Not used in this revision (MRTR retries carry requests) | Not applicable | Not applicable | Not applicable |

KyawForge MUST NOT reject a notification for lacking `Mcp-Method`, `Mcp-Name`, or `Mcp-Param-*`;
those are request fields.

### 9.1.1 Notification POST admission profile (C6)

**`allow_unversioned_notifications` (default `false`)** is narrowed to one meaning: it permits the
**absence** of `MCP-Protocol-Version` for a notification POST that matches an explicitly configured
`notification_profile` and an allowlisted peer and endpoint. It relaxes nothing else.

**Profile record (write-once, revocable).**

| Field | Meaning |
|---|---|
| `profile_id` | Unique profile identifier. |
| `peer_id` | Exact authenticated peer/device identity; never a wildcard. |
| `endpoint` | Exact MCP endpoint path. |
| `methods[]` | Explicit notification-method allowlist. |
| `allow_missing_version` | `true` only if this profile may omit the version header. |
| `max_body_bytes`, `rate_limit` | Per-profile limits. |
| `issued_at`, `expires_at`, `revoked_at` | Validity and revocation. |
| `approved_by` | PM/operator approval reference for the configuration change. |

Configuration validation MUST reject: a wildcard or empty peer, an empty method list, any privileged
method, any profile without expiry, and any attempt to set the flag globally. Profiles are evaluated
per request; expired or revoked profiles are rejected.

**Accepted notification class.** Only a JSON-RPC 2.0 notification enters the handler:
`jsonrpc` exactly `"2.0"`, a non-empty `method` string, **no `id`**, and params valid for the
allowlisted method. Anything else is not a notification. A body with an `id` is a **request** and is
never exempt from request headers. Arbitrary JSON is never classified as a notification.

**Privileged methods are forbidden in notification context.** Notification POSTs MUST NOT invoke
write, exec, device, network, model-invoke, or approval-consuming operations. Such methods are
rejected even if a profile lists them; the configuration validator refuses to save such a profile.

**Mandatory checks that the flag MUST NOT disable:** Origin, TLS/mTLS, authentication, peer
authorization, HTTP method, content type, body-size limit, header syntax and duplicate detection,
JSON parsing, JSON-RPC envelope validation, request-versus-notification classification, method
allowlist, schema/parameter validation, rate limits, replay/dedup, audit logging, and safe error
handling.

**Version-header states.**

| State | Detection | Flag off | Flag on, matching profile |
|---|---|---|---|
| Absent | no header | 400 `-32020` | Allowed only for this notification |
| Supported | exactly `2026-07-28` | Accept | Accept |
| Unsupported | well-formed other version | 400 `-32022` | 400 `-32022` (never treated as absent) |
| Malformed | invalid syntax or internal whitespace | 400 `-32020` | 400 `-32020` |
| Duplicate | repeated header fields | 400 `-32020` | 400 `-32020` |
| Conflicting | duplicates with different values | 400 `-32020` | 400 `-32020` |

Leading/trailing optional whitespace is trimmed per HTTP; the value itself is case-sensitive. A
malformed or unsupported value is **not** absence and never activates the flag.

**Version-source consistency: header versus `_meta` (C7).** Two version sources exist: the HTTP
header `MCP-Protocol-Version` and the JSON body field
`_meta["io.modelcontextprotocol/protocolVersion"]`.

- **Normative (requests).** For `2026-07-28` requests, the header is required on the POST and the
  header value MUST equal the body `_meta` value; a mismatch is `-32020` and an unsupported version is
  `-32022`. A request with no body `_meta` version fails this comparison (`-32020`).
- **Local policy (notifications).** The revision defines no client-to-server notifications over
  Streamable HTTP, so it defines no notification header/body consistency rule. The table below is
  **KyawForge local policy** for the extension profile, not MCP normative behavior.

| Header state | `_meta` version | Flag off | Flag on + matching profile |
|---|---|---|---|
| Absent | Absent | 400 `-32020` | Accept; `version_state = ABSENT_BOTH` |
| Absent | Supported | 400 `-32020` | Accept; `version_state = HEADER_ABSENT_META_SUPPORTED` |
| Absent | Unsupported | 400 `-32022` | 400 `-32022` (body claim is unsupported) |
| Absent | Malformed | 400 `-32020` | 400 `-32020` |
| Supported | Absent | Accept (header governs) | Accept; `version_state = META_ABSENT` |
| Supported | Same value | Accept | Accept; `version_state = MATCH` |
| Supported | Different value | 400 `-32020` | 400 `-32020` (source divergence) |
| Supported | Malformed | 400 `-32020` | 400 `-32020` |
| Unsupported | Any | 400 `-32022` | 400 `-32022` |
| Malformed | Any | 400 `-32020` | 400 `-32020` |
| Duplicate/conflicting | Any | 400 `-32020` | 400 `-32020` |

Rules that follow:
- A body `_meta` value never substitutes for a missing header when the flag is off.
- When both sources are present they must be exactly equal; there is no "newest wins" or coercion.
- Malformed and unsupported values are never treated as absent and never enable the flag.
- Values are compared exactly (case-sensitive, no trimming beyond HTTP optional whitespace around the
  header).
- `version_state` is recorded in the admission record (C8) for audit.

**Deterministic fail-closed pipeline.** Checks run in this order; a failure stops the pipeline and
nothing later runs. Classification never skips an earlier check.

1. TCP/TLS/mTLS handshake, authentication, peer authorization.
2. HTTP method is POST; `Origin` validation.
3. `Content-Type` and body-size limit.
4. Header syntax, duplicates, conflicting values.
5. Version classification and local notification-profile policy.
6. JSON parsing (strict; no trailing data).
7. JSON-RPC envelope validation.
8. Request-versus-notification classification.
9. Notification method allowlist.
10. Parameter schema validation.
11. Rate limit and replay/dedup.
12. **Commit the durable admission/audit record** (fail closed; see below).
13. Dispatch to the notification handler.
14. Record completion or failure in a separate transaction.
15. Return `202` with no body on success (or the mapped error).

Ordering rationale: transport and identity are cheapest and most security-critical, so they run
first; version selection precedes body interpretation because it selects the contract; classification
requires a parsed, validated envelope; allowlisting and schema checks precede any dispatch.

**Durable admission and audit before dispatch (C8).** Admission is not an in-memory decision. After
steps 1–11 pass, one database UoW inserts a `notification_admissions` row and commits **before** the
handler runs. If that commit fails, the request is rejected with `503` and **nothing is dispatched**.

| Field | Meaning |
|---|---|
| `admission_id` | Unique admission identifier. |
| `peer_id`, `profile_id`, `endpoint` | Exact bound identity and route. |
| `method` | Notification method. |
| `version_state` | C7 state (`MATCH`, `META_ABSENT`, `ABSENT_BOTH`, `HEADER_ABSENT_META_SUPPORTED`, …). |
| `body_hash` | SHA-256 of the canonical body; never the raw payload. |
| `dedup_key` | `SHA-256(peer_id ‖ profile_id ‖ endpoint ‖ method ‖ body_hash)` with `0x00` separators. |
| `dedup_active`, `dedup_expires_at` | Active-window flag and expiry (5 min). |
| `state` | `ADMITTED`, `CLAIMED`, `DISPATCHED`, `SUCCEEDED`, `FAILED`, `UNKNOWN`, `RECONCILIATION_REQUIRED`. |
| `effect_idempotency_key` | Immutable 128-bit key generated once at admission, unique, persisted before dispatch, reused unchanged on every permitted retry. |
| `effect_scope` | `(profile_id, endpoint, method)` target/effect contract scope. |
| `retry_contract` | `TARGET_ENFORCED_IDEMPOTENT` or `NO_IDEMPOTENCY`. |
| `claim_token`, `claim_owner`, `claim_epoch`, `claim_lease_expires_at` | Per-attempt ownership: fresh token (never reused across attempts), owner, monotonic fencing epoch, lease deadline (integer Unix epoch ms, §9.1.1 time source). |
| `attempts` | Monotonic attempt counter. |
| `admitted_at`, `dispatch_started_at`, `completed_at` | Timeline. |
| `outcome_reason` | Local reason code only. |

**Canonical body hash and dedup key (C8-B).** The body hash is SHA-256 over the canonical JSON
encoding of the JSON-RPC notification (UTF-8, sorted object keys, no insignificant whitespace, no
`id`). The dedup key is the SHA-256 of the null-separated tuple
`(peer_id, profile_id, endpoint, method, body_hash)`. Scoping is therefore exact per peer, profile,
endpoint, and method; two peers or two profiles never collide.

**Atomic admission with a database-enforced window (C8-B).** The dedup check and the insert are one
transaction; there is no application-level SELECT-then-INSERT.

1. `BEGIN IMMEDIATE` (acquires the write lock up front).
2. Expire any active row for this key whose window ended:
   `UPDATE notification_admissions SET dedup_active=0 WHERE dedup_key=? AND dedup_active=1 AND dedup_expires_at<=now`.
3. Insert the new admission with `dedup_active=1` and `dedup_expires_at=now+5 min`.
4. The schema enforces `CREATE UNIQUE INDEX ux_admission_active_dedup ON notification_admissions(dedup_key) WHERE dedup_active=1`.
5. On `SQLITE_CONSTRAINT` (unique), select the existing active row in the same transaction and return
   its `admission_id` with `202`; **no second dispatch**.
6. Commit.

Concurrent identical requests serialize on the write lock: one inserts, the other hits the unique
index and returns the same `admission_id`. Concurrent different requests have different keys and both
insert. A duplicate arriving while the admission transaction is open waits for the lock and then sees
the active row. `SQLITE_BUSY`/`SQLITE_LOCKED` are retried under the §8.5 policy; when the budget is
exhausted the request returns `503` and nothing is dispatched.

**Window and pruning.** The window is five minutes from `admitted_at`. At expiry the row is
deactivated, so a later request creates a new admission. Pruning deletes only rows with
`dedup_active=0 AND dedup_expires_at < now - 90 days`; it never deletes an active dedup key and
cannot reopen a race.

**Identity and token separation (C8-A).**

| Identifier | Lifetime | Mutability | Purpose |
|---|---|---|---|
| `admission_id` | Admission lifetime | Immutable | Identity of the accepted notification. |
| `effect_idempotency_key` | Admission lifetime | **Immutable** | Stable key for the external effect, reused on every permitted retry. |
| `claim_token` | One claim attempt | Fresh each claim/reclaim; **never reused** | Identifies exactly one owner attempt; never used as the effect key and never repeated across retries. |
| `claim_epoch` | Admission lifetime | Monotonic, +1 per successful claim | Fencing generation for all later writes. |
| `claim_owner` | One claim attempt | Replaced on claim | Worker identity. |
| `claim_lease_expires_at` | One claim attempt | Replaced on claim/renewal | Lease deadline. |

`claim_token` is **never** passed as the idempotency key. The handler receives
`effect_idempotency_key` (where the target supports one) and `claim_epoch` as the fencing generation.
Every retry rotates identity: a new `claim_token` and `claim_epoch+1`, while `admission_id` and
`effect_idempotency_key` stay unchanged (C8-A.4). Reusing a `claim_token` is a defect, not a retry
strategy.

**Effect idempotency key.** Generated once in the admission UoW as a 128-bit CSPRNG value
(base64url), stored with `effect_scope=(profile_id, endpoint, method)`, and protected by
`UNIQUE(effect_idempotency_key)`. It is persisted **before any dispatch** and reused unchanged for
every permitted retry. The target receives it as its idempotency key. If the target cannot enforce
idempotency, the admission records `retry_contract=NO_IDEMPOTENCY`.

**First claim (CAS).**

`UPDATE notification_admissions SET state='CLAIMED', claim_token=:new_token, claim_owner=:owner, claim_epoch=claim_epoch+1, claim_lease_expires_at=:now+:lease_ms, attempts=attempts+1 WHERE admission_id=:id AND state='ADMITTED' AND dispatch_started_at IS NULL AND claim_token IS NULL`

Exactly one row must be affected. Zero rows means it is not eligible or another worker won; the
worker does nothing.

**Reclaim of an expired claim (CAS).**

`UPDATE notification_admissions SET state='CLAIMED', claim_token=:new_token, claim_owner=:owner, claim_epoch=claim_epoch+1, claim_lease_expires_at=:now+:lease_ms, attempts=attempts+1 WHERE admission_id=:id AND state='CLAIMED' AND dispatch_started_at IS NULL AND claim_lease_expires_at<=:now+:guard_ms AND retry_contract='TARGET_ENFORCED_IDEMPOTENT'`

Exactly one row must be affected. This is the missing path in v1.2.1: a `CLAIMED` row whose lease
expired is reclaimable **only** when dispatch never began and the retry contract is target-enforced
idempotent. A second concurrent worker's CAS sees the new future lease and affects zero rows.
Reclaim always rotates identity — a new `claim_token` and `claim_epoch+1` — and never reuses the
previous attempt's token. Each of the claim, reclaim, expiry, gate, renewal, and completion CAS
statements obeys the `:now` rules stated under **Authoritative time source** below.

**Non-retryable expiry (CAS).**

`UPDATE notification_admissions SET state='UNKNOWN', outcome_reason='CLAIM_EXPIRED_NO_IDEMPOTENCY' WHERE admission_id=:id AND state='CLAIMED' AND dispatch_started_at IS NULL AND claim_lease_expires_at<=:now+:guard_ms AND retry_contract='NO_IDEMPOTENCY'`

Exactly one row. No handler is invoked.

**Authoritative time source (`:now`) — C8-A.3.**

Lease expiry is only meaningful against one clock, read at one instant, inside the transaction that
decides. These rules are binding:

1. **Single clock.** The DB worker's wall clock in integer Unix epoch milliseconds (UTC, `Date.now()`
   semantics) is the only time source for lease arithmetic: claim, reclaim, expiry, dispatch gate,
   renewal, and expiry scans. Daemon, CLI, HTTP, and SQLite `CURRENT_TIMESTAMP` /
   `strftime('%s','now')` values MUST NOT be mixed into the same predicate or row. A unit mismatch
   (seconds versus milliseconds) or statement-level rounding can present an expired lease as live.
2. **Read after the lock, once per transaction.** `:now` is read inside the `BEGIN IMMEDIATE` critical
   section, immediately before the CAS statement it governs. A `:now` captured before the write lock
   was acquired is invalid for any predicate: the worker may have spent the whole lease in the
   `SQLITE_BUSY` queue, so a pre-lock value can make an expired lease appear live.
3. **One value, every use.** The same bound `:now` is used by every predicate and timestamp write in
   that transaction (`claim_lease_expires_at = :now + :lease_ms`, `dispatch_started_at = :now`,
   `completed_at = :now`). Re-reading the clock mid-transaction would let two predicates in one
   decision disagree.
4. **Never carried across a retry.** Each `SQLITE_BUSY`/`SQLITE_LOCKED` retry is a new transaction:
   re-run `BEGIN IMMEDIATE`, re-read `:now`, re-evaluate every predicate. A retry that reuses an
   earlier `:now` is a defect.
5. **Integer comparison, strict boundary.** `claim_lease_expires_at` stores epoch milliseconds. A
   lease is **live** iff `claim_lease_expires_at > :now + :guard_ms`; it is **expired** iff
   `claim_lease_expires_at <= :now + :guard_ms`. Equality counts as expired (fail closed).
6. **Guard.** `:guard_ms` is `claim_lease_guard_ms` (default 250 ms; permitted range 0 …
   `lease_ms/4`). It requires the lease to stay live past the decision instant so ordinary
   in-transaction latency cannot turn a just-expired lease into an accepted dispatch.
7. **Stated residual window.** Wall time still advances between the `:now` read and `COMMIT`. The
   guard bounds that window; it does not eliminate it. This document does not claim an expired lease
   can never be dispatched in the physical sense. It claims that the gate cannot pass unless the whole
   read-to-commit interval exceeds the guard, and that a pre-lock timestamp is never used.
8. **Wall-clock regression is fail-closed.** Lease columns store absolute wall-clock epoch milliseconds,
   so a **backward** step of `:now` makes a fixed `claim_lease_expires_at` appear **farther in the
   future**, i.e. the lease can look live **longer** than intended. That is a safety hazard, not a safe
   direction; it never makes a lease expire sooner. Detection and handling: a DB-wide high-water value
   `now_high_water` is persisted with the authoritative admission/audit write; the DB worker compares
   each new `:now` against it and also compares wall-clock deltas against monotonic deltas between
   consecutive samples. Detection is **limited and must not be overstated** (§9.1.4 C1–C3): rollback below
   the last committed `:now` is detectable (C2), and a within-run backward step is detectable by the
   Δwall/Δmonotonic comparison (C1); a rollback to a value **at or above** the persisted high-water after an
   idle window is **not** detectable from persisted state (C3). Where a regression is detected, **no gate CAS
   is attempted** for any admission; attempts affect zero rows with cause `CLOCK_UNSAFE` and are never retried
   as transient. Because C3 cannot be detected, lease safety does not rely on cross-restart clock continuity:
   the run-scoped rule in §9.1.4 invalidates every pre-restart claim and rebaselines before any claim or gate
   CAS. Completion, which uses the token/epoch and not time, is unaffected; reclaims become later (a liveness
   cost, not an authorization extension). A monotonic process clock is **never** compared with persisted
   wall-clock lease timestamps: it is per-process, resets across restarts, and has no sound mapping to stored
   epochs; it is used only to measure durations inside one process.

**Lease-guard selection and measurement (R-26 / TBD-32 — OPEN, PM decision §23.1).** The guard bounds
exactly one interval: **from the `:now` sample to the durable commit** (`P − S`, §15.6). Because `:now`
is sampled only after `BEGIN IMMEDIATE` succeeds, the lock wait (`S0 → L`) is **not** part of the
guarded interval; a long wait simply reduces the remaining lease visible at `S` and the CAS decides
there, which is safe. The guard does not change the clock source, the predicate shape, or the boundary
rule. Its **value is not validated**: the 250 ms figure in §21 is an **unvalidated candidate default**,
not a measured constant. Candidate derivations are (M1) measured `max`/`p99.9` of `t_guard = P − S` per
platform plus a safety margin, (M2) a static fraction of the lease (`lease_ms/8`), and (M3) a bounded
adaptive estimate. None is selected here. Rules that hold regardless of the chosen value:
`0 ≤ claim_lease_guard_ms ≤ lease_ms/4`; `>` is live and `<=` is expired (a lease with exactly `guard`
remaining fails closed); an out-of-range configuration is rejected (`KF_ERR_MCP_CONFIG`) with no silent
clamp; a platform without an accepted profile uses the static fallback and is reported `UNVERIFIED` by
`doctor`; a measured profile needing a guard above the cap makes dispatch fail closed rather than
silently raising the guard. Wall-clock regression is **fail-closed** (time-source rule 8): a smaller `:now` makes a fixed expiry
appear later, so no gate CAS is attempted while the clock is unsafe. The measurement protocol is §15.6.
**TBD-32 stays OPEN** until measurements exist and the PM ratifies a profile.

**Dispatch gate (CAS) — corrected (C8-A.3).**

The gate is the last database decision before a handler may run. It requires a live lease at that
decision in addition to the ownership identity:

```sql
BEGIN IMMEDIATE;                    -- write lock acquired before any timestamp is read
-- :now := kf_now_ms()             -- read here, after the lock, exactly once
UPDATE notification_admissions
   SET state = 'DISPATCHED',
       dispatch_started_at = :now
 WHERE admission_id = :id
   AND state = 'CLAIMED'
   AND claim_token = :token
   AND claim_epoch = :epoch
   AND dispatch_started_at IS NULL
   AND claim_lease_expires_at > :now + :guard_ms;  -- lease must still be live
-- rows := sqlite3_changes()       -- MUST be exactly 1
COMMIT;                             -- the handler runs only after this commit succeeds
```

| `rows` | Meaning | Required behaviour |
|---|---|---|
| `1` | This attempt owns a live claim and has not dispatched | Commit. The commit **authorizes at most one handler invocation attempt** for this admission/claim epoch; the worker may then begin one attempt with the immutable `effect_idempotency_key`. It does not guarantee that an attempt begins, and it never authorizes a second attempt (C9) |
| `0` | Claim lost, already dispatched, or **lease expired** at the decision | **No handler invocation, no external effect, no state change.** The worker records `KF_ERR_CLAIM_LEASE_EXPIRED` in its own log, treats itself as stale/expired, and stops: no retry of this claim, no renewal, no completion write |

**Restore precondition (R-32).** Before the CAS, the same transaction asserts `kf_runtime.restore_state='NORMAL'`
and that the admission is not quarantined; if not, it rolls back, the CAS affects zero rows, and no handler runs
(§9.1.5). This asserts a state; it adds no counter and changes no C9.3 value.
| `> 1` | Impossible (`admission_id` is the primary key) | `KF_ERR_ADMISSION_STATE` (fatal); fail closed, no dispatch |

Zero rows is therefore a **terminal local outcome for that attempt**, not a transient error. It never
degrades to "dispatch anyway" and it never retries the same claim.

**Invocation attempts versus gate commits (C9).** The durable gate authorizes; it does not execute.

| Rule | Binding statement |
|---|---|
| A | A successful gate commit authorizes **at most one** handler invocation attempt for that admission and `claim_epoch`. It does **not** guarantee that an attempt occurs. |
| B | After a successful commit the worker MAY begin one invocation attempt. It MUST NOT begin a second attempt for that admission/`claim_epoch`. |
| C | A crash after the commit and before the call begins leaves the row `DISPATCHED`; the invocation count is **zero**. Recovery moves it to `UNKNOWN`; there is no automatic retry. |
| D | A crash during the handler, or after the external effect but before the durable completion, leaves the outcome `UNKNOWN` with **one** attempt. No automatic retry. Reconcile using target observability and the immutable `effect_idempotency_key`. No exactly-once external effect is promised. |
| E | Three quantities are counted separately and are never equated: **gate commits**, **handler invocation attempts begun**, and **externally completed effects** (whose outcome may be unknown). All three are **per-worker, per-admission, per-`claim_epoch` deltas** (C9.3), never lifetime totals, and claims/reclaims/renewals/scans are counted elsewhere. |
| F | Ordering is unchanged: durable `DISPATCHED` commit → invocation outside any transaction → durable completion. No retry after `DISPATCHED`; uncertain outcomes are `UNKNOWN` and reconciled. |
| G | The guarantee is **at-most-once handler invocation attempt**. The specification does not imply at-least-once delivery, guaranteed execution, exactly-once processing, or exactly-once external effects. |
| H | A gate commit is **not** proof that an invocation began, and an invocation attempt is **not** proof that an external effect occurred. Only a durable terminal record plus target observation can establish an effect. |

| Quantity | Definition | Bound | Failure reading |
|---|---|---|---|
| `gate_commits` | Successful `CLAIMED → DISPATCHED` CAS commits by one worker for one admission/`claim_epoch` | ≤ 1 per admission/`claim_epoch` | 0 means no authorization; never inferred from anything else |
| `invocation_attempts` | Handler calls actually begun by that worker for that admission/`claim_epoch` | ≤ 1 per admission/`claim_epoch`; may be 0 after a crash | 0 with `DISPATCHED`/`UNKNOWN` is a valid, non-error outcome |
| `external_effects` | Effects the target actually completed for the admission (no worker scope) | No database bound | `UNKNOWN` unless the target can prove or disprove the effect |

**Counter glossary and invariants (C9.3).** Every counter value in this section, in the crash-window
table, and in every vector is a **per-worker, per-admission, per-`claim_epoch` delta**. It is never a
lifetime total and never includes another worker's activity.

| Counter | Increments iff | Never increments for |
|---|---|---|
| `gate_commits(w, a, e)` | worker `w`'s durable `CLAIMED → DISPATCHED` CAS on admission `a`/epoch `e` affects exactly one row | a claim, a reclaim, a lease renewal, an expiry CAS, a recovery scan, a stale worker wake-up, or any zero-row/failed CAS |
| `invocation_attempts(w, a, e)` | worker `w`'s handler call on `a`/`e` actually begins | a gate commit alone, a planned call that never started, a completion write, another worker's call |
| `external_effects(a)` | the target completes an effect for `a` | anything the target cannot prove; value is `UNKNOWN` |

Normative equations:

1. `invocation_attempts(w, a, e) ≤ gate_commits(w, a, e) ≤ 1` for every worker, admission, and epoch.
2. `gate_commits = 1` does **not** imply `invocation_attempts = 1`. The pair `1 → 0` is a valid outcome
   when the process dies after the commit and before the call begins.
3. A failed gate, a zero-row gate, or no gate attempt yields `0 → 0`, and no handler runs.
4. `claims`, `reclaims`, `renewals`, `expiry_transitions`, and `recovery_scans` are separate counters.
   They are never added to `gate_commits` and never imply an invocation.
5. Two workers on one admission occupy **separate rows and separate counters**. A replacement worker's
   `1 → 1` is never merged into a stale worker's `0 → 0`.
6. Because gate commits are mutually exclusive per admission (§9.1.1), `Σ_w gate_commits(w, a, ·) ≤ 1`,
   so a summed invocation count for one admission never exceeds 1.

The crash-window table and vectors V89–V134 use exactly these definitions.

**What enforces "no second invocation".** Two mechanisms, neither of which is an atomic
database-to-process guarantee:

1. **Durable state.** No path returns `DISPATCHED` to `CLAIMED`. Recovery only moves an expired
   `DISPATCHED` row to `UNKNOWN`; it never requeues it. Repeated scans and concurrent recovery workers
   therefore cannot re-invoke, because a re-invocation would require a fresh claim and the gate can
   never match a `DISPATCHED` row.
2. **Process-local control flow.** The worker that committed the gate makes at most one call, in one
   linear code path, and stops when that call returns or the process dies.

**Stated limitation.** A database cannot atomically guarantee that a handler call happens across a
process crash: the commit and the call are not one atomic step. This design deliberately prefers a
possible **zero invocation with `UNKNOWN`** over the risk of a duplicate effect. A zero-invocation
outcome is reconciled, not silently recorded as success.

**Dispatch races (C8-A.3).** SQLite admits one writer, and the gate, reclaim, expiry, and renewal all
target the same row, so they serialize:

| # | Race | Winner | Stale worker / loser |
|---|---|---|---|
| RACE-1 | Stale worker **attempts** the dispatch-gate CAS **after** its lease expired, **before** any reclaim | The live-lease predicate rejects it: **zero rows affected, no gate commit** | No handler invocation, no effect, no state change; the row stays expired `CLAIMED` for the recovery scanner |
| RACE-2 | Recovery reclaim commits **concurrently** with the stale worker's gate **attempt** | Exactly one commits. Reclaim first → the attempted gate CAS fails on token/epoch (**zero rows, no gate commit**). Gate first (lease still live) → reclaim's `dispatch_started_at IS NULL` fails (`0` rows) | The loser dispatches nothing; the recovery worker must not dispatch on a zero-row reclaim |
| RACE-3 | Stale worker resumes **after** a new `claim_token`/`claim_epoch` is committed | The new owner | The attempted gate CAS matches no row (**zero rows, no gate commit**); every later write under the stale token or epoch also affects `0` rows |
| RACE-4 | Lease expires **while the gate waits** for the write lock (`BEGIN IMMEDIATE`, `SQLITE_BUSY`) | Whichever transaction runs with a freshly read `:now` | The retry re-reads `:now` after the lock; a lease that expired during the wait fails the predicate (`0` rows) even though a pre-lock timestamp would have shown it live |
| RACE-5 | Owner renews **concurrently** with its own gate | Serialized on the row | Renewal first → the gate sees the extended deadline and may pass. Gate first → renewal finds `state='CLAIMED'` in no row (`0` rows), which is expected, not lease loss |

**Mutual exclusion of gate and reclaim (proof obligation).** The gate requires
`dispatch_started_at IS NULL` and sets it non-NULL in the same statement. Reclaim requires
`dispatch_started_at IS NULL` **and** an expired lease (`claim_lease_expires_at <= :now + :guard_ms`).
Writers serialize on the row, so:

- Gate commits first → `dispatch_started_at` is non-NULL and `state='DISPATCHED'`; reclaim affects `0`
  rows.
- Reclaim commits first → it replaces `claim_token` **and** increments `claim_epoch`; the gate's
  token/epoch predicates affect `0` rows.

Either order has exactly one winner. Therefore **at most one gate commit — and at most one handler
invocation attempt — exists per admission per claim epoch**. A handler MUST NOT be invoked without a
successful gate commit by the same worker, and the gate-commit count is never used as the invocation
count or as evidence of an external effect (C9).

**Lease renewal versus the gate (C8-A.3).**

`UPDATE notification_admissions SET claim_lease_expires_at=:now+:lease_ms WHERE admission_id=:id AND state='CLAIMED' AND claim_token=:token AND claim_epoch=:epoch AND claim_lease_expires_at>:now+:guard_ms`

1. One row: the same live owner extended its lease; a later gate may pass.
2. Zero rows by `state`, token, or epoch: ownership was lost; the worker stops.
3. Zero rows because the lease had already expired means **renewal cannot revive it**. The only
   continuation is the reclaim CAS — new `claim_token`, `claim_epoch+1`, new lease — still under the
   same immutable `effect_idempotency_key`. Renewal is never a substitute for a claim.
4. Renewal after the gate committed affects `0` rows because `state` is `DISPATCHED`. That is
   expected: the worker stops renewing and does **not** treat it as lease loss, since the dispatch
   decision is already durable.
5. The lease gates only pre-effect decisions (claim, reclaim, expiry, gate, renewal). It never gates
   completion: an effect that has started must stay recordable after its lease expires, so completion
   requires only the current `claim_token` and `claim_epoch`.

**Completion (fenced, separate transaction).**

`UPDATE notification_admissions SET state='SUCCEEDED'|'FAILED', completed_at=:now WHERE admission_id=:id AND state='DISPATCHED' AND claim_token=:token AND claim_epoch=:epoch`

One row required; zero means the completion commit lost ownership and the outcome is `UNKNOWN` for
reconciliation, never silently overwritten.

**No retry after `DISPATCHED` (C8-A.3).** Once the gate commits, the row is `DISPATCHED` permanently;
no path returns it to `CLAIMED`. `DISPATCHED` rows are never automatically retried; a crash or timeout
after the gate yields `UNKNOWN` and reconciliation. A permitted retry (an expired `CLAIMED` row under
`TARGET_ENFORCED_IDEMPOTENT`) still requires the target to enforce idempotency on the immutable
`effect_idempotency_key` and to expose observability for reconciliation. No exactly-once external
effect is promised.

**Transaction strategy.** Claim, reclaim, expiry, dispatch gate, renewal, and completion each run in
`BEGIN IMMEDIATE` with the predicates above. Every attempt re-acquires the lock and re-reads `:now`
after acquisition; a timestamp captured before the lock, or carried across a retry, is invalid.
`SQLITE_BUSY`/`SQLITE_LOCKED` are retried under §8.5 (bounded attempts); exhaustion returns
`503`/backoff and **nothing is dispatched**. SQLite serializes writers, so two recovery workers cannot
both affect a row; the loser sees zero rows and, at the dispatch gate, must treat itself as stale.

**Recovery startup algorithm.** On boot, before any claim attempt or gate CAS, the run-scoped startup
transaction of §9.1.4 runs: invalidate every pre-restart claim, mark `DISPATCHED` rows `UNKNOWN`, then
rebaseline `now_high_water`. Only after it commits does one scanner process, in order:
1. `ADMITTED` rows: attempt first claim.
2. `CLAIMED` rows with `dispatch_started_at IS NULL` and expired lease: reclaim if
   `TARGET_ENFORCED_IDEMPOTENT`; otherwise CAS to `UNKNOWN`.
3. `DISPATCHED` rows with expired lease: CAS to `UNKNOWN` (no retry, **no re-invocation**; recovery
   never requeues `DISPATCHED`, so repeated or concurrent scans cannot produce a second attempt).
4. `UNKNOWN` rows: leave for reconciliation.
5. Never modify `SUCCEEDED`, `FAILED`, or `RECONCILIATION_REQUIRED`.
Each row is scanned in its own `BEGIN IMMEDIATE` transaction with a freshly read `:now`; the scanner
re-checks `dispatch_started_at IS NULL` inside that transaction and never dispatches an expired
`CLAIMED` row without a successful reclaim CAS.

**Commit ordering.** claim/reclaim commit → `DISPATCHED` commit → handler invocation attempt →
completion commit. The handler never runs inside a database transaction, and the invocation attempt
may never begin at all if the process dies after the `DISPATCHED` commit (C9); that case is `UNKNOWN`,
not a retry.

**Crash windows (C8-A).**

| # | Scenario | Subject (worker, epoch) | Durable state after the event | Retry? | Gate commits → invocation attempts (per subject) | Required action |
|---|---|---|---|---|---|---|
| 1 | Before any claim | none | `ADMITTED`, no claim | Yes | 0 → 0 | Any worker may claim; one wins |
| 2 | **A.** Claim commit, crash before the gate | W1, E1 | `CLAIMED`, lease live | No until expiry **or the next DB-worker start**, whichever is first (§9.1.4) | **0 → 0** | No handler. The claim is not a gate commit; expiry or startup invalidation decides row 3 |
| 3 | **B.** Lease expires **or the process restarts**, reclaim succeeds | W1, E1 (original) | row reclaimed to W2/E2 | — | **0 → 0** | W1 stops. The reclaim is a *reclaim* counter event, never a `DISPATCHED` gate commit; at startup the rule is unconditional (§9.1.4) |
| 4 | **B.** Replacement worker gates and begins the call | W2, E2 | `DISPATCHED` (W2) | No | **1 → 1** | Counted only on W2's row; a pre-call crash gives W2 `1 → 0` (row 8) |
| 5 | **C.** Old worker wakes after replacement claim and **attempts** the dispatch-gate CAS | W1, E1 (stale) | owned by W2; the attempt is rejected | No | **0 → 0** | **Zero rows affected, no gate commit, no handler invocation**; every stale write also affects 0 rows |
| 6 | **C.** Replacement worker gates and begins the call | W2, E2 | `DISPATCHED` (W2) | No | **1 → 1** | Separate row; never merged into W1's `0 → 0` |
| 7 | **D.** Normal path: gate commit, call begins | W1, E1 | `DISPATCHED` | No | **1 → 1** | Completion recorded |
| 8 | **E.** Crash after gate commit, before the call begins | W1, E1 | `DISPATCHED` → `UNKNOWN` | **No** | **1 → 0** | Zero invocation attempts; reconcile; no retry |
| 9 | **F.** Crash during handler or completion commit failure | W1, E1 | `DISPATCHED` → `UNKNOWN` | **No** | **1 → 1** | Effect outcome may be unknown; reconcile; no retry |
| 10 | **G.** Attempted gate CAS affects zero rows (expired lease, wrong token/epoch, already `DISPATCHED`) | W1, E1 | unchanged | No | **0 → 0** | No handler invocation, no gate commit; the worker treats itself as stale and stops |
| 11 | Gate waits for the write lock; lease expires before the CAS | W1, E1 | unchanged, expired `CLAIMED` | Reclaim path only | **0 → 0** | `:now` re-read after `BEGIN IMMEDIATE`; gate affects 0 rows |
| 12 | Renewal attempted after expiry | W1, E1 | unchanged, expired | Reclaim only | **0 → 0** | Renewal affects 0 rows and never revives |
| 13 | `SQLITE_BUSY`/commit failure | W1, E1 | no row change | Yes (bounded) | **0 → 0** | 503/backoff; fail closed |
| 14 | Two recovery workers race for one expired claim | W2 vs W3 | one reclaim winner | — | **0 → 0** (both) | The winner still needs its own gate; see rows 4/6 |

**Lease, fencing, and limits.** Lease defaults to 30 s. `claim_epoch` increases on every successful
claim or reclaim; all later writes require the current token **and** epoch. In addition, the dispatch
gate requires a **live lease** (`claim_lease_expires_at > :now + :guard_ms`), so a claim whose lease
expired before the gate can never dispatch from that attempt — the stale worker gets zero rows and
stops. A stale worker cannot commit database state, but a stale worker that has already begun an
external call can still produce a duplicate effect; the design does **not** claim that database
fencing stops a running external worker, and it does **not** promise exactly-once execution.

**Idempotent versus non-idempotent recovery.** Automatic reclaim is allowed only when the target
enforces idempotency via `effect_idempotency_key` and provides observability/reconciliation.
Otherwise an expired `CLAIMED` row becomes `UNKNOWN` and requires manual reconciliation or a new
human-approved action. `DISPATCHED` and `UNKNOWN` are never automatically retried.

**State machine.** `ADMITTED → CLAIMED → DISPATCHED → SUCCEEDED | FAILED | UNKNOWN`;
`CLAIMED` with an expired lease is **reclaimable** only under the idempotent retry contract;
`DISPATCHED` and `UNKNOWN` are **not retryable**; `UNKNOWN → RECONCILIATION_REQUIRED` or a reconciled
terminal state. `SUCCEEDED`, `FAILED`, and `RECONCILIATION_REQUIRED` are immutable. `DISPATCHED` means
"authorized to attempt once", not "invoked" and not "effect performed" (C9): a `DISPATCHED` row with no
completion becomes `UNKNOWN` with zero or one attempts, and both are reconciled rather than retried.

**Audit content.** Records store identifiers, method, version state, body hash, decision, reason code,
claim metadata, and timestamps. They MUST NOT store raw params, message bodies, tokens, peer
certificates, or secrets. Admission rows are retained 90 days.

**Errors and responses.**

| Condition | HTTP | JSON-RPC | Local reason code (audit only) |
|---|---|---|---|
| Peer not allowlisted | 403 | none (no internal detail) | `PEER_NOT_ALLOWLISTED` |
| No profile / notifications disabled | 400 | `-32600` | `NOTIFICATION_PROFILE_DISABLED` |
| Malformed JSON | 400 | `-32700` | `JSON_PARSE` |
| Invalid envelope / `id` present | 400 | `-32600` | `ENVELOPE_OR_REQUEST_ID` |
| Method not allowlisted | 400 | `-32601` | `METHOD_NOT_ALLOWED` |
| Privileged method | 403 | none | `PRIVILEGED_METHOD` |
| Invalid params | 400 | `-32602` | `PARAMS` |
| Version malformed/duplicate | 400 | `-32020` | `VERSION_HEADER` |
| Version unsupported | 400 | `-32022` | `VERSION_UNSUPPORTED` |
| Body too large / wrong type | 413 / 415 | none | `BODY_LIMIT` / `CONTENT_TYPE` |
| Rate limited | 429 | none | `RATE_LIMIT` |
| Accepted | 202 | none (no body) | `ACCEPTED` |
| Admission/audit store unavailable | 503 | none | `ADMISSION_AUDIT_FAILED` |
| Handler failed after admission | 500 | none | `HANDLER_FAILED` |
| Duplicate within dedup window | 202 | none (references existing admission) | `DUPLICATE_DEDUPED` |
| Header/body version mismatch | 400 | `-32020` | `VERSION_SOURCE_MISMATCH` |
| Body `_meta` version malformed | 400 | `-32020` | `VERSION_META_MALFORMED` |

External messages are generic and never include peer internals, tokens, or stack traces. The audit
record includes `peer_id`, `profile_id`, `endpoint`, `method`, `version_state`, `decision`,
`reason_code`, a body hash, and a timestamp.

**C6 notification vectors (planned).**

| Vector | Input | Expected |
|---|---|---|
| V23 | Flag off; notification; version absent | 400 `-32020` |
| V24 | Flag on; matching profile; version absent; all else valid | 202, no body |
| V25 | Flag on; peer not allowlisted | 403, no internal detail |
| V26 | Flag on; endpoint outside profile | 403 |
| V27 | Flag on; profile expired | 403 |
| V28 | Flag on; profile revoked | 403 |
| V29 | Supported version present | Accepted regardless of flag |
| V30 | Flag on; unsupported version | 400 `-32022` |
| V31 | Flag on; malformed version | 400 `-32020` |
| V32 | Duplicate version headers | 400 `-32020` |
| V33 | Conflicting duplicate versions | 400 `-32020` |
| V34 | Malformed JSON | 400 `-32700` |
| V35 | Request with `id` on notification path | 400 `-32600` |
| V36 | Missing `method` | 400 `-32600` |
| V37 | Wrong `jsonrpc` value | 400 `-32600` |
| V38 | Method not in profile allowlist | 400 `-32601` |
| V39 | Invalid params | 400 `-32602` |
| V40 | Privileged method attempt | 403 |
| V41 | Bad `Origin` | 403 |
| V42 | Wrong `Content-Type` | 415 |
| V43 | Oversized body | 413 |
| V44 | Rate limit exceeded | 429 |
| V45 | Replayed notification | 202 without re-dispatch (dedup window) |
| V46 | Unauthenticated peer | 401 |
| V47 | Valid notification, all invariants satisfied | 202, no body, audit row |

**C7/C8 vectors (planned).**

| Vector | Input | Expected |
|---|---|---|
| V48 | Flag off; header absent; `_meta` absent | 400 `-32020` |
| V49 | Flag on; profile; header absent; `_meta` absent | 202; `ABSENT_BOTH` |
| V50 | Flag on; header absent; `_meta` supported | 202; `HEADER_ABSENT_META_SUPPORTED` |
| V51 | Flag on; header absent; `_meta` unsupported | 400 `-32022` |
| V52 | Flag on; header absent; `_meta` malformed | 400 `-32020` |
| V53 | Header supported; `_meta` absent | 202; `META_ABSENT` |
| V54 | Header supported; `_meta` equal | 202; `MATCH` |
| V55 | Header supported; `_meta` different | 400 `-32020` |
| V56 | Header supported; `_meta` malformed | 400 `-32020` |
| V57 | Header unsupported; `_meta` any | 400 `-32022` |
| V58 | Header malformed; `_meta` any | 400 `-32020` |
| V59 | Duplicate/conflicting version headers | 400 `-32020` |
| V60 | Request (not notification) with header/`_meta` mismatch | 400 `-32020` (normative) |
| V61 | Admission DB commit fails | 503; no dispatch; no row |
| V62 | Crash after admission before dispatch | Re-dispatch at most once if idempotent; else `UNKNOWN` |
| V63 | Crash during dispatch | `UNKNOWN`; no auto retry |
| V64 | Crash after handler success before completion commit | `UNKNOWN`; reconciliation |
| V65 | Handler returns failure | `FAILED`; no auto retry |
| V66 | Duplicate within dedup window | 202; same `admission_id`; no dispatch |
| V67 | Duplicate after dedup window | New admission; dispatch |
| V68 | Audit record inspected | No params/body/tokens; body hash only |
| V69 | Admission retention check | Row present for 90 days |
| V70 | Privileged method with valid admission path | 403 before admission |

**C8-A/C8-B vectors (planned).**

| Vector | Input | Expected DB state / dispatch | Response |
|---|---|---|---|
| V83 | Two concurrent identical notifications | One admission, one dispatch, one handler call | Both 202, same `admission_id` |
| V84 | Two concurrent different notifications | Two admissions, two dispatches | Both 202, different IDs |
| V85 | Duplicate arrives during admission transaction | One admission; loser waits then sees active row | 202, same ID; one dispatch |
| V86 | Duplicate just before 5 min / just after | Before: duplicate; after: new admission | 202 same / 202 new |
| V87 | Two boot recovery workers claim one `ADMITTED` row | One `CLAIMED` winner, one zero-row loser | One dispatch |
| V88 | Crash after claim, before `DISPATCHED` commit | Lease expires; new epoch claims; stale CAS affects 0 rows | One dispatch; stale worker must not invoke |
| V89 | Crash after `DISPATCHED`, before handler | `DISPATCHED` with `dispatch_started_at` set; `1 → 0` for the crashed worker | `UNKNOWN`; no auto retry; reconcile |
| V90 | Crash during handler | `DISPATCHED`; `1 → 1` for that worker | `UNKNOWN`; no auto retry |
| V91 | Handler success, completion commit fails | `DISPATCHED` with stale epoch; `1 → 1` | `UNKNOWN` → reconciliation |
| V92 | Stale lease holder attempts a fenced write | CAS affects 0 rows | Rejected; no state change |
| V93 | Idempotent, observable handler recovery | `CLAIMED` expired; reclaim commits a **new** `claim_token` and `claim_epoch+1`; `effect_idempotency_key` unchanged; one gate commit by the new owner | At most one effect if the target honors the key; terminal recorded |
| V94 | Non-idempotent handler recovery | `CLAIMED` expired | `UNKNOWN`; manual reconciliation |
| V95 | `SQLITE_BUSY` at admission beyond retry budget | No admission row | 503; no dispatch |
| V96 | Admission commit failure | No row, no dispatch | 503 |

**C8-A corrected vectors (planned).**

| Vector | Input | Expected DB state / dispatch | Response |
|---|---|---|---|
| V97 | Expired `CLAIMED`, idempotent contract | One reclaim; epoch+1; new token; same `effect_idempotency_key`; 1 gate commit | 202 on admission; at most one handler attempt |
| V98 | Unexpired `CLAIMED` | CAS affects 0 rows; no dispatch | No handler |
| V99 | Two concurrent recovery workers | Exactly one reclaim CAS wins; loser 0 rows | Loser `0 → 0`; the winner's gate is a later, separate event |
| V100 | Stale worker after epoch/token replacement | The attempted `DISPATCHED` CAS affects **zero rows** (no gate commit); must not invoke | Stale worker `0 → 0`; the current owner's counts are on its own row |
| V101 | Retry after reclaim | `claim_token` changes; `effect_idempotency_key` identical | 1 effect if target honors key |
| V102 | Target-enforced idempotent retry | Same effect key; target rejects duplicate | 1 external effect |
| V103 | Target without idempotency, claim expired | `CLAIMED` → `UNKNOWN`; no retry | Reconciliation required |
| V104 | Crash after `DISPATCHED` | `UNKNOWN`; no auto retry | Reconciliation |
| V105 | Completion commit fails | `UNKNOWN`; no overwrite | Reconciliation |
| V106 | `SQLITE_BUSY` beyond retry budget | No state change; `0 → 0` | 503 |
| V107 | Admission or claim commit failure | No row change; `0 → 0` | 503 |
| V108 | Lease renewal by owner vs stale holder | Owner 1 row; stale 0 rows | Owner continues; stale stops |
| V109 | Effect key persisted before dispatch | Key present and unique; duplicate key impossible | — |
| V110 | Terminal immutability | `SUCCEEDED`/`FAILED`/`RECONCILIATION_REQUIRED` unchanged | — |

**C8-A.3/C8-A.4 corrected vectors (planned).**

| Vector | Input | Expected DB state / dispatch | Response |
|---|---|---|---|
| V111 | Stale worker **attempts** the dispatch-gate CAS after its lease expired, before any reclaim | The CAS affects **zero rows**: no gate commit, no state change, `KF_ERR_CLAIM_LEASE_EXPIRED`, row stays expired `CLAIMED` | No handler invocation; counters `0 → 0` |
| V112 | Recovery reclaim races the stale worker's gate **attempt** | Exactly one CAS wins: reclaim first → the attempted gate CAS affects **zero rows (no gate commit)**; gate first → reclaim affects 0 rows | Stale worker `0 → 0`; at most one gate commit by the winner, counted on the winner's row |
| V113 | Stale worker resumes after a new `claim_token`/`claim_epoch` committed | The attempted gate CAS affects **zero rows** on token/epoch (no gate commit); no renewal; no completion | Stale worker `0 → 0`; the new owner's counts appear on its own row |
| V114 | Lease expires while the gate waits for `BEGIN IMMEDIATE`/`SQLITE_BUSY` | Retry re-reads `:now` after the lock; gate 0 rows | No handler; `0 → 0` |
| V115 | Renewal attempted after the lease expired | Renewal 0 rows; lease not extended; no revival | No handler; reclaim path only |
| V116 | Stale owner attempts renewal | Renewal 0 rows on token/epoch | Owner stops; no extension |
| V117 | Permitted retry after reclaim | New `claim_token`, `claim_epoch+1`, same `effect_idempotency_key`, immutable `admission_id` | New owner may reach `1 → 1`; effect known only if the target honors the key |
| V118 | Renewal after the gate committed | `state='DISPATCHED'`; renewal 0 rows; not lease loss; completion still possible with token+epoch | One attempt at most; no re-invocation |
| V119 | `NO_IDEMPOTENCY` contract, lease expired at the gate | The attempted gate CAS affects **zero rows** (no gate commit, `0 → 0`); the non-retryable expiry CAS moves the row to `UNKNOWN` | No handler; reconciliation |
| V120 | Same owner attempts a second gate for the same admission | `state='DISPATCHED'`; gate 0 rows | No second handler attempt |

**C9 invocation-count vectors (planned).**

| Vector | Input | Expected counts / DB state | Response |
|---|---|---|---|
| V121 | Normal path only (no crash): gate commit succeeds; the worker begins the handler call once | 1 gate commit, 1 invocation attempt | Normal path only; completion recorded. Not a guarantee that an attempt always occurs |
| V122 | Crash after the gate commit, before the call begins | 1 gate commit, **0** invocation attempts; `DISPATCHED` → `UNKNOWN` | No retry; reconcile |
| V123 | Crash during the handler | 1 gate commit, 1 attempt; outcome `UNKNOWN` | No retry; reconcile with the effect key |
| V124 | Handler succeeds, completion commit fails | 1 gate commit, 1 attempt; `UNKNOWN` | Reconcile; never overwritten |
| V125 | Worker restart finds `DISPATCHED` | 1 gate commit, 0 new attempts | No re-invocation; `UNKNOWN` |
| V126 | Repeated scans or concurrent recovery workers on `DISPATCHED` | 1 gate commit, 0 new attempts | No second invocation; CAS cannot match |
| V127 | Counting audit of a crash case | `gate_commits=1`, `invocation_attempts∈{0,1}`, `external_effects=UNKNOWN` | No equality between the three counters is asserted |

**C9.3 counter-semantics vectors (planned).**

| Vector | Scenario | Per-subject counters | Response / evidence |
|---|---|---|---|
| V128 | **A.** Claim commit, then crash before the gate | W1: `0 → 0`; state `CLAIMED` | No handler; claim counted as a claim, not as a gate commit |
| V129 | **B.** Reclaim succeeds after W1's lease expired | W1: `0 → 0`; reclaim recorded on the reclaim counter | No handler on W1; reclaim never raises `gate_commits` |
| V130 | **B/C.** Replacement worker gates and begins the call | W2: `1 → 1`; W1 stays `0 → 0` | Counts appear only on W2's row |
| V131 | **C.** Stale W1 wakes and **attempts** the dispatch-gate CAS | W1: `0 → 0`; **zero rows affected; no gate commit** | No handler invocation; W2's counters unchanged |
| V132 | **G.** Gate CAS zero rows (expired lease, wrong token, wrong epoch, already `DISPATCHED`) | W1: `0 → 0` | No handler; worker stale |
| V133 | Two recovery workers race for one expired claim | W2 and W3: `0 → 0`; one reclaim winner | Winner's gate is a later, separate event |
| V134 | Equation audit over A–G | `invocation_attempts ≤ gate_commits ≤ 1`; `1 → 0` and `0 → 0` both present; `Σ_w gate_commits ≤ 1` per admission | No equality between gate commits and invocations is assumed anywhere |
| V135 | DB-worker start with a live claim from the previous run | The startup transaction invalidates `CLAIMED` (reclaim if `TARGET_ENFORCED_IDEMPOTENT`, else `UNKNOWN`) and moves `DISPATCHED` → `UNKNOWN`, then rebaselines; no claim or gate CAS runs before it commits | No pre-restart lease can be used after a restart |
| V136 | Idle-window rollback above the persisted high-water (10:00 → 10:05 idle → 10:03, restart) | `10:03 ≥ 10:00` passes, so the rollback is **not detected**; the affected lease was already invalidated by V135, so it cannot be dispatched | Documented undetectable case; neutralised only by the run-scoped rule |
| V137 | Backup 10:00 with A `ADMITTED`; 10:05 A dispatched and its effect completes, B admitted and dispatched; 10:08 restore the 10:00 snapshot | Startup cannot prove freshness → `RESTORE_QUARANTINE`; A is **not** re-dispatched; no admission for B is created; POSTs return 503 `KF_ERR_RESTORE_QUARANTINE` | No duplicate effect; service withheld |
| V138 | V137 plus: target cannot answer for A's effect key and peer cannot attest gap deliveries | Stays `QUARANTINE`/`RECONCILING` indefinitely; no dispatch; no timeout resumes service | Manual reconciliation required |
| V139 | Continuity fence missing, unreadable, different `db_uuid`, or older generation | `QUARANTINE` in every case; no silent resume | Fail closed |
| V140 | Reconciliation: A `CONFIRMED`; C `DENIED` with `TARGET_ENFORCED_IDEMPOTENT` and never dispatched; D `UNKNOWN` | A → terminal `SUCCEEDED` with no dispatch; C may be re-queued as `ADMITTED` under the same key; D → `RECONCILIATION_REQUIRED`; release only when none are unresolved | At-most-once kept for A and C; D manual |
| V141 | **Full-directory restore** (database **and** a fence stored inside the data directory are rolled back together) with the trust anchor outside that directory | Anchor `run_counter` is ahead of the database ⇒ **restore detected** ⇒ `QUARANTINE`; nothing dispatched | Detected by the anchor only; an anchor inside the directory is unsupported |
| V142 | Anchor missing, unreadable, unreachable, or `db_uuid` mismatched on a database that is not pristine under §9.1.5 §3.2 or §9.1.5 §3.3 | `QUARANTINE`; **no auto-create** of the anchor; deleting the anchor cannot bypass the check | Fail closed |
| V143 | Restore + complete, anchored ledger for every peer; lost entry B has no `event_id` row in the DB | B gets a recovered tombstone (`UNKNOWN`, dedup active **permanently**); re-delivery returns 202 with no dispatch; release only after every non-terminal admission is resolved | H2 contained without duplicate effect |
| V144 | Ledger gap, duplicate or out-of-order entry, unsigned head, peer unavailable, or peer untrusted | Quarantine persists; no tombstone is trusted as complete; no dispatch, no timeout resume | Completeness unproven ⇒ stay closed |
| V145 | Equal `run_counter` with a different `last_run_id` (restored snapshot vs interrupted boot) | `QUARANTINE`; the mismatch is **not** read as a crash and no retry is authorised | Closes the v1.3.4 misclassification |
| V146 | INTENT recorded, then crash before the database commit / after the database commit / with an unmatched pair | Resume the same INTENT; finish the anchor; or quarantine respectively | Only the recorded intent may be resumed |
| V147 | Database **and** anchor rolled back together | Undetectable from those artifacts; configuration unsupported unless an independent witness exists | No local detection claimed |
| V148 | Crash after the pre-send intent row, before/during/after the send | Resolve by `event_id` against the peer ledger: found ⇒ adopt response; provably absent in a complete range ⇒ at most one more send; unknown ⇒ `QUARANTINE` | No speculative re-send |
| V149 | Two legitimate identical payloads with different `event_id`s | Two inventory events; payload hash is never an identity; each gets its own tombstone/admission | Identity is `event_id` |
| V150 | Byzantine peer omits entries or rewinds its own ledger; or peer history unprovable | No completeness claim ⇒ `QUARANTINE`; only out-of-band authoritative evidence can release | Threat model stated |
| V151 | INTENT `{r, k+1}` present, database still at the exact prior pair `(k, q)` (crash before the database commit) | `BOOT_RECOVERY_PRE_DB_COMMIT`: reuse `r`, run the pending database transaction once, then CLEAN `(k+1, r)`; no new run id | Exactly one startup mutation |
| V152 | INTENT `{r, k+1}` present, database already at `(k+1, r)` (crash after the database commit) | `BOOT_RECOVERY_POST_DB_COMMIT`: **no** database mutation, only CLEAN `(k+1, r)`; repeated crash resumes the same state | Startup mutation never repeated |
| V153 | INTENT `{r, k+1}` with a database at any other pair, or a CLEAN anchor with an equal counter and a different run id | `QUARANTINE`; never treated as a crash and never resumed | All non-matching states closed |
| V154 | Two daemons start concurrently, or the same pending INTENT is retried repeatedly | Second boot cannot acquire the lock and exits with no state change; retries are idempotent on the same INTENT | No duplicate startup |
| V155 | Anchor absent, database file absent, **and** every §9.1.5 §3.3 location positively inspected ABSENT (`EXT_CLEAR`) | `BOOTSTRAP_NEW`: one `db_uuid` + one `run_id`, INTENT durable, one bootstrap transaction, CLEAN, then `READY` (see V164) | Single identity; file absence alone is not the proof |
| V156 | Anchor absent with an initialised-but-empty database: `DB_BASELINE_EMPTY` (baseline schema, zero operational rows) vs non-pristine (any identity/run/admission/claim/lease/audit/tombstone row or unknown schema), each with §9.1.5 §3.3 inspected | `BOOTSTRAP_NEW` only when §9.1.5 §3.2 **and** §9.1.5 §3.3 both pass; otherwise `QUARANTINE` | Emptiness of one table is not sufficient |
| V157 | Crash after the bootstrap INTENT, before the database commit | `RECOVERY_BOOTSTRAP_PRE_COMMIT`: reuse the recorded `db_uuid`/`run_id`, run the bootstrap transaction once, CLEAN the same identity | Never a second bootstrap |
| V158 | Crash after the bootstrap commit, before CLEAN; separately, an anchor deleted after that commit | First: `RECOVERY_BOOTSTRAP_POST_COMMIT` — CLEAN only, no database work. Second: row 3 `QUARANTINE` | CLEAN without duplicate mutation; no silent re-creation |
| V159 | Absent anchor; database at baseline schema with **every** §9.1.5 §3.2 inventory store empty, including `outbound_events`, `peer_seq_allocations`, peer reconciliation records and tombstones, and **every** §9.1.5 §3.3 location positively inspected ABSENT | `BOOTSTRAP_NEW` after both proofs | Pristine is proven, not assumed |
| V160 | Absent anchor; database otherwise empty but one `outbound_events` row in `PENDING` | Not pristine under §9.1.5 §3.2 ⇒ `QUARANTINE`; never bootstrap | A pre-send intent alone blocks bootstrap |
| V161 | Absent anchor; one `AMBIGUOUS` ledger row, or a `peer_seq_allocations`/peer checkpoint row | Not pristine under §9.1.5 §3.2 ⇒ `QUARANTINE` over `notification_admissions` rows | Ledger/peer state is operational |
| V162 | Absent anchor; any other durable operational record (outbox, execution, effect attempt, approval, device, nonce, sequence, idempotency, memory, audit, recovered/sequence tombstone) | Not pristine under §9.1.5 §3.2 ⇒ `QUARANTINE` | Inventory is exhaustive |
| V163 | Absent anchor; database inventory empty but out-of-database operational state exists (vault material, update or recovery journal, backup marker, exported reconciliation) or cannot be inspected | Not pristine ⇒ `QUARANTINE` (§9.1.5 §3.3) | Out-of-DB state is checked too |
| V164 | Anchor absent; **database file absent**; every §9.1.5 §3.3 location (O1–O8) positively inspected and `ABSENT`, with each location readable/inspectable | `DB_ABSENT` **and** `EXT_CLEAR` ⇒ `BOOTSTRAP_NEW` after the §9.1.5 §3.3 proof; file absence alone is never sufficient | Positive proof, not an assumption |
| V165 | Anchor absent; database file absent; vault material (ciphertext/header, wrapped `MK`, recovery blob or key directory) present | `EXT_PRESENT` under §9.1.5 §3.3 ⇒ not pristine ⇒ `QUARANTINE`; never `BOOTSTRAP_NEW` | Vault state is prior operation |
| V166 | Anchor absent; database file absent; an update journal/staging tree or a recovery/rotation journal present | `EXT_PRESENT` under §9.1.5 §3.3 ⇒ not pristine ⇒ `QUARANTINE`; never `BOOTSTRAP_NEW` | Update/recovery state is prior operation |
| V167 | Anchor absent; database file absent; a backup marker/manifest or an exported reconciliation file/evidence present | `EXT_PRESENT` under §9.1.5 §3.3 ⇒ not pristine ⇒ `QUARANTINE`; never `BOOTSTRAP_NEW` | Backup/reconciliation state is prior operation |
| V168 | Anchor absent; database file absent; any required O1–O8 location is unknown, unreadable, unreachable or uninspectable (positive absence cannot be established) | `EXT_UNPROVEN` under §9.1.5 §3.3 ⇒ not pristine ⇒ `QUARANTINE`; no bootstrap, no timeout resume | Fail closed on uncertainty |
| V169 | Crash immediately after the bootstrap INTENT is durable, before B1/B2 or the staging DB exists | Row 11 **S0**: next boot verifies the INTENT/path/lease, creates B1/B2 and staging DB exclusively, runs one bootstrap transaction, publishes atomically, CLEAN; one identity | No canonical file created before commit |
| V170 | Crash immediately after B1/B2 and a zero-byte staging DB are created, before `BEGIN IMMEDIATE` | Row 11 **S1/S2**: next boot opens the existing staging file read-write (no `SQLITE_OPEN_CREATE`), runs one bootstrap transaction, publishes, CLEAN; canonical remains absent until publish | SQLite creates only the staging file, never canonical |
| V171 | Crash during the bootstrap transaction before `COMMIT` | Row 11 **S2**: SQLite rollback on reopen; one bootstrap transaction may run again; a partial schema without identity is **S4** `QUARANTINE`; no second identity | At most one committed bootstrap |
| V172 | Crash after the staging bootstrap transaction `COMMIT`, before publish | Row 11 **S3**: next boot verifies the committed staging identity/pair, publishes atomically, CLEAN; no second transaction | No duplicate DB mutation |
| V173 | Crash after atomic publish, before CLEAN | Row 12 **P1/P2/P3**: canonical exact pair; CLEAN only, no DB mutation; matching staging cleaned idempotently | CLEAN-only recovery |
| V174 | Pre-existing unrelated zero-byte canonical DB, anchor absent | Row 3 `QUARANTINE`; never treated as `DB_BASELINE_EMPTY`, never bootstrap, never adopted | Zero-byte is not pristine |
| V175 | Pre-existing malformed/partial canonical DB with a bootstrap INTENT, not attributable to this INTENT | Row 13 `QUARANTINE`; staging is not used to overwrite it; no adoption, no second identity | Unattributable file is not adopted |
| V176 | Symlink/path substitution, changed `db_dir_realpath`, direct-mode `dev`/`ino` mismatch, foreign B1/B2/lease, or unsupported exclusive-create/no-replace/fsync primitive | `BOOTSTRAP_UNAVAILABLE`/`QUARANTINE`; no fallback to SQLite create, replacing rename, truncation or adoption | Fail closed on unprovable path/primitive |
| V177 | Concurrent boot while a bootstrap INTENT is pending | Boot lock admits one winner; the second exits with no state change; no second identity, no second transaction, no duplicate publish | One winner only |
| V178 | B1 exists, `db.sqlite` exists, B2 `lease.json` absent | `MISSING_LEASE_WITH_EXISTING_STAGING` ⇒ `QUARANTINE`; no new lease is created around the existing B1/DB | Missing lease never authorizes adoption |
| V179 | B2 exists, staging DB created, B3 `identity.json` absent (crash before identity receipt) | `IDENTITY_RECEIPT_MISSING` ⇒ `QUARANTINE`; exact `dev`/`ino` is unproven | No unproven zero-byte/empty staging DB adoption |
| V180 | B2/B3 exist but actual staging `dev`/`ino` differs from B3 (replaced inode) | `FOREIGN` ⇒ `QUARANTINE`; never adopt the replacement | Exact inode required |
| V181 | B3 exists but `receipt_mac`, field, path or lease does not match the INTENT/B2 | `FOREIGN` ⇒ `QUARANTINE`; unkeyed `record_hash` alone is not authentication | Receipt MAC required |
| V182 | B2/B3 exist but the staging DB is absent | `RECEIPT_WITHOUT_DB` ⇒ `QUARANTINE`; never create a DB from a receipt | Receipt/DB state must agree |
| V183 | Canonical exact pair but canonical `dev`/`ino` differs from B3, or publish yields a different inode | `QUARANTINE`; exact published identity unproven | No copy/replacement publish |
| V184 | B1 contains a foreign empty `db.sqlite` but no B2/B3 | `MISSING_LEASE_WITH_EXISTING_STAGING`/`FOREIGN` ⇒ `QUARANTINE`; never adopt the empty DB | Foreign empty DB is not pristine/recoverable |
| V185 | Crash after `renameat2(staging_db, db_path)` before both directory fsyncs | If canonical absent: S3 re-publishes; if canonical exact with B3 inode: P1/P2 CLEAN; if both source and destination absent: row 13 `QUARANTINE`; no second DB mutation | Directory entry durability is not assumed |
| V186 | Crash after `link(staging_db, db_path)` before `unlink(staging_db)` | Canonical exact with B3 inode; source remains same inode ⇒ P2; CLEAN then idempotent cleanup; no duplicate DB mutation | Link/unlink ordering explicit |
| V187 | Crash after `unlink(staging_db)` before source-directory fsync | Canonical exact with B3 inode; source may reappear ⇒ P2, or be absent ⇒ P1; CLEAN then cleanup | Source directory fsync required |
| V188 | Crash after destination-parent fsync before source-directory fsync | Canonical durable exact with B3 inode; source may remain ⇒ P2; CLEAN then cleanup; no re-publish | Both directory fsyncs required before CLEAN |
| V189 | Crash after CLEAN before any cleanup | CLEAN cleanup record present; B1/B2/B3/DB still matching ⇒ `CLEANUP_RECOVERY`; cleanup idempotently; not quarantined solely for the crash | CLEAN evidence authorizes cleanup |
| V190 | Crash during partial B1/B2/B3 cleanup (some artifacts removed) | CLEAN cleanup record present; remaining subset matches ⇒ resume cleanup; no DB mutation; no second identity | Partial cleanup is idempotent |
| V191 | Restart with CLEAN and matching stale B1/B2/B3 | Verify against CLEAN cleanup record and B3 inode; remove matching artifacts with per-step fsync; proceed to `BOOT_FRESH` | Matching stale artifacts are authorized |
| V192 | Restart with CLEAN and foreign or mismatched B1/B2/B3 | Row 7 `QUARANTINE`; never adopt or delete the foreign artifact | Foreign artifacts are not stale |

**Invalid `x-mcp-header` annotations (normative)**

- A tool definition is invalid if any `x-mcp-header` violates the constraints in §9.1.
- A client using Streamable HTTP **MUST** reject the invalid tool definition and **MUST** exclude that
  tool from the `tools/list` result it exposes. It **SHOULD** log the tool name and reason.
- One invalid tool MUST NOT prevent valid tools from being listed.
- Clients using stdio **MAY** ignore `x-mcp-header` annotations entirely.
- Servers MUST validate the annotation and MUST NOT rely on a client having done so.

**Deterministic precedence when several checks fail (local policy, not MCP normative)**

The specification defines the individual errors but does not fully order simultaneous failures. For
determinism KyawForge applies this **local** order and labels it as such:

1. `Origin` validation (403).
2. `MCP-Protocol-Version` presence and syntax (`-32020`).
3. Unsupported protocol version (`-32022`).
4. `Mcp-Method` presence/mismatch (`-32020`).
5. `Mcp-Name` presence/mismatch (`-32020`).
6. `Mcp-Param-*` presence/mismatch/duplicates (`-32020`).
7. Body schema validation.

Version is checked before the method headers because the version determines which header contract
applies. An intermediary may choose a different order; only the error classes are normative.
Consequently, an unsupported version **plus** a missing `Mcp-Method` yields `-32022` (vector V19),
and a missing version header yields `-32020` even if the claimed version would be unsupported
(vector V21).

**Positive and negative vectors (planned)**

| Vector | Input | Expected |
|---|---|---|
| V1 | Request POST with all required headers matching body | Accept |
| V2 | Notification POST with `MCP-Protocol-Version` only | Accept; no request-header requirement |
| V3 | Notification POST with `Mcp-Method` present | Accept (ignored); MUST NOT be required |
| V4 | Request missing `MCP-Protocol-Version` | 400 `-32020` |
| V5 | Version header ≠ `_meta` | 400 `-32020` |
| V6 | Unsupported version | 400 `-32022` |
| V7 | Request missing `Mcp-Method` | 400 `-32020` |
| V8 | `tools/call` missing `Mcp-Name` | 400 `-32020` |
| V9 | `tools/list` with `Mcp-Name` (not applicable) | Accept; header ignored or rejected per local policy, never used for authorization |
| V10 | Declared param present and non-null | Header required and must match |
| V11 | Declared param `null` or absent | Header omitted; not expected |
| V12 | Header present but body value null/absent | 400 `-32020` |
| V13 | Non-ASCII / control / leading-trailing whitespace value | Base64 sentinel; decode and match |
| V14 | Sentinel-looking plain value | Must be encoded; decode and match |
| V15 | Malformed sentinel (missing `?=`, bad Base64) | 400 `-32020` |
| V16 | Duplicate security header | 400 `-32020` (KyawForge strict) |
| V17 | Undeclared `Mcp-Param-*` | 400 `-32020` (KyawForge strict) |
| V18 | Invalid `x-mcp-header` annotation | Tool excluded from `tools/list`; server rejects if called |
| V19 | Unsupported version + missing `Mcp-Method` | `-32022` by local precedence |
| V20 | Bad `Origin` + bad version | 403 by local precedence |
| V21 | Missing version header + unsupported version claim in body | 400 `-32020` (version presence precedes version support) |
| V22 | Unsupported version + missing `Mcp-Method` + bad param | 400 `-32022` (version support precedes method headers) |

**Older-revision behaviour**

- `2025-06-18` and `2025-11-25` do not define `Mcp-Method`, `Mcp-Name`, or `Mcp-Param-*`; those
  headers MUST NOT be used to make authorization decisions on those revisions.
- `2025-03-26` does not define `MCP-Protocol-Version`; a server that supports only `2026-07-28` MUST
  reject a request without the header rather than guess.
- The host applies exactly one revision's contract per connection and never mixes checks across
  revisions.

**Transport selection (INV-04)**

| Server location | Transport | Allowed |
|---|---|---|
| Bundled / local process | stdio | Always |
| LAN or remote | Streamable HTTP | Only with explicit config, policy allow, and a negotiated revision |
| Legacy remote | HTTP+SSE (`2024-11-05`) | Only through an isolated `legacy-sse` adapter |

Transport contracts MUST be separate code paths. A server configured for stdio is never reachable
over HTTP and vice versa (AC-mcphost-01). Mixing HTTP+SSE with Streamable HTTP is forbidden.

**Revision-keyed behaviour in KyawForge**

| Revision | Startup | Liveness | Termination |
|---|---|---|---|
| `2026-07-28` | `server/discover` (servers MUST implement it), then `tools/list` | `server/discover` or a normal request; **`ping` was removed and MUST NOT be used** | Close the transport connection; there is no protocol session to delete |
| `2025-06-18`, `2025-11-25` | `initialize` → `notifications/initialized` → `tools/list` | `ping` where the revision defines it | Session termination as defined (`DELETE` where defined) |
| `2025-03-26` | `initialize` → `initialized` → `tools/list` | `ping` | Session termination as defined |
| `2024-11-05` | Legacy adapter only | Legacy adapter only | Legacy adapter only |

**Cancellation (revision-specific)**

- stdio: the revision's cancellation notification (`notifications/cancelled`).
- Streamable HTTP in `2026-07-28`: closing the SSE response stream **is** the cancellation signal;
  no `notifications/cancelled` message is expected on that transport.
- Revisions ≤ `2025-11-25`: as each revision defines.

**Negotiation and fail-closed**
- The host advertises only revisions it implements and has tested. `2026-07-28` and `2025-06-18`
  are the baseline; `2025-11-25` and `2025-03-26` are targeted but `UNVERIFIED` until T-COMPAT-07
  passes.
- A server that selects an unsupported revision is rejected with `KF_ERR_MCP_VERSION_UNSUPPORTED`.
- The host MUST NOT silently fall back to an older contract.
- Applying session semantics to `2026-07-28`, or stateless semantics to an older revision, is
  rejected with `KF_ERR_MCP_REVISION_SEMANTICS`.
- No behaviour is claimed beyond the revisions and mechanisms cited in §25.

### 9.1.2 Invocation-accounting report schema (R-28 / TBD-34 — PROPOSED, PM decision §23.2)

**Status.** Proposed, unimplemented, not accepted. Adds no AC, test, CI check or error code. Until the PM
decides (§23.2), AC-mcp-109, AC-mcp-113, AC-mcp-114, T-SEC-79 and T-SEC-80 remain the only counter
requirements.

**Purpose.** One machine-readable record that answers three separate questions without letting any one be
inferred from another: (1) did this worker commit the dispatch gate; (2) did a handler call begin; (3) what
did the target do.

**Schema id:** `kf.invocation_accounting/v1`.

| Field | Type | Required | Meaning / rule |
|---|---|---|---|
| `schema` | string | yes | Literal `kf.invocation_accounting/v1`. |
| `report_id` | string (UUIDv4) | yes | Unique report identity. |
| `counter_scope` | enum | yes | `PER_WORKER_ADMISSION_EPOCH` only. |
| `admission_id` | string | yes | Immutable admission identity. |
| `worker_id` | string | yes | Pseudonymous id (HMAC of `claim_owner` with a rotating key). |
| `claim_epoch` | integer | yes | The epoch this report covers. |
| `epoch_open` | boolean | yes | True while the epoch is still claimable/claimed and not terminal; a provisional `gate_commits=0` is allowed only with this flag set. |
| `effect_key_hash` | string | yes | SHA-256 (base64url) of `effect_idempotency_key`; the raw key MUST NOT appear. |
| `window_start`, `window_end` | integer (epoch ms) | yes | Reporting window. |
| `gate_commits` | `0` \| `1` \| `null` | yes | **DB-derived** (see derivation below); `null` only when the row evidence for this admission/epoch is unavailable. |
| `gate_attempts` | integer \| `null` | yes | Telemetry-only; `null` when the event stream for the window is incomplete. |
| `invocation_attempts` | integer \| `null` | yes | Telemetry-only (`INVOCATION_START`); `null` when absent/incomplete. |
| `external_effects` | enum \| `null` | yes | `NONE_OBSERVED`, `COMPLETED`, `REJECTED_DUPLICATE`, `FAILED_DEFINITE`, `UNKNOWN`. |
| `reconciliation_state` | enum | yes | `NOT_REQUIRED`, `REQUIRED`, `IN_PROGRESS`, `RESOLVED`. |
| `coverage` | object | yes | Per-metric `{status, sources}` where status ∈ `COMPLETE`, `PARTIAL`, `UNAVAILABLE`. |
| `derived_from` | object | yes | Counts of admission rows, counter events and audit events used. |
| `partial` | boolean | yes | **Derived**: true iff any entry in `coverage` is not `COMPLETE`. Not an independent input. |
| `missing_sources` | array | yes | `TELEMETRY_GAP`, `AUDIT_OUTAGE`, `ROW_UNAVAILABLE`, `ROTATED_KEY`, `NOT_YET_WRITTEN`. |
| `record_hash` | string | yes | SHA-256 of the canonical JSON of the record without this field. |

`coverage` shape:

```json
{ "gate_commits":        { "status": "COMPLETE",    "sources": ["notification_admissions"] },
  "gate_attempts":       { "status": "PARTIAL",     "sources": ["counter_events"] },
  "invocation_attempts": { "status": "UNAVAILABLE", "sources": [] },
  "external_effects":    { "status": "PARTIAL",     "sources": ["target_observation"] } }
```

**`gate_commits` derivation (authoritative).**

| Value | Condition |
|---|---|
| `1` | The durable row for `(admission, claim_epoch)` shows `dispatch_started_at IS NOT NULL` — equivalently, the epoch reached `DISPATCHED` (or later `SUCCEEDED`/`FAILED`/`UNKNOWN`/`RECONCILIATION_REQUIRED`). |
| `0` | The row is available, `dispatch_started_at IS NULL`, and the epoch is terminal **or** `epoch_open=false`. With `epoch_open=true` the value is a provisional `0` and MUST be flagged as non-final. |
| `null` | The row evidence for that admission/epoch is unavailable (purged, unreadable, not yet written). `coverage.gate_commits` is `UNAVAILABLE` or `PARTIAL`. **Never substitute `0`.** |

Per-worker attribution: the row stores the **current** `claim_epoch` and `claim_owner`. Attribution is
authoritative for the epoch that equals the row's current epoch; for a superseded epoch the row no longer
records that owner, so worker-level attribution is `UNKNOWN` (coverage `PARTIAL` for that worker view)
unless telemetry corroborates it. The `(admission, claim_epoch)` count itself remains authoritative, and
`Σ_w gate_commits = 1` at admission level is evaluated from the single `dispatch_started_at` field.

**Metric-by-metric coverage.** Coverage is per metric; one metric can be `COMPLETE` while another is
`PARTIAL` or `UNAVAILABLE`.

| Metric | Evidence | `COMPLETE` requires | If its own evidence is missing |
|---|---|---|---|
| `gate_commits` | durable row | row present for every epoch in the window | `null` + `UNAVAILABLE`/`PARTIAL` (never `0`) |
| `gate_attempts` | telemetry events | no `TELEMETRY_GAP` in the window | `null` + `PARTIAL` (never `0`) |
| `invocation_attempts` | `INVOCATION_START` events | no gap in the window | `null` + `PARTIAL`/`UNAVAILABLE` (never `0`) |
| `external_effects` | target observation / reconciliation | target can confirm or deny | `UNKNOWN` |

**Rules.** R1 an invocation is counted only from an `INVOCATION_START` event, never from a gate commit.
R2 an effect is `COMPLETED` only on target confirmation, never from an invocation. R3 `1 → 0` is a normal
crash outcome. R4 `null` means *not observed*; `0` means *observed absent* — never convertible.
R5 records are per worker/admission/epoch and summed `gate_commits` per admission never exceeds 1.
R6 canonical JSON (UTF-8, sorted keys, no insignificant whitespace, integers only). R7 redaction: no
params, bodies, tokens, raw effect keys, certificates, paths or hashes of user content.
R8 retention follows the 90-day admission window. R9 optional telemetry partiality **must not** null
`gate_commits` while row evidence is complete, and a missing row **must not** be replaced by telemetry
counts. R10 a report whose `coverage.gate_commits=COMPLETE` is authoritative for gate counts even if every
other metric is `UNAVAILABLE`.

**Reconciliation.** `external_effects` stays `UNKNOWN` until the target or a human resolves it; the
report then carries `reconciliation_state` and the outcome in later revisions of the same record set.
No exactly-once external effect is claimed.

**Not claimed.** That any report proves an effect occurred; that reporting is exactly-once; that the
telemetry stream exists or is complete.

### 9.1.3 Counter telemetry and audit event schema (R-30 / TBD-36 — PROPOSED, PM decisions §23.4 / §23.5)

**Status.** Proposed, unimplemented, not accepted. No AC, test or error code is added.

**Durability split (binding for this proposal).** Two layers exist and are never conflated:

| Layer | Content | Inside the gate transaction? | Behaviour on failure |
|---|---|---|---|
| **Authoritative transactional state** | The `notification_admissions` row transition (`CLAIMED → DISPATCHED`, `dispatch_started_at`) and the durable admission/audit record required before dispatch (§9.1.1) | **Yes** — one transaction with the CAS | The transaction rolls back, the CAS affects 0 rows, and nothing is dispatched (fail closed) |
| **Best-effort telemetry** | `kf.counter_event/v1` diagnostic events | **No** — emitted only after the transaction returns | Never rolls back or blocks the transaction; the gap is recorded and reports become `partial` |

**A gate attempt is not an authoritative fact.** A process that dies between `S` and the emitter leaves no
attempt record, even though the attempt happened. Consequently:

- `gate_commits` is derived from the **row** (`dispatch_started_at IS NOT NULL` for that admission/epoch),
  never from the stream; the stream may only corroborate it. Worker-level attribution is authoritative only
  for the row's current epoch (§9.1.2); for superseded epochs the worker attribution is `UNKNOWN`.
- `gate_attempts` is a telemetry-only quantity. With an incomplete stream it is `null`, never `0`.
- `invocation_attempts` requires an `INVOCATION_START` event. Without it the value is `null`/`UNKNOWN`;
  it is never inferred from a gate commit and never defaulted to `0`.
- `external_effects` remains `UNKNOWN` unless the target confirms; it is never inferred from an invocation.

**Emission points (all post-transaction).**

| `event_type` | Emitted | `cas_affected_rows` | Notes |
|---|---|---|---|
| `GATE_ATTEMPT` | After the transaction returns, with the attempt outcome known; carries `txn_id` and the sampled `:now` | `null` | Diagnostic; may be missing after a crash |
| `GATE_COMMIT` | CAS committed with one row | `1` | Corroborates the row; never authoritative |
| `GATE_REJECTED` | CAS returned zero rows | `0` | `cause` ∈ {`LEASE_EXPIRED`,`TOKEN_MISMATCH`,`EPOCH_MISMATCH`,`ALREADY_DISPATCHED`,`STATE_NOT_CLAIMED`} |
| `INVOCATION_START` | Handler call begins, outside any transaction | `null` | Requires `gate_event_id`, or an authoritative `dispatch_started_at` correlation when the commit event is missing |
| `COMPLETION_RECORDED` | Completion commit returned | `1` | |
| `OUTCOME_UNKNOWN` | Expiry scan/recovery moved `DISPATCHED → UNKNOWN` | `1` | `cause` ∈ {`LEASE_EXPIRED_AFTER_DISPATCH`,`RECOVERY_SCAN`} |
| `RECONCILED` | Reconciliation recorded | `1` | `cause` ∈ {`TARGET_CONFIRMED`,`TARGET_DENIED`,`HUMAN_DECISION`} |

A missing `GATE_ATTEMPT`/`GATE_REJECTED` pair must **not** be read as "no attempt". This document does not
claim the stream records every attempt.

**Ordering.** Per-worker `emit_seq` (monotonic at the emitter) plus `causal_parent` (the `event_id` this
event follows). Cross-worker total order per admission is **not** claimed for telemetry; the authoritative
order is the row timeline (`admitted_at`, `dispatch_started_at`, `completed_at`) plus `claim_epoch`. `at` is
diagnostic only and may step.

**Deduplication and integrity.** `event_id` is the primary key; `dedup_key = SHA-256(admission_id,
worker_id, claim_epoch, event_type, emit_seq)`; a duplicate insert is a no-op, not an error; an optional
per-admission hash chain is allowed, and a chain break marks the window `partial`.

**Invariants and their evidential status (R-30 classification).** Three categories are kept separate and
are never mixed: DB-authoritative state, the normative protocol rule, and telemetry-observed counts.

| ID | Class | Statement | Verified by | If its evidence is missing |
|---|---|---|---|---|
| D1 | DB-authoritative | At most one epoch per admission reaches `DISPATCHED`: the row stores a single `dispatch_started_at`, so `Σ_w gate_commits(w,a,·) ≤ 1`. | Row state | gate counts `null`, never `0` |
| D2 | DB-authoritative | Completion requires the current `claim_token`/`claim_epoch` and `state='DISPATCHED'`. | Row state + completion CAS | — |
| D3 | DB-authoritative | `DISPATCHED` never returns to `CLAIMED`; recovery only moves an expired `DISPATCHED` row to `UNKNOWN`, so a second gate commit for the same epoch is impossible. | Row state / CAS predicates | — |
| P1 | Protocol rule (normative, **not** a DB guarantee) | A handler invocation may begin only after that worker's successful durable gate commit for the same admission/epoch, and at most one attempt is made per `(worker, admission, epoch)`. | Worker control flow + gate mutual exclusion; **runtime evidence is telemetry** | Rule still applies; evidence absent ⇒ `NOT_OBSERVED`, never "satisfied" |
| T1 | Telemetry-observed | For a complete window: `count(INVOCATION_START) ≤ count(GATE_COMMIT) ≤ 1` per worker/epoch. | Event stream | `NOT_EVALUATED` |
| T2 | Telemetry-observed | `INVOCATION_START` without a `GATE_COMMIT` event **or** an authoritative `dispatch_started_at` is a finding. | Event stream + row | `NOT_EVALUATED` |
| T3 | Telemetry-observed | `GATE_COMMIT` where the row never shows `dispatch_started_at` is a finding. | Event stream + row | `NOT_EVALUATED` |

**Why P1 is not authoritative.** `invocation_attempts` is derived from best-effort `INVOCATION_START` events,
so `invocation_attempts ≤ gate_commits` cannot be verified from the database alone. The safety contract
("at most one attempt, only after a successful durable commit") is normative and enforced by the worker's
single linear call path plus the gate's mutual exclusion. When invocation telemetry is missing, the report
sets `invocation_attempts=null` with coverage `PARTIAL`, `T1` is reported `NOT_EVALUATED`, and the window is
**not** claimed to have empirically verified the inequality — while P1 continues to hold normatively. No
best-effort telemetry is ever described as authoritative.

**Storage failure.** Bounded queue; on overflow the event is dropped with a `TELEMETRY_GAP` marker. A
telemetry failure never turns a rejected CAS into an accepted one, never rolls back a committed
authorization, and never creates an undocumented authorization failure.

**Authoritative per-attempt audit is a separate PM decision.** If the PM requires every gate attempt to be
durably recorded as part of authorization, that changes failure behaviour (audit failure would abort the
gate) and is **not** adopted here: see §23.5, `PM_DECISION_REQUIRED`.

**Privacy and retention.** Pseudonymous `worker_id`, no payloads, bodies, tokens, raw effect keys or paths;
90-day retention aligned with admissions; `redaction_class` recorded per event.

**Reconciliation.** `OUTCOME_UNKNOWN` is the only event that sets `reconciliation_state=REQUIRED`;
`RECONCILED` closes it with an observer and outcome. A window with unresolved unknown outcomes surfaces
`external_effects=UNKNOWN` in §9.1.2, and each metric carries its own `coverage` status there, so a partial
event stream never turns into an authoritative claim about invocations or effects. No exactly-once external
effect is claimed.

**Not claimed.** That the stream exists, that it records every attempt, or that it is authoritative.

### 9.1.4 Clock continuity, high-water, and run-scoped leases (R-26 / R-31 — new safety rule, PM decision §23.6)

**Status.** The detection limits (C1–C3) and the run-scoped lease rule are normative in this revision. The
*policy trade* — abandoning in-flight claims at every DB-worker start — requires PM ratification (§23.6) and
implementation is pending (TBD-37). No continuity, recovery or measurement is claimed to have been tested.

**1. What the persisted state can and cannot prove.**

| Claim | Status | Basis |
|---|---|---|
| **C1** Within one process run, a backward wall step between two consecutive `:now` samples is detectable | Provable | compare Δwall with Δmonotonic (`process.hrtime.bigint()`) over the same interval; a negative or short Δwall is a discrepancy |
| **C2** A `:now` strictly below the persisted `now_high_water` is detectable | Provable | direct comparison |
| **C3** After an interval with no committed transaction that sampled `:now`, a rollback to a value **at or above** the persisted high-water is detectable | **NOT provable — impossible with persisted state alone** | nothing in the database records wall time between the last commit and the rollback; the check `:now ≥ now_high_water` passes |

**Worked C3 case (the review scenario).**

1. The last committed transaction persisted `now_high_water = 10:00`.
2. Wall time advances to 10:05; the process is idle or stopped, so **no** transaction commits a new value.
3. Wall time moves backward to 10:03.
4. The DB worker restarts; persisted high-water is still 10:00, and `10:03 ≥ 10:00` passes.
5. A lease created at 10:00 with expiry 10:04 still looks **live** at 10:03, although roughly five minutes of
   real time elapsed. Nothing in the database can distinguish 10:03 from a correct 10:03.

Therefore `now_high_water` detects **only** rollback below the last committed `:now`. It does not prove clock
continuity across idle periods, restart, backup restore, or file replacement, and this document does not claim
that it does.

**2. Consequence.** An absolute wall-clock lease is only as trustworthy as the clock. Because continuity cannot
be proven after downtime, **no lease may outlive the process run that created it**.

**3. Run-scoped lease rule (normative).** Before any claim attempt or gate CAS in a new DB-worker process, in
one `BEGIN IMMEDIATE` transaction:

1. every `CLAIMED` row with `dispatch_started_at IS NULL` is invalidated — reclaimable under the existing
   contract (`TARGET_ENFORCED_IDEMPOTENT`) or moved to `UNKNOWN` otherwise;
2. every `DISPATCHED` row becomes `UNKNOWN` (the effect may or may not have run; reconcile);
3. **only then** `now_high_water := :now` and `rebaseline_count := rebaseline_count + 1`, with reason
   `STARTUP_REBASELINE`, in the same transaction;
4. the count and IDs of invalidated rows are audited.

No claim or gate CAS is attempted until step 3 commits. If this transaction fails, the worker does not process
notifications: it fails closed.

Why this is provable from existing state: the DB worker is the single writer and single process (§8.1), so every
live claim visible at startup was created before the restart; steps 1–2 remove all of them before the new
baseline exists. No lease can predate the baseline, so no rollback can resurrect one, and **no trusted time
source is required**.

**4. Cost.** A restart abandons in-flight claims: undispatched claims become re-eligible only for idempotent
targets, and dispatched work becomes `UNKNOWN`. That is a liveness cost, not a safety cost. Elapsed downtime
stays unknown and is not needed for safety.

**5. Within-run regression.** Every `:now` sample compares Δwall with Δmonotonic since the previous sample.
A backward step, or a discrepancy beyond a small NTP-slew tolerance, sets `CLOCK_UNSAFE`: no gate CAS is
attempted, and the only recovery is a restart (which applies the run-scoped rule). The tolerance value is not
specified here and is not validated.

**6. Recovery contract.** Recovery is a **restart**, not a privileged command: the startup transaction performs
invalidation and rebaseline atomically. There is no manual rebaseline path, and none is authorised. If a
no-restart recovery is wanted, that is a separate decision and is not provided.

**7. What remains unknowable.** True elapsed downtime; whether an effect ran during downtime; whether a
rollback happened inside an idle window (C3). These are stated as limits, not solved.

**8. External trust assumption required for the alternative.** Keeping leases across a restart would require an
independent trusted time source — authenticated time, or a hardware monotonic counter with a formally sound
persistence mapping. The baseline has neither, so the alternative is a new dependency (§23.6 option b), not an
available capability.

**9. Safe-recovery statement.** Safe recovery after an arbitrary clock rollback or backup restore is possible
**only by invalidating the affected leases**. Under this rule that invalidation happens automatically at
startup. Preserving those leases across such an event is **not** possible without the trust assumption in §8.

**10. Storage and scope (unchanged).** One `kf_clock_guard` row in the primary database: `now_high_water`,
`updated_at`, `rebaseline_count`, `schema_epoch`. Database scope; advanced only inside the decision transaction
(`UPDATE … WHERE now_high_water < :now`); a strict backward step rolls the transaction back and the gate reports
zero rows with cause `CLOCK_UNSAFE`. Backup/restore/rollback behaviour is subsumed by the run-scoped rule: after
a restore the first startup invalidates pre-restore leases and rebaselines, so a stale high-water value cannot
resurrect work.

**Restore is outside this rule.** The run-scoped rule invalidates claims, not `ADMITTED` rows, and cannot
recover work lost by a rollback. Restore freshness and post-restore reconciliation are specified separately in
§9.1.5.

**TBD-32 is independent and stays OPEN.** The guard value and per-platform profile remain unvalidated.

### 9.1.5 Restore safety: boot state machine and trust anchor (R-32)

**Authority split.** Two things are separated: (a) **fail-closed safety behaviour**, normative in this draft because
it is the only safe behaviour; (b) **operational policy** — anchor choice, whether an unanchored deployment is
permitted, and who authorises release — which is PM decision 27 (§23.7) and is **not adopted, approved or selected
here**. Until the PM decides, only the fail-closed behaviour may apply.

**1. Why database-local state cannot prove freshness.** A restore rolls back every in-database marker — admissions,
dedup keys, `claim_epoch`, `now_high_water`, any in-database generation, and the audit rows that would have recorded
the restore. Freshness must come from outside the rollback domain or the daemon must refuse to serve.

**2. Hazards.** **H1** a pre-snapshot `ADMITTED` row whose effect already ran would be dispatched again; **H2**
post-snapshot admissions and their dedup rows are absent, so a re-delivery looks new; **H3** `DISPATCHED`/`UNKNOWN`
outcomes may have progressed. Worked case: backup 10:00 with A `ADMITTED`; 10:05 A dispatched and its effect
completes, B admitted and dispatched; 10:08 restore the 10:00 snapshot; 10:09 start.

**3. Trust anchor (out-of-rollback).** `{anchor_version, db_uuid, run_counter, last_run_id, phase, intent}` where
`phase ∈ {CLEAN, INTENT}` and `last_run_id` is `null` while a bootstrap intent is pending. For a normal intent,
`intent = {run_id, run_counter, bootstrap=false, db_path=null, db_dir_realpath=null, staging_dir=null, file_lease=null, receipt_key=null}`.
For a bootstrap intent, `intent = {run_id, run_counter=1, bootstrap=true, db_path, db_dir_realpath, staging_dir,
file_lease, receipt_key}`:

- `db_path` is the canonical absolute database path.
- `db_dir_realpath` is the resolved real path of the canonical database's parent directory at INTENT time.
- `file_lease` is a 128-bit CSPRNG value generated once for this bootstrap attempt.
- `staging_dir` is `<db_dir_realpath>/.kyawforge-bootstrap-<db_uuid>-<file_lease>` on the same filesystem as
  `db_path`; it contains `lease.json` (B2), `identity.json` (B3) and `db.sqlite` (the staging database).
- `receipt_key` is a 256-bit CSPRNG key stored **only in the anchor**; it keys the B2/B3 MACs and is never written to
  B2 or B3. It is not a substitute for anchor protection.

**CLEAN representation.** A `CLEAN` anchor is `{db_uuid, run_counter, last_run_id, cleanup?}`. For a completed
bootstrap, `cleanup = {staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}` is written with the
CLEAN and authenticated by the anchor checksum/auth. For a normal boot, `cleanup=null`. The CLEAN cleanup record is
retained after cleanup completes; absent matching artifacts mean cleanup is complete. It is the **only** authoritative
evidence for post-CLEAN staging cleanup: B2/B3 are verified against it, and a foreign/mismatched artifact is
`QUARANTINE`. A crash during authorized cleanup leaves a matching subset and is retried idempotently from CLEAN; it is
not a reason to quarantine by itself.

Recovery MUST re-resolve the parent directory and compare it byte-for-byte with `db_dir_realpath`, and MUST verify
`staging_dir` and `file_lease` exactly. A mismatch, a symlinked path component, or an unreadable/unwritable
directory is `QUARANTINE`; the INTENT is never replaced, re-signed, deleted or superseded to repair a path mismatch.
Requirements: placement in OS secure storage, a TPM NV counter, an external medium/host excluded from backups, or an
opt-in remote witness — never inside the data directory; written only by the daemon OS user with owner-only
permissions, unreadable to plugins and children; monotonic `run_counter` (+1 per completed boot, never decreasing);
every anchor write is atomic (rename + fsync, or a secure-storage transaction) and carries a checksum; unreadable,
unreachable or unwritable ⇒ `QUARANTINE`.

**3.1 Persistence order (normative, applies to every branch).** An `INTENT` is durably persisted **before** the
database transaction it protects and **before any bootstrap staging file is created**. The database transaction
commits **only after** that exact INTENT is durable. The matching `CLEAN` is durably persisted **after** the database
commit. No statement in this document says "every
anchor write happens after the database commit": that would be false for INTENT.

**3.2 Pristine database definition (authoritative inventory).** Bootstrap may be entered only if the database is
**pristine**, proven under the boot lock. Pristine is defined by §9.1.5 §3.2 and §9.1.5 §3.3 together; every other
reference in this document is to **§9.1.5 §3.2** or **§9.1.5 §3.3**, never to the top-level §3.2 (which covers
`node:sqlite` accuracy, COR-11) or the top-level §3.3 (platform support).

**PRISTINE** ⇔ **DB_SIDE_PRISTINE ∧ EXT_CLEAR ∧ PROVEN**, where:

1. **DB_SIDE_PRISTINE.** Exactly one of:
   - `DB_ABSENT`: the database file does not exist; or
   - `DB_BASELINE_EMPTY`: the file exists with the baseline `schema_epoch`, the complete expected schema, a passing
     `integrity_check`, no `db_uuid` row and no run metadata row (`run_counter`, `last_run_id`), and **zero rows in
     every durable operational store** in the inventory below — in **any** state, including `PENDING`,
     completed-response, `AMBIGUOUS`, tombstoned, archived or recovered rows.
   `DB_ABSENT` satisfies only this DB-side half. It is **not** pristine and is **never** sufficient on its own.
2. **No out-of-database operational state: `EXT_CLEAR` (§9.1.5 §3.3).** The complete out-of-database inspection
   proves that every required location is inspectable and ABSENT, and that the trust anchor is absent. This check is
   mandatory **even when the database file is absent**.
3. **Provability.** Every one of the above can be inspected. A missing table that the baseline schema requires, an
   unreadable page, an unknown/newer `schema_epoch`, or any uninspectable §9.1.5 §3.3 location makes the relevant
   predicate `UNPROVEN`; `UNPROVEN` is treated exactly as **not pristine**.

The two inspections return closed, enumerated results:

| Inspection | Result | Meaning |
|---|---|---|
| `inspect_database_state()` | `DB_ABSENT` | File absent; DB-side half satisfied, external half not yet known |
| | `DB_BASELINE_EMPTY` | Baseline schema/integrity pass, no identity/run metadata, every inventory store empty |
| | `DB_NONPRISTINE` | Any identity/run metadata/inventory row, non-baseline or newer schema, or failed integrity |
| | `DB_UNPROVEN` | A required table/page cannot be read or the schema cannot be established |
| `inspect_external_state(allow_anchor, allow_staging)` | `EXT_CLEAR` | Every §9.1.5 §3.3 location inspected and ABSENT; anchor absent; B1/B2 absent |
| | `EXT_CLEAR_BOOTSTRAP` | O1 is exactly the recorded bootstrap INTENT; B1/B2 are `ABSENT` or `MATCHING`; every O2–O8 location is ABSENT; all inspectable |
| | `EXT_PRESENT` | At least one O-location holds durable state, or B1/B2 is `FOREIGN` |
| | `EXT_UNPROVEN` | At least one required location is unknown, unreadable or uninspectable |

Only `DB_ABSENT` or `DB_BASELINE_EMPTY` **and** `EXT_CLEAR`, with both proven, yields `PRISTINE`. `DB_NONPRISTINE`,
`DB_UNPROVEN`, `EXT_PRESENT` and `EXT_UNPROVEN` each make the database not pristine.

Each inspection result carries `proven: boolean`, true iff every required table, page and external location was
readable and inspectable. A readable database result also carries `db_uuid`, `run_counter`, `last_run_id`, and the
filesystem identity `dev`/`ino` of the opened file (`null` when the file is absent or the field is not established).
`D.proven`, `E.proven`, `D2.proven` and `E2.proven` in §4.3 refer to this field.

**SQLite open rule (normative).** `inspect_database_state()` and `inspect_canonical_readonly()` open the canonical
path **read-only** (`SQLITE_OPEN_READONLY`; no `SQLITE_OPEN_CREATE`, no read-write connection). A missing path yields
`DB_ABSENT` and MUST NOT create a file. No bootstrap step opens the canonical path read-write before the bootstrap
transaction has committed and been published. `BEGIN IMMEDIATE` is never treated as non-creating: it is issued only
on an already-existing staging database file.

**Inventory of durable operational stores (exhaustive as specified).**

| # | Store | Specified in | Any row — including these states — makes the database not pristine |
|---|---|---|---|
| 1 | `notification_admissions` | §9.1.1 | every admission in any state (`ADMITTED` … `RECONCILIATION_REQUIRED`), including duplicate-window rows |
| 2 | notification profile records | §9.1.1 | any profile (active, expired or revoked) |
| 3 | `kf_runtime` | §9.1.5 | identity, run metadata, `restore_state` |
| 4 | `kf_clock_guard` | §9.1.4 | the high-water row |
| 5 | `executions`, `outbox`, `effect_attempts` | §8.13 | any execution, outbox or effect-attempt row in any state |
| 6 | approval store | §1.5, §8.3 | any approval record in any state |
| 7 | device registry | §10.1, §10.3 | any paired, revoked or pending device |
| 8 | `daemon_nonce` store | §10.3 | any nonce row |
| 9 | per-device sequence state | §10.3 | any sequence counter or high-water row |
| 10 | idempotency records and reservations | §8.13, §10.3 | any idempotency or reservation row |
| 11 | tombstones (sequence tombstones, recovered tombstones) | §9.1.6, §10.3 | any tombstone row, permanent or otherwise |
| 12 | `outbound_events` ledger | §9.1.6 | **any** ledger row: `PENDING`, recorded 2xx/non-2xx/timeout/reset outcome, or `AMBIGUOUS` |
| 13 | `peer_seq_allocations` | §9.1.6 | any per-peer `seq` allocation or watermark row |
| 14 | peer reconciliation and inventory records | §9.1.6 §9 | any reconciliation result, evidence or release-decision row |
| 15 | memory-engine tables | §7.4 | any memory or embedding row |
| 16 | audit records | §7.9, §9.1.1 | any admission, approval, effect, restore or bootstrap audit row |

**3.3 Out-of-database durable state (mandatory, including when the database file is absent).** Bootstrap also
requires that no durable KyawForge state outside the database records prior operation. The trust anchor must be
**absent** for bootstrap classification (a present anchor is classified by rows 6–13 of §4 and never reaches
bootstrap), and every location in the following closed manifest must be inspected:

| # | Out-of-database location | Present means |
|---|---|---|
| O1 | trust anchor (all configured anchor backends) | prior boot/run state; rows 6–13, never bootstrap |
| O2 | vault material: vault ciphertext/header and key directory | a vault was provisioned |
| O3 | wrapped `MK`, recovery blob or passphrase-derived key material | vault key state exists |
| O4 | update journal, staging tree or `current`/`previous` swap state | an update was staged or applied |
| O5 | recovery/rotation journal | a restore/rotation was in progress |
| O6 | backup marker, backup manifest or backup lock | a backup was taken or is running |
| O7 | exported reconciliation file or reconciliation evidence | prior admissions/effects are being reconciled |
| O8 | any other durable operational state declared by deployment configuration (pairing artifacts, exported audit, bootstrap inspection manifest, operator notes) | prior or concurrent operation may exist |

**Bootstrap-bound artifacts (B1/B2/B3; not general O-state).** These are allowed only while a bootstrap `INTENT` is
present and only in the exact forms below. They are not prior operation when they match the INTENT; they are
`FOREIGN`/`UNPROVEN` and force quarantine otherwise.

| # | Artifact | Allowed form |
|---|---|---|
| B1 | staging directory `<db_dir_realpath>/.kyawforge-bootstrap-<db_uuid>-<file_lease>` | mode `0700`, not a symlink, same device as `db_dir_realpath`; contains `lease.json`, `identity.json`, `db.sqlite` and transient SQLite sidecars during staging |
| B2 | `lease.json` inside B1 | written **immediately after B1 is exclusively created and before the staging DB exists**; canonical JSON `{schema:"kf.bootstrap_lease/v1", db_uuid, run_id, file_lease, db_path, db_dir_realpath, staging_dir, created_at, record_hash, receipt_mac}` |
| B3 | `identity.json` inside B1 | written **immediately after the staging DB is exclusively created and before SQLite opens it**; canonical JSON `{schema:"kf.bootstrap_identity/v1", db_uuid, run_id, file_lease, db_path, staging_dir, staging_db_name:"db.sqlite", staging_dev, staging_ino, size_at_creation:0, created_at, record_hash, receipt_mac}` |

**Receipt authentication.** `record_hash` is an unkeyed hash used only for corruption detection; it does **not**
authenticate file ownership. `receipt_mac` is HMAC-SHA256 over the canonical receipt without that field, keyed by
the 256-bit `receipt_key` held only in the anchor INTENT. B2/B3 are `MATCHING` only if every field equals the INTENT,
the path/lease are exact, `receipt_mac` verifies, and (for B3) the actual staging DB `dev`/`ino` equals
`staging_dev`/`staging_ino`. A missing `receipt_key` or MAC failure is `FOREIGN`.

**B1/B2/B3 validation (blocking rules).**

- B1 absent: no staging state; B2/B3 must also be absent.
- B1 present and **B2 absent**: `FOREIGN/UNPROVEN` ⇒ `QUARANTINE`. A new B2 is **never** created around an
  already-existing B1 or staging DB.
- B2 present, staging DB absent, B3 absent: permitted only to create the staging DB and then B3.
- B2 present, staging DB absent, B3 present: `UNPROVEN` (receipt without DB) ⇒ `QUARANTINE`.
- B2 present, staging DB present, B3 absent: `UNPROVEN` (identity unproven) ⇒ `QUARANTINE`.
- B2/B3 present, staging DB present, actual `dev`/`ino` match B3: `MATCHING`.
- Any field/MAC/path/lease/`dev`/`ino` mismatch: `FOREIGN` ⇒ `QUARANTINE`.
- B1/B2/B3 with no bootstrap INTENT are ordinary external state (O8) and force `QUARANTINE`; they are never adopted.

The manifest is closed: a deployment MUST declare every additional durable location it uses; an undeclared location
is not silently ignored. Each location yields exactly one of `ABSENT`, `PRESENT`, `UNKNOWN`.

- **Initial `EXT_CLEAR`** (no bootstrap INTENT) iff every O1–O8 location is `ABSENT` and inspectable, the anchor is
  absent, and B1/B2 are `ABSENT`.
- **`EXT_CLEAR_BOOTSTRAP(anchor)`** iff O1 is exactly the recorded bootstrap `INTENT`, B1/B2/B3 are `ABSENT` or
  `MATCHING`, every O2–O8 location is `ABSENT`, and every location is inspectable. B2/B3 `MATCHING` requires the
  exact INTENT fields, MAC verification and B3 `dev`/`ino` equality; any `FOREIGN`/`UNPROVEN` or extra state is not
  clear.
- `EXT_PRESENT` if any O-location is `PRESENT` or B1/B2/B3 is `FOREIGN`/`UNPROVEN`.
- `EXT_UNPROVEN` if any location is `UNKNOWN`, unreadable or uninspectable.
- `EXT_PRESENT` and `EXT_UNPROVEN` are both **not pristine** and force `QUARANTINE`; they never permit
  `BOOTSTRAP_NEW`.

**File absence is not a bypass.** `DB_ABSENT` does not skip this subsection. An absent database file with vault
material, an update/recovery journal, a backup marker, an exported reconciliation file, any other durable
operational state, or any uninspectable location is **not pristine** and is classified by row 3
(`QUARANTINE`), never by row 1. An absent file with every location positively proven `ABSENT` and no bootstrap
INTENT is row 1 and may start a bootstrap. A positive proof of absence is required; "not found" without an
inspectable location is `EXT_UNPROVEN`.

After a bootstrap INTENT exists, a `DB_ABSENT` canonical path with matching B1/B2 is **row 11 staging recovery**,
not row 1; the canonical path is still absent and is never opened read-write to "discover" it. An absent file and an
initialised-but-empty file are distinguished explicitly: the former is never created by SQLite; a staging database
is created exclusively under B1, and only its committed, verified file is published to the canonical path after
`EXT_CLEAR_BOOTSTRAP(anchor)` and the bootstrap transaction commit. The latter is verified store-by-store against
this inventory **and** §9.1.5 §3.3, then bootstrapped. Emptiness of one application table is never sufficient
evidence, and the absence of `notification_admissions` rows does **not** imply the absence of ledger, peer, outbox,
tombstone, nonce or audit rows.

**4. Canonical boot classification (the only authoritative table).** Cross-artifact atomicity is impossible, so the
protocol tolerates **exactly four** INTENT partial states and quarantines every other combination. `A` is the anchor,
`D` the database; `(k, q)` a completed pair; `{r, k+1}` a normal intent; `{r, 1, bootstrap}` a bootstrap intent.
Rows are mutually exclusive and exhaustive.

| # | Anchor | Database | Classification | Action |
|---|---|---|---|---|
| 1 | absent | file absent **and** §9.1.5 §3.3 `EXT_CLEAR` (all O-locations positively ABSENT) | first initialisation | `BOOTSTRAP_NEW` |
| 2 | absent | present and **`DB_BASELINE_EMPTY`** (§9.1.5 §3.2 inventory) **and** §9.1.5 §3.3 `EXT_CLEAR` | initialisation of an empty database | `BOOTSTRAP_NEW` |
| 3 | absent | **every other absent-anchor state:** present and not `DB_BASELINE_EMPTY` (any identity/run/inventory row or unknown/newer `schema_epoch`), `DB_UNPROVEN`, or `EXT_PRESENT`/`EXT_UNPROVEN` at any §9.1.5 §3.3 location (including when the database file is absent) | identity exists without its anchor, external state exists without a database, or pristine cannot be proven | `QUARANTINE` |
| 4 | unreadable, checksum/auth-invalid, or unwritable | any | trust unavailable | `QUARANTINE` (never bootstrap) |
| 5 | readable, `A.db_uuid ≠ D.db_uuid` (including `D` absent) | — | different database | `QUARANTINE` |
| 6 | CLEAN `(k, q)` | `(k, q)` exact **and** (no cleanup record, or every remaining B1/B2/B3 matches the CLEAN cleanup record and is absent/matching) | last boot completed; cleanup complete or idempotently resumable | `BOOT_FRESH` (after idempotent cleanup) |
| 7 | CLEAN `(k, q)` | anything else: `(k, r≠q)`, `(k±1, ·)`, `D` absent, `D` pristine under §9.1.5 §3.2 **and** §9.1.5 §3.3, or a foreign/mismatched B1/B2/B3 artifact against the CLEAN cleanup record | restore, stale copy, unrecorded commit, corruption, foreign cleanup artifact | `QUARANTINE` |
| 8 | INTENT, completed `(k, q)`, intent `{r, k+1, bootstrap=false}` | `(k, q)` exact | crash before the database commit | `RECOVERY_PRE_DB_COMMIT` |
| 9 | same | `(k+1, r)` exact | crash after the database commit, before CLEAN | `RECOVERY_POST_DB_COMMIT` |
| 10 | same | any other state | unmatched pair | `QUARANTINE` |
| 11 | INTENT, completed `null`, intent `{r, 1, bootstrap=true}` | `DB_ABSENT` or `DB_BASELINE_EMPTY`, **and** `EXT_CLEAR_BOOTSTRAP(anchor)` (B1/B2/B3 `ABSENT` or `MATCHING`); canonical path never created by SQLite; staging sub-state **S0–S4** (§4.7) | crash before the bootstrap database commit | `RECOVERY_BOOTSTRAP_PRE_COMMIT` |
| 12 | same | canonical `db_uuid = A.db_uuid`, `run_counter = 1`, `last_run_id = r`, canonical `dev`/`ino` exactly equal to B3 `staging_dev`/`staging_ino`, **and** B2/B3 `MATCHING`; staging sub-state **P1–P2** (§4.7) | crash after the bootstrap commit, before CLEAN | `RECOVERY_BOOTSTRAP_POST_COMMIT` |
| 13 | same | any other state, including canonical 0-byte/partial/malformed, B1 present without B2, DB present without B3, receipt MAC/field mismatch, canonical inode ≠ B3, staging `FOREIGN`/`UNPROVEN`, or a path/lease/identity mismatch; P3/P4 (§4.7) | unmatched, foreign or unattributable database | `QUARANTINE` |
| 14 | any | a write would decrease the counter or skip more than one | non-monotonic | `QUARANTINE` |
| 15 | any | the exclusive boot lock cannot be acquired | concurrent boot | exit, no state change |

Rows 11–12 require the only out-of-database state to be the recorded bootstrap `INTENT` plus B1/B2/B3 `ABSENT` or `MATCHING`; any O2–O8 location that is PRESENT/UNKNOWN or B1/B2/B3 `FOREIGN`/`UNPROVEN` moves the case to row 13. Rows 1–2 require **both** `DB_SIDE_PRISTINE` and `EXT_CLEAR`; row 3 is the catch-all for an absent anchor, including a `DB_ABSENT` file with external state.

**4.1 The only narrow exceptions.** Row 8 is the **only** case in which `A.run_counter > D.run_counter` may proceed
and row 9 the **only** case in which `A.run_counter < D.run_counter` may proceed; both require `phase=INTENT` with
exact completed and intent pairs. Rows 11–12 are the only permitted bootstrap partial states and require the
`bootstrap=true` flag with the exact recorded identity. No other absent-anchor, anchor-ahead, database-ahead,
equal-counter-different-id, or bootstrap-shaped state proceeds. In particular, rows 1–2 are never reached on
`DB_ABSENT` alone: `EXT_CLEAR` is a required conjunct.

**4.2 Mutually exclusive boot branches (each terminates).**

**A — `BOOTSTRAP_NEW`** (rows 1–2). Under the boot lock, prove **both** `DB_SIDE_PRISTINE` (§9.1.5 §3.2 inventory)
**and** `EXT_CLEAR` (§9.1.5 §3.3). For a `DB_ABSENT` file, `EXT_CLEAR` is still mandatory: file absence is never a
bypass. If either half is `NONPRISTINE`/`PRESENT`/`UNPROVEN`, return `QUARANTINE` and never mint an identity. Mint
**exactly one** `db_uuid`, one `run_id` (counter 1), one 128-bit `file_lease` and one 256-bit `receipt_key`; resolve
`db_dir_realpath` and derive `staging_dir`. Durably persist anchor `INTENT {bootstrap=true, db_uuid, completed=null,
intent={r,1,db_path,db_dir_realpath,staging_dir,file_lease,receipt_key}}` **before any file creation**. Then run
`BS_PREPARE(anchor)` (exclusive B1, B2 lease before DB, exclusive DB, B3 identity receipt after DB),
`BS_COMMIT(anchor)` (one bootstrap transaction on the staging DB) and `BS_PUBLISH(anchor)` (atomic no-replace
publish of the committed staging DB, verified against B3 `dev`/`ino`, with both source and destination directory
fsyncs). Persist `CLEAN_WITH_CLEANUP (db_uuid, 1, r)` only after the canonical file and both directory fsyncs are
verified; then run idempotent cleanup. The canonical path is never opened read-write by this branch; SQLite never
creates it.

**B — `RECOVERY_BOOTSTRAP_PRE_COMMIT`** (row 11). Reuse the **persisted** `A.db_uuid`, `A.intent.run_id`,
`A.intent.file_lease`, `A.intent.receipt_key`, `A.intent.db_path`, `A.intent.db_dir_realpath` and
`A.intent.staging_dir`. Do not mint a second identity, do not overwrite/delete/re-sign the intent, and do not treat
this as a fresh bootstrap. Verify the path and lease, inspect staging state S0–S4 (§4.7): create B1+B2 only when B1 is
absent (S0), create the staging DB+B3 only when B2 is matching and the DB/B3 are absent (S1), run the bootstrap
transaction exactly once if the B3 identity matches (S2), publish if already committed (S3), and `QUARANTINE` on
missing B2 with an existing B1/DB, missing B3 with an existing DB, B3 without a DB, `dev`/`ino` mismatch, MAC/field
mismatch, `FOREIGN` or `UNPROVEN` (S4). Then persist `CLEAN_WITH_CLEANUP (A.db_uuid, 1, A.intent.run_id)` after canonical verification and both directory
fsyncs, and run idempotent cleanup.

**C — `RECOVERY_BOOTSTRAP_POST_COMMIT`** (row 12). Perform **no** database mutation. Verify the canonical `D` is
exactly the recorded identity and pair, that canonical `dev`/`ino` equals B3 `staging_dev`/`staging_ino`, and that
staging is P1–P2 (§4.7); persist `CLEAN_WITH_CLEANUP (A.db_uuid, 1, A.intent.run_id)` and run idempotent cleanup.
A repeated crash re-enters row 12 and is idempotent. A canonical 0-byte/partial/malformed file, a missing/mismatched B2/B3, a
different inode (P3), or any receipt mismatch (P4) is row 13 `QUARANTINE`, never overwritten from staging.

**D — `BOOT_FRESH`** (row 6). Before minting a new `run_id`, if `CLEAN.cleanup` is present, run
`CLEANUP_RECOVERY` (§4.7): verify any remaining B1/B2/B3 against the CLEAN cleanup record, clean a matching subset
idempotently with per-step directory fsync, and `QUARANTINE` on a foreign/mismatched artifact. Only then mint a new
`run_id`; durably persist `INTENT {bootstrap=false, db_uuid, completed=(k,q), intent={r,k+1}}`; then the database
transaction `(k+1, r)` with invalidation, rebaseline and audit; then `CLEAN (k+1, r)` with `cleanup=null`. A crash
before the commit lands in row 8; after it, row 9. A crash during `CLEANUP_RECOVERY` leaves CLEAN and a matching
subset, so the next boot repeats cleanup; it is not quarantined merely for the crash.

**E — `RECOVERY_PRE_DB_COMMIT`** (row 8). Reuse the persisted intent; run the pending database transaction exactly
once; then `CLEAN (k+1, r)`.

**F — `RECOVERY_POST_DB_COMMIT`** (row 9). **No** database mutation; only `CLEAN (k+1, r)`.

**4.3 Pseudocode (normative; every label defined, every variable initialised).**

```text
acquire_exclusive_boot_lock()                 # row 15 -> exit, no state change
A := read_anchor()                            # checksum/auth verified; fail -> row 4
D := inspect_database_state()                 # READ-ONLY; never creates the canonical file
E := inspect_external_state(allow_anchor=ABSENT, allow_staging=ABSENT)
row := classify(A, D, E)                      # rows 1-3 consume E; rows 4-15 as specified

DB_SIDE_OK := (D.state in {DB_ABSENT, DB_BASELINE_EMPTY}) and D.proven
EXT_OK      := (E.state == EXT_CLEAR) and E.proven
PRISTINE    := DB_SIDE_OK and EXT_OK

switch row:
  QUARANTINE:               audit_quarantine(); return STOPPED
  BOOTSTRAP_NEW:
      if not PRISTINE:      audit_quarantine('NOT_PRISTINE'); return STOPPED
      u := mint_uuid(); r := mint_run_id(); lease := mint_file_lease(); rk := mint_receipt_key()
      db_dir_realpath := realpath(parent(db_path))
      staging_dir := join(db_dir_realpath, '.kyawforge-bootstrap-' + u + '-' + lease)
      anchor := INTENT{bootstrap=true, db_uuid=u, completed=null,
                       intent={r, 1, db_path, db_dir_realpath, staging_dir, file_lease=lease, receipt_key=rk}}
      write_anchor(anchor)                   # INTENT durable BEFORE any file creation
      if D.state == DB_BASELINE_EMPTY: goto BS_DIRECT(anchor)
      else:                            goto BS_PREPARE(anchor)   # D.state == DB_ABSENT
  RECOVERY_BOOTSTRAP_PRE_COMMIT:
      anchor := A
      if D.state == DB_BASELINE_EMPTY and staging_absent(A): goto BS_DIRECT(anchor)
      else: goto BS_PREPARE(anchor)
  RECOVERY_BOOTSTRAP_POST_COMMIT:
      S := inspect_staging_state(A)          # P1 | P2 | P3 | P4
      if S.state not in {P1, P2}: audit_quarantine('STAGING_FOREIGN_OR_INODE_MISMATCH'); return STOPPED
      write_anchor(CLEAN(A.db_uuid, 1, A.intent.run_id))
      cleanup_staging(A)                     # only after CLEAN; never touches canonical
      return READY
  BOOT_FRESH:
      if A.cleanup != null: goto CLEANUP_RECOVERY(A)
      else: goto BOOT_FRESH_START(A)
  RECOVERY_PRE_DB_COMMIT:   anchor := A; goto NORMAL_COMMIT(anchor)
  RECOVERY_POST_DB_COMMIT:  write_anchor(CLEAN(A.db_uuid, A.intent.run_counter, A.intent.run_id))
                            return READY

CLEANUP_RECOVERY(A):                          # post-CLEAN, idempotent staging cleanup
  verify A.phase == CLEAN and A.cleanup != null
  if no B1/B2/B3/staging DB exists: goto BOOT_FRESH_START(A)
  if not B1 exists: audit_quarantine('ORPHAN_STAGING_ARTIFACT'); return STOPPED
  if not is_dir_not_symlink(B1): audit_quarantine('CLEANUP_STAGING_NOT_DIRECTORY'); return STOPPED
  if B2 exists and not B2_matches_cleanup(A): audit_quarantine('CLEANUP_B2_MISMATCH'); return STOPPED
  if B3 exists and not B3_matches_cleanup(A): audit_quarantine('CLEANUP_B3_MISMATCH'); return STOPPED
  if staging DB exists and not inode_matches(A.cleanup.db_dev, A.cleanup.db_ino, staging DB):
      audit_quarantine('CLEANUP_DB_INODE_MISMATCH'); return STOPPED
  if any file in B1 is not exactly B2, B3 or the staging DB:
      audit_quarantine('CLEANUP_FOREIGN_FILE'); return STOPPED
  if B2 exists: unlink(B2); fsync(B1)
  if B3 exists: unlink(B3); fsync(B1)
  if staging DB exists: unlink(staging DB); fsync(B1)
  if B1 is empty: rmdir(B1); fsync(parent(B1))
  else: audit_quarantine('CLEANUP_B1_NOT_EMPTY'); return STOPPED
  goto BOOT_FRESH_START(A)

BOOT_FRESH_START(A):                          # normal boot after any authorized cleanup
  r := mint_run_id()
  anchor := INTENT{bootstrap=false, db_uuid=D.db_uuid,
                   completed={D.run_counter, D.last_run_id},
                   intent={r, D.run_counter+1, null, null, null, null, null}}
  write_anchor(anchor); goto NORMAL_COMMIT(anchor)

BS_DIRECT(anchor):                            # canonical file already exists (DB_BASELINE_EMPTY)
  E2 := inspect_external_state(allow_anchor=anchor, allow_staging=ABSENT)
  if not ((E2.state == EXT_CLEAR_BOOTSTRAP) and E2.proven):
      audit_quarantine('EXTERNAL_NOT_CLEAR'); return STOPPED
  D2 := inspect_database_state()             # read-only; file already exists
  if not ((D2.state == DB_BASELINE_EMPTY) and D2.proven):
      audit_quarantine('NOT_BASELINE_EMPTY'); return STOPPED
  db := sqlite_open_existing(anchor.intent.db_path, READ_WRITE)  # no SQLITE_OPEN_CREATE
  if fstat(db).dev != D2.dev or fstat(db).ino != D2.ino:
      close(db); audit_quarantine('FILE_IDENTITY_CHANGED'); return STOPPED
  PRAGMA journal_mode=WAL; PRAGMA synchronous=FULL
  BEGIN IMMEDIATE
    if committed_identity_or_run_exists(db):
      ROLLBACK; audit_quarantine('UNEXPECTED_IDENTITY'); return STOPPED
    create_schema_idempotent(anchor.db_uuid)
    write_identity(anchor.db_uuid)
    write_run(run_counter=1, run_id=anchor.intent.run_id)
    startup_invalidation(); rebaseline(); audit('BOOTSTRAP')
  COMMIT
  PRAGMA wal_checkpoint(TRUNCATE); close(db)
  C := inspect_canonical_readonly()
  if not (C.exact_pair(anchor.db_uuid, 1, anchor.intent.run_id) and C.proven):
      audit_quarantine('COMMIT_NOT_VISIBLE'); return STOPPED
  write_anchor(CLEAN(anchor.db_uuid, 1, anchor.intent.run_id))
  return READY

BS_PREPARE(anchor):                           # DB_ABSENT mode only; no canonical creation
  verify_path_and_lease(anchor)               # realpath(db_dir), staging_dir, file_lease, receipt_key exact
  if canonical_path_exists(anchor.intent.db_path):
      C := inspect_canonical_readonly()
      if (C.exact_pair(anchor.db_uuid, 1, anchor.intent.run_id) and C.proven
          and B2_matches(anchor) and identity_receipt_exists(anchor.intent.staging_dir)
          and B3_matches(anchor, C)):
          write_anchor(CLEAN(anchor.db_uuid, 1, anchor.intent.run_id)); cleanup_staging(anchor); return READY
      audit_quarantine('CANONICAL_PRESENT_NOT_OURS'); return STOPPED
  if not staging_dir_exists(anchor.intent.staging_dir):
      mkdir_exclusive(anchor.intent.staging_dir, 0700); fsync(parent(anchor.intent.staging_dir))
      write_lease_exclusive(anchor.intent.staging_dir, lease_payload(anchor)); fsync(anchor.intent.staging_dir)
  else:
      if not is_dir_not_symlink(anchor.intent.staging_dir):
          audit_quarantine('STAGING_NOT_DIRECTORY'); return STOPPED
      if not lease_file_exists(anchor.intent.staging_dir):
          audit_quarantine('MISSING_LEASE_WITH_EXISTING_STAGING'); return STOPPED
      if not B2_matches(anchor):
          audit_quarantine('LEASE_MISMATCH'); return STOPPED
  if staging_db_exists(anchor.intent.staging_dir):
      if not identity_receipt_exists(anchor.intent.staging_dir):
          audit_quarantine('IDENTITY_RECEIPT_MISSING'); return STOPPED
      if not B3_matches(anchor, fstat(staging_db_path(anchor))):
          audit_quarantine('IDENTITY_RECEIPT_MISMATCH'); return STOPPED
  else:
      if identity_receipt_exists(anchor.intent.staging_dir):
          audit_quarantine('RECEIPT_WITHOUT_DB'); return STOPPED
      fd := open_exclusive_no_follow(staging_db_path(anchor), 0600)
      st := fstat(fd); fsync(fd); close(fd); fsync(anchor.intent.staging_dir)
      write_identity_exclusive(anchor.intent.staging_dir, identity_payload(anchor, st.st_dev, st.st_ino))
      fsync(anchor.intent.staging_dir)
  goto BS_COMMIT(anchor)

BS_COMMIT(anchor):                            # staging database transaction, exactly once
  E2 := inspect_external_state(allow_anchor=anchor, allow_staging=anchor.intent.staging_dir)
  if not ((E2.state == EXT_CLEAR_BOOTSTRAP) and E2.proven):
      audit_quarantine('EXTERNAL_NOT_CLEAR'); return STOPPED
  S := inspect_staging_state(anchor)
  switch S.state:
    S0, S1: goto BS_PREPARE(anchor)           # missing staging artifacts; create them
    S2:                                      # 0-byte or valid empty/uncommitted staging DB
        if not (identity_receipt_exists(anchor.intent.staging_dir)
                and B3_matches(anchor, fstat(staging_db_path(anchor)))):
            audit_quarantine('IDENTITY_RECEIPT_MISMATCH'); return STOPPED
        db := sqlite_open_existing(staging_db_path(anchor), READ_WRITE)  # no CREATE
        if not B3_matches(anchor, fstat(db)):
            close(db); audit_quarantine('IDENTITY_CHANGED_ON_OPEN'); return STOPPED
        PRAGMA journal_mode=WAL; PRAGMA synchronous=FULL
        BEGIN IMMEDIATE
          if committed_identity_or_run_exists(db):
            ROLLBACK; goto S3_CHECK              # committed by an earlier crash
          create_schema_idempotent(anchor.db_uuid)
          write_identity(anchor.db_uuid)
          write_run(run_counter=1, run_id=anchor.intent.run_id)
          startup_invalidation(); rebaseline(); audit('BOOTSTRAP')
        COMMIT
        PRAGMA wal_checkpoint(TRUNCATE); close(db)
        if not B3_matches(anchor, fstat(staging_db_path(anchor))):
            audit_quarantine('IDENTITY_CHANGED_AFTER_COMMIT'); return STOPPED
        if sqlite_sidecars_exist(staging_db_path(anchor)): audit_quarantine('STAGING_SIDECARS'); return STOPPED
        if not staging_integrity_ok(anchor): audit_quarantine('STAGING_INTEGRITY'); return STOPPED
        goto BS_PUBLISH(anchor)
    S3_CHECK:
        S3 := inspect_staging_state(anchor)
        if S3.state == S3: goto BS_PUBLISH(anchor)
        audit_quarantine('STAGING_NOT_COMMITTED'); return STOPPED
    S3:
        if not (identity_receipt_exists(anchor.intent.staging_dir)
                and B3_matches(anchor, fstat(staging_db_path(anchor)))):
            audit_quarantine('IDENTITY_RECEIPT_MISMATCH'); return STOPPED
        goto BS_PUBLISH(anchor)               # committed staging DB, exact identity
    S4: audit_quarantine('STAGING_FOREIGN_OR_UNPROVEN'); return STOPPED

BS_PUBLISH(anchor):                           # atomic no-replace publish; no DB mutation
  E3 := inspect_external_state(allow_anchor=anchor, allow_staging=anchor.intent.staging_dir)
  if not ((E3.state == EXT_CLEAR_BOOTSTRAP) and E3.proven):
      audit_quarantine('EXTERNAL_NOT_CLEAR_BEFORE_PUBLISH'); return STOPPED
  if canonical_path_exists(anchor.intent.db_path):
      C := inspect_canonical_readonly()
      if (C.exact_pair(anchor.db_uuid, 1, anchor.intent.run_id) and C.proven
          and B2_matches(anchor) and identity_receipt_exists(anchor.intent.staging_dir)
          and B3_matches(anchor, C)):
          clean := CLEAN_WITH_CLEANUP(anchor)   # authenticated cleanup evidence
          write_anchor(clean)
          cleanup_staging_from_clean(clean)     # idempotent; fsync each step
          return READY
      audit_quarantine('CANONICAL_NOT_OURS'); return STOPPED
  fsync(staging_db_path(anchor))
  if not publish_noreplace_and_fsync(staging_db_path(anchor), anchor.intent.db_path,
                                     anchor.intent.staging_dir, parent(anchor.intent.db_path)):
      audit_quarantine('PUBLISH_OR_DIRECTORY_FSYNC_FAILED'); return STOPPED
  C := inspect_canonical_readonly()
  if not (C.exact_pair(anchor.db_uuid, 1, anchor.intent.run_id) and C.proven
          and B2_matches(anchor) and B3_matches(anchor, C)):
      audit_quarantine('PUBLISH_NOT_VISIBLE_OR_INODE_MISMATCH'); return STOPPED
  clean := CLEAN_WITH_CLEANUP(anchor)
  write_anchor(clean)                           # only after both dir fsyncs + canonical verify
  cleanup_staging_from_clean(clean)
  return READY

NORMAL_COMMIT(anchor):                        # non-bootstrap database work, exactly once
  k := anchor.completed.run_counter; q := anchor.completed.run_id
  r := anchor.intent.run_id
  BEGIN IMMEDIATE
    if not (D.db_uuid == anchor.db_uuid and D.run_counter == k and D.last_run_id == q):
      ROLLBACK; audit_quarantine('PAIR_MISMATCH'); return STOPPED
    write_run(run_counter=k+1, run_id=r)
    startup_invalidation(); rebaseline(); audit('BOOT')
  COMMIT
  write_anchor(CLEAN(anchor.db_uuid, k+1, r))
  return READY
```

Every path ends in `READY` or `STOPPED`; `NORMAL_COMMIT` is never reached from a bootstrap row and `BS_COMMIT` is
never reached from a CLEAN row, so no assertion is applied to a database pair that does not exist.

`inspect_external_state(allow_anchor=ABSENT, allow_staging=ABSENT)` requires the anchor and B1/B2 to be absent;
`BS_DIRECT` and `BS_COMMIT` use `EXT_CLEAR_BOOTSTRAP(anchor)`, which allows only the exact recorded bootstrap
`INTENT` and B1/B2 `ABSENT` or `MATCHING`, with every O2–O8 location still `ABSENT`. The second inspection is a
re-read immediately before opening the staging/existing database, not an atomic snapshot of all external locations:
an observed `PRESENT`/`UNKNOWN` or `FOREIGN` causes `ROLLBACK`/`STOPPED`, while an unobservable concurrent change
remains the explicit limitation stated in §9.1.5 §8. SQLite opens only an existing staging or canonical file; no
bootstrap step uses `SQLITE_OPEN_CREATE` on the canonical path.

**4.4 Atomicity, durability, lock order.** Lock order: boot lock → anchor read → canonical read-only → external-state
inspection → anchor INTENT write → (`BS_PREPARE` B1 create → B2 lease → staging DB → B3 identity receipt →
`BS_COMMIT` external re-inspection → staging transaction/commit → `BS_PUBLISH` no-replace publish with B3 inode
verification and **both source and destination directory fsyncs**) or (`BS_DIRECT` existing-file
transaction/commit) → canonical read-only verification → anchor CLEAN write with cleanup record → idempotent
staging cleanup. Anchor writes are atomic (rename + fsync, or secure-storage transaction) with a checksum. The
bootstrap transaction is atomic and durable (`synchronous=FULL`); staging uses WAL with a
`wal_checkpoint(TRUNCATE)` and clean close before publish. CLEAN is not written until both directory fsyncs and the
canonical inode/identity check succeed. The external-state inspection is repeated before the
transaction and again before publish, and is **not** an atomic snapshot of every external store: an observed
`PRESENT`/`UNKNOWN` aborts, while
an unobservable concurrent change remains the limitation in §9.1.5 §8. Crash after the INTENT write lands in row 8 or
11; crash after the database commit lands in row 9 or 12; crash during the CLEAN write leaves the INTENT (atomic
write fails whole) and re-enters the same recovery row. Crash after CLEAN before/during cleanup leaves CLEAN plus a
matching subset; `CLEANUP_RECOVERY` resumes idempotently. No path reaches `READY` before the matching CLEAN is durable,
and no path repeats a database startup mutation because branch C/F never touch the database and branches B/E assert
the exact prior pair. The canonical path is never opened read-write before the bootstrap transaction commits, so
SQLite cannot create it ahead of the INTENT-authorized staging/publish sequence.

**4.5 Prohibitions.** While `phase=INTENT` (bootstrap or normal): no new run id, no second `db_uuid`, no intent
replacement, deletion, re-signing or supersession, no fresh boot, no bootstrap attempt, and no second database
startup transaction. A retry is only branch B, C, E or F with the persisted values. Bootstrap additionally forbids:
opening the canonical path read-write before the bootstrap transaction commits; using `SQLITE_OPEN_CREATE` on the
canonical path; letting SQLite create the canonical file; using a replacing `rename`; adopting a zero-byte, partial
or malformed canonical file; deleting or truncating a foreign staging artifact; publishing without the exact
INTENT-bound lease and B3 file identity; creating B2 around an existing B1 or staging DB; creating B3 around an
existing DB or without the exact `fstat`; adopting a DB whose `dev`/`ino` does not equal B3; and accepting an
unkeyed `record_hash` as ownership authentication.

**4.6 Anchor absent after a database initialisation commit.** If the database holds an identity but the anchor is
absent (row 3), or if the database file is absent while any §9.1.5 §3.3 location is PRESENT or UNKNOWN (also row 3),
or if B1/B2/B3 exist without a matching bootstrap INTENT **or matching CLEAN cleanup record**, the only permitted
outcome is `QUARANTINE`: there is no durable bootstrap intent or completed-bootstrap cleanup record to prove the exact
identity, and a second bootstrap would mint a second identity or orphan external state. The anchor must never be
recreated silently, and a staging artifact is never adopted without an exact INTENT-bound lease and B3 identity
receipt, or without a matching CLEAN cleanup record for authorized post-CLEAN cleanup.

**4.7 SQLite file creation and bootstrap staging (normative).** SQLite may create a missing database file when a
read-write connection is opened, before `BEGIN IMMEDIATE`. v1.4.0 opened the canonical path and then sampled `D2`, so a
`DB_ABSENT` state could become an unattributable zero-byte canonical file. v1.4.1 therefore **never opens the
canonical path read-write before the bootstrap transaction commits**. Two modes are used:

- **Direct mode** (`DB_BASELINE_EMPTY`): the canonical file already exists with the baseline schema and no
  identity/run/operational rows. SQLite opens that existing file read-write (no creation) and runs the one bootstrap
  transaction. There is no staging directory and no publish.
- **Staging mode** (`DB_ABSENT`): after the durable bootstrap INTENT, create B1/B2 and `db.sqlite` with exclusive
  primitives; SQLite opens only the existing staging file; commit; checkpoint; close; publish atomically no-replace to
  the canonical path; CLEAN. The canonical path is never opened read-write by this mode.

**Staging states S0–S4 (row 11, before the bootstrap transaction commits).**

| State | Durable evidence | Permitted action |
|---|---|---|
| **S0** | B1/B2/B3 absent; staging DB absent; canonical absent | `mkdir` B1 exclusively, write B2 exclusively, then S1 |
| **S1** | B1/B2 matching; staging DB absent; B3 absent | Create staging DB exclusively, `fstat` it, write B3 identity receipt, then S2 |
| **S2** | B1/B2/B3 matching; staging DB zero-byte or valid empty with no identity/run row; actual `dev`/`ino` equals B3 | Open existing staging DB read-write; run the bootstrap transaction **once**; checkpoint and close; then S3 |
| **S3** | B1/B2/B3 matching; staging DB committed, `db_uuid`/`run_counter=1`/`last_run_id` exactly match INTENT; actual `dev`/`ino` equals B3 | Publish atomically; CLEAN after canonical verification |
| **S4** | B1 present without B2; B2/B3 foreign; staging DB present without B3; B3 present without DB; `dev`/`ino` mismatch; MAC/field/path/lease mismatch; symlink; extra file; unreadable; malformed/partial schema without identity | `QUARANTINE`; never delete, truncate, adopt or re-run |

**Post-commit states P1–P4 (row 12, after the bootstrap transaction committed).**

| State | Durable evidence | Permitted action |
|---|---|---|
| **P1** | canonical committed exact pair; canonical `dev`/`ino` equals B3; B2/B3 matching; staging DB absent | CLEAN only; remove B2/B3/staging after CLEAN |
| **P2** | canonical committed exact pair; canonical `dev`/`ino` equals B3; B2/B3 matching; staging DB same inode | CLEAN only; remove B2/B3/staging after CLEAN |
| **P3** | canonical committed exact pair but canonical `dev`/`ino` differs from B3, or staging DB is a different inode/foreign duplicate | `QUARANTINE`; exact published identity unproven |
| **P4** | B2/B3 missing, MAC/field/path/lease mismatch, or receipt/DB state inconsistent | `QUARANTINE`; never adopt |

**Creation and publish primitives (binding).**

1. Resolve `db_dir_realpath` before INTENT; record it and `staging_dir` in the INTENT. On recovery, re-resolve and
   compare byte-for-byte. A mismatch or a symlinked path component is `QUARANTINE`. Direct mode additionally compares
   the `dev`/`ino` captured by the read-only `D2` inspection with `fstat` of the read-write handle; a mismatch is
   `QUARANTINE`.
2. Create B1 with an exclusive directory creation (`mkdir`, mode `0700`) that fails if it exists. Do not use a
   recursive create that could follow or accept a pre-existing symlink. If B1 already exists, never create B2.
3. **Immediately after B1 is created and before the staging DB exists**, create B2 (`lease.json`) with
   `O_CREAT|O_EXCL|O_NOFOLLOW`, mode `0600`; write canonical JSON
   `{schema:"kf.bootstrap_lease/v1", db_uuid, run_id, file_lease, db_path, db_dir_realpath, staging_dir, created_at,
   record_hash, receipt_mac}` and `fsync` the file and B1.
4. Create the staging DB with `O_CREAT|O_EXCL|O_NOFOLLOW`, mode `0600`; `fstat` it and require a regular file, the
   same device as B1, and owner/mode as configured. Do not let SQLite create it. **Immediately after creation and
   before SQLite opens it**, create B3 (`identity.json`) with `O_CREAT|O_EXCL|O_NOFOLLOW`, mode `0600`, containing
   the exact `staging_dev`, `staging_ino`, `size_at_creation=0`, INTENT/lease fields, `record_hash` and
   `receipt_mac`; `fsync` B3 and B1.
5. Open the staging DB with `SQLITE_OPEN_READWRITE` **without** `SQLITE_OPEN_CREATE`. If the file is missing, fail
   closed; do not retry by creating it. Verify `fstat` before open, on the open handle, and after close equals B3.
6. Use `journal_mode=WAL` and `synchronous=FULL` on staging. After `COMMIT`, run `wal_checkpoint(TRUNCATE)`, close,
   and require that no `-wal`/`-shm` sidecar remains. If a sidecar remains, `QUARANTINE`; do not publish a
   multi-file database.
7. Publish with an atomic **no-replace** operation: `renameat2(..., RENAME_NOREPLACE)` where available, otherwise
   `link(staging_db, db_path)` followed by `unlink(staging_db)`. Never use a replacing `rename`. If the canonical
   path appears, inspect it read-only: exact committed pair **and** canonical `dev`/`ino` equal to B3 ⇒ CLEAN;
   anything else ⇒ `QUARANTINE`. After publish, the canonical inode must still equal B3.
8. `fsync` the staging DB before publish and the parent directory after create/link/rename/unlink. If the platform
   cannot provide exclusive create, no-replace publish, no-follow open, file identity checks and directory fsync,
   bootstrap is `BOOTSTRAP_UNAVAILABLE` and `QUARANTINE`; there is no fallback that lets SQLite create the canonical
   file or a replacing rename.
9. After CLEAN, remove B1/B2/B3/staging only if they match the INTENT. Never remove or modify a foreign artifact and
   never remove the canonical DB.

**Directory durability ordering (normative).** Publish has two permitted primitives. Each must complete both
directory fsyncs before CLEAN is written:

- **renameat2:** (1) `renameat2(staging_db, db_path, RENAME_NOREPLACE)`; (2) `fsync(destination_parent)`;
  (3) `fsync(source_parent)`.
- **link + unlink:** (1) `link(staging_db, db_path)`; (2) `fsync(destination_parent)`; (3) `unlink(staging_db)`;
  (4) `fsync(source_parent)`.

`fsync(staging_db)` precedes both. `publish_noreplace_and_fsync(source, dest, source_dir, dest_dir)` implements
exactly this ordering and returns false on any link/rename/unlink/fsync failure; `cleanup_staging_from_clean(clean)`
implements the CLEAN cleanup list below. If any link/rename/unlink or directory fsync fails or is unsupported, the
result is `PUBLISH_OR_DIRECTORY_FSYNC_FAILED` ⇒ `QUARANTINE` and CLEAN is **not** written. No CLEAN is written before both
directory fsyncs and the canonical read-only inode/identity check. B1/B2/B3/DB creation, link, rename and publish
unlink operations are all fsynced before CLEAN. Post-CLEAN cleanup is a separate **authorized** phase: CLEAN is
written first with the cleanup record, and each cleanup unlink/rmdir is followed by its directory fsync; cleanup is
not a precondition for CLEAN, but its per-step fsync is required for cleanup completion and idempotent recovery. The
spec does not claim durability beyond what the selected filesystem's directory fsync provides; a filesystem that
reports success without persisting is outside the model.

**CLEAN cleanup recovery (normative).** `CLEAN_WITH_CLEANUP(anchor)` constructs the authenticated cleanup record
`{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}` from B2/B3 and the canonical inode. CLEAN
is written with this record. After CLEAN, cleanup is idempotent:

1. If B1/B2/B3/staging DB are all absent, cleanup is complete.
2. If B1 is absent but any B2/B3/staging DB exists, the artifact is orphaned/foreign ⇒ `QUARANTINE`.
3. If B1 exists, every entry must be exactly B2, B3 or the staging DB; any extra file/symlink is foreign ⇒
   `QUARANTINE`.
4. B2/B3 must verify against the CLEAN cleanup record (fields, hashes, MAC, lease/path); the staging DB `dev`/`ino`
   must equal `cleanup.db_dev`/`db_ino`; otherwise `QUARANTINE`.
5. Remove B2, then fsync B1; remove B3, then fsync B1; remove the staging DB, then fsync B1; remove B1, then fsync
   its parent. Each step is idempotent.
6. A crash after CLEAN or during any subset of cleanup leaves CLEAN plus a matching subset; the next boot runs
   `CLEANUP_RECOVERY` and resumes. A crash during authorized cleanup is never itself a quarantine reason.
7. A CLEAN state never adopts or deletes a foreign/unproven artifact; row 7 quarantines it.

**Publish crash windows.** (a) After rename/link before the destination fsync: if the canonical path is absent, S3
re-publishes; if it is exact with B3 inode, P1/P2 CLEANs; if both source and destination are absent, row 13
quarantines. (b) After destination fsync before source fsync, or after link before unlink: canonical exact with B3
inode and the source may still exist ⇒ P2; CLEAN, then cleanup. (c) After unlink before source fsync: canonical exact
with B3 inode; source may reappear ⇒ P2, or be absent ⇒ P1. (d) After both fsyncs before CLEAN: P1/P2. (e) After
CLEAN before/during cleanup: `CLEANUP_RECOVERY` matching subset; foreign/mismatch ⇒ row 7 `QUARANTINE`.

**Receipt authentication.** `record_hash` is an unkeyed corruption check only; it does **not** authenticate file
ownership. `receipt_mac` is HMAC-SHA256 keyed by the anchor-held `receipt_key`, which is never written to B2/B3.
A missing B2 with an existing B1 or staging DB is `MISSING_LEASE_WITH_EXISTING_STAGING` ⇒ `QUARANTINE`; a missing B3
with an existing DB is `IDENTITY_RECEIPT_MISSING` ⇒ `QUARANTINE`; B3 without a DB is `RECEIPT_WITHOUT_DB` ⇒
`QUARANTINE`; any `dev`/`ino`/MAC/field/path/lease mismatch is `FOREIGN`/`UNPROVEN` ⇒ `QUARANTINE`. A new lease is
created only when B1 is absent and is created by the current recovery operation; it is never created around an
existing B1 or DB.

`BOOTSTRAP_UNAVAILABLE` is a terminal boot classification, not a new `KF_ERR_*` code; it always maps to
`QUARANTINE`/`STOPPED` and never to `BOOTSTRAP_NEW`.

**Platform scope.** Staging mode is supported only on local filesystems that provide the primitives above,
reliable `dev`/`ino` identity, directory fsync for **both** source and destination directories, and protected
anchor-held `receipt_key`. No stronger durability than the filesystem's reported directory-fsync behaviour is
claimed. Linux
(ext4/xfs/f2fs) and Android/Termux are the baseline targets, subject to T-COMPAT execution. macOS APFS is
`UNVERIFIED` until `link`/directory-fsync behaviour is demonstrated. Windows is `UNAVAILABLE` for staging unless a
platform adapter proves an atomic no-replace publish and directory durability; direct mode remains available where
the canonical file already exists. These are implementation-verification obligations, not runtime claims.

**Crash-window summary (explicit).**

- Crash after INTENT, before B1/B2/DB ⇒ **S0**; next recovery creates B1 then B2, then DB/B3.
- Crash after B1 creation but before B2 ⇒ **S4** `MISSING_LEASE_WITH_EXISTING_STAGING` ⇒ `QUARANTINE`; B2 is never
  created around an existing B1.
- Crash after B2 but before the staging DB/B3 ⇒ **S1**; next recovery creates the DB, writes B3, then proceeds.
- Crash after staging DB creation but before B3 ⇒ **S4** `IDENTITY_RECEIPT_MISSING` ⇒ `QUARANTINE`; exact `dev`/`ino`
  is unproven.
- Crash during the bootstrap transaction ⇒ **S2** (SQLite rollback) or **S4** if the staging file is not a valid
  uncommitted DB; B3 must still match the file.
- Crash after the staging commit before publish ⇒ **S3**; publish with B3 inode verification.
- Crash after `renameat2`/`link` before the destination fsync ⇒ if canonical is absent, S3 re-publishes; if canonical
  is exact with B3 inode, P1/P2 CLEANs; if both source and destination are absent, row 13 `QUARANTINE`.
- Crash after destination fsync before source fsync, or after `link` before `unlink` ⇒ canonical exact with B3 inode;
  source may remain ⇒ **P2**; CLEAN then cleanup.
- Crash after `unlink` before source fsync ⇒ canonical exact with B3 inode; source may reappear ⇒ **P2**, or be
  absent ⇒ **P1**.
- Crash after both directory fsyncs before CLEAN ⇒ **P1/P2**.
- Crash after CLEAN before/during cleanup ⇒ `CLEANUP_RECOVERY` with a matching subset; idempotent cleanup; foreign or
  mismatched artifacts ⇒ row 7 `QUARANTINE`. A crash during authorized cleanup is not itself a quarantine reason.
- A canonical zero-byte, partial or malformed file under INTENT is never S2/P1/P2; it is row 13 `QUARANTINE`.

**5. No inference from a mismatch.** A run-id mismatch on equal counters is **never** read as "interrupted boot".
Resuming an interrupted boot is permitted only for the exact `INTENT` pair recorded in the anchor, which is proof
that this specific boot wrote neither processing state nor a completed run. A retry never authorises processing on
its own; it only completes a boot whose intent is already durably recorded.

**6. Bootstrap eligibility, absent anchor, and corruption.** Bootstrap eligibility is exactly rows 1–2 of the
canonical table and is the conjunction **`DB_SIDE_PRISTINE ∧ EXT_CLEAR`** (§9.1.5 §3.2 and §9.1.5 §3.3). The
database file being absent is only `DB_ABSENT`; it is **not** `PRISTINE` and is **not** sufficient. Bootstrap is
permitted only when the anchor is absent **and**:

- **`DB_SIDE_PRISTINE`:** the database file is absent (`DB_ABSENT`), or the file exists at the baseline
  `schema_epoch` with no identity row, no run metadata row, and **zero rows in every store of the §9.1.5 §3.2
  inventory** — including the §9.1.6 `outbound_events` ledger in any state (`PENDING`, recorded outcome or
  `AMBIGUOUS`), `peer_seq_allocations`, peer reconciliation records, recovered and sequence tombstones, and the
  outbox/execution/effect-attempt, approval, device, nonce, sequence, idempotency, memory and audit stores; **and**
- **`EXT_CLEAR`:** the complete §9.1.5 §3.3 inspection proves every required out-of-database location is inspectable
  and ABSENT. This is mandatory even when the database file is absent. Vault material, an update/recovery journal, a
  backup marker, an exported reconciliation file, any other durable operational state, or any unknown/unreadable
  location is **not** `EXT_CLEAR`; the case is row 3 `QUARANTINE`, never `BOOTSTRAP_NEW`.

`DB_ABSENT` bootstrap uses **staging mode** (§9.1.5 §4.7): the canonical path is never opened read-write, and SQLite
never creates it. B1 is created exclusively; B2 is written immediately after B1 and before the staging DB; the staging
DB is created exclusively; B3 binds its exact `dev`/`ino` before SQLite opens it. Only the committed staging DB is
published atomically, and the canonical inode must equal B3. `DB_BASELINE_EMPTY` bootstrap uses **direct mode**: the
canonical file already exists and is opened read-write without `SQLITE_OPEN_CREATE`; its read-only `dev`/`ino` must
match the read-write handle. A canonical zero-byte, partial or malformed file is neither `DB_BASELINE_EMPTY` nor a
valid staging source; with an absent anchor it is row 3, and with a bootstrap INTENT it is row 13 `QUARANTINE`.

"Non-empty" is **not** a separate rule. Wherever this document says a database is "not pristine" it means exactly the
negation of `DB_SIDE_PRISTINE ∧ EXT_CLEAR`: a database file that exists with the baseline schema and **zero rows in
every inventory store** is `DB_BASELINE_EMPTY` but is pristine **only if `EXT_CLEAR` also holds**; a database holding
any identity, run metadata, or any operational row in any inventory store is **not pristine** and, with an absent or
unreadable anchor, ⇒ `QUARANTINE` with **no auto-create**. A `DB_ABSENT` file is likewise pristine **only if
`EXT_CLEAR` holds**. An unreadable, checksum-invalid or unwritable anchor ⇒ `QUARANTINE` in every case and never
bootstrap. Because deleting or damaging the anchor cannot make a database pristine and cannot make external state
disappear, it cannot bypass the check; and per §4.6 no anchor is ever recreated silently after a database
initialisation commit.

**7. Monotonicity, locking, availability.** `run_counter` never decreases and never skips by more than one; an
anchor or database write that would violate this is rejected and the system quarantines. The boot lock excludes
concurrent daemons. Anchor unavailability (offline medium, unreachable witness) is treated as distrust, never as a
bypass. Every write is atomic (rename + fsync or secure-storage transaction); a partially written anchor fails its
checksum and is treated as unreadable.

**8. Operator recovery and the limit of detection.** Recovery from `QUARANTINE` is only the reconciliation of
§9.1.6 plus an audited, PM/operator-authorised record; there is no automatic transition and no timeout. **If the
anchor is rolled back together with the database, the rollback is undetectable from those two artifacts alone;
that configuration is unsupported unless an independent witness or monotonic authority outside both rollback
domains exists.** This document does not claim local detection in that case. An adversary who can write both
artifacts is outside the same-OS-user threat model.

**9. Consequences.** While trust is ambiguous: no admission, claim, reclaim, expiry transition, gate CAS, handler
invocation or completion. Liveness lost: all notification processing, dispatch and completion; only health/`doctor`
and the reconciliation interface remain. With **no anchor configured**, a restore or any uncertain startup stays
quarantined **permanently** until out-of-band authoritative reconciliation; the daemon never auto-clears.

**10. Not claimed.** Detection of a restore that also rolls back the anchor; that a boot retry is ever authorised
without a recorded intent; that exclusive create, no-replace publish, no-follow open, destination/source directory
fsync, receipt MAC verification, `dev`/`ino` stability or post-CLEAN cleanup are implemented or durable on any
platform; that any filesystem, restore, anchor or crash drill has been executed.

### 9.1.6 Outbound event ledger and H2 completeness (R-32)

**Authority split.** Safety rules here are normative; the ledger's deployment, retention and any automation are PM
policy (§23.7) and not adopted.

**1. What a signed chain does and does not prove.** A hash chain proves the **integrity and order** of the records
presented; it does not prove that every outbound notification was recorded, nor that the peer did not omit or
truncate. Completeness therefore needs (a) a local durable record of every outbound **attempt**, written before the
send, and (b) a peer-side chain anchored against a head the daemon recorded **outside** its own rollback domain.

**2. Outbound ordering (durable intent before send).**

1. One transaction: allocate the per-peer `seq` (in-transaction, so an aborted transaction consumes no sequence),
   generate or reuse the immutable `event_id`, and insert the ledger row `state=PENDING` with
   `{event_id, seq, profile_id, endpoint, method, canonical_payload_hash, peer_id}`. Commit.
2. Send the request (outside any transaction).
3. One transaction: record the outcome on the same row — `2xx`, non-2xx status, timeout, connection reset, or
   `AMBIGUOUS` — plus the response correlation.

Crash semantics: before step 1 nothing was sent; after step 1 the attempt is durably recorded and the peer is asked
by `event_id` whether it arrived; a crash during or after the send is `AMBIGUOUS` and is resolved only by the peer's
ledger (found ⇒ adopt its recorded response; provably absent within a complete range ⇒ send at most once more;
unknown ⇒ `QUARANTINE`). A send is **never** repeated on speculation, and an `AMBIGUOUS` row is never treated as
failed or succeeded.

**3. Peer ledger and anchors.** Each peer keeps an append-only, per-peer monotonic, hash-chained, signed ledger
`{event_id, seq, received_at, profile_id, endpoint, method, canonical_payload_hash, response_status}`. The daemon
persists, **in the anchor** (outside the database), a checkpoint `{peer_id, seq_head, chain_hash, daemon_signature}`;
the peer stores the daemon's signature, so neither side can silently rewind past it. Verification requires a
contiguous chain from the anchored checkpoint to the peer's signed head; a gap, truncation, fork/equivocation
(two different records for one `seq`), stale head (head < anchored), unsigned or invalid head, or an unauthenticated
peer is a failure.

**4. Authentication, keys, canonicalisation.** Peer identity is an Ed25519 key bound at pairing; signatures cover the
canonical JSON of the entry and the head; key rotation and revocation are explicit and audited; a revoked key's
entries are not trusted for completeness. Hashing and signatures use the documented canonical form (§1, sorted keys,
no insignificant whitespace) and never floating point.

**5. Retention, pagination, replay.** The peer retains its ledger at least as long as any daemon backup may be
restored; pagination is cursor-based on `seq` with a signed head returned per page; a replayed page must match the
anchored chain or the peer is quarantined.

**6. Event identity (mandatory).** Safety-critical records carry an immutable `event_id` (128-bit CSPRNG generated at
admission and persisted before any send), the immutable `effect_idempotency_key`, a canonical payload binding
`(profile_id, endpoint, method, canonical_payload_hash)` and the source identity `(peer_id, device key)`. Inventory
dedup scope is `(peer_id, profile_id, endpoint, method, event_id)`. **A payload hash is never used as an identity:**
two legitimate identical notifications have different `event_id`s and must remain two events. The existing
time-bounded payload dedup window (C8-B) is a duplicate-suppression policy, not an identity, and must never be used
to reconstruct inventory. A missing identity, or one mapping to conflicting records, is fail-closed.

**7. What completeness proves (threat model).** Under an **honest but crash-prone** peer and a rollback-resistant
daemon anchor, the anchored chain proves that no event before the anchored head was omitted and that no record was
altered or reordered. It does **not** prove anything about events after the last anchored head, and it cannot prove
anything against a **Byzantine** peer that omits events or rewinds its own ledger. Therefore: if completeness cannot
be established against an independent durable source (the anchored head plus a peer that cannot rewind it), the
daemon **remains `QUARANTINED`** and no completeness is claimed. For a Byzantine peer the only route is out-of-band
authoritative evidence supplied by the operator.

**8. Requeue and duplicate delivery.** A requeue is permitted only when: the target independently proves the effect
did not occur, the target enforces the same immutable idempotency/fencing key, and the daemon proves the event was
never dispatched. A duplicate delivery returns `202` with the existing admission and **no dispatch**; a duplicate
whose identity is unknown is a quarantine condition, never a new dispatch. Missing, unknown, conflicting or
ambiguous evidence keeps quarantine; no timeout resumes.

**9. Reconciliation replay.** Re-running the inventory with the same evidence yields the same outcomes; inserts are
keyed by `event_id`, results and the release decision are written once with an audit record.

### 9.2 Isolation model: supervision versus containment (COR-09)

`plugin-sandbox` provides three levels. Only the third is an OS-enforced sandbox, and only where the
OS supports it.

| Level | What it actually does | What it does **not** do |
|---|---|---|
| `ISO_NONE` | Spawn, capture stdout/stderr, monitor, restart, kill. | No filesystem, network, memory, or CPU containment. **Not a sandbox.** |
| `ISO_PROCESS` | Separate process; `setrlimit`; scrubbed env; fixed cwd; signal-based kill. | No filesystem namespace; the child sees the host filesystem subject to OS permissions. |
| `ISO_NAMESPACE` | `ISO_PROCESS` + Linux namespaces (user/mount/pid/net), seccomp-BPF, cgroup v2 caps, bind-mount root. | Nothing beyond the kernel's guarantees; unavailable on Termux/Windows. |

**Controls and their exact meaning**

| Control | Effect | Limitation |
|---|---|---|
| `RLIMIT_AS` | Caps virtual address space | Does not cap file cache or kernel memory; some allocators over-reserve |
| `RLIMIT_CPU` | Caps CPU seconds | Kills on soft/hard limit; coarse |
| `RLIMIT_NOFILE` | Caps open descriptors | Does not prevent repeated open/close |
| `RLIMIT_NPROC` | Caps processes/threads for the UID | Shared per-UID on some systems |
| `RLIMIT_FSIZE` | Caps file size written | Does not cap total disk use across files |
| `RLIMIT_CORE=0` | No core dumps (avoids secret spill) | — |
| cgroup v2 `memory.max`/`cpu.max`/`pids.max` | Hard memory/CPU/PID caps | Requires cgroup delegation; unavailable on Termux |
| namespaces | Filesystem/PID/network isolation | Requires privileges or unprivileged userns, often disabled |
| seccomp-BPF | Syscall allowlist | Profile maintenance burden; arch-specific |
| `--max-old-space-size` | Caps **V8 old-space heap only** | **Not** total RSS; excludes native buffers, code, mmap, child processes |

The last row is called out because it is a common false claim: capping the V8 heap does not bound
process RSS.

### 9.3 Platform capability matrix and fail-closed behaviour

| Capability | Linux | Termux | Android app | Windows/macOS |
|---|---|---|---|---|
| `ISO_NONE` | Yes | Yes | N/A | Yes |
| `ISO_PROCESS` (rlimits) | `ENFORCED` | `BEST_EFFORT` (Android may cap/ignore) | N/A | `BEST_EFFORT` |
| `ISO_NAMESPACE` | `ENFORCED` if kernel + tooling present, else `UNAVAILABLE` | `UNAVAILABLE` | `UNAVAILABLE` | `UNAVAILABLE` |
| cgroup v2 caps | `ENFORCED` if delegated | `UNAVAILABLE` | `UNAVAILABLE` | `UNAVAILABLE` |
| seccomp-BPF | `ENFORCED` if available | `UNAVAILABLE` (system filter, not ours) | `UNAVAILABLE` | `UNAVAILABLE` |
| `openat2(RESOLVE_BENEATH)` | `ENFORCED` on kernel ≥ 5.6 | `BEST_EFFORT` | N/A | `BEST_EFFORT` |
| Local IPC peer-credential check (`SO_PEERCRED`) | `ENFORCED` | `ENFORCED` | N/A | `TBD (R-13)` |

**Fail-closed rule (binding).**
1. A plugin manifest declares `required_isolation`.
2. The host computes the capability report at startup.
3. If `required_isolation` is not available, the host **refuses to spawn** with
   `KF_ERR_ISOLATION_UNAVAILABLE`.
4. Downgrade is permitted **only** if the user sets an explicit per-plugin `allow_degraded` flag;
   the downgrade is logged as an audit event and surfaced in `doctor`.
5. Termux is never described as a strong sandbox. Its maximum is `ISO_PROCESS` at `BEST_EFFORT`.

### 9.4 Filesystem path-jail, TOCTOU, and symlink escape (INV-05)

The `fs` server and any filesystem capability resolve every path through a single jail function.

**Resolution algorithm**
1. Reject non-absolute inputs and inputs containing NUL.
2. Resolve the jail root to a canonical real path at startup.
3. Lexically normalize the candidate path; reject any traversal that escapes the root.
4. Resolve symlinks and re-check the canonical result is within the root (defeats symlink escape).
5. Re-check after open where the platform allows (`fstat` on the descriptor) to defeat TOCTOU.

**Enforcement levels**

| Step | Without `openat2` | With `openat2(RESOLVE_BENEATH \| RESOLVE_NO_SYMLINKS)` |
|---|---|---|
| Lexical jail | `ENFORCED` | `ENFORCED` |
| Symlink escape | `BEST_EFFORT` (canonicalize + re-check) | `ENFORCED` (kernel refuses escape) |
| TOCTOU between check and use | `BEST_EFFORT` (open then `fstat`, compare) | `ENFORCED` (resolution and open are atomic) |

**Honest statement.** Node's `fs` API does not expose `openat2`. Full TOCTOU prevention requires
either a native helper (explicitly **not** in this baseline, D-14) or accepting the app-layer
`BEST_EFFORT` mitigation. The specification does not claim `ENFORCED` TOCTOU protection without
`openat2`.

Additional controls: no following symlinks for delete/move; deny device files and FIFOs; cap file
size on read; `RLIMIT_FSIZE` on write; and a deny-list for the KyawForge data dir and vault paths.

### 9.5 JSON-RPC framing, limits, timeout, backpressure, cancellation

**Framing (INV-07)**
- stdio: newline-delimited JSON; a frame MUST NOT contain an embedded newline. Oversized frames are
  rejected, never truncated.
- Streamable HTTP: bounded request/response bodies with a hard maximum.

| Limit | Default | Class |
|---|---|---|
| Max frame/body size | 1 MiB | Implementation-specific |
| Max header size | 8 KiB | Implementation-specific |
| Per-request timeout | 60 s | Implementation-specific |
| Concurrent requests per server | 8 | Implementation-specific |
| Per-server queue depth | 64 | Implementation-specific |
| Idle transport timeout | 10 min | Implementation-specific |
| Max tool result size | 4 MiB | Implementation-specific |

**Backpressure.** When the per-server queue is full, new calls are rejected with
`KF_ERR_MCP_BACKPRESSURE` rather than buffered without bound. Streaming results apply consumer
backpressure.

**Cancellation.** Revision-keyed (§9.1): stdio uses the revision's cancellation notification;
`2026-07-28` Streamable HTTP uses stream closure as the cancellation signal. A cancelled request
frees its concurrency slot; side effects already performed are not rolled back.

**Sessions.** Protocol-level sessions exist only in revisions ≤ `2025-11-25`. For `2026-07-28`
there is no protocol session, so the only timeouts are transport timeouts. The "idle transport
timeout" above is a connection-level control and MUST NOT be described as a protocol session
timeout.

**Errors.** Protocol errors map to `KF_ERR_MCP_*`; transport errors to `KF_ERR_MCP_TRANSPORT`; a
server crash to `KF_ERR_MCP_SERVER_EXIT`; a revision/semantics mismatch to
`KF_ERR_MCP_REVISION_SEMANTICS`. Raw server text is logged (redacted) but not returned verbatim to
the model.

### 9.6 Server lifecycle

Lifecycle is revision-keyed (§9.1).

- **Start (≤ `2025-11-25`):** validate config → capability/isolation check → spawn/connect →
  `initialize` → `notifications/initialized` → `tools/list` → `READY`.
- **Start (`2026-07-28`):** validate config → capability/isolation check → spawn/connect →
  `server/discover` → `tools/list` → `READY`. No `initialize`, no session identifier.
- **Health:** for `2026-07-28`, use `server/discover` or a normal request; `ping` MUST NOT be used
  because that revision removed it. For older revisions, `ping` where the revision defines it.
- **Stop:** for revisions with sessions, terminate the session as defined (`DELETE` where defined),
  then close the transport; for `2026-07-28`, close the transport only.
- **Restart:** bounded (max 3 in 60s) with backoff; a crash loop disables the server and requires
  user action.

### 9.7 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-iso-01 | On a host without `ISO_NAMESPACE`, a namespace-requiring plugin is refused; the capability report matches reality (negative test per control). |
| AC-iso-02 | `--max-old-space-size` is never used as the sole memory control; a test asserts RSS can exceed the V8 cap while the process remains alive. |
| AC-iso-03 | Under `ISO_PROCESS`, a child cannot see secrets in its environment (probe child dumps env; zero secret matches). |
| AC-mcp-01 | Version negotiation rejects an unsupported revision; no silent fallback. |
| AC-mcp-02 | For `2026-07-28`, a POST missing `MCP-Protocol-Version`, or whose header disagrees with `_meta`, is rejected. |
| AC-mcp-03 | For `2025-06-18`, the header is required on post-initialization requests. |
| AC-mcp-04 | Invalid `Origin` → 403; loopback binding is verified. |
| AC-mcp-05 | Oversized frames are rejected with a typed error; a 2 MiB frame never reaches the parser. |
| AC-mcp-06 | A deprecated HTTP+SSE server is only reachable through the isolated adapter; the default path cannot connect to it. |
| AC-fs-01 | Traversal and symlink-escape corpora are 100% rejected. |
| AC-fs-02 | With `openat2` available, a race-injection test proves no escape; without it, the limitation is reported by `doctor`, not hidden. |
| AC-mcp-07 | Revision-keyed semantics: using session/`initialize` behaviour against `2026-07-28` is rejected with `KF_ERR_MCP_REVISION_SEMANTICS`. |
| AC-mcp-08 | A `2025-11-25` server negotiates its revision and uses `initialize` plus the revision's session mechanism exactly as defined. |
| AC-mcp-09 | `2026-07-28` POST without `MCP-Protocol-Version`, or with a value differing from `_meta`, is rejected with 400 and `-32020`. |
| AC-mcp-10 | A `2026-07-28` **request** POST without `Mcp-Method`, or with a value differing from the body `method`, is rejected with `-32020`; notifications are exempt. |
| AC-mcp-11 | `Mcp-Name` is required for `tools/call`, `resources/read`, and `prompts/get`, and is not required elsewhere. |
| AC-mcp-12 | A non-ASCII or sentinel-matching `Mcp-Name` is sent in `=?base64?…?=` form and decodes to the body value. |
| AC-mcp-13 | Duplicate or undeclared `Mcp-Param-*` headers are rejected with `-32020`. |
| AC-mcp-14 | An unsupported version yields 400 with `-32022`; an unknown method yields 404 with `-32601`. |
| AC-mcp-15 | `2025-06-18`/`2025-11-25` servers are not sent `Mcp-Method`/`Mcp-Name`, and those headers are not used for authorization there. |
| AC-mcp-16 | No cross-revision mixing: a connection/session uses exactly one revision's header contract. |
| AC-mcp-17 | `Mcp-Param-{Name}` is omitted when the annotated value is null or the parameter is absent, and the server does not expect it. |
| AC-mcp-18 | A header present without a corresponding non-null body value, or a body value without its header, is rejected with `-32020`. |
| AC-mcp-19 | Encoding is applied for non-ASCII, control characters, leading/trailing whitespace, and sentinel-looking values; type conversion matches the specification. |
| AC-mcp-20 | The server decodes `=?base64?…?=` before comparison; encoded/plain mismatch is rejected. |
| AC-mcp-21 | Integer values compare numerically, so `42.0` and `42` are equal. |
| AC-mcp-22 | Unrecognized `Mcp-Param-*` is forwarded by intermediaries; KyawForge's undeclared-header rejection is labelled strict, not normative. |
| AC-mcp-23 | The normative text and its notification-POST ambiguity are recorded; KyawForge's requirement is labelled local policy, not normative. |
| AC-mcp-31 | Under local policy, a notification POST without `MCP-Protocol-Version` is rejected with `-32020` by default. |
| AC-mcp-32 | With the flag on, an unversioned notification POST is accepted only when peer, endpoint, profile, method, expiry, and every non-version check pass; no check other than version presence is relaxed. |
| AC-mcp-33 | Precedence is consistent across prose, table, vectors, and tests: version presence (`-32020`) before version support (`-32022`) before method headers; V19/V21/V22 match. |
| AC-mcp-34 | Normative MCP, local interoperability, and security invariants are separated; local policy is never called normative. |
| AC-mcp-35 | The revision's "no client-to-server notifications over Streamable HTTP" note and `202` semantics are recorded; notification support is labelled an extension profile. |
| AC-mcp-36 | `allow_unversioned_notifications` only relaxes version-header presence for a matching peer, endpoint, and profile. |
| AC-mcp-37 | The flag never disables Origin, TLS/mTLS, auth, peer authorization, method, content type, body limit, header syntax, JSON parse, envelope, classification, allowlist, schema, rate/replay, audit, or safe errors. |
| AC-mcp-38 | Malformed or unsupported version values are never treated as absent. |
| AC-mcp-39 | A body with `id` is always a request and is never exempt from request headers. |
| AC-mcp-40 | Version states absent/supported/unsupported/malformed/duplicate/conflicting are deterministic. |
| AC-mcp-41 | Profiles bind exact peer, endpoint, methods, expiry, and revocation; global or wildcard configuration is rejected. |
| AC-mcp-42 | The validation pipeline is ordered and fail-closed; classification never skips an earlier check. |
| AC-mcp-43 | Accepted notifications are JSON-RPC 2.0 notifications with no `id`, valid method, and valid params. |
| AC-mcp-44 | Privileged methods are forbidden in notification context. |
| AC-mcp-45 | Success returns 202 with no body; errors use the defined statuses and never leak internals. |
| AC-mcp-46 | Audit records include peer, profile, endpoint, method, version state, decision, reason code, body hash, and timestamp. |
| AC-mcp-47 | Vectors V23–V47 produce the documented outcomes. |
| AC-mcp-48 | The two version sources are defined; header/body consistency is normative for requests and local policy for notifications. |
| AC-mcp-49 | Flag off rejects absent header+absent `_meta`; flag on with profile accepts it as `ABSENT_BOTH`. |
| AC-mcp-50 | Header absent with supported/unsupported/malformed `_meta` yields accept/`-32022`/`-32020`. |
| AC-mcp-51 | Header present with `_meta` absent/same/different/malformed yields accept/accept/`-32020`/`-32020`. |
| AC-mcp-52 | Malformed, duplicate, or conflicting version headers are rejected `-32020`. |
| AC-mcp-53 | Header/`_meta` mismatch is `-32020`; unsupported is `-32022`; no coercion. |
| AC-mcp-54 | Vectors V48–V60 produce the documented outcomes. |
| AC-mcp-55 | A durable admission/audit row is committed before handler dispatch. |
| AC-mcp-56 | Admission commit failure returns 503, dispatches nothing, and leaves no partial state. |
| AC-mcp-57 | Completion/failure is recorded in a separate transaction; states are ADMITTED/DISPATCHED/SUCCEEDED/FAILED/UNKNOWN/RECONCILIATION_REQUIRED. |
| AC-mcp-58 | Crash after admission before dispatch re-dispatches at most once if idempotent, else `UNKNOWN`. |
| AC-mcp-59 | Crash during/after dispatch yields `UNKNOWN`; no automatic retry. |
| AC-mcp-60 | Handler failure yields `FAILED`; no automatic retry. |
| AC-mcp-61 | Duplicate within the dedup window returns 202 with the same `admission_id` and no dispatch; after the window a new admission is created. |
| AC-mcp-62 | Audit records contain no raw params, bodies, tokens, or secrets; body hash only. |
| AC-mcp-63 | Admission rows retain the defined fields for 90 days. |
| AC-mcp-64 | Vectors V61–V70 produce the documented outcomes. |
| AC-mcp-65 | Dedup check and admission insert occur in one `BEGIN IMMEDIATE` transaction, not SELECT-then-INSERT. |
| AC-mcp-66 | A partial unique index enforces one active admission per `dedup_key`. |
| AC-mcp-67 | Canonical body hash, dedup key inputs, scoping, and 5-minute window are defined exactly. |
| AC-mcp-68 | A uniqueness conflict returns the existing `admission_id` with 202 and no second dispatch. |
| AC-mcp-69 | `SQLITE_BUSY`/`SQLITE_LOCKED` retries are bounded; exhaustion returns 503 with no admission. |
| AC-mcp-70 | Dedup pruning never deletes an active key and cannot reopen a race. |
| AC-mcp-71 | Recovery claim is a CAS with unique token/epoch; exactly one worker wins. |
| AC-mcp-72 | `DISPATCHED` and completion writes require the current token and epoch; stale writes affect 0 rows. |
| AC-mcp-73 | Commit ordering is claim → `DISPATCHED` → handler → completion, with no handler inside a DB transaction. |
| AC-mcp-74 | Crash before claim, after claim, after `DISPATCHED`, during handler, and before completion commit are each defined. |
| AC-mcp-75 | Automatic re-dispatch after claim expiry is allowed only for target-enforced idempotent, observable methods; otherwise `UNKNOWN`. |
| AC-mcp-76 | No exactly-once external effect is promised; uncertain outcomes become `UNKNOWN`/`RECONCILIATION_REQUIRED`. |
| AC-mcp-77 | Vectors V83–V96 produce the documented DB state, dispatch count, and response. |
| AC-mcp-78 | `admission_id`, `effect_idempotency_key`, `claim_token`, `claim_epoch`, `claim_owner`, and lease are distinct with the defined lifetimes. |
| AC-mcp-79 | First-claim and reclaim CAS predicates are exact; exactly one row must be affected, else no dispatch. |
| AC-mcp-80 | Concurrent recovery workers cannot both win a claim/reclaim. |
| AC-mcp-81 | `DISPATCHED` requires the current `claim_token`, the current `claim_epoch`, `dispatch_started_at IS NULL`, and a live lease (`claim_lease_expires_at > :now + :guard_ms`); zero rows means no handler invocation. |
| AC-mcp-82 | `effect_idempotency_key` is immutable, unique, persisted before dispatch, and reused on every permitted retry; `claim_token` is never the effect key. |
| AC-mcp-83 | Automatic reclaim requires target-enforced idempotency plus observability and reuses the same effect key. |
| AC-mcp-84 | Without target idempotency, an expired claim becomes `UNKNOWN`; no automatic retry. |
| AC-mcp-85 | `DISPATCHED` and `UNKNOWN` are never automatically retried. |
| AC-mcp-86 | Completion commit failure yields `UNKNOWN`, never a silent overwrite. |
| AC-mcp-87 | `SQLITE_BUSY`/`LOCKED` retries are bounded; exhaustion fails closed with 503. |
| AC-mcp-88 | Admission/claim commit failure fails closed with no dispatch. |
| AC-mcp-89 | Lease renewal requires current token+epoch and a live lease; stale renewal affects 0 rows. |
| AC-mcp-90 | State machine distinguishes reclaimable expired `CLAIMED` from non-retryable `DISPATCHED`/`UNKNOWN`; terminal states are immutable. |
| AC-mcp-91 | Vectors V97–V110 produce the documented DB state, dispatch count, and response. |
| AC-mcp-92 | The recovery startup algorithm processes ADMITTED, expired CLAIMED, expired DISPATCHED, and UNKNOWN rows as specified. |
| AC-mcp-93 | The dispatch CAS atomically requires a live lease (`claim_lease_expires_at > :now + :guard_ms`) in addition to `admission_id`, `state='CLAIMED'`, the current `claim_token`, the current `claim_epoch`, and `dispatch_started_at IS NULL`. |
| AC-mcp-94 | Exactly one authoritative `:now` exists: the DB worker's integer epoch-millisecond clock, read once per write transaction inside `BEGIN IMMEDIATE` immediately before the CAS; no pre-lock timestamp and no mixed SQLite clock is used in any lease predicate. |
| AC-mcp-95 | The gate must affect exactly one row; zero rows means no handler invocation, no external effect, no state change, `KF_ERR_CLAIM_LEASE_EXPIRED`, and the worker marks itself stale and stops (no renewal, no completion, no retry of that claim). |
| AC-mcp-96 | Dispatch and reclaim are mutually exclusive under SQLite write serialization; exactly one can win, so at most one dispatch exists per admission per claim epoch. |
| AC-mcp-97 | A lease that expires while the gate waits for the write lock or a busy retry cannot pass the gate; each retry re-begins the transaction and re-reads `:now`. |
| AC-mcp-98 | Renewal cannot revive an already-expired lease, and a stale owner cannot renew; both cases affect zero rows. |
| AC-mcp-99 | Renewal and the gate serialize on the row; renewal after `DISPATCHED` affects zero rows and is not treated as lease loss; the lease never gates completion, which requires only the current token and epoch. |
| AC-mcp-100 | No automatic retry occurs after `DISPATCHED`; a handler attempt begins only after a successful gate commit by the same worker, at most once per admission/`claim_epoch`, and external effects remain at-most-once attempts with target-enforced idempotency and reconciliation — never exactly-once. |
| AC-mcp-101 | Every retry uses a new `claim_token` and `claim_epoch+1` with the same immutable `effect_idempotency_key` and the same `admission_id`; no retry reuses an old `claim_token` (V93 corrected). |
| AC-mcp-102 | Vectors V111–V120, together with corrected V93 and V101, produce the documented DB state, dispatch count, response, and reason codes. |
| AC-mcp-103 | `claim_lease_guard_ms` defaults to 250 ms with a permitted range of 0 … `lease_ms/4`; the residual read-to-commit window is documented and bounded, not eliminated, and no "expired dispatch is impossible" claim is made. |
| AC-mcp-104 | Recovery scans evaluate each row in its own transaction with a freshly read `:now` and re-check `dispatch_started_at IS NULL`; an expired `CLAIMED` row is never dispatched without a reclaim CAS. |
| AC-mcp-105 | A successful gate commit authorizes at most one handler invocation attempt for that admission/`claim_epoch` and does not guarantee that an attempt begins or that an external effect occurs. |
| AC-mcp-106 | After a successful commit the worker may begin at most one invocation attempt and must not begin a second for that admission/`claim_epoch`. |
| AC-mcp-107 | A crash after the gate commit and before the call begins leaves `DISPATCHED` with zero invocation attempts, resolves to `UNKNOWN`, and is not retried. |
| AC-mcp-108 | A crash during the handler or after the effect but before durable completion leaves `UNKNOWN` with one attempt, is not retried, and is reconciled with the immutable effect key and target observability; no exactly-once external effect is promised. |
| AC-mcp-109 | Gate commits, invocation attempts begun, and externally completed effects are counted and reported as three distinct quantities; no statement equates them. |
| AC-mcp-110 | Recovery never requeues `DISPATCHED`; repeated scans and concurrent recovery workers cannot produce a second invocation attempt. |
| AC-mcp-111 | The specification states that a database cannot atomically guarantee a handler call across a process crash and that the design prefers zero invocation/`UNKNOWN` over duplicate-effect risk. |
| AC-mcp-112 | No wording implies at-least-once delivery, guaranteed execution, or exactly-once processing; "exactly once" remains only for database state transitions and explicitly scoped items (approval consumption, cached replay result). Vectors V121–V127 produce the documented counts and states. |
| AC-mcp-113 | `gate_commits` and `invocation_attempts` are per-worker/per-admission/per-epoch deltas with the stated increment rules; `invocation_attempts ≤ gate_commits ≤ 1`; a gate commit does not imply an invocation; `1 → 0` is a valid crash outcome. |
| AC-mcp-114 | Claims, reclaims, renewals, expiry CASes, recovery scans, stale wake-ups, and zero-row CASes never increment `gate_commits`; two-worker scenarios are reported as separate rows with separate counters; vectors V128–V134 produce the documented per-subject values. |
| AC-mcp-115 | At DB-worker start, before any claim attempt or gate CAS, every pre-restart `CLAIMED` row is invalidated (reclaim only for idempotent contracts, otherwise `UNKNOWN`) and every `DISPATCHED` row becomes `UNKNOWN`; the invalidation is audited with row IDs and counts. |
| AC-mcp-116 | `now_high_water` is rebaselined to the startup `:now` only in the same transaction that completes AC-mcp-115 and increments `rebaseline_count`; if that transaction fails, no notification is processed. Vectors V135–V136 produce the documented outcomes, including the non-detection in V136. |
| AC-mcp-117 | While `restore_state≠NORMAL`, no claim, reclaim, expiry transition, gate CAS, admission, or completion write occurs; notification POSTs return `503 KF_ERR_RESTORE_QUARANTINE`; the gate transaction asserts the state and rolls back otherwise, so the CAS affects zero rows and no handler runs. |
| AC-mcp-118 | The canonical boot table (§9.1.5 §4) is applied exactly and its rows are mutually exclusive: 1–2 `BOOTSTRAP_NEW` (only with **both** `DB_SIDE_PRISTINE` — §9.1.5 §3.2 complete inventory, zero rows in every store including `outbound_events` in `PENDING`/outcome/`AMBIGUOUS`, `peer_seq_allocations`, peer reconciliation records and tombstones, or `DB_ABSENT` — **and** `EXT_CLEAR` — §9.1.5 §3.3, every O1–O8 location inspectable and ABSENT; file absence alone is never sufficient), 3 `QUARANTINE` (identity without anchor, **or any absent-anchor state with `DB_UNPROVEN` or any §9.1.5 §3.3 location PRESENT/UNKNOWN, including `DB_ABSENT`**), 4–5 `QUARANTINE` (unreadable/corrupt/mismatched, never bootstrap), 6 `BOOT_FRESH`, 7 `QUARANTINE`, 8 `RECOVERY_PRE_DB_COMMIT`, 9 `RECOVERY_POST_DB_COMMIT`, 10 `QUARANTINE`, 11 `RECOVERY_BOOTSTRAP_PRE_COMMIT` (staging S0–S4 or direct mode), 12 `RECOVERY_BOOTSTRAP_POST_COMMIT` (staging P1–P3 or direct P1), 13 `QUARANTINE`, 14 `QUARANTINE`, 15 exit. Rows 11–12 require B1/B2 `ABSENT`/`MATCHING`; a canonical 0-byte/partial/malformed file is row 13, never adopted. `A.run_counter > D.run_counter` proceeds only in row 8 and `<` only in row 9; bootstrap partial states only in rows 11–12. Vectors V139, V141, V142, V145, V151–V153, V155–V177. |
| AC-mcp-119 | Release from quarantine requires an audited reconciliation record, an anchor consistent with §9.1.5 §4, a chain-verified ledger for every peer, and a resolved outcome for every non-terminal admission: `CONFIRMED` becomes terminal `SUCCEEDED` without dispatch, `DENIED` re-queues only for `TARGET_ENFORCED_IDEMPOTENT` never-dispatched rows whose key is known, `UNKNOWN` becomes `RECONCILIATION_REQUIRED`, and unresolved or missing evidence keeps quarantine. Vectors V137–V140, V143. |
| AC-mcp-120 | H2 completeness is proven only by (a) a local pre-send intent row and (b) a contiguous peer chain from the checkpoint anchored **outside** the database to the peer's signed head; each anchored 2xx entry whose `event_id` is absent from the restored database produces a recovered tombstone (`UNKNOWN`, `RECONCILIATION_REQUIRED`, dedup active permanently) so a re-delivery returns 202 with no dispatch; a gap, truncation, fork, stale head, unsigned head, unavailable or untrusted peer keeps quarantine and never triggers a re-dispatch. Vectors V144, V149, V150. |
| AC-mcp-121 | Boot runs exactly one terminating branch from the canonical table: `BOOTSTRAP_NEW` (**both** `DB_SIDE_PRISTINE` over the full §9.1.5 §3.2 inventory and `EXT_CLEAR` over §9.1.5 §3.3; `DB_ABSENT` alone is never eligible; one identity, INTENT before any file creation, one bootstrap transaction, CLEAN after), `RECOVERY_BOOTSTRAP_PRE_COMMIT` / `RECOVERY_BOOTSTRAP_POST_COMMIT` (reuse the recorded `db_uuid`, `run_id`, `file_lease`, `db_path`, `db_dir_realpath` and `staging_dir`; the post-commit branch performs no database mutation), `BOOT_FRESH`, `RECOVERY_PRE_DB_COMMIT` (apply the pending mutation once), `RECOVERY_POST_DB_COMMIT` (CLEAN only). `DB_ABSENT` uses staging S0–S4/P1–P3; `DB_BASELINE_EMPTY` uses direct mode; SQLite never creates the canonical file. No branch mints a second identity; while an INTENT is pending no new run id is generated and no intent is replaced, deleted or re-signed; a retry is idempotent, a concurrent boot exits without a state change, and processing starts only after the matching CLEAN is durable. Vectors V146, V151, V152, V154, V156–V177. |
| AC-mcp-122 | Every outbound attempt is durably recorded (state `PENDING`) before the request is sent; a crash before, during or after the send, and every `AMBIGUOUS` outcome, is resolved only by the peer ledger keyed on `event_id`, and an unresolvable attempt keeps quarantine with no speculative re-send. Vector V148. |
| AC-mcp-123 | Safety-critical records carry a mandatory immutable `event_id`, the immutable `effect_idempotency_key`, a canonical payload binding and the source identity; inventory dedup scope is `(peer_id, profile_id, endpoint, method, event_id)`; a payload hash is never used as identity, and two identical payloads with different `event_id`s remain two events. Vector V149. |
| AC-mcp-125 | Bootstrap is a distinct crash-safe protocol, not a fall-through to fresh-boot logic: exactly one `db_uuid`/`run_id`/`file_lease` is minted, the bootstrap INTENT is durable before any file creation, the database initialisation commits exactly once, and the matching CLEAN follows; a crash before the commit is recovered by reusing the recorded identity and staging state (never a second bootstrap), a crash after it only completes CLEAN/publish, and an absent anchor with an initialised database quarantines instead of re-bootstrapping. Eligibility is **`DB_SIDE_PRISTINE ∧ EXT_CLEAR`**: zero rows in every §9.1.5 §3.2 inventory store and every §9.1.5 §3.3 location inspectable and ABSENT. A single `PENDING`/`AMBIGUOUS` ledger row, peer sequence/checkpoint row, tombstone or any other durable operational record makes the database non-pristine; a `DB_ABSENT` file with vault material, an update/recovery journal, a backup marker, an exported reconciliation file, other durable state or any uninspectable location is row 3 `QUARANTINE`, never bootstrap. The bootstrap branch never asserts a prior `(k,q)` pair. Vectors V155–V177. |
| AC-mcp-126 | SQLite file-creation safety: the canonical path is opened read-only for inspection and never read-write before the bootstrap transaction commits; `DB_ABSENT` uses INTENT-bound B1/B2/B3 staging with exclusive create, WAL/checkpoint/clean close, both source and destination directory fsyncs and atomic no-replace publish; `DB_BASELINE_EMPTY` uses direct mode. B2 is written before the staging DB; B3 binds its exact `dev`/`ino` before SQLite opens it. Missing B2 with existing B1/DB, missing B3 with existing DB, B3 without DB, replaced inode, MAC/field mismatch, foreign empty DB, zero-byte/partial/malformed canonical, symlink/path substitution or unsupported primitive is `QUARANTINE`/`BOOTSTRAP_UNAVAILABLE`. Vectors V169–V192. |
| AC-mcp-127 | Staging receipt identity: B2/B3 are bound to the exact INTENT and lease by HMAC-SHA256 under the anchor-held `receipt_key`; B3 records the staging DB `dev`/`ino` before SQLite opens it. A missing lease never authorizes adoption; a missing identity receipt, replaced inode, receipt MAC/field/path mismatch, receipt without DB, DB without receipt, foreign empty DB, or canonical inode differing from B3 is `QUARANTINE`; an unkeyed `record_hash` is never treated as ownership authentication. Vectors V178–V184. |
| AC-mcp-128 | Publish durability and post-CLEAN cleanup: both `renameat2` and `link`+`unlink` fsync the destination parent and source staging directory before CLEAN; no CLEAN before both fsyncs and canonical inode verification. CLEAN carries an authenticated cleanup record; row 6 permits no artifacts or a matching subset and cleans idempotently, while foreign/mismatched artifacts are row 7 `QUARANTINE`. A crash after CLEAN or during authorized cleanup is resumed from CLEAN, not quarantined solely for the crash. Vectors V185–V192. |
| AC-mcp-124 | Completeness is claimed only under the honest-but-crash-prone peer model with a rollback-resistant daemon anchor; a Byzantine peer, an unanchored peer head, or any unprovable history keeps quarantine with no timeout resume, and the limitation is stated rather than papered over. Vector V150. |
| AC-mcp-24 | `Mcp-Method` is required on requests but not on notifications. |
| AC-mcp-25 | `Mcp-Name` and `Mcp-Param-*` are not required on notifications and never used for authorization there. |
| AC-mcp-26 | An invalid `x-mcp-header` annotation excludes the tool from `tools/list`; one bad tool does not hide valid tools. |
| AC-mcp-27 | Simultaneous-failure precedence is documented as local policy, not MCP normative, with a single ordering used everywhere. |
| AC-mcp-28 | A malformed sentinel (missing terminator or invalid Base64) is rejected with `-32020`. |
| AC-mcp-29 | Duplicate and undeclared `Mcp-Param-*` are rejected under the labelled strict policy. |
| AC-mcp-30 | Vectors V1–V20 produce the expected outcomes deterministically. |


---

## 10. Bridge Protocol: Pairing, Offline Queue, Ordering/Replay, Android Cryptography

This section resolves **COR-02** (clock skew vs expiry), **COR-03** (ordering/replay), and
**COR-04** (Android crypto separation).

### 10.1 Pairing

1. The daemon displays a QR payload containing: `daemon_id`, daemon Ed25519 public key, daemon TLS
   certificate SPKI pin, LAN endpoint (or "USB only"), a single-use pairing nonce, and expiry
   (default 5 minutes).
2. The device generates its Ed25519 identity keypair locally and sends its public key plus a
   capability list.
3. Both sides derive a **short authentication string (SAS)** from the two public keys and the
   pairing nonce; the user compares the SAS on both screens and confirms. This defeats
   man-in-the-middle pairing.
4. The daemon records a `DeviceRecord { device_id, pubkey, cert_fingerprint, caps, paired_at,
   revoked_at }`.
5. The daemon issues a **client certificate** for the device (see §10.4.2) with a short lifetime.
6. The pairing nonce is consumed; replay of the QR is refused.

Pairing is refused if the SAS is not confirmed, the nonce is expired/used, or the device requests
capabilities the daemon policy forbids.

### 10.2 Command intent, clock skew, and expiry (COR-02)

The protocol separates **durable intent** from **per-connection proof**. A queued command carries
only the intent; the proof is created after reconnect on a fresh session (§10.3, §10.4.3).

**CommandIntent (durable, signed, queued)**

| Field | Type | Purpose |
|---|---|---|
| `intent_version` | int | Wire compatibility. |
| `command_id` | UUID | Unique per intent. |
| `device_id` | string | Registered device. |
| `daemon_id` | string | Target daemon; prevents cross-daemon replay. |
| `task_id` | string | Task scope; bound into the approval tuple. |
| `command_class` | enum | `read` / `mutate` / `destructive`. |
| `tool_id` | string | Tool to invoke. |
| `args_canonical` | bytes | Canonical tool arguments (or `args_hash`). |
| `payload_sha256` | 32 bytes | Hash of the exact payload. |
| `approval_ref` | UUID | Approval bound to `intent_hash`. |
| `client_seq` | uint64 | Strictly increasing per device. |
| `idempotency_key` | 128-bit | Duplicate suppression. |
| `issued_at` | epoch ms | When the device created the intent. |
| `expires_at` | epoch ms | End of the **user authorization** validity. |
| `nonce` | 128-bit | Freshness. |
| `signature` | 64 bytes | Ed25519 over the canonical intent (domain-separated). |

**Signature coverage (binding).** The device signature MUST cover `intent_version`, `command_id`,
`device_id`, `daemon_id`, `task_id`, `command_class`, `tool_id`, `args_canonical`/`args_hash`,
`payload_sha256`, `approval_ref`, `client_seq`, `idempotency_key`, `issued_at`, `expires_at`, and
`nonce`. Omitting any of these from the signed bytes is a defect.

**SessionProof (ephemeral, never queued, never persisted)**

| Field | Type | Purpose |
|---|---|---|
| `command_id` | UUID | Intent being bound. |
| `intent_hash` | 32 bytes | Hash of the exact signed intent. |
| `cb_type` | string | `tls-exporter`. |
| `exporter` | 32 bytes | RFC 9266 exporter for the **live** session. |
| `daemon_nonce` | 32 bytes | Fresh challenge from this connection. |
| `daemon_id`, `device_id` | string | Bind to both endpoints. |
| `proof_issued_at` | epoch ms | Proof freshness. |
| `signature` | 64 bytes | Ed25519 over the domain-separated proof bytes. |

**Two independent concepts — never conflated**

| Concept | Field | Rule |
|---|---|---|
| **Clock-skew tolerance** | `issued_at` | Accepted if `abs(daemon_now − issued_at) ≤ Δ` (default **120 s**). Outside Δ → `KF_ERR_CLOCK_SKEW`. Validates timestamps only; never extends authorization. |
| **Command expiry** | `expires_at` | Set at **approval time**. If `daemon_now > expires_at` → `KF_ERR_CMD_EXPIRED`. Rejected regardless of skew. |

**Offline queue semantics**
- The queue stores `CommandIntent` only. It MUST NOT store a TLS exporter, a session identifier, or
  a `SessionProof`, because none of those survives a reconnect.
- A queued intent remains valid until `expires_at`; time spent offline does not invalidate it.
- The daemon never extends `expires_at`.
- An expired queued intent is rejected on reconnect and requires a **fresh user approval, a new
  `CommandIntent`, a new signature, and a new `idempotency_key`**.
- Default expiry classes: `read` 24 h, `mutate` 15 min, `destructive` 5 min (policy-configurable).
- Device clock changes are handled by the skew check; a clock beyond Δ yields `KF_ERR_CLOCK_SKEW`
  and a prompt to fix time.

### 10.3 Ordering, replay, idempotency, and session-bound verification (COR-03)

**Sequence model.** `client_seq` starts at 1 and increments by 1 per accepted command, persisted
**before** transmission. The daemon persists `expected_seq` (high-water + 1) per device.

**Acceptance rules**

| Condition | Behaviour |
|---|---|
| `seq == expected_seq` | Apply, advance the watermark, continue draining the buffer. |
| `expected_seq < seq ≤ expected_seq + W` | Buffer (reorder window `W`, default **64**). |
| `seq > expected_seq + W` | Reject `KF_ERR_SEQ_GAP`; do **not** advance; request resync. |
| `seq < expected_seq` | Duplicate: consult the idempotency ledger. |
| Duplicate, same `idempotency_key` + same `payload_sha256` | Return stored result; no second effect. |
| Duplicate, same key + different hash | Reject `KF_ERR_IDEMPOTENCY_CONFLICT`. |
| Duplicate, different key, seq already applied | Reject `KF_ERR_SEQ_DUPLICATE`. |

**Reconnect and rebinding**

On every connection the device and daemon MUST perform a fresh binding. One connection authenticates
exactly one command (§10.4.7).

1. Complete a TLS 1.3 handshake on a **new** connection (§10.4.2).
2. The daemon sends a fresh `daemon_nonce` for this connection (TTL **60 s**).
3. Both sides compute the RFC 9266 exporter (§10.4.3).
4. The device builds `SessionProof` over the domain-separated bytes
   `"kyawforge-session-proof-v1" || intent_hash || exporter || daemon_nonce || command_id || daemon_id || device_id || proof_issued_at`
   and signs it with the device Ed25519 identity key.
5. The device sends `CommandIntent` + `SessionProof`.
6. The daemon verifies, in order: intent signature → `intent_hash` recomputation → exporter
   equality (constant time) → `daemon_nonce` freshness and single use → `proof_issued_at` skew →
   `expires_at` → duplicate/idempotency classification (§10.3.4) → `client_seq` rules → approval
   state.
7. **Duplicate replay path:** if the idempotency record is already committed with the same payload
   hash, return the stored result. Do **not** consume the nonce, advance the sequence, consume the
   approval, or re-execute (§10.3.4).
8. **First-execution path:** one UoW commits `daemon_nonce` consumption, sequence advance,
   idempotency record, approval compare-and-set, `executions` + `outbox` rows (§8.13), and audit.
9. The dispatcher executes the external effect outside the database transaction (§8.13). The
   connection may close before the effect completes; the outbox is durable.
10. The daemon sends the ack or typed error and closes the connection (§10.4.7).

**Failure semantics**

| Failure | Error | Effect |
|---|---|---|
| Intent bytes differ from `intent_hash` | `KF_ERR_INTENT_TAMPERED` | Reject; no state change. |
| Proof signature invalid | `KF_ERR_SESSION_PROOF` | Reject. |
| Exporter mismatch (replay into another session) | `KF_ERR_SESSION_PROOF` | Reject. |
| Nonce reused or expired | `KF_ERR_SESSION_PROOF` | Reject; a new challenge is required. |
| Intent expired | `KF_ERR_CMD_EXPIRED` | Reject; new approval + new intent required. |
| Approval already consumed | `KF_ERR_APPROVAL_CONSUMED` | Reject. |
| Approval context mismatch | `KF_ERR_APPROVAL_CONTEXT_DRIFT` | Reject; new approval required. |
| `daemon_nonce` already used | `KF_ERR_NONCE_REPLAY` | Reject; no effect. |

**Properties that follow**
- A queued intent cannot gain authority by reconnecting: the proof only binds it to a session, and
  it cannot change fields because the signature covers them and `intent_hash` is recomputed.
- A captured proof cannot be replayed into a different TLS session: the exporter differs.
- Proofs are never persisted, so a stale exporter can never be "reused" after reconnect.
- Duplicate delivery is safe for database state: sequence, idempotency, execution/outbox, and audit commit atomically; the external effect is dispatched separately (§8.13).

**Out-of-order approvals.** An approval is matched on the full binding tuple (§1.5), not on
`approval_id` alone. A command referencing an approval that has not yet arrived is held in execution
state `EXEC_WAITING_APPROVAL` for at most **60 s** or until the approval's `expires_at`, whichever is
first. Consumption is the §1.5 compare-and-set inside the authorization UoW (§10.3.1, §8.13).

**Sequence regression.** `seq` below the persisted high-water for a new command yields
`KF_ERR_SEQ_REGRESSION`; the watermark is never rewound. Recovery requires resync or re-pair.

**Idempotency retention.** 30 days, keyed by `idempotency_key`, storing `payload_sha256` and the
serialized result.

#### 10.3.1 Approval state machine and atomic consumption

The states, transitions, and write-once binding fields are defined in §1.5. In the command path:

- Approval creation records the full binding tuple and a `decision_signature`; the fields are
  immutable thereafter.
- A command whose `(command_id, device_id, daemon_id, task_id, tool_id, canonical_args_hash,
  intent_hash, approval_ref)` tuple does not exactly match the approval is rejected with
  `KF_ERR_APPROVAL_MISMATCH` or `KF_ERR_APPROVAL_CONTEXT_DRIFT`.
- Consumption is the §1.5 compare-and-set executed inside the **authorization UoW**, which also
  consumes the nonce, advances the sequence, records idempotency, and writes the execution/outbox
  rows. That UoW commits before any external effect. Exactly one concurrent request can win; all
  others observe zero rows affected.
- A `PENDING` approval with no matching command after 60 s moves to `EXPIRED`; the waiting execution
  moves to `EXEC_ABORTED` (`KF_ERR_EXEC_WAIT_TIMEOUT`). A late approval after that timeout is marked
  `SUPERSEDED` and cannot revive the execution (`KF_ERR_APPROVAL_LATE`).
- Terminal approvals are immutable. Reviving, re-binding, or re-using one is a defect and returns
  `KF_ERR_APPROVAL_REVIVED`.
- An expired or mismatched approval is never promoted to `GRANTED`; the user must approve a new
  `approval_ref`.

#### 10.3.2 Sequence gaps, tombstones, and authenticated resync

If `expected_seq` refers to an intent that will never be applied (it expired, was discarded, or was
lost), the daemon MUST NOT advance the watermark on its own. Two authenticated mechanisms exist.

**A. Signed tombstone (device-initiated)**

`SequenceSkip { device_id, from_seq, to_seq, reason, entries[{seq, command_id, intent_hash, expires_at}], issued_at, expires_at, signature }`

The daemon verifies the device signature, checks that none of the skipped sequences is already
applied, checks that every entry is expired (`expires_at < now`) or absent beyond retention, then in
one UoW inserts immutable tombstone rows and advances the watermark to `to_seq + 1`. Any other
outcome returns `KF_ERR_SEQ_TOMBSTONE`.

**B. Authenticated resync (daemon-initiated)**

`ResyncChallenge { device_id, challenge_nonce, max_advance, expires_at }` →
`ResyncAck { device_id, last_acked_seq, challenge_nonce, signature }`.

The daemon advances the watermark at most to `min(last_acked_seq + 1, high_water + max_advance)`
(default `max_advance = 64`), writes tombstones for the skipped range, and audits the event. The
challenge nonce is single-use and consumed in the same UoW.

**Deterministic recovery**

1. Reject the expired intent with `KF_ERR_CMD_EXPIRED` and return `last_acked_seq`; do **not**
   advance the watermark.
2. The device sends a tombstone for that sequence, or answers a resync challenge.
3. If neither succeeds within 3 attempts or 5 minutes, the device is marked `NEEDS_REPAIR`
   (`KF_ERR_DEVICE_NEEDS_REPAIR`) and must re-pair. The watermark stays unchanged.

**Unauthorized advancement is impossible.** The watermark changes only via (a) an applied intent,
(b) a device-signed tombstone, or (c) a device-signed resync ack bounded by `max_advance`. Each path
is one UoW with an audit row. The daemon never advances it unilaterally, and a gap never causes a
silent skip.

#### 10.3.3 `daemon_nonce` single-use atomicity

Validating a nonce is not enough; its consumption must be atomic.

- Table `session_nonces(device_id, nonce, issued_at, expires_at, consumed_at, consumed_by_uow)` with a
  unique key on `(device_id, nonce)`.
- The authorization UoW performs a compare-and-set:
  `UPDATE session_nonces SET consumed_at=?, consumed_by_uow=? WHERE device_id=? AND nonce=? AND consumed_at IS NULL AND expires_at>?`.
- Exactly one row must be affected. Zero rows means the nonce was already used, expired, or unknown →
  `KF_ERR_NONCE_REPLAY`; the request is rejected and audited.
- **Concurrent replay:** two requests presenting the same nonce race on the same row. SQLite
  serializes writers, so exactly one UoW commits and the other sees zero rows affected. The loser
  performs no effect.
- The same UoW also contains the sequence advance, idempotency record, approval consumption,
  execution/outbox rows, and audit event (§8.4). The external effect is **not** in this UoW. A crash
  at any point leaves either all of the database state or none of it.
- Nonce TTL is 60 s; rows are pruned after 120 s. Pruning never removes an unconsumed, unexpired
  nonce.

#### 10.3.4 Duplicate replay versus first execution (B8)

There are two distinct transaction paths. They must not be merged.

| Path | Trigger | Database actions | External effect |
|---|---|---|---|
| **First execution** | No committed idempotency record for `idempotency_key` | Consume nonce, advance sequence, insert idempotency record, consume approval (CAS), insert execution + outbox, audit — one UoW | Queued once via the outbox |
| **Duplicate replay** | Committed record with **same** `idempotency_key` **and** same `payload_sha256` | **None.** No nonce consume, no sequence advance, no approval consume, no new execution/outbox | **None.** Return the stored result |
| **Conflict** | Same `idempotency_key`, different `payload_sha256` | None | None; reject `KF_ERR_IDEMPOTENCY_CONFLICT` |

**Rules**

- A duplicate replay reads `result_ref`/serialized result from the committed idempotency record and
  returns it verbatim. It MUST NOT re-consume approval or nonce, MUST NOT advance the watermark, and
  MUST NOT create a second effect.
- **In-flight duplicate** (the first execution is `EXEC_AUTHORIZED`/`EXEC_QUEUED`/`EXEC_DISPATCHING`/
  `EXEC_EFFECT_STARTED`): return `KF_ERR_DUPLICATE_INFLIGHT` with the current execution state and
  `execution_id`. Do not start a second effect. The client may poll the execution status.
- **Concurrent same-nonce submissions:** the `session_nonces` compare-and-set admits exactly one
  (§10.3.3); the loser receives `KF_ERR_NONCE_REPLAY`.
- **Concurrent same-idempotency-key submissions on different connections:** the unique
  `idempotency_key` constraint admits exactly one insert; the loser re-reads the committed record and
  follows the duplicate-replay or in-flight rule.

**Uniqueness constraints and compare-and-set predicates**

| Object | Constraint / predicate |
|---|---|
| `idempotency_records` | `UNIQUE(idempotency_key)`; replay requires `payload_sha256` equality |
| `session_nonces` | `UNIQUE(device_id, nonce)`; `UPDATE ... WHERE consumed_at IS NULL AND expires_at > now` |
| `device_seq` | `UPDATE ... WHERE device_id=? AND expected_seq=?` (optimistic) |
| `approvals` | `UPDATE ... WHERE approval_ref=? AND state='GRANTED' AND expires_at>now AND <full binding tuple>` |
| `executions` | `UNIQUE(command_id)`; `UNIQUE(execution_id)` |
| `outbox` | `UNIQUE(execution_id)`; lease claim `WHERE state='EXEC_QUEUED' AND lease_id IS NULL` |

**Why separate paths:** replay must be able to succeed without the original nonce (which is gone),
the original connection (which is closed), and without a second approval (which is consumed). Folding
replay into the first-execution path would force one of those, and would either fail valid retries or
double-consume security state.

### 10.4 Android cryptography (COR-04)

Two mechanisms with **separate keys** and **separate purposes**. Conflating them is the defect this
correction removes.

#### 10.4.1 Device identity — Ed25519 challenge-response

- The device generates an Ed25519 keypair on first run.
- Used for: pairing proof, command signatures (§10.2), and challenge-response liveness.
- Challenge-response: daemon sends a random 32-byte nonce plus `daemon_id` and an expiry; the device
  signs a **domain-separated** message (`"kyawforge-device-auth-v1" || nonce || daemon_id ||
  expires_at`). The daemon verifies and rejects on nonce reuse or expiry.
- **Hardware backing is not assumed.** Ed25519 support in the platform provider and in Android
  Keystore is API-level and vendor dependent. The design uses a hardware-backed Ed25519 key **only
  when the device reports support**, and otherwise a software-generated key whose private bytes are
  stored encrypted in app-private storage, wrapped by an AES-GCM key held in Android Keystore. The
  chosen backing is recorded in the `DeviceRecord` (`key_backing: hardware | software`).

#### 10.4.2 Transport — TLS 1.3 client certificate authentication

- The LAN bridge uses **TLS 1.3** with **mutual authentication** (client certificate).
- The client certificate key is **separate** from the Ed25519 identity key. Default: **ECDSA P-256**,
  because client-certificate support for Ed25519 depends on the platform TLS provider and is not
  universal. Ed25519 client certificates are used only where the compatibility matrix proves support.
- The daemon runs a private CA; it issues short-lived client certificates (default **30 days**) to
  paired devices.
- The server presents a certificate whose **SPKI hash is pinned** at pairing (§10.4.5).

**Why separate:** app-layer signatures authenticate *messages*; TLS client certificates
authenticate the *channel*. A compromise of one must not imply the other, and the platform support
matrices differ.

#### 10.4.3 Channel binding — RFC 9266 `tls-exporter`, fail-closed

**Standard.** This design uses the `tls-exporter` channel binding type from **RFC 9266**, which
updates RFC 5929 and is defined for TLS 1.3. The exporter inputs are fixed by the RFC:

| Input | Value |
|---|---|
| Exporter label | `EXPORTER-Channel-Binding` (ASCII, no NUL) |
| Context | zero-length |
| Length | 32 bytes |

RFC 9266 defines the value only when the handshake yields unique master secrets: always true for
TLS 1.3, and true for TLS < 1.3 only with the extended master secret extension (RFC 7627). When TLS
renegotiation is enabled, the RFC states the type is not defined and implementations MUST NOT
support it.

**Computation and verification**
- The KyawForge bridge requires **TLS 1.3** (§10.4.2). TLS 1.2 with the extended master secret is
  mentioned only because RFC 9266 defines the exporter for that case; it is **not** accepted for the
  bridge. A connection that cannot produce the exporter is not channel-bound.
- Node.js: `tls.TLSSocket.prototype.exportKeyingMaterial(length, label, context)` is documented as
  delegating to OpenSSL's `SSL_export_keying_material`. Call it as
  `socket.exportKeyingMaterial(32, "EXPORTER-Channel-Binding", Buffer.alloc(0))`.
- The daemon recomputes the exporter on its side of the same session and compares in constant time.
- The exporter is used **only** inside `SessionProof` (§10.3). It is never persisted, never queued,
  and never logged.
- RFC 9266 registers the channel binding as **not secret** ("Channel-binding is secret: no"), but
  KyawForge still treats the exporter as sensitive: it is never logged and never persisted.

**Evidence status (important).** The Node API and TLS 1.3 behaviour were probed locally during this
revision: on Node 24.22.3 (probe host; the pinned baseline is 24.24.0) with OpenSSL 3.5.10, a TLS 1.3
handshake produced a 32-byte exporter that
matched on both endpoints and differed across two connections. That is a **local API probe**, not a
product test, not a CI run, and not external verification. It does not establish Android support.

**`tls-server-end-point` is not a session binding.** RFC 5929 `tls-server-end-point` binds to a
certificate, not to a session, so it does not prevent replay into a different session that uses the
same certificate. It MUST NOT be accepted as channel binding and MUST NOT authorize `mutate` or
`destructive`. Certificate pinning (§10.4.5) remains a separate control.

**Fail-closed policy (binding).**

| Command class | `tls-exporter` present | No genuine session binding |
|---|---|---|
| `destructive` | Allow | **Always reject** (`KF_ERR_CB_UNAVAILABLE`) |
| `mutate` | Allow | **Always reject** (`KF_ERR_CB_UNAVAILABLE`) |
| `read` | Allow | Reject unless the explicit, audited policy `allow_tls_only_reads=true` is set (default `false`) |

- There is **no certificate-only or TLS-only downgrade** for `mutate` or `destructive`.
- `allow_tls_only_reads` is opt-in, logged on every use, surfaced by `doctor`, and can never be
  applied to `mutate`/`destructive`.
- If the exporter is unavailable (TLS 1.2 without EMS, renegotiation, or a platform that cannot
  produce it), `mutate`/`destructive` fail closed with `KF_ERR_CB_UNAVAILABLE`.
- Android: the standard SDK may not expose an RFC 9266 exporter. The device MUST probe at runtime;
  if unavailable, it uses the fail-closed path above. Exporter support is never assumed.

**Reconnect binding flow**

```mermaid
sequenceDiagram
  participant D as Android device
  participant S as Daemon
  D->>S: TLS 1.3 handshake (mTLS, pinned server cert)
  S->>D: daemon_nonce (fresh per connection, TTL 60 s)
  Note over D,S: both compute TLS-Exporter("EXPORTER-Channel-Binding", "", 32)
  D->>S: CommandIntent (durable, Ed25519) + SessionProof (ephemeral)
  S->>S: verify sig, intent_hash, exporter, nonce, expiry, seq, idempotency, approval
  S-->>D: ack watermark or typed error
```

#### 10.4.4 API-level and device compatibility tests

The following matrix is **UNVERIFIED until tested** and is a release gate:

| Dimension | Values to test |
|---|---|
| API level | `minSdk` **26 (tentative)** through `targetSdk` **TBD pending device/toolchain validation** (see §23 #8) |
| Key backing | hardware-backed (TEE/StrongBox) and software |
| TLS 1.3 client auth | supported and unsupported |
| Ed25519 client cert | supported and unsupported (expect fallback to P-256) |
| Pinning | first-connect pin, rotation overlap, revocation |
| Offline replay | long offline, expiry during offline, clock jump |

Each cell must record: identity sign/verify, TLS handshake, pinning outcome, fallback taken, and
result. A cell that cannot pass forces the corresponding fallback path (below), not a silent
downgrade.

#### 10.4.5 Key rotation, pinning, revocation

- **Identity rotation:** device generates a new Ed25519 keypair, signs the new public key with the
  old key, and the daemon records a rotation event. Old key is retired after a grace period.
- **Certificate rotation:** the private CA issues a new client cert before expiry; the daemon
  accepts both during an overlap window, then the old cert is refused.
- **Pinning:** the daemon's SPKI pin set contains a current pin and a **backup pin** for the next
  rotation, enabling overlap without a trust-on-first-use gap.
- **Revocation:** a device is revoked by adding it to the daemon device registry denylist and
  refusing its certificate; short certificate lifetimes bound the window. The design does **not**
  rely on OCSP/CRL for a private CA; revocation is enforced at the daemon and by certificate
  expiry.

#### 10.4.6 Safe fallback (fail closed)

| Situation | Behaviour |
|---|---|
| TLS 1.3 mTLS unavailable | **Refuse LAN**; loopback/USB only. |
| `tls-exporter` unavailable | `mutate`/`destructive` rejected (`KF_ERR_CB_UNAVAILABLE`); `read` only with audited `allow_tls_only_reads`; otherwise refuse. |
| Second command on an already-authenticated connection | Reject `KF_ERR_CONNECTION_REUSE`; close the connection. |
| Android exporter unverified or absent | `mutate`/`destructive` fail closed; `doctor` reports it. |
| Ed25519 client cert unsupported | Use ECDSA P-256 client cert (separate key); identity remains Ed25519. |
| Certificate pinning cannot be established | Refuse connection (no trust-on-first-use over LAN). |
| No hardware key store | Software key with Keystore-wrapped AES key; recorded as `software`. |
| All LAN paths fail | USB/ADB reverse-forward to **loopback only**, still signed. |

The daemon binds the bridge listener to loopback by default; LAN exposure requires explicit
configuration and a valid paired device. Certificate-only binding is never a substitute for a
session binding.

#### 10.4.7 Connection lifecycle — one authentication per TLS connection (B5)

**Rule.** A TLS connection authenticates **exactly one** command. The exporter, the `daemon_nonce`,
and the `SessionProof` are single-use per connection and are never reused for a second command.
Multi-command "sessions" are **not defined** in this revision; any attempt to send a second command on the
same connection fails closed.

| Phase | Action |
|---|---|
| `CONN_OPEN` | TCP accepted. |
| `CONN_TLS` | TLS 1.3 handshake completes; mTLS client certificate verified; server certificate pin checked. |
| `CONN_CHALLENGE` | Daemon sends a fresh `daemon_nonce` (TTL 60 s). |
| `CONN_PROOF` | Device sends `CommandIntent` + `SessionProof`; both sides compute the exporter. |
| `CONN_VERIFIED` | Intent signature, `intent_hash`, exporter (constant time), nonce, skew, expiry, duplicate class, sequence, and approval all pass. |
| `CONN_AUTHORIZED` | Authorization UoW commits (nonce, sequence, idempotency, approval, execution/outbox, audit). |
| `CONN_DISPATCHED` | Execution proceeds under §8.13; it may outlive the connection. |
| `CONN_RESPONSE` | Ack or typed error sent. |
| `CONN_CLOSING` | Server closes the connection; exporter and nonce are discarded. |
| `CONN_CLOSED` | Terminal. |

```mermaid
stateDiagram-v2
  [*] --> CONN_OPEN
  CONN_OPEN --> CONN_TLS: TLS 1.3 + mTLS + pin
  CONN_TLS --> CONN_CHALLENGE: daemon_nonce issued
  CONN_CHALLENGE --> CONN_PROOF: intent + SessionProof
  CONN_PROOF --> CONN_VERIFIED: all checks pass
  CONN_PROOF --> CONN_CLOSING: any check fails
  CONN_VERIFIED --> CONN_AUTHORIZED: authorization UoW commits
  CONN_AUTHORIZED --> CONN_DISPATCHED: outbox queued
  CONN_DISPATCHED --> CONN_RESPONSE: ack or typed error
  CONN_RESPONSE --> CONN_CLOSING
  CONN_CLOSING --> CONN_CLOSED
  CONN_CLOSED --> [*]
```

**Enforcement**
- After `CONN_VERIFIED` the connection is bound to one `command_id`. A second command on the same
  connection is rejected with `KF_ERR_CONNECTION_REUSE` and the connection is closed.
- The exporter is derived once per connection, held only in memory, and discarded at `CONN_CLOSING`.
  It is never cached, persisted, or attached to another connection.
- HTTP keep-alive MUST NOT carry a second authenticated command; the daemon closes after
  `CONN_RESPONSE`. The bridge does not multiplex authenticated commands over HTTP/2; if HTTP/2 is
  used at all, each command uses a dedicated connection.
- Reconnect always starts a new handshake, nonce, exporter, and proof.
- Authorization is evaluated only after `CONN_VERIFIED`; no external effect may begin before the
  authorization UoW commits (§8.13).
- Fail closed: if the exporter cannot be produced or verification fails, `mutate`/`destructive` are
  rejected with `KF_ERR_CB_UNAVAILABLE` / `KF_ERR_SESSION_PROOF`. There is no certificate-only or
  TLS-only fallback.

**Feasibility (documented vs tested)**

| Platform | Evidence | Status |
|---|---|---|
| Node.js 24 | `tlsSocket.exportKeyingMaterial(length, label[, context])` documented (added v13.10/v12.17); local probe on Node 24.22.3 / OpenSSL 3.5.10 produced matching 32-byte exporters that differed per connection | Documented + local probe; **not** verified on the pinned 24.24.0 |
| Android | No documented standard-SDK API for RFC 9266 exporters was found in the reviewed sources | **Unverified**; runtime probe required; absent → fail closed for `mutate`/`destructive` |

A local probe is not a product test. Android support is not claimed.

### 10.5 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-bridge-05 | Clock skew beyond Δ yields `KF_ERR_CLOCK_SKEW`; a valid `issued_at` never overrides an expired `expires_at`. |
| AC-bridge-06 | A command queued offline for 10× the skew tolerance but before `expires_at` is accepted; the same command after `expires_at` is rejected and requires re-approval. |
| AC-bridge-07 | Out-of-order delivery within `W` is reordered and applied in sequence order. |
| AC-bridge-08 | A gap beyond `W` is rejected without advancing the watermark; a resync restores order. |
| AC-bridge-09 | Duplicate `idempotency_key` with identical payload returns the stored result without re-execution; with different payload returns conflict. |
| AC-bridge-10 | Sequence regression is detected and never rewinds the watermark. |
| AC-bridge-11 | Identity key and TLS client key are distinct; rotating one does not require rotating the other. |
| AC-bridge-12 | On a device without Ed25519 client-cert support, P-256 client cert is used and the identity mechanism is unchanged. |
| AC-bridge-13 | With mTLS unavailable, the app refuses LAN and uses loopback/USB only. |
| AC-bridge-14 | Every cell of §10.4.4 is executed and recorded before Android release. |
| AC-bridge-15 | The offline queue stores only `CommandIntent`; no exporter, session identifier, or `SessionProof` is persisted (storage inspection test). |
| AC-bridge-16 | After reconnect, a fresh TLS 1.3 session yields a new exporter and a new `SessionProof`; the queued intent is accepted. |
| AC-bridge-17 | A `SessionProof` captured from session A is rejected when replayed into session B (`KF_ERR_SESSION_PROOF`). |
| AC-bridge-18 | A queued intent altered in storage fails `intent_hash`/signature verification (`KF_ERR_INTENT_TAMPERED`). |
| AC-bridge-19 | With no genuine session binding, `mutate`/`destructive` are rejected (`KF_ERR_CB_UNAVAILABLE`); no certificate-only path exists. |
| AC-bridge-20 | Degraded read-only mode requires explicit opt-in, is audited per use, appears in `doctor`, and cannot authorize `mutate`/`destructive`. |
| AC-bridge-21 | An expired queued intent is rejected and requires new approval + new intent + new signature + new idempotency key. |
| AC-bridge-22 | Duplicate delivery with the same idempotency key produces exactly one effect and returns the stored result. |
| AC-bridge-23 | An approval is consumed exactly once, even under concurrent duplicate submissions. |
| AC-bridge-24 | MCP `2026-07-28` is driven statelessly: no `initialize`, no session header, `server/discover` used, `ping` not used. |
| AC-bridge-25 | Rejecting an expired queued intent returns `last_acked_seq` and leaves the daemon watermark unchanged. |
| AC-bridge-26 | A device-signed tombstone advances the watermark atomically and writes immutable tombstone rows. |
| AC-bridge-27 | A forged or unsigned tombstone/resync ack is rejected (`KF_ERR_SEQ_TOMBSTONE` / `KF_ERR_RESYNC_AUTH`). |
| AC-bridge-28 | Resync advances at most `max_advance` and never beyond `last_acked_seq`. |
| AC-bridge-29 | After 3 failed resync attempts or 5 minutes, the device is `NEEDS_REPAIR` and the watermark is unchanged. |
| AC-bridge-30 | `daemon_nonce` consumption commits in the same UoW as sequence, idempotency, approval, execution/outbox, and audit; the external effect is not in that UoW. |
| AC-bridge-31 | Two concurrent proofs with the same nonce: exactly one commits; the other receives `KF_ERR_NONCE_REPLAY`. |
| AC-bridge-32 | A nonce replay after commit is rejected and produces no effect. |
| AC-bridge-33 | A terminal approval cannot be revived or re-bound; the attempt returns `KF_ERR_APPROVAL_REVIVED`. |
| AC-bridge-34 | Exactly one command is authenticated per TLS connection; a second command is rejected with `KF_ERR_CONNECTION_REUSE` and the connection closes. |
| AC-bridge-35 | The exporter is derived once per connection, held only in memory, and discarded at close; it is never cached or persisted. |
| AC-bridge-36 | Reconnect always uses a new handshake, new `daemon_nonce`, new exporter, and new `SessionProof`. |
| AC-bridge-37 | Authorization is evaluated only after `CONN_VERIFIED`; no external effect begins before the authorization UoW commits. |
| AC-bridge-38 | The server closes the connection after the response; keep-alive cannot carry a second authenticated command. |
| AC-bridge-39 | If exporter derivation or proof verification fails, `mutate`/`destructive` fail closed with no TLS-only fallback. |
| AC-bridge-40 | An unverified Android exporter path fails closed; Node exporter support is not claimed for the pinned runtime without T-COMPAT-01 evidence. |
| AC-bridge-41 | A committed duplicate (same key, same payload hash) returns the stored result without consuming nonce/approval, advancing sequence, or re-executing. |
| AC-bridge-42 | Same idempotency key with a different payload hash is rejected with `KF_ERR_IDEMPOTENCY_CONFLICT`. |
| AC-bridge-43 | An in-flight duplicate returns `KF_ERR_DUPLICATE_INFLIGHT` with the execution state and does not start a second effect. |
| AC-bridge-44 | Concurrent same-key submissions insert exactly one idempotency row; the loser follows replay or in-flight rules. |


---

## 11. Secret Vault and Cloud Consent

This section resolves **COR-06** (vault provisioning and limits) and **COR-07** (consent record and
fail-closed evaluation).

### 11.1 Secret vault (COR-06)

#### 11.1.1 Goals and non-goals

**Goals:** secrets encrypted at rest; a master key that is never stored in plaintext beside the
vault; key separation by purpose; rotation; a recovery path; explicit behaviour on key loss.
**Non-goals:** defending against a fully compromised host with a live unlocked process; hardware
root of trust (deferred, D-10); guaranteed memory zeroization (§11.1.10).

#### 11.1.2 Key hierarchy

| Key | Size | Derivation / storage |
|---|---|---|
| Master key `MK` | 256-bit random | Generated once; **never** written in plaintext |
| Passphrase KEK | 256-bit | `scrypt(passphrase, salt, N, r, p)`; salt + params stored in header |
| Wrapped `MK` | — | `AES-256-GCM(KEK, MK)`, AAD = header; stored in a **separate directory** from vault ciphertext |
| Recovery KEK | 256-bit | `scrypt(recovery_code, recovery_salt, ...)`; wraps `MK` into a separate recovery blob |
| Subkeys | 256-bit each | `HKDF-SHA256(MK, info=purpose)` → `meta`, `data`, `backup`, `audit` |
| Item DEK | 256-bit random | Per item; wrapped under the `data` subkey |

**Key separation rule.** No key is used for two purposes. The `data` subkey never encrypts metadata;
the `audit` subkey never encrypts user data; the passphrase KEK never encrypts items directly.

**Location rule (binding).** The vault ciphertext and the wrapped `MK` live in **different
directories**, both `0700`/`0600`. The plaintext `MK` exists only in process memory while unlocked.
Storing `MK` or the passphrase in the same file, directory, or environment as the vault is refused
by configuration validation.

#### 11.1.3 Headless provisioning (Linux and Termux)

There is no universal OS keyring or TPM on headless Linux or Termux. Provisioning is therefore
explicit:

| Method | How | Notes |
|---|---|---|
| Interactive TTY | `vault init` prompts with echo disabled | Default; recommended |
| Operator pipe | `--passphrase-fd` reads from a pipe/file descriptor at start | Documented risk: the operator must not persist it |
| Recovery code | Generated at init, displayed once | Second independent unlock path |

`scrypt` parameters: default `N=2^17, r=8, p=1` (≈128 MiB); a low-RAM profile (`N=2^15`) is selected
on constrained Termux devices and recorded in the header. Parameters are stored so future unlocks
reproduce the derivation; they are not secret.

#### 11.1.4 Encryption format

- Algorithm: **AES-256-GCM**, 96-bit random nonce, 128-bit tag.
- AAD binds `{ vault_id, item_id, item_version, purpose }` so ciphertext cannot be moved between
  items or purposes.
- Nonce uniqueness is per `(key, item_version)`; a nonce is never reused with the same key.
- Item record stores: `item_id`, `version`, `nonce`, `ciphertext`, `tag`, `wrapped_dek`,
  `dek_nonce`, `aad_hash`.

#### 11.1.5 Rotation

| Rotation | Operation | Cost |
|---|---|---|
| Passphrase change | Re-derive KEK, re-wrap `MK`, re-wrap recovery blob if requested | Cheap; no data re-encryption |
| Data-key rotation | New `data` subkey version; re-wrap every item DEK; retire old subkey after verification | Moderate; no item ciphertext rewrite |
| Full re-encryption | New `MK`; re-encrypt items | Expensive; optional |

A rotation journal records progress so an interrupted rotation can resume or roll back without
leaving items undecryptable.

#### 11.1.6 Unattended unlock — declared impossible

**Statement.** Unattended (no-human) unlock is **impossible** without persisting a secret somewhere.
Any design that unlocks at boot with no operator input must store the passphrase, the `MK`, or an
equivalent capability. That defeats the separation invariant.

Consequences:
- Headless/systemd deployments require an operator-supplied secret **at start** (TTY, fd, or
  systemd credential passed once). KyawForge does not persist it.
- A flag `--allow-unattended` exists only to acknowledge a **degraded** mode where the operator
  supplies the secret from an external mechanism; the acknowledgment is audited. It does not make
  the mode secure, and it is not the default.
- If no secret is available at start, the daemon starts **locked**: secrets are unavailable, and
  operations requiring them fail closed with `KF_ERR_VAULT_LOCKED`.

#### 11.1.7 Secret handling in processes

- Secrets are resolved in the daemon and passed to consumers as short-lived handles, not as
  environment variables.
- Child processes (MCP servers, plugins) MUST receive a **scrubbed environment** constructed from an allowlist;
  no vault value, provider key, or token is ever placed in a child environment (INV-09).
- Secrets never appear in logs, audit rows, error messages, metrics labels, or crash dumps
  (`RLIMIT_CORE=0`).

#### 11.1.8 Recovery and backup

- **Recovery code:** 256-bit random, shown once at init (base32). It wraps `MK` independently of the
  passphrase. Losing the passphrase but keeping the recovery code still allows unlock.
- **Backup contents:** vault ciphertext + header + wrapped `MK` + recovery blob. Never plaintext
  `MK`. The wrapped `MK` is useless without the passphrase or recovery code.
- **Backup procedure:** use the DB worker online backup (§8.9) for the ciphertext database; verify
  integrity on the copy before publishing.
- **Restore:** requires the passphrase or recovery code; a restore without either is refused.

#### 11.1.9 Key loss

- If **both** the passphrase and the recovery code are lost, the data is **unrecoverable**. There is
  no backdoor, escrow, or vendor recovery.
- Re-initialization destroys existing ciphertext only after explicit, typed confirmation; the
  operation is audited.
- A locked vault never falls back to plaintext storage.

#### 11.1.10 Memory zeroization — honest limitation

JavaScript cannot guarantee zeroization:
- Strings are immutable and may be copied by the engine; `Buffer.fill(0)` clears only that buffer,
  and copies may persist until GC.
- Secrets are therefore handled as `Buffer`s, zeroed after use, never stringified, never logged, and
  never placed in long-lived structures.
- This is **`BEST_EFFORT`**. The document does not claim reliable zeroization, and no security
  property depends on it.

#### 11.1.11 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-vault-06 | Vault ciphertext and wrapped `MK` are in different directories; a config validator rejects same-directory placement. |
| AC-vault-07 | Unlock with the recovery code works when the passphrase is unavailable; the reverse also works. |
| AC-vault-08 | Rotation interrupted at any journal step leaves every item decryptable (resume or rollback). |
| AC-vault-09 | A child process environment contains zero secret values (probe test). |
| AC-vault-10 | With no secret at start, the daemon runs locked and secret-dependent ops fail closed. |
| AC-vault-11 | Key loss with both factors produces a deterministic unrecoverable state, not partial plaintext. |

---

### 11.2 Cloud consent (COR-07)

#### 11.2.1 Consent record

| Field | Meaning |
|---|---|
| `grant_id` | Unique grant identifier. |
| `provider` | Provider identity (e.g., an OpenAI-compatible endpoint name). |
| `endpoint_host` | Exact host the grant applies to. |
| `data_class` | Highest data class authorized (`D0`–`D2`; **`D3` is never grantable**). |
| `scope[]` | Operations authorized (e.g., `chat.completions`, `embeddings`, `media.transcribe`). |
| `purpose` | Human-readable reason recorded at consent time. |
| `consent_version` | Policy schema version in force when consent was granted. |
| `issued_at`, `expires_at` | Validity window. |
| `revoked_at` | Set on revocation. |
| `granted_by`, `device_id` | Who granted it and from which device. |
| `signature` | Integrity over the grant record. |

#### 11.2.2 Evaluation — fail closed

An egress request is permitted only if **all** hold:

1. A grant exists for the exact `provider` and `endpoint_host`.
2. `revoked_at` is null.
3. `now < expires_at`.
4. `consent_version` equals the current policy schema version (a version bump invalidates old
   grants until re-consent).
5. The requested `data_class` is **≤** the grant's `data_class`, and is never `D3`.
6. The requested operation is within `scope[]`.
7. The effective merged policy (§11.2.3) still permits egress.

If any check fails → **deny** with `KF_ERR_CONSENT_*`. There is no "warn and continue" path.

#### 11.2.3 Most-restrictive-wins

Effective policy is the **intersection** of every applicable source:

| Source | Can it widen? |
|---|---|
| Profile (user config) | No |
| Daemon policy | No |
| CLI overrides | No |
| Paired-device grants | No |

A narrower source always wins. A device grant cannot widen the profile; a CLI flag cannot widen the
daemon. This rule is enforced in one merge function used by every component (AC-daemon-05).

#### 11.2.4 Scrubbing is not consent

Redaction, hashing, truncation, or removing identifiers **reduces** what leaves the host but does
**not** authorize egress. A scrubbed payload still requires a valid grant. The two controls are
independent and both apply.

#### 11.2.5 Enforcement point

- `EgressBroker` in `core-daemon` is the only component that initiates outbound connections.
- Adapters receive a broker capability; they do not receive a socket or a fetch function.
- **Enforcement label:** `ENFORCED` architecturally (no other egress path exists in shipped code);
  `BEST_EFFORT` against in-process code that imports `node:net` directly. Strong mode runs adapters
  in an `ISO_PROCESS` host with an outbound allowlist, which is `BEST_EFFORT` on Linux and
  `UNAVAILABLE` on Termux.
- The limitation is stated rather than hidden: a policy boundary is not an OS boundary unless strong
  mode is available.

#### 11.2.6 Revocation and expiry

- Revocation is immediate for future requests; the next egress check fails.
- Requests already transmitted cannot be recalled. This is stated, not glossed over.
- Expiry is enforced per request; there is no grace period.
- A device can revoke its own grants; the daemon can revoke any grant.

#### 11.2.7 Audit

Every egress decision (allow or deny) writes an audit event: `grant_id`, provider, host, data class,
scope, bytes, timestamp, decision, and reason code. Secrets and payload content are never recorded.

#### 11.2.8 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-consent-01 | Missing, expired, revoked, or version-mismatched grants all deny (table-driven, 100%). |
| AC-consent-02 | A `D3` egress request is denied even with a `D2` grant and even with a forged `D3` grant. |
| AC-consent-03 | A device grant cannot widen the profile; the 3-source merge yields the intersection in 100% of cases. |
| AC-consent-04 | Scrubbed payloads without a grant are still denied. |
| AC-consent-05 | With `LOCAL_ONLY`, zero egress occurs; the broker is the only caller of the network API (static check). |
| AC-consent-06 | Every allow/deny produces exactly one audit event with no payload content. |


---

## 12. Update Manager: Trust Anchors, Signatures, Anti-Rollback, Recovery

This section resolves **COR-08**.

### 12.1 Trust anchor provisioning and rotation

**Rule UA-1 (bundle cannot be its own anchor).** Verification reads trust anchors only from the
**installed trust store** (delivered by the installer or compiled into the bootstrap). Any
`trust_anchor`, `public_key`, or equivalent field inside an update bundle is ignored and its
presence is grounds for rejection (`KF_ERR_UPDATE_SELF_ANCHOR`).

**Two-tier key model**

| Key | Lifetime | Storage | Role |
|---|---|---|---|
| Root key (Ed25519) | Long-lived, offline | Baked into installer / bootstrap trust store | Signs release-key delegations and rollback authorizations |
| Release key(s) (Ed25519) | Rotated periodically | Used by the release pipeline | Signs update manifests |

**Provisioning.** The root public key is delivered out-of-band: in the signed installer, or pinned
in the bootstrap binary. It is never fetched over the update channel.

**Rotation.**
- Release-key rotation: root signs a delegation `{ key_id, release_pubkey, not_before, not_after }`.
  The daemon accepts a manifest only if its `key_id` resolves to a valid, unexpired delegation.
- Root-key rotation: requires a new installer/bootstrap (out-of-band), because the root is the
  anchor. The new installer may carry both old and new roots during a transition.
- Revocation: a root-signed revocation list marks `key_id`s invalid; revoked keys are rejected even
  if a delegation exists.

### 12.2 Manifest

| Field | Meaning |
|---|---|
| `schema_version` | Manifest format version. |
| `release_version` | Human-readable version. |
| `release_epoch` | **Monotonic integer**; the anti-rollback counter. |
| `key_id` | Which release key signed this manifest. |
| `artifacts[]` | `{ path, sha256, size }` for every file. |
| `schema_epoch_min`, `schema_epoch_max` | DB schema compatibility window. |
| `min_runtime` | Minimum Node runtime. |
| `created_at` | Issue time. |
| `signature` | Ed25519 over the canonical manifest (excluding the signature field). |

### 12.3 Verification order (binding)

1. Parse and schema-validate the manifest (reject unknown critical fields).
2. Resolve `key_id` against the trust store; reject unknown/expired/revoked keys.
3. **Verify the manifest signature** over canonical bytes.
4. **Then** verify each artifact's SHA-256 and size.
5. Check `release_epoch` against the stored epoch (anti-rollback, §12.4).
6. Check `schema_epoch` window and `min_runtime`.
7. Check free disk space for staging.

Signature-before-digest is deliberate: digest values are only trustworthy once the manifest is
authenticated. Verifying digests first would let an attacker force expensive hashing with a forged
manifest.

### 12.4 Anti-rollback and migration compatibility

- The highest accepted `release_epoch` is stored in the **primary DB** with `synchronous=FULL` and
  mirrored to a small file for bootstrap.
- A manifest with `release_epoch ≤ stored` is rejected (`KF_ERR_UPDATE_ROLLBACK_BLOCKED`) unless it
  carries a **root-signed rollback authorization** naming the target epoch and a reason.
- Even with authorization, the rollback manifest is signature- and digest-verified like any other.
- **Migration compatibility:** the daemon refuses an update whose `schema_epoch` window excludes its
  current schema, or that would require a downgrade. A pre-migration backup is taken automatically
  (§8.9). Rolling code back across a schema change requires restoring that backup; otherwise the
  older code refuses to start with `KF_ERR_DB_SCHEMA_TOO_NEW` (§8.10).

### 12.5 Atomic staging and swap

1. Download/extract into `staging/<epoch>/` on the **same filesystem** as `current`.
2. Verify (§12.3) inside staging.
3. Write a journal entry `VERIFIED`.
4. Swap atomically: rename `current` → `previous`, `staging/<epoch>` → `current`; where available use
   an atomic exchange (`renameat2(RENAME_EXCHANGE)`); otherwise a symlink flip plus `rename`.
5. `fsync` the parent directory so the swap is durable.
6. Start the new version, run health checks; on success write `COMMITTED`; keep `previous` as N-1.

No partially written tree is ever made `current`: staging is complete and verified before the swap.

### 12.6 Interrupted-update recovery

The journal has explicit states; on startup `recover()` inspects it:

| Journal state at crash | Recovery action |
|---|---|
| `STAGED` / `VERIFIED` | Discard staging; keep `current`. |
| `SWAPPING` | Determine which tree is complete and verified; complete the swap or restore `previous`. Never leave a partial `current`. |
| `ACTIVATED` (health pending) | Run health checks; pass → `COMMITTED`; fail → roll back to `previous`. |
| `COMMITTED` | No action; clean old staging. |
| `ROLLED_BACK` | No action; clean staging. |

Recovery is deterministic and idempotent; running it twice yields the same state.

### 12.7 Rollback integrity

- The `previous` tree retains its signed manifest. A rollback re-verifies signature and digests
  before activating it.
- An unsigned or digest-mismatched rollback target is refused.
- A rollback that would violate anti-rollback requires the root-signed authorization (§12.4).

### 12.8 Acceptance criteria

| ID | Criterion |
|---|---|
| AC-update-05 | A bundle containing its own trust anchor is rejected (`KF_ERR_UPDATE_SELF_ANCHOR`). |
| AC-update-06 | A manifest signed by an unknown, expired, or revoked `key_id` is rejected. |
| AC-update-07 | Digests are checked only after a valid signature; a forged manifest never triggers hashing. |
| AC-update-08 | Power loss at every journal state recovers to a verified, bootable tree. |
| AC-update-09 | A rollback to an unverified tree is impossible; the N-1 manifest is re-verified. |
| AC-update-10 | A `release_epoch` regression is blocked without a root-signed authorization. |
| AC-update-11 | An update requiring an incompatible `schema_epoch` is refused before download completes. |


---

## 13. Threat Model and Trust Boundaries

### 13.1 Assets

| Asset | Why it matters |
|---|---|
| Vault plaintext and master key | Compromise exposes all stored credentials |
| Provider API keys (BYOK) | Financial and data exposure |
| User files and repositories | Integrity and confidentiality |
| Conversation/memory database | Personal content (`D2`) |
| Device identity and client keys | Impersonation of a paired device |
| Update trust anchor | Supply-chain integrity of the whole system |
| Approval/authorization state | Prevents unauthorized side effects |
| Audit log | Non-repudiation and forensics |

### 13.2 Adversaries

| ID | Adversary | Capability |
|---|---|---|
| A1 | Malicious or buggy third-party plugin | Runs as `T1`, may attempt fs/net/secret access |
| A2 | Compromised MCP server package | Controls its own tool responses; may attempt injection |
| A3 | Network attacker on the LAN | Can MITM, replay, DNS-rebind |
| A4 | Stolen or rooted Android device | Holds device keys; may replay commands |
| A5 | Malicious update or mirror | Can serve arbitrary bundles |
| A6 | Prompt-injection content | Text that tries to steer the agent into abusive tool calls |
| A7 | Local unprivileged user (multi-user host) | Can connect to sockets, read world-readable files |
| A8 | Curious/abusive legitimate user | Tries to bypass consent or approvals |
| A9 | Disk thief | Has the offline vault and database files |

### 13.3 Trust boundaries

| ID | Boundary | Crossing control | Enforcement |
|---|---|---|---|
| TB-1 | CLI ↔ daemon | Unix socket `0600`, peer UID check | `ENFORCED` (Linux) |
| TB-2 | Daemon ↔ plugin/MCP child | Process spawn, scrubbed env, capability grant, isolation level | `ENFORCED` for env/caps; isolation per §9.3 |
| TB-3 | Daemon ↔ Android device | Pairing + SAS, Ed25519 intent signatures, TLS 1.3 mTLS, RFC 9266 `tls-exporter` session proof | `ENFORCED` when mTLS + exporter available; else fail closed for `mutate`/`destructive` |
| TB-4 | Daemon ↔ cloud provider | Egress broker + consent grant | `ENFORCED` architecturally; `BEST_EFFORT` vs in-process bypass |
| TB-5 | Update bundle ↔ running system | Signature + digest + anti-rollback against out-of-band anchor | `ENFORCED` |
| TB-6 | At-rest files ↔ disk thief | AES-256-GCM vault, passphrase KDF, file perms | `ENFORCED` cryptographically; perms `BEST_EFFORT` if disk unencrypted |

### 13.4 Threat table

| ID | Threat | Mitigation | Enforcement | Residual risk |
|---|---|---|---|---|
| TH-01 | Plugin reads files outside its grant | Path-jail, capability gate, `ISO_NAMESPACE` where available | `ENFORCED` lexical; `BEST_EFFORT` symlink/TOCTOU without `openat2` | Native escape on kernels without `openat2` |
| TH-02 | Plugin exfiltrates secrets over network | Scrubbed env, no secret handles, egress only via broker | `ENFORCED` for env/handles; network `BEST_EFFORT` in-process | A plugin that imports `node:net` in-process can attempt egress; strong mode mitigates |
| TH-03 | DNS rebinding to local HTTP MCP server | Origin validation → 403, loopback bind | `ENFORCED` | Misconfigured allowlist |
| TH-04 | LAN MITM / replay of device commands | TLS 1.3 mTLS, pinning, Ed25519 intent signatures, RFC 9266 session proof, sequence + idempotency | `ENFORCED` | Stolen device with valid keys until revoked |
| TH-05 | Offline queue replay after expiry | `expires_at` enforced independently of skew; re-approval required | `ENFORCED` | None if clocks sane; skew handled explicitly |
| TH-06 | Path traversal / symlink escape | Canonical jail, re-check, `openat2` where present | `BEST_EFFORT`/`ENFORCED` per §9.4 | TOCTOU window without `openat2` |
| TH-07 | Oversized/malformed JSON causing crash or smuggling | Size limits, strict schema, unknown-field rejection | `ENFORCED` | None |
| TH-08 | Crash during write corrupts DB | WAL, single writer, atomic UoW, crash-injection tests | `ENFORCED` | Hardware/storage faults outside model |
| TH-09 | `SQLITE_BUSY` under contention | Bounded retry/backoff, typed errors | `ENFORCED` | Caller-visible `KF_ERR_DB_BUSY` under extreme contention |
| TH-10 | Malicious update / rollback attack | Out-of-band anchor, signature+digest, monotonic epoch | `ENFORCED` | Root key compromise (out of band) |
| TH-11 | Secrets leak via logs/child env | Redaction chokepoint, env allowlist, no core dumps | `ENFORCED` | Memory zeroization not guaranteed |
| TH-12 | Cloud over-sharing / consent bypass | Consent grant + fail-closed + most-restrictive-wins | `ENFORCED` policy; `BEST_EFFORT` vs in-process bypass | Adapter that ignores the broker |
| TH-13 | Prompt injection triggers destructive tool | Approval binding to tool+args, short TTL, single use | `ENFORCED` | User approves without reading |
| TH-14 | Resource exhaustion by plugin/model | Bounded queues, rlimits/cgroups where available, timeouts | `ENFORCED` for our queues; `BEST_EFFORT` for child RSS | No hard RSS cap without cgroups |
| TH-15 | Vault brute force | scrypt KDF, high cost params, no oracle on failure | `ENFORCED` | Weak user passphrase |
| TH-16 | Backup theft | Ciphertext only; wrapped MK useless without passphrase | `ENFORCED` cryptographically | Weak passphrase |
| TH-17 | Approval reuse or double-spend | Compare-and-set consume in the authorization UoW; terminal state | `ENFORCED` | None |
| TH-18 | Sequence corruption / silent skip | Atomic persistence, explicit skip audit, regression detection | `ENFORCED` | None |
| TH-19 | Queued intent replayed into a different TLS session | RFC 9266 exporter bound in `SessionProof`; constant-time comparison | `ENFORCED` | None if exporter available; otherwise `mutate`/`destructive` fail closed |
| TH-20 | Queued intent altered in storage to gain authority | Ed25519 signature over all intent fields; `intent_hash` recomputation | `ENFORCED` | None |
| TH-21 | Certificate-only binding mistaken for session binding | `tls-server-end-point` explicitly rejected as binding; policy table | `ENFORCED` | Operator misconfiguration |
| TH-22 | MCP revision confusion (session semantics applied to a stateless revision) | Revision-keyed adapters; `KF_ERR_MCP_REVISION_SEMANTICS` | `ENFORCED` | None |
| TH-23 | Approval double-spend race (two commands, one approval) | Single compare-and-set in the authorization UoW; exactly one row affected | `ENFORCED` | None |
| TH-24 | Approval context drift (swap command/args after approval) | Write-once binding tuple; `SUPERSEDED` on change; full-tuple match at consume | `ENFORCED` | None |
| TH-25 | Unauthorized watermark advancement | Only signed tombstone, signed resync ack, or applied intent; bounded `max_advance` | `ENFORCED` | Device key compromise |
| TH-26 | Nonce replay race | Unique `(device_id, nonce)` plus compare-and-set inside the authorization UoW | `ENFORCED` | None |
| TH-27 | Reuse of one exporter/proof for multiple commands | One authentication per connection; connection bound to one `command_id`; second command rejected | `ENFORCED` | None |
| TH-28 | Header/body divergence (intermediary routes on header, server executes body) | Server validates every mirrored header against the body; `-32020` on mismatch | `ENFORCED` | Misconfigured intermediary that strips validation |
| TH-29 | Database rollback mistaken for external-effect rollback | Execution/outbox model; external effects never inside the UoW (§8.13) | `ENFORCED` | External system with no observability |
| TH-30 | Blind retry of a non-idempotent effect with unknown outcome | `EXEC_UNKNOWN` blocks retry; reconciliation or new approval | `ENFORCED` | None |
| TH-31 | In-flight duplicate causes a second effect | Unique idempotency key; `KF_ERR_DUPLICATE_INFLIGHT`; single outbox row | `ENFORCED` | None |
| TH-32 | Approval/execution state confusion | Separate namespaces; no shared `PENDING`; `EXEC_WAITING_APPROVAL`; transition tables | `ENFORCED` | None |
| TH-33 | Approval consumed without a durable dispatch intent | Approval CAS is in the authorization UoW with execution/outbox rows | `ENFORCED` | None |
| TH-34 | Stale dispatcher commits a second **database** result/state write after losing ownership | Monotonic `lease_epoch` fences DB writes only; stale DB writes rejected | `ENFORCED` (DB writes only) | External effects are **not** fenced by this control; see TH-36 |
| TH-35 | Late approval revives an aborted execution | Timeout aborts execution; late approval is `SUPERSEDED` (`KF_ERR_APPROVAL_LATE`) | `ENFORCED` | None |
| TH-36 | Paused stale worker performs an external effect after losing its lease | Target-enforced `effect_token`/idempotency only where the target supports it; otherwise no auto-retry, `EXEC_UNKNOWN` → `EXEC_RECONCILIATION_REQUIRED` | `TARGET_ENFORCED` targets: `ENFORCED`; `NOT_ENFORCEABLE`: `UNAVAILABLE` (residual, manual reconciliation) | Duplicate external effect cannot be excluded for `NOT_ENFORCEABLE` targets |
| TH-37 | Duplicate outbox delivery causes two attempts | Lease + epoch for DB; one attempt row; no auto-retry for unfenceable targets | `ENFORCED` (DB) | See TH-36 for external residual |
| TH-38 | 60 s wait and 5 min approval TTL conflated, causing premature expiry or stale authorization | Separate timers; explicit supersede policy; no silent approval expiry | `ENFORCED` | None |
| TH-39 | Idempotency reservation left orphaned or double-committed | Reservation state machine (RESERVED/COMMITTED/RELEASED) with unique key | `ENFORCED` | None |
| TH-40 | Notification POST used as a validation bypass | Profile-scoped flag; all mandatory checks always run; classification after envelope | `ENFORCED` | Misconfiguration rejected by config validator |
| TH-41 | Over-broad notification allowlist or wildcard peer | Exact peer/endpoint/method binding; no wildcard; expiry and revocation | `ENFORCED` | None |
| TH-42 | Privileged action smuggled through a notification | Privileged methods forbidden in notification context and refused at config validation | `ENFORCED` | None |
| TH-43 | Header and `_meta` version divergence confuses routing/validation | Exact equality when both present; mismatch `-32020`; unsupported `-32022`; no coercion | `ENFORCED` | None |
| TH-44 | Unaudited notification dispatched after audit-store failure | Admission commit precedes dispatch; commit failure → 503 and no dispatch | `ENFORCED` | None |
| TH-45 | Duplicate notification causes double dispatch | Unique dedup key; 202 with existing admission; no re-dispatch in window | `ENFORCED` | None |
| TH-46 | Audit rows leak sensitive payloads | Body hash and identifiers only; no params/bodies/tokens | `ENFORCED` | None |
| TH-47 | Concurrent identical notifications create two admissions or two dispatches | Atomic admission + partial unique index on active dedup key | `ENFORCED` | None |
| TH-48 | Two recovery workers dispatch the same admission | Claim CAS with token/epoch; one row affected | `ENFORCED` | None |
| TH-49 | Stale recovery lease holder commits or dispatches after losing ownership | Epoch fencing on `DISPATCHED`/completion **plus** a live-lease predicate at the gate (`claim_lease_expires_at > :now + :guard_ms`); stale writes 0 rows; external ambiguity → `UNKNOWN` | `ENFORCED` (DB); residual external (TH-36) | Duplicate external effect possible for non-idempotent handlers |
| TH-50 | Dedup pruning deletes an active key and reopens a race | Prune only `dedup_active=0` beyond retention; unique index remains | `ENFORCED` | None |
| TH-51 | Expired `CLAIMED` row cannot be reclaimed (liveness failure) | Separate reclaim CAS for expired `CLAIMED`; one winner; else `UNKNOWN` | `ENFORCED` | None |
| TH-52 | Unstable idempotency token causes duplicate external effects | Immutable `effect_idempotency_key` persisted before dispatch; `claim_token` never used | `ENFORCED` (DB); target-dependent | Weak target idempotency remains residual |
| TH-53 | Stale external worker duplicates an effect after epoch replacement | DB fencing plus target idempotency key; no exactly-once claim | `ENFORCED` (DB); residual external | Duplicate possible if target ignores the key |
| TH-54 | A worker wakes after its lease expired and passes the dispatch gate before a recovery worker reclaims | Gate requires `claim_lease_expires_at > :now + :guard_ms` with `:now` read inside the locked transaction; zero rows, no handler, worker treats itself as stale | `ENFORCED` (DB) | Guard-bounded read-to-commit window only |
| TH-55 | A retry reuses a `claim_token` and a target deduplicates on it, or the effect key drifts across attempts | Identity rotation: new `claim_token`, `claim_epoch+1`, immutable `effect_idempotency_key`; `claim_token` never used as the effect key | `ENFORCED` (DB); target-dependent | Weak target idempotency remains residual (R-25) |
| TH-56 | A durable gate commit is misreported as a handler invocation or as a completed effect (zero-invocation crash counted as success) | Gate commit authorizes at most one attempt; three counters kept separate; `DISPATCHED` without completion becomes `UNKNOWN` and is reconciled; recovery never requeues `DISPATCHED` | `ENFORCED` (DB + reporting rule) | Zero-invocation outcome remains possible and must be reconciled (R-28) |
| TH-57 | Counter table or telemetry overstates gate commits by counting claims, reclaims, scans, or stale wake-ups as `DISPATCHED` gate commits | Normative counter glossary with per-worker/per-epoch deltas; `invocation_attempts ≤ gate_commits ≤ 1`; two-worker rows split; vectors V128–V134 check each scenario | `ENFORCED` (specification rule) | Reporting implementation still unverified (R-30) |
| TH-58 | An absent database file is treated as sufficient proof of pristine, so vault material, an update/recovery journal, a backup marker, an exported reconciliation file or other durable state outside SQLite is orphaned by `BOOTSTRAP_NEW` | Bootstrap is the conjunction `DB_SIDE_PRISTINE ∧ EXT_CLEAR`; `DB_ABSENT` never bypasses §9.1.5 §3.3; inspection is tri-state and any PRESENT/UNKNOWN fails closed; `BS_COMMIT` re-inspects under the boot lock; vectors V164–V168 | `ENFORCED` (specification rule) | Unobservable concurrent external changes remain the §9.1.5 §8 limitation; implementation unverified |
| TH-59 | SQLite creates a missing canonical database file on read-write open before `BEGIN IMMEDIATE`, turning `DB_ABSENT` into an unattributable zero-byte/partial file and leaving a pending bootstrap INTENT unrecoverable or wrongly adopted | Canonical path is inspected read-only and never opened read-write before commit; `DB_ABSENT` uses INTENT-bound B1/B2/B3 staging with exclusive create, one transaction, WAL checkpoint/clean close and atomic no-replace publish; `DB_BASELINE_EMPTY` uses direct mode on the existing file; S0–S4/P1–P4 recovery; zero-byte/malformed canonical is row 13; vectors V169–V184 | `ENFORCED` (specification rule) | Platform primitives and implementation unverified; unsupported filesystems fail closed |
| TH-60 | A staging DB is adopted without a matching lease or exact identity: B1 exists without B2, B3 is missing, the inode is replaced, the receipt MAC/fields are forged, a receipt exists without a DB, or a foreign empty DB sits at the staging path | B2 is written immediately after B1 and before the DB; B3 binds `dev`/`ino` before SQLite opens it; both are HMAC-SHA256 keyed by the anchor-held `receipt_key`; missing/mismatched receipt, replaced inode, receipt/DB disagreement and foreign empty DB are S4/P3/P4 `QUARANTINE`; vectors V178–V184 | `ENFORCED` (specification rule) | Implementation and filesystem identity semantics unverified; same-OS-user attacker who can write anchor and staging dir is outside the model |
| TH-61 | Publish directory entries are not durable, or CLEAN cleanup misclassifies a matching stale artifact as foreign (or vice versa): crash after rename/link before directory fsync, crash after unlink before source fsync, crash after CLEAN before/during cleanup, or restart with CLEAN and foreign artifacts | Publish fsyncs destination parent and source staging directory before CLEAN; CLEAN carries an authenticated cleanup record; row 6 permits only no artifacts or a matching subset and cleans idempotently; row 7 quarantines foreign/mismatched artifacts; vectors V185–V192 | `ENFORCED` (specification rule) | Directory fsync semantics and crash behaviour unverified; a filesystem that reports false durability is outside the model |

### 13.5 Abuse cases

- **Confused deputy:** the agent is asked to read `~/.ssh` and send it to a "helper" endpoint. Blocked
  by path-jail (fs), `D3` egress prohibition, and consent.
- **Approval laundering:** a broad approval is reused for a different command. Blocked by binding to
  `canonical_args_hash` and single-use consumption.
- **Queue flooding:** thousands of offline commands to exhaust the daemon. Bounded queue depth and
  per-device rate limits reject excess with typed errors.
- **Plugin persistence:** a plugin tries to write a startup hook. Blocked by capability default-deny
  and no auto-load of plugin-provided config.

### 13.6 Residual risk statement

The largest residual risks are (1) in-process code bypassing the egress broker when strong mode is
unavailable, (2) TOCTOU/symlink escapes on kernels without `openat2`, and (3) a user approving a
destructive action without reading it. These are documented, not eliminated, and are tracked as
R-01, R-02, and R-03 in §18.


---

## 14. Test Strategy and Matrix

All tests are **PLANNED** and **NOT RUN**. The matrix defines what a future implementation must run; it does not
claim any test has passed.

### 14.1 Levels and gates

| Level | Purpose | Gate |
|---|---|---|
| Unit | Pure logic, schemas, policy merge, crypto wrappers | Every PR |
| Integration | Multi-process: daemon + DB worker + MCP servers + bridge | Every PR (subset), nightly (full) |
| Security | Adversarial corpus, fuzzing, negative controls | Every PR for changed areas, nightly full |
| Compatibility | Node 24/26, Android API levels, platforms | Release candidate |
| Performance | Reproducible benchmark profile (§15) | Release candidate, report-only |

### 14.2 Unit and integration

| ID | Test | Proves |
|---|---|---|
| T-UNIT-01 | Canonicalization determinism | AC-contracts-02 |
| T-UNIT-02 | Error taxonomy completeness | AC-contracts-03 |
| T-UNIT-03 | Policy merge intersection | AC-daemon-05, AC-consent-03 |
| T-UNIT-04 | Consent evaluation truth table | AC-consent-01/02/04 |
| T-UNIT-05 | Sequence acceptance rules | AC-bridge-07/08/09/10 |
| T-UNIT-06 | Expiry vs skew separation | AC-bridge-02/05/06 |
| T-UNIT-07 | Vault key separation & nonce uniqueness | AC-vault-02/04 |
| T-UNIT-08 | Manifest verification order | AC-update-06/07 |
| T-UNIT-09 | Session-proof canonical bytes and domain separation | AC-bridge-17/18 |
| T-UNIT-10 | Approval transition table and terminal immutability | AC-daemon-06, AC-daemon-07, AC-bridge-33 |
| T-UNIT-11 | Tombstone/resync canonical bytes and domain separation | AC-bridge-26, AC-bridge-27 |
| T-UNIT-12 | Execution transition table and illegal transitions | AC-exec-09, AC-daemon-08 |
| T-UNIT-13 | Duplicate classification (replay/conflict/in-flight) | AC-bridge-41, AC-bridge-42, AC-bridge-43 |
| T-UNIT-14 | Header canonicalization and sentinel encoding | AC-mcp-12, AC-mcp-13 |
| T-UNIT-15 | Execution transition table including `EXEC_WAITING_APPROVAL` | AC-exec-16, AC-exec-22 |
| T-UNIT-16 | Lease epoch monotonicity and fencing predicate | AC-exec-12 |
| T-UNIT-17 | `fence_class` classification and `effect_token` uniqueness | AC-exec-25 |
| T-UNIT-18 | Two-timer model, waiting transitions, reservation states | AC-exec-33, AC-exec-41 |
| T-UNIT-19 | Header applicability model (request/notification/method) | AC-mcp-23, AC-mcp-24 |
| T-INT-01 | Dependency-cycle and layer check | **NON-AC (ARCH)** — §5.1–§5.3 acyclicity obligation |
| T-INT-02 | DB worker request/response + backpressure | AC-db-02 |
| T-INT-03 | UoW atomicity per op index | AC-db-03 |
| T-INT-04 | Graceful shutdown under load | AC-db-07, AC-daemon-04 |
| T-INT-05 | Crash injection at 1000 points | AC-db-05 |
| T-INT-06 | Concurrent external writer no-loss | **NON-AC (ARCH)** — §8.5 no-loss obligation |
| T-INT-07 | Backup + integrity + publish | AC-db-06, AC-memory-04 |
| T-INT-08 | Migration atomicity | AC-memory-03 |
| T-INT-09 | MCP transport separation | AC-mcphost-01 |
| T-INT-10 | MCP limits/timeout/cancel/backpressure | AC-mcphost-04/05, §9.5 |
| T-INT-11 | Update stage/swap/health/rollback | AC-update-08/09 |
| T-INT-12 | Device offline queue replay | AC-bridge-01/06/09 |
| T-INT-13 | Approval consume-once under concurrency | AC-daemon-03, AC-bridge-04 |
| T-INT-14 | Event loop not blocked by DB | AC-db-01 |
| T-INT-15 | Offline queue reconnect with fresh exporter | AC-bridge-15/16 |
| T-INT-16 | Altered queued intent rejected | AC-bridge-18 |
| T-INT-17 | Proof replay into a different TLS session rejected | AC-bridge-17 |
| T-INT-18 | MCP `2026-07-28` stateless flow (no initialize, server/discover) | AC-bridge-24, AC-mcp-07 |
| T-INT-19 | Approval compare-and-set race (10k concurrent) | AC-daemon-06 |
| T-INT-20 | Expired intent → tombstone/resync recovery | AC-bridge-25, AC-bridge-26, AC-bridge-28, AC-bridge-29, AC-bridge-30 |
| T-INT-21 | Concurrent same-nonce proofs | AC-bridge-31 |
| T-INT-22 | Android companion boundary (no heavy work on device) | AC-android-01, AC-android-02, AC-android-03, AC-android-04 |
| T-INT-23 | CLI boundary (no DB/network handles; typed errors) | AC-cli-01, AC-cli-02, AC-cli-03 |
| T-INT-24 | Bridge offline queue, ordering, and pairing fallbacks | AC-bridge-03, AC-bridge-05, AC-bridge-06, AC-bridge-08, AC-bridge-09, AC-bridge-10, AC-bridge-11, AC-bridge-12, AC-bridge-13, AC-bridge-14, AC-bridge-16 |
| T-INT-25 | Update lifecycle and recovery | AC-update-02, AC-update-03, AC-update-04, AC-update-05, AC-update-07, AC-update-09, AC-update-10, AC-update-11 |
| T-INT-26 | Vault lifecycle, rotation, recovery, key loss | AC-vault-01, AC-vault-04, AC-vault-05, AC-vault-06, AC-vault-07, AC-vault-08, AC-vault-10, AC-vault-11 |
| T-INT-27 | Memory/DB schema, pragmas, crash safety | AC-memory-01, AC-memory-02, AC-memory-05, AC-db-04 |
| T-INT-28 | Inference queue bounds and cancellation | AC-inference-01, AC-inference-02, AC-inference-03, AC-inference-04 |
| T-INT-29 | MCP host transport, limits, and revision semantics | AC-mcphost-02, AC-mcphost-03, AC-mcphost-05, AC-mcp-01, AC-mcp-02, AC-mcp-03, AC-mcp-06, AC-mcp-08 |
| T-INT-30 | Bundled MCP servers (fs/git/sqlite-eval/media-srt) | AC-mcpsrv-01, AC-mcpsrv-02, AC-mcpsrv-03, AC-mcpsrv-04 |
| T-INT-31 | Observability redaction and append-only audit | AC-obs-02, AC-obs-03 |
| T-INT-32 | Daemon policy and same-UID IPC boundary | AC-daemon-02 |
| T-INT-33 | Second command on an authenticated connection rejected | AC-bridge-34, AC-bridge-37, AC-bridge-38 |
| T-INT-34 | Reconnect uses a fresh exporter and proof | AC-bridge-35, AC-bridge-36 |
| T-INT-35 | Duplicate replay returns stored result with no consumption | AC-bridge-41, AC-bridge-44 |
| T-INT-36 | In-flight duplicate behaviour | AC-bridge-43 |
| T-INT-37 | Outbox crash windows and lease recovery | AC-exec-02, AC-exec-03, AC-exec-06 |
| T-INT-38 | Reconciliation of unknown outcomes | AC-exec-04, AC-exec-08 |
| T-INT-39 | Authorization UoW commits before any external effect | AC-exec-10, AC-exec-11, AC-exec-15 |
| T-INT-40 | Dispatcher fencing rejects a stale lease holder | AC-exec-12 |
| T-INT-41 | Effect result persisted in a separate transaction | AC-exec-13 |
| T-INT-42 | Waiting-for-approval lifecycle and 60 s bound | AC-exec-16, AC-exec-17, AC-exec-19 |
| T-INT-43 | Timeout and late-approval behaviour | AC-exec-17, AC-exec-18 |
| T-INT-44 | Reconnect resume and cancellation | AC-exec-20, AC-exec-21 |
| T-INT-47 | Crash before dispatch and during dispatch | AC-exec-31 |
| T-INT-48 | Crash after effect before outcome persistence | AC-exec-31, AC-exec-27 |
| T-INT-49 | Stale worker resumes after lease expiry | AC-exec-28, AC-exec-29 |
| T-INT-50 | Duplicate outbox delivery | AC-exec-30 |
| T-INT-51 | Target-enforced duplicate token rejection | AC-exec-26 |
| T-INT-52 | Reconciliation to terminal state | AC-exec-32 |
| T-INT-53 | Timeout versus approval TTL | AC-exec-33, AC-exec-34, AC-exec-35 |
| T-INT-54 | Cancellation versus approval arrival | AC-exec-36, AC-exec-42 |
| T-INT-55 | Duplicate approval decision | AC-exec-39, AC-exec-40 |
| T-INT-56 | Restart/reconnect while waiting | AC-exec-37, AC-exec-38 |
| T-INT-57 | Boot recovery checks all conditions in order | AC-exec-44, AC-exec-45 |
| T-INT-58 | Multiple elapsed deadlines precedence | AC-exec-45 |
| T-INT-59 | Restart versus approval arrival race | AC-exec-47, AC-exec-48 |
| T-INT-60 | Cancellation/duplicate approval no revival | AC-exec-49 |

### 14.3 Security tests

| ID | Test | Proves |
|---|---|---|
| T-SEC-01 | Path traversal + symlink escape corpus | AC-fs-01, TH-06 |
| T-SEC-02 | TOCTOU race injection (with/without `openat2`) | AC-fs-02 |
| T-SEC-03 | Plugin env scrubbing probe | AC-sandbox-02, AC-vault-09 |
| T-SEC-04 | Isolation fail-closed | AC-sandbox-01, AC-iso-01 |
| T-SEC-05 | Redaction corpus (10k secrets) | AC-obs-01 |
| T-SEC-06 | Origin validation / DNS rebinding | AC-mcp-04, TH-03 |
| T-SEC-07 | Oversized/malformed frame fuzz | AC-mcp-05, TH-07 |
| T-SEC-08 | Replay/idempotency flood | AC-bridge-01/09 |
| T-SEC-09 | Consent bypass attempts | AC-consent-02/04/05 |
| T-SEC-10 | Update tamper/self-anchor/rollback | AC-update-01/05/10 |
| T-SEC-11 | Vault tamper & auth failure | AC-vault-03 |
| T-SEC-12 | Same-UID IPC enforcement | AC-daemon-01 |
| T-SEC-13 | Secret absence in audit/logs/metrics | AC-consent-06, AC-obs-01 |
| T-SEC-14 | Malicious plugin corpus (fs/net/proc) | **NON-AC (THREAT)** — TH-01/02/14 |
| T-SEC-15 | Exporter unavailable → mutate/destructive fail closed | AC-bridge-19 |
| T-SEC-16 | Degraded read-only mode boundaries and audit | AC-bridge-20 |
| T-SEC-17 | Expired queued intent requires re-approval | AC-bridge-21 |
| T-SEC-18 | Duplicate idempotency produces one effect | AC-bridge-22 |
| T-SEC-19 | Approval consumed exactly once under concurrency | AC-bridge-23 |
| T-SEC-20 | Certificate-only binding rejected as session binding | AC-bridge-19 (TH-21) |
| T-SEC-21 | Approval context drift rejected | AC-daemon-07, AC-bridge-33 |
| T-SEC-22 | Forged tombstone/resync rejected | AC-bridge-27 |
| T-SEC-23 | Nonce replay after commit rejected | AC-bridge-32 |
| T-SEC-24 | Expired intent does not advance the watermark | AC-bridge-25 |
| T-SEC-25 | Consent fail-closed and scrubbing-is-not-consent | AC-consent-04, AC-consent-05 |
| T-SEC-26 | Contracts validation and unknown-field rejection | AC-contracts-01, AC-contracts-04 |
| T-SEC-27 | Sandbox/isolation negative controls | AC-sandbox-03, AC-sandbox-04, AC-iso-02, AC-iso-03 |
| T-SEC-28 | Exporter/proof reuse across commands rejected | AC-bridge-34, AC-bridge-35, AC-bridge-39 |
| T-SEC-29 | Header missing/malformed/duplicated/mismatched | AC-mcp-09, AC-mcp-10, AC-mcp-11, AC-mcp-13, AC-mcp-14, AC-mcp-29 |
| T-SEC-30 | Header sentinel encoding round-trip | AC-mcp-12 |
| T-SEC-31 | Cross-revision header mixing rejected | AC-mcp-15, AC-mcp-16 |
| T-SEC-32 | External effect not undone by DB rollback | AC-exec-01, AC-exec-07, AC-exec-11 |
| T-SEC-33 | Blind retry of uncertain non-idempotent effect prevented | AC-exec-05 |
| T-SEC-34 | Approval/execution state separation | AC-daemon-08, AC-daemon-09 |
| T-SEC-40 | Header missing/extra/duplicate negatives | AC-mcp-09, AC-mcp-13, AC-mcp-18 |
| T-SEC-41 | `Mcp-Param` null/absent handling | AC-mcp-17 |
| T-SEC-42 | Encoding matrix: non-ASCII, control, whitespace, sentinel | AC-mcp-19 |
| T-SEC-43 | Decode-before-compare mismatch | AC-mcp-20 |
| T-SEC-44 | Integer numeric comparison | AC-mcp-21 |
| T-SEC-35 | Approval not consumed by effect or result transaction | AC-exec-15 |
| T-SEC-36 | Stale lease epoch writes rejected | AC-exec-12 |
| T-SEC-37 | Operator recovery authorization and audit | AC-exec-14 |
| T-SEC-38 | No execution state named `PENDING`; namespaces never compared | AC-exec-23, AC-exec-16 |
| T-SEC-45 | No claim that DB lease fences external targets | AC-exec-24, AC-exec-43 |
| T-SEC-46 | `NOT_ENFORCEABLE` no-auto-retry policy | AC-exec-27, AC-exec-28 |
| T-SEC-47 | No nonce/sequence/approval consumption before authorization | AC-exec-41 |
| T-SEC-53 | No approval consumption after expiry or terminalization | AC-exec-46 |
| T-SEC-48 | Request versus notification header scope | AC-mcp-23, AC-mcp-24, AC-mcp-25 |
| T-SEC-49 | Invalid `x-mcp-header` tool exclusion | AC-mcp-26 |
| T-SEC-50 | Malformed sentinel and encoding vectors | AC-mcp-28, AC-mcp-29 |
| T-SEC-51 | Simultaneous-failure precedence | AC-mcp-27, AC-mcp-30 |
| T-SEC-52 | Unsupported version + missing method and other multi-failure vectors | AC-mcp-33, AC-mcp-30 |
| T-SEC-54 | Notification POST version local policy | AC-mcp-23, AC-mcp-31 |
| T-SEC-55 | Unversioned-notification interop flag | AC-mcp-32 |
| T-SEC-56 | Three-layer separation and normative/local wording | AC-mcp-34, AC-mcp-35 |
| T-SEC-57 | Flag scope: peer/endpoint/profile only | AC-mcp-36, AC-mcp-37 |
| T-SEC-58 | Version states (absent/supported/unsupported/malformed/duplicate/conflicting) | AC-mcp-38, AC-mcp-40 |
| T-SEC-59 | Request-with-id is never exempt | AC-mcp-39 |
| T-SEC-60 | Profile validation, expiry, revocation | AC-mcp-41 |
| T-SEC-61 | Pipeline order and no-skip classification | AC-mcp-42 |
| T-SEC-62 | Notification envelope constraints | AC-mcp-43 |
| T-SEC-63 | Privileged methods forbidden | AC-mcp-44 |
| T-SEC-64 | Status codes and no internal leakage | AC-mcp-45 |
| T-SEC-65 | Audit fields | AC-mcp-46 |
| T-SEC-66 | Vectors V23–V47 | AC-mcp-47 |
| T-SEC-67 | Header/`_meta` version matrix | AC-mcp-48, AC-mcp-49 |
| T-SEC-68 | Absent header with `_meta` variants | AC-mcp-50 |
| T-SEC-69 | Header present with `_meta` variants and mismatch | AC-mcp-51, AC-mcp-53 |
| T-SEC-70 | Malformed/duplicate/conflicting version headers | AC-mcp-52 |
| T-INT-61 | Admission committed before dispatch | AC-mcp-55, AC-mcp-57, AC-mcp-73 |
| T-INT-62 | Admission audit failure → 503, no dispatch | AC-mcp-56 |
| T-INT-63 | Crash recovery after admission / during dispatch | AC-mcp-58, AC-mcp-59 |
| T-INT-64 | Handler failure recording | AC-mcp-60 |
| T-INT-65 | Duplicate dedup behavior | AC-mcp-61 |
| T-SEC-71 | Audit content has no secrets/raw payload | AC-mcp-62 |
| T-SEC-72 | Vectors V48–V70 | AC-mcp-54, AC-mcp-64 |
| T-SEC-73 | Admission retention and fields | AC-mcp-63 |
| T-INT-66 | Two concurrent identical notifications | AC-mcp-65, AC-mcp-66, AC-mcp-68, AC-mcp-77 |
| T-INT-67 | Two concurrent different notifications | AC-mcp-67, AC-mcp-77 |
| T-INT-68 | Duplicate during admission transaction | AC-mcp-65, AC-mcp-68 |
| T-INT-69 | Dedup expiry boundary and pruning | AC-mcp-67, AC-mcp-70 |
| T-INT-70 | Concurrent boot recovery workers | AC-mcp-71 |
| T-INT-71 | Crash after claim before `DISPATCHED` | AC-mcp-72, AC-mcp-73, AC-mcp-74 |
| T-INT-72 | Crash after `DISPATCHED` before handler | AC-mcp-74, AC-mcp-76 |
| T-INT-73 | Crash during handler | AC-mcp-74, AC-mcp-76 |
| T-INT-74 | Handler success but completion commit fails | AC-mcp-72, AC-mcp-74 |
| T-INT-75 | Stale lease/fencing rejection | AC-mcp-72 |
| T-SEC-74 | Idempotent versus non-idempotent recovery | AC-mcp-75 |
| T-INT-76 | SQLite busy and admission commit failure | AC-mcp-69 |
| T-SEC-75 | Vectors V83–V96 | AC-mcp-77 |
| T-INT-77 | Reclaim expired claim / reject unexpired claim | AC-mcp-78, AC-mcp-79, AC-mcp-91 |
| T-INT-78 | Concurrent recovery workers | AC-mcp-80 |
| T-INT-79 | Stale dispatch CAS rejected | AC-mcp-81 |
| T-INT-80 | Stable effect key across retries | AC-mcp-78, AC-mcp-82, AC-mcp-91 |
| T-SEC-76 | Target idempotency support policy | AC-mcp-83, AC-mcp-84 |
| T-INT-81 | DISPATCHED crash never auto-retried | AC-mcp-85 |
| T-INT-82 | Completion commit failure | AC-mcp-86 |
| T-INT-83 | SQLite busy / commit failure | AC-mcp-87, AC-mcp-88 |
| T-INT-84 | Lease renewal ownership | AC-mcp-89 |
| T-INT-85 | Terminal immutability | AC-mcp-90 |
| T-SEC-77 | Vectors V97–V110 | AC-mcp-91 |
| T-INT-86 | Recovery startup algorithm | AC-mcp-92, AC-mcp-104 |
| T-INT-87 | Expired-lease dispatch gate rejection (zero rows, no handler) | AC-mcp-93, AC-mcp-95 |
| T-INT-88 | Stale worker versus recovery reclaim race and gate/reclaim exclusivity | AC-mcp-96 |
| T-INT-89 | Single `:now`, lease expiry while waiting for the write lock, guard bound | AC-mcp-94, AC-mcp-97, AC-mcp-103 |
| T-INT-90 | Renewal after expiry and stale-owner renewal rejected | AC-mcp-98, AC-mcp-99 |
| T-INT-91 | Renewal after `DISPATCHED` and no retry after dispatch | AC-mcp-99, AC-mcp-100 |
| T-INT-92 | Retry identity rotation with stable effect key (corrected V93/V101) | AC-mcp-101 |
| T-SEC-78 | Vectors V111–V120 plus corrected V93/V101 | AC-mcp-102 |
| T-INT-93 | Outbox effect-start gate requires a live lease | AC-exec-50 |
| T-INT-94 | Normal path: after a successful gate commit, the worker begins one handler invocation attempt | AC-mcp-105, AC-mcp-106 — normal path only (no crash) |
| T-INT-95 | Crash after gate commit before the call: zero attempts, `UNKNOWN`, no retry | AC-mcp-107 |
| T-INT-96 | Crash during handler and failed completion commit: one attempt, `UNKNOWN` | AC-mcp-108 |
| T-INT-97 | Restart/recovery finds `DISPATCHED`: no re-invocation | AC-mcp-110 |
| T-INT-98 | Repeated and concurrent recovery scans on `DISPATCHED`: no second invocation | AC-mcp-106, AC-mcp-110 |
| T-SEC-79 | Invocation counting model, stated limitation, and vectors V121–V127 | AC-mcp-109, AC-mcp-111, AC-mcp-112 |
| T-INT-99 | Counter deltas per worker and epoch across scenarios A–G | AC-mcp-113 |
| T-INT-100 | Old versus replacement worker rows are never merged; a reclaim is not a gate commit | AC-mcp-114 |
| T-INT-101 | Startup invalidation precedes every claim and gate CAS | AC-mcp-115 |
| T-INT-102 | Startup rebaseline atomicity and audit; V136 non-detection limit | AC-mcp-116 |
| T-INT-103 | Restore quarantine blocks claim, dispatch, admission and completion (V137) | AC-mcp-117 |
| T-INT-104 | Continuity-fence failure modes and no silent resume (V139) | AC-mcp-118 |
| T-INT-105 | Reconciliation outcomes, release gating, and ambiguous-evidence hold (V138, V140) | AC-mcp-119 |
| T-INT-106 | Anchor contract and quarantine rows: absent+`DB_SIDE_PRISTINE`+`EXT_CLEAR` (all inventory stores empty and all §9.1.5 §3.3 locations ABSENT) vs absent+non-pristine, unreadable/corrupt, mismatched, no auto-create (V139, V141, V142, V145, V156, V159, V164) | AC-mcp-118 |
| T-INT-107 | H2 ledger completeness, tombstones, and untrusted-peer hold (V144) | AC-mcp-120 |
| T-INT-108 | Normal boot branches: PRE_DB_COMMIT, POST_DB_COMMIT, BOOT_FRESH, wrong run id/counter, malformed INTENT (V146, V151, V152, V153) | AC-mcp-121 |
| T-INT-112 | Bootstrap protocol: two-part pristine eligibility (§9.1.5 §3.2 **and** §9.1.5 §3.3), single identity, crash before/after the commit, absent anchor after init (V155–V158, V164) | AC-mcp-125 |
| T-INT-113 | Pristine inventory completeness under §9.1.5 §3.2 and §9.1.5 §3.3: PENDING/AMBIGUOUS ledger rows, peer seq/checkpoint, tombstones, other durable records, and out-of-database state (V159–V163) | AC-mcp-118, AC-mcp-125 |
| T-INT-114 | Absent database file with no external state: `DB_ABSENT` alone is not eligible; `DB_SIDE_PRISTINE` **and** `EXT_CLEAR` are both required, and the `BS_COMMIT` re-inspection runs under the boot lock (V164) | AC-mcp-118, AC-mcp-121, AC-mcp-125 |
| T-INT-115 | Absent database file with external state: vault material, update/recovery journal, backup marker/exported reconciliation, or unknown/unreadable location ⇒ `QUARANTINE`, never bootstrap (V165–V168) | AC-mcp-118, AC-mcp-125 |
| T-INT-116 | SQLite file-creation staging protocol: INTENT before file creation; exclusive B1/B2/staging DB create; SQLite opens only the existing staging file; one bootstrap transaction; WAL checkpoint/clean close; atomic no-replace publish; crash windows S0–S4/P1–P3 (V169–V173) | AC-mcp-121, AC-mcp-125, AC-mcp-126 |
| T-INT-117 | Adoption refusal: pre-existing unrelated zero-byte DB, malformed/partial DB, canonical 0-byte under INTENT, symlink/path substitution, foreign staging artifact, unsupported exclusive/no-replace/fsync primitive ⇒ `QUARANTINE`/`BOOTSTRAP_UNAVAILABLE`, never adopt or overwrite (V174–V176) | AC-mcp-118, AC-mcp-126 |
| T-INT-118 | Concurrent boot while bootstrap INTENT is pending: one winner, second exits with no state change, no second identity and no duplicate publish (V177) | AC-mcp-121, AC-mcp-126 |
| T-INT-119 | Staging receipt identity: B2 lease before DB; B3 `dev`/`ino` before SQLite; missing lease with existing B1/DB, crash before B3, replaced inode, receipt MAC/field/path mismatch, receipt without DB, DB without receipt, foreign empty DB, canonical inode ≠ B3 and publish inode mismatch all quarantine; no unkeyed checksum ownership claim (V178–V184) | AC-mcp-126, AC-mcp-127 |
| T-INT-120 | Publish directory durability and CLEAN cleanup recovery: renameat2/link fsync both source and destination directories before CLEAN; crash after rename before fsync, link before unlink, unlink before source fsync, destination fsync before source fsync, CLEAN before cleanup, partial cleanup, CLEAN+matching stale artifacts and CLEAN+foreign artifacts (V185–V192) | AC-mcp-126, AC-mcp-128 |
| T-INT-111 | Concurrent boot exclusion and idempotent repeated retry of a pending INTENT (V154) | AC-mcp-121 |
| T-INT-109 | Outbound intent ordering and ambiguous-send resolution (V148) | AC-mcp-122 |
| T-INT-110 | Mandatory event identity and completeness threat model (V149, V150) | AC-mcp-123, AC-mcp-124 |
| T-SEC-80 | Vectors V128–V134 and the counter invariants | AC-mcp-113, AC-mcp-114 |

### 14.4 Compatibility tests

| ID | Dimension | Matrix |
|---|---|---|
| T-COMPAT-01 | Node runtime | 24.15.0 (floor), 24.24.0 (pinned), 26.15.1 (conditional) — **NON-AC (COMPAT)** §3.1, D-01/D-02 |
| T-COMPAT-02 | `node:sqlite` behavior | pragmas, backup, error codes on each runtime — **NON-AC (COMPAT)** §3.2, COR-11/R-04 |
| T-COMPAT-03 | OS | Linux x86_64, Linux ARM64, Termux, Windows/macOS (planned) — **NON-AC (COMPAT)** §3.3, R-07/R-13 |
| T-COMPAT-04 | Android API levels | `minSdk` → `targetSdk`, hardware/software keys — **NON-AC (COMPAT)** §10.4.4, TBD-01/TBD-02 |
| T-COMPAT-05 | TLS/Ed25519 client cert | supported/unsupported cells (§10.4.4) — **NON-AC (COMPAT)** §10.4.4, COR-04 |
| T-COMPAT-06 | MCP revisions | `2026-07-28`, `2025-11-25`, `2025-06-18` servers; revision-keyed headers and lifecycle — **NON-AC (COMPAT)** §9.1, D-13/R-11 |
| T-COMPAT-07 | MCP session semantics per revision | `2026-07-28` stateless (no session) vs `2025-11-25`/`2025-06-18` session mechanisms — **NON-AC (COMPAT)** §9.1, TBD-13 |
| T-COMPAT-08 | Android RFC 9266 exporter availability | AC-bridge-40; per API level and device; fail-closed path verified |
| T-COMPAT-09 | MCP header contract per revision | `2026-07-28` (`Mcp-Method`, `Mcp-Name`, sentinel) vs older revisions — **NON-AC (COMPAT)** §9.1, D-13 |
| T-COMPAT-10 | Node exporter on the pinned runtime | AC-bridge-40; 24.24.0, not only the probe host |
| T-COMPAT-11 | Header rules per revision (no new rules on older revisions) | AC-mcp-15, AC-mcp-16, AC-mcp-22 |
| T-COMPAT-12 | Header vectors V1–V20 across revisions | AC-mcp-30 |

**Node 26 rule.** Node 26 is promoted from conditional to supported only when T-COMPAT-01/02 pass
fully and the PM signs D-01. Until then, running on Node 26 is unsupported.

### 14.5 Performance tests

| ID | Test | Output |
|---|---|---|
| T-PERF-01 | Idle RSS/PSS, 10 min, 5 s sampling | p50/p95/max — **NON-AC (PERF)** §15.1–§15.5, D-12 |
| T-PERF-02 | Load profile, 30 min | p50/p95/p99 RSS, CPU, DB latency — **NON-AC (PERF)** §15.1–§15.5, D-12 |
| T-PERF-03 | DB queue latency under saturation | p50/p95/p99, overflow behavior — **NON-AC (PERF)** §15.1–§15.5, D-12 |
| T-PERF-04 | Backup duration vs DB size | seconds/GB — **NON-AC (PERF)** §15.1–§15.5, D-12 |
| T-PERF-05 | Cold vs warm start | time to ready — **NON-AC (PERF)** §15.1–§15.5, D-12 |

### 14.6 Fixtures

- `fixtures/db`: WAL snapshots, corrupted files, crash-injection seeds.
- `fixtures/updates`: valid signed manifests, tampered artifacts, self-anchor bundles, rollback manifests.
- `fixtures/plugins`: malicious corpus (fs escape, net egress, fork bomb, memory hog).
- `fixtures/secrets`: synthetic keys/tokens for redaction testing.

### 14.7 Release gates

A release candidate is blocked if any of the following fail: T-INT-01/03/05/06/15/17/19/20/21,
T-SEC-01/03/05/09/10/15/17/21/22/23/24, T-COMPAT-01/04/05/07, and the performance report is missing.
The §14.9 non-AC obligations are release evidence as well: a missing evidence row blocks the
candidate exactly like a failing test.

### 14.8 Acceptance-coverage rule

Every `AC-*` criterion MUST be referenced by at least one `T-*` test. CI MUST fail if a new
acceptance criterion has no test mapping. Coverage is reported as `mapped AC / total AC`; a value
below 100% blocks the release candidate.

**Two coverage classes (C9.2).** Every defined `T-*` test belongs to exactly one class, and both are
reported separately. "All tests map to ACs" is **not** claimed.

| Class | Definition | Count at v1.4.3 | Reported as |
|---|---|---|---|
| **AC-linked** | The `Proves` cell names at least one valid `AC-*` criterion | **244** | `AC-linked tests / total tests`, plus the AC mapping in the traceability document |
| **NON-AC verification** | No `AC-*` expresses the obligation; the test verifies an architecture/integration invariant, a threat/risk control, a compatibility cell, or a performance measurement | **16** | §14.9 table with source section, threat/risk/decision, verification method, and expected evidence |

Total defined tests: **260** = 244 AC-linked + 16 non-AC. A test must appear in
exactly one class: not both, not neither. Reclassifying a test requires updating §14.9 and the
traceability document in the same revision. NON-AC tests are marked `**NON-AC (<CLASS>)**` in the
definition tables. This is a rule for the **planned** suite: no test has been executed, and no
implementation exists.

### 14.9 Non-AC verification obligations

These tests verify obligations that no acceptance criterion expresses. They are **not** evidence that
an AC is satisfied, and they are not counted as AC-linked coverage. Classes: `ARCH`
(architecture/integration invariant), `THREAT` (threat/risk control), `COMPAT` (compatibility cell),
`PERF` (performance measurement, §15 report-only).

| Test | Class | Source section | Threat / risk / decision | Verification method | Expected evidence |
|---|---|---|---|---|---|
| `T-INT-01` | ARCH | §5.1–§5.3 | Layering rule; INV-10 boundary | Static import-graph analysis of the planned tree; every edge checked against §5.2 | Import-graph report: 0 cycles, 0 forbidden edges, per-package adjacency list |
| `T-INT-06` | ARCH | §8.5 | COR-05 no-loss obligation | Two-writer contention harness with an external writer; committed-UoW counter before/after | Run log: 0 lost committed UoWs, busy-retry histogram, terminal-error count |
| `T-SEC-14` | THREAT | §7.6, §9.2–§9.3 | TH-01/TH-02/TH-14; R-07 | Malicious plugin corpus (fs escape, egress, fork bomb, RSS hog) at each isolation level | Per-case expected control, observed enforcement label, no daemon crash |
| `T-COMPAT-01` | COMPAT | §3.1 | D-01, D-02; R-04 | Matrix run on 24.15.0 / 24.24.0 / 26.15.1 | Per-cell pass/fail with runtime and kernel versions |
| `T-COMPAT-02` | COMPAT | §3.2 | COR-11; R-04 | `node:sqlite` pragma, backup, and error-code probes per runtime | Per-cell pragma dump, backup result, typed error codes |
| `T-COMPAT-03` | COMPAT | §3.3 | R-07, R-13 | Install/run on Linux x86_64, Linux ARM64, Termux, Windows/macOS (planned) | Platform capability report; unsupported cells marked and fail-closed behaviour shown |
| `T-COMPAT-04` | COMPAT | §10.4.4 | TBD-01, TBD-02 | Device matrix from `minSdk` to `targetSdk`, hardware and software keys | Matrix table: API level, keystore type, result |
| `T-COMPAT-05` | COMPAT | §10.4.4 | COR-04 | TLS/Ed25519 client-certificate cells per platform | Supported/unsupported cell matrix with failure modes |
| `T-COMPAT-06` | COMPAT | §9.1 | D-13; R-11 | Server matrix: `2026-07-28`, `2025-11-25`, `2025-06-18` | Negotiation and lifecycle transcript per server |
| `T-COMPAT-07` | COMPAT | §9.1 | TBD-13 | Session versus stateless semantics per revision | Transcript: session behaviour on older revisions, stateless behaviour on `2026-07-28` |
| `T-COMPAT-09` | COMPAT | §9.1 | D-13 | Header contract per revision (`Mcp-Method`, `Mcp-Name`, sentinel) | Per-revision header matrix with accepted/rejected cases |
| `T-PERF-01` | PERF | §15.1–§15.3 | D-12; R-08 | 10 min idle, 5 s sampling | p50/p95/max RSS/PSS report; no universal target claimed |
| `T-PERF-02` | PERF | §15.1–§15.3 | D-12; R-08 | 30 min load profile | p50/p95/p99 RSS, CPU, DB latency report |
| `T-PERF-03` | PERF | §8.5, §15.3 | D-12 | Queue saturation ramp | Latency percentiles and overflow behaviour |
| `T-PERF-04` | PERF | §8.9, §15.3 | D-12 | Backup duration versus DB-size sweep | seconds/GB table |
| `T-PERF-05` | PERF | §15.3 | D-12 | Cold versus warm start timing | Time-to-ready distribution |

---

### 14.10 Test-classification checker contract (R-29 / TBD-35 — PROPOSED, PM decision §23.3)

**Status.** Proposed. No CI job exists, no checker has been written, and none has run. No AC, test or
`KF_ERR_*` code is added by this subsection.

**Source of truth.** The specification tables in §14.2–§14.5 and §14.9 remain normative. A derived manifest
(`kf.test_classification/v1`, JSON) is a build artifact; the checker fails when the manifest and the spec
disagree.

**Manifest** (`kf.test_classification/v1`): fields `schema`, `revision`, `generated_at`, and `tests[]` where
each entry has `id`, `class` (`AC_LINKED` or `NON_AC`), `non_ac_class` (`ARCH`/`THREAT`/`COMPAT`/`PERF`, else
`null`), `proves` (array of `AC-*` ids; empty only for `NON_AC`), `source_section`, `evidence` (for `NON_AC`:
source, threat/risk/decision, method, expected evidence), and `ac_list` (the ACs that name this test).

| Code | Condition | Severity |
|---|---|---|
| `KF_CHK_DUPLICATE` | A test ID is defined twice | fatal |
| `KF_CHK_UNDEFINED` | A `T-*` reference has no definition | fatal |
| `KF_CHK_ORPHAN` | A defined test is never referenced | fatal |
| `KF_CHK_BOTH` | A test is classified AC-linked and NON-AC | fatal |
| `KF_CHK_NEITHER` | A test is in no class | fatal |
| `KF_CHK_AC_UNMAPPED` | An `AC-*` has no AC-linked test | fatal |
| `KF_CHK_AC_UNDEFINED` | An `AC-*` reference has no definition | fatal |
| `KF_CHK_DUP_AC_ROW` | An `AC-*` row is defined twice | fatal |
| `KF_CHK_NONAC_EVIDENCE` | A NON-AC row is missing source, method, or expected evidence | fatal |
| `KF_CHK_NONAC_CLASS` | A NON-AC row uses an unknown class token | fatal |
| `KF_CHK_MANIFEST_DRIFT` | Manifest extraction differs from the spec tables | fatal |

`KF_CHK_*` identifiers are **checker codes**, not runtime error classes; they are deliberately not
`KF_ERR_*` and do not extend the §20 taxonomy.

**Determinism.** UTF-8 input, LF normalization, no wall-clock input, sorted JSON output, no network access,
exit `0` = clean, `1` = findings, `2` = tool error.

**Fixtures (specification only).**

| Fixture | Input | Expected |
|---|---|---|
| `FX-COV-01` | Duplicate definition of one `T-*` | `KF_CHK_DUPLICATE` |
| `FX-COV-02` | Reference to a `T-*` that is not defined | `KF_CHK_UNDEFINED` |
| `FX-COV-03` | Definition never referenced | `KF_CHK_ORPHAN` |
| `FX-COV-04` | One test in both classes | `KF_CHK_BOTH` |
| `FX-COV-05` | One test in neither class | `KF_CHK_NEITHER` |
| `FX-COV-06` | NON-AC row without evidence | `KF_CHK_NONAC_EVIDENCE` |
| `FX-COV-07` | Current tree | no findings, exit `0` |

**Checker acceptance cases (specification of expected behaviour only; not executable tests in this revision).**

| Case | Statement |
|---|---|
| `CHK-01` | Two definitions of the same ID produce exactly one `KF_CHK_DUPLICATE` and exit `1`. |
| `CHK-02` | A dangling `T-*` reference produces `KF_CHK_UNDEFINED` naming the reference line. |
| `CHK-03` | An unreferenced definition produces `KF_CHK_ORPHAN`. |
| `CHK-04` | A dual-class test produces `KF_CHK_BOTH` and not `KF_CHK_NEITHER`. |
| `CHK-05` | A test with no class produces `KF_CHK_NEITHER` and not `KF_CHK_BOTH`. |
| `CHK-06` | A NON-AC row missing expected evidence produces `KF_CHK_NONAC_EVIDENCE`. |
| `CHK-07` | An AC with no AC-linked test produces `KF_CHK_AC_UNMAPPED`. |
| `CHK-08` | Manifest/spec divergence produces `KF_CHK_MANIFEST_DRIFT` even when the spec alone is clean. |
| `CHK-09` | Output is byte-identical across two runs on the same input. |
| `CHK-10` | Clean input exits `0` with an empty findings array. |

**Not claimed.** That CI runs, that a manifest exists, or that TBD-35 is resolved.

---

## 15. Performance Baseline (Reproducible, Report-Only)

This section replaces any universal memory guarantee (e.g., "<100 MB RSS"). No such universal claim
is made. Memory depends on device, runtime, model size, and workload.

### 15.1 Benchmark profile (ARM64 Termux, low RAM)

| Parameter | Value |
|---|---|
| Device class | ARM64 Android phone/tablet, **4 GB RAM** reference profile (exact model recorded per run) |
| OS | Android with Termux; kernel version recorded |
| Runtime | Node 24.24.0 (pinned); Node 26 run separately when conditional testing is enabled |
| Storage | eMMC/UFS; free space ≥ 2 GB |
| Locale/timezone | Recorded; irrelevant to memory but recorded for reproducibility |
| Build | Same commit hash; `--max-old-space-size` recorded (heap only, not RSS) |

### 15.2 Measurement protocol

| Phase | Duration | Sampling | Metrics |
|---|---|---|---|
| Cold start | Until ready | 100 ms | Time to ready, peak RSS |
| Idle | **10 min** | **5 s** | RSS/PSS, CPU %, event-loop delay, open FDs |
| Load | **30 min** | **5 s** | RSS/PSS, CPU %, DB latency p50/p95/p99, queue depths, WAL size |
| Shutdown | Until exit | 100 ms | Time to exit, final WAL checkpoint |

- On Android, report **PSS** (proportional set size) alongside RSS; RSS overstates shared pages.
- Each phase runs **3 times**; report the median and the spread.
- Load profile is fixed: e.g., 1 chat turn per 30 s with 2 tool calls, plus 1 DB write per turn.
- The same script and fixture set are used across runs; the script version is recorded.

### 15.3 Report-only baseline

The benchmark produces a report with measured values. It is **report-only** at v1.4.3: there are no
hard pass/fail thresholds yet, because no measurements exist. Tentative, non-binding targets for
the 4 GB Termux profile (to be ratified after the first three runs, D-12):

| Metric | Tentative target (report-only) |
|---|---|
| Idle RSS (daemon, no model loaded) | ≤ 120 MB |
| Idle PSS (Android) | ≤ 90 MB |
| Peak RSS during 30-min load | ≤ 300 MB |
| DB latency p95 (single-row UoW) | ≤ 20 ms |
| Event-loop delay p99 | ≤ 50 ms |
| Time to ready (cold) | ≤ 5 s |

These are **targets to observe**, not guarantees. Exceeding a target produces a report entry and a
discussion, not an automatic failure.

### 15.4 Reproducibility requirement

Two runs on the same device, same commit, same runtime must agree within **±10%** on median RSS and
DB p95 latency; otherwise the harness or environment is considered unstable and the run is invalid.

### 15.5 Explicit non-claims

- No universal RSS ceiling is promised on any platform.
- `--max-old-space-size` bounds V8 old-space only; it does not bound total RSS.
- Model memory (llama.cpp/Ollama) is external to the daemon and reported separately.
- Termux/Android memory accounting differs from desktop Linux; PSS is reported to avoid misleading
  comparisons.


---

### 15.6 Lease-guard measurement protocol (R-26 / TBD-32 — PROPOSED, PM decision §23.1)

**Status.** Protocol only. No run has been executed, no percentile or maximum is measured, and no numeric
guard value is validated. TBD-32 stays OPEN.

**Timeline and sampling points (authoritative).**

| Point | Meaning |
|---|---|
| `S0` | `BEGIN IMMEDIATE` issued |
| `L` | Write lock acquired (this transaction is now the single writer) |
| `S` | `:now := kf_now_ms()` sampled — **only after `L`**, once per transaction, immediately before the CAS |
| `C` | Gate CAS statement complete; `sqlite3_changes()` known |
| `P` | `COMMIT` returned durably (`synchronous=FULL`) |

| Interval | Symbol | Inside the guarded interval? |
|---|---|---|
| Lock wait | `t_wait = L − S0` | **No.** `:now` is sampled after `L`, so a long wait is already visible as reduced remaining lease at `S`; the CAS decides there and fails with 0 rows if the lease is gone. Safe by construction. |
| Decision | `t_decision = C − S` | Yes |
| Commit | `t_commit = P − C` | Yes |
| **Guarded interval** | **`t_guard = P − S`** | **Yes — the only interval the guard bounds** |

**Why `P − S` and not `S0 → P`.** The CAS reads `:now` at `S` and the predicate is
`claim_lease_expires_at > :now + guard`. The durable record is written at `P`. Therefore:

- The predicate is correct at `S` by definition.
- The interval that can invalidate it is exactly `P − S`.
- `t_guard ≤ guard` ⇒ a lease accepted at `S` is still unexpired at `P`.
- `t_guard > guard` ⇒ an expired lease can be recorded as `DISPATCHED`; this is the R-26 defect.
- Adding `t_wait` to the guard would over-state the requirement: lock wait cannot make an accepted lease
  expired at `S`, because the sample happens after the wait.

**Sampling and clock rules.** `:now` is the DB worker wall clock in integer epoch milliseconds, sampled
once at `S` and bound literally to the CAS. `t_decision` and `t_commit` are measured with the monotonic
clock (`process.hrtime.bigint()`); wall-clock subtraction is never used for durations, and the monotonic
clock is never compared with a persisted wall-clock lease value (it is per-process and resets across
restarts). Clock-regression rule: if `Δwall < 0` while `Δmonotonic > 0` between consecutive samples, the
run is invalid and the platform profile is discarded. Regression is a **safety hazard, not a safe
direction**: a smaller `:now` makes a fixed `claim_lease_expires_at` appear **later**, so a lease can look
live longer than intended. Gate behaviour therefore fails closed globally per §9.1.1 rule 8 until
`:now ≥ now_high_water` and the clock is stable; high-water persistence, restore behaviour and recovery
authority are §9.1.4 / §23.6. A run that observes any regression must not be used to justify a guard value.

**Boundaries.** Live iff `claim_lease_expires_at > :now + claim_lease_guard_ms`; expired iff `<=`.
Equality fails closed. `0 ≤ claim_lease_guard_ms ≤ lease_ms/4`; out-of-range configuration is rejected
(`KF_ERR_MCP_CONFIG`) with no silent clamp.

**Measurement matrix.** The measured metric is **`t_guard`** — never `t_wait`, never `S0 → P`.

| Item | Requirement |
|---|---|
| Nominal sample | ≥ 10,000 successful gate commits per platform |
| Contended sample | ≥ 1,000 runs with `busy_timeout` saturation, a competing writer, and an injected 1 s IO delay |
| Statistics | n, p50, p90, p99, p99.9, **max**, busy-retry count per transaction, reclaim rate |
| Targets (baseline) | Linux x86_64 ext4; Linux ARM64 Termux profile; Windows/macOS planned |
| Runtime/profile | Node pinned 24.24.0; SQLite WAL, `synchronous=FULL`, `busy_timeout=5000` |

**Selection rule (candidate, not applied).** `guard_ms ≥ ceil(p99.9(t_guard)) + margin` **and**
`guard_ms ≥ max(t_guard)` from the same run set, with `margin = 3×MAD`. If `max(t_guard)` exceeds
`lease_ms/4`, the platform profile is rejected and dispatch on that profile fails closed. Where no profile
exists, the static fallback `lease_ms/8` applies and `doctor` reports `UNVERIFIED`.

**Evidence unavailable.** With no accepted profile the static candidate remains **unvalidated**, no
production value is selected, and TBD-32 stays OPEN. The PM decision is §23.1.

**Not claimed.** No benchmark, percentile, maximum, reclaim rate, or platform profile in this document is
measured.

---

## 16. Milestones (M0 Onward)

All milestones are **PLANNED**. Entry criteria must be met before work starts; exit criteria must
be demonstrated (tests, review, artifacts) before the milestone is closed. No milestone is
complete at v1.4.3.

| Milestone | Goal | Entry criteria | Exit criteria |
|---|---|---|---|
| **M0** | Ratify v1.4.3-spec | This document circulated | **OPEN.** Requires the GPT-6 review of v1.4.3 (currently `PENDING`), the seven PM decisions in §23.1–§23.7 (run-scoped leases and restore anchor/ledger policy included), PM sign-off in §19 including the R-01…R-32 risk record, all COR-01…COR-12 accepted, and no open blocker in §18 |
| **M1** | Skeleton + contracts + observability | M0 closed (**M1 ON HOLD** per PM directive) | Monorepo created; `contracts` + `observability` implemented; dependency-cycle check (T-INT-01) green; redaction corpus (T-SEC-05) green; no module imports `node:sqlite` except `memory-engine` |
| **M2** | DB worker + memory-engine | M1 closed | Worker protocol implemented; pragmas asserted; UoW atomicity (T-INT-03); crash injection (T-INT-05); no-loss (T-INT-06); backup (T-INT-07); migrations (T-INT-08) all green |
| **M3** | Secret vault | M2 closed | Key hierarchy, AES-256-GCM, HKDF subkeys, rotation, recovery, key-loss behaviour; AC-vault-01…11 green |
| **M4** | MCP host + `fs` server | M1 closed | Transport separation (T-INT-09); version negotiation (T-COMPAT-06); limits/cancel (T-INT-10); path-jail corpus (T-SEC-01/02) green |
| **M5** | Plugin sandbox + remaining MCP servers | M4 closed | Capability probe + fail-closed (T-SEC-04); env scrubbing (T-SEC-03); `git`, `sqlite-eval`, `media-srt` with AC-mcpsrv-01…04 green |
| **M6** | Inference + core-daemon | M2, M4 closed | Bounded CPU queue; policy merge (T-UNIT-03); egress broker + consent (T-UNIT-04, T-SEC-09); approval consume-once (T-INT-13); zero egress under `LOCAL_ONLY` (AC-daemon-02) |
| **M7** | CLI | M6 closed | Commands implemented; same-UID IPC (T-SEC-12); zero DB/network handles (AC-cli-01); typed errors |
| **M8** | Bridge + Android | M6 closed | Pairing + SAS; Ed25519 identity; TLS 1.3 mTLS; offline queue (T-INT-12); sequence/replay (T-UNIT-05/06); Android compatibility matrix (T-COMPAT-04/05) executed |
| **M9** | Update manager | M2 closed | Trust anchors; signature+digest; anti-rollback; atomic swap; recovery (T-INT-11, T-SEC-10) green |
| **M10** | Hardening + release candidate | M1–M9 closed | Full security suite; Node 24/26 compatibility; performance report (§15); threat model reviewed; residual risks accepted by PM |

**Sequencing notes**
- M1 is the hard dependency for everything; `contracts` must stabilize first.
- M2 precedes M3, M6, M9 because they all persist state.
- M8 depends on M6 (policy/approval) and on the bridge contract from M1.
- M10 is not a feature milestone; it is evidence collection and risk acceptance.

---

## 17. Decision Log

Status values: `PROPOSED` (awaiting PM), `ACCEPTED` (PM approved), `SUPERSEDED`.

| ID | Decision | Rationale | Status |
|---|---|---|---|
| D-01 | Node 24 LTS is the primary runtime; Node 26 stays **conditional** until T-COMPAT-01/02 pass | `node:sqlite` is Release candidate, not Stable; behavior can shift across minors; Node 26 is upstream LTS but unproven for this stack | `PROPOSED` |
| D-02 | Pin CI to Node 24.24.0; support window `>=24.15.0 <25.0.0` | 24.15.0 is where `node:sqlite` reached Release candidate; pinning one minor makes results reproducible | `PROPOSED` |
| D-03 | All SQLite access through a dedicated worker thread; no async wrapper | Synchronous API would block the event loop; worker isolates blocking | `PROPOSED` |
| D-04 | pnpm workspaces, single lockfile | Deterministic installs; strict dependency boundaries | `PROPOSED` |
| D-05 | TypeScript-only monorepo; no Rust/Python by default | Keeps the toolchain simple; native helpers require a separate decision (D-14); optional OS binaries such as `ffmpeg` are external tools, not modules (C1) | `PROPOSED` |
| D-06 | Three isolation levels `ISO_NONE`/`ISO_PROCESS`/`ISO_NAMESPACE`; fail closed | Honest about Termux/Windows limits; prevents false "sandbox" claims | `PROPOSED` |
| D-07 | Ed25519 for device identity; ECDSA P-256 for TLS client certs by default | Platform support for Ed25519 client certs is not universal; separation limits blast radius | `PROPOSED` |
| D-08 | Vector search deferred; schema leaves room for embeddings | Avoids premature dependency; not required for v1 | `PROPOSED` |
| D-09 | Consent version bump invalidates existing grants until re-consent | Prevents silent scope drift when policy schema changes | `PROPOSED` |
| D-10 | TPM/OS keychain integration deferred | Not available on Termux; baseline uses passphrase + recovery code | `PROPOSED` |
| D-11 | Two-tier update keys (offline root + online release) with out-of-band anchor | Bundle must not supply its own trust anchor | `PROPOSED` |
| D-12 | Performance is report-only with tentative targets | No measurements exist; hard gates would be arbitrary | `PROPOSED` |
| D-13 | Support MCP `2026-07-28` and `2025-06-18`; reject others | These are the latest stable and the widely deployed revision; no invented support | `PROPOSED` |
| D-14 | No native helper (e.g., `openat2` binding) in the baseline | Would add a compiled component and break the TS-only baseline; documented as `BEST_EFFORT` | `PROPOSED` |
| D-15 | Single-user, single-host daemon; no multi-tenant mode | Keeps trust model and IPC simple | `PROPOSED` |


---

## 18. Unresolved Risks

| ID | Risk | Likelihood | Impact | Mitigation / status |
|---|---|---|---|---|
| R-01 | In-process adapter ignores the egress broker and opens a socket directly | Medium | High | Strong mode (`ISO_PROCESS` adapter host) where available; static network-API allowlist; code review. Residual on Termux. |
| R-02 | TOCTOU/symlink escape on kernels without `openat2` | Medium | High | Canonical jail + re-check + `fstat`; documented `BEST_EFFORT`; native helper deferred (D-14). |
| R-03 | User approves a destructive action without reading it | Medium | High | Bind approval to canonical args hash; show diff/preview; short TTL; single use. Not eliminable. |
| R-04 | `node:sqlite` API changes in a minor Node release | Medium | Medium | Pin runtime; isolate driver; compatibility tests; Node 26 conditional. |
| R-05 | Vault passphrase too weak to resist offline brute force | Medium | High | scrypt with high cost; no oracle; guidance; recovery code. User-dependent. |
| R-06 | Android device with valid keys is stolen and used before revocation | Low | High | Short-lived client certs; daemon-side revocation; optional biometric gate. |
| R-07 | Termux users believe they have a strong sandbox | Medium | Medium | Documentation states `BEST_EFFORT`; `doctor` reports capability; fail closed for strict plugins. |
| R-08 | Performance targets prove unrealistic on 4 GB devices | Medium | Low | Report-only baseline; targets ratified after three runs (D-12). |
| R-09 | Update root key compromise | Low | Critical | Offline root; two-tier; revocation list; out-of-band rotation. Out of technical scope to fully prevent. |
| R-10 | Unattended deployments cannot unlock the vault | High | Medium | Declared impossible; operator-supplied secret at start; locked mode fails closed. |
| R-11 | MCP ecosystem revision drift | Medium | Medium | Negotiated revisions; reject unknown; no invented support; adapter isolation for deprecated transport. |
| R-12 | Disk not encrypted; file perms are the only at-rest control outside the vault | Medium | Medium | Vault encrypts secrets; recommend full-disk encryption; perms `BEST_EFFORT`. |
| R-13 | Windows/macOS isolation is weaker than Linux, and the Windows/macOS local IPC peer-credential mechanism is unspecified | Medium | Medium | `BEST_EFFORT` labels; fail closed for strict plugins; IPC peer-credential `TBD`; platform support marked planned. |
| R-14 | Sequence/approval state lost if primary DB is restored from an old backup | Low | High | Pre-restore watermark check; regression detection; require resync/re-pair. |
| R-15 | Android TLS stack may not expose an RFC 9266 exporter, making `mutate`/`destructive` unavailable over LAN | Medium | Medium | Runtime probe; fail closed (`KF_ERR_CB_UNAVAILABLE`); `doctor` reports it; USB/loopback remains available. |
| R-16 | External effect outcome may be unknown after a crash, requiring reconciliation or renewed approval | Medium | High | Durable execution/outbox; `EXEC_UNKNOWN`; reconciliation; no blind retry; at-most-once external semantics. |
| R-17 | UI/UX design is unvalidated: accessibility, localization, and approval-preview usability may fail in practice | Medium | Medium | Design-review gate (§24.13); measurable ACs/tests; no implementation before review. |
| R-18 | Contrast or focus tokens regress when themes/components change | Medium | Medium | Measured token table (§24.5); T-A11Y-07 recomputes every pair in CI; no unmeasured pair allowed. |
| R-19 | Requiring `MCP-Protocol-Version` on notification POSTs under local policy may reject otherwise-working peers | Medium | Low | Profile-scoped flag (default false); ambiguity documented; exact peer/endpoint/method binding. |
| R-20 | Notification profile misconfiguration could broaden acceptance | Medium | High | Exact peer/endpoint/method binding; no wildcard; config validator; expiry/revocation; audit. |
| R-21 | Notification admission/audit store outage rejects all notifications | Medium | Medium | Fail closed by design; 503; no unaudited dispatch; operator alerting. |
| R-22 | Concurrent duplicate admission race could double-dispatch | Medium | High | Atomic transaction + partial unique index; conflict returns existing admission |
| R-23 | Stale recovery worker may still perform a non-idempotent external effect | Medium | High | Epoch fencing for DB; no auto-retry; `UNKNOWN`/reconciliation; exactly-once not promised |
| R-24 | Expired claim cannot be reclaimed, stalling notifications | Low | Medium | Reclaim CAS for expired `CLAIMED`; else `UNKNOWN` and alert |
| R-25 | Target ignores `effect_idempotency_key`, allowing duplicate effects on retry | Medium | High | Reclaim only for target-enforced idempotent contracts; no exactly-once claim |
| R-26 | An expired claim passes the dispatch gate because expiry was evaluated with a stale (pre-lock) timestamp or a second clock | Medium | High | One `:now` per transaction read after `BEGIN IMMEDIATE`; live-lease predicate plus guard whose guarded interval is `P − S` (lock wait excluded, §15.6); **wall-clock regression is fail-closed** (rule 8: a smaller `:now` extends apparent liveness, so gate CAS is suspended until `:now ≥ now_high_water`); zero rows stops the worker (AC-mcp-93…95, AC-mcp-103). **Guard value still unvalidated: TBD-32 OPEN, PM decision §23.1** |
| R-27 | A retry reuses an old `claim_token`, so a target deduplicates or fences on the wrong identity | Low | High | `claim_token` is never reused; every reclaim rotates token and epoch while `effect_idempotency_key` stays immutable (AC-mcp-101) |
| R-28 | A zero-invocation outcome after the gate commit is misreported as success, or an operator assumes the effect happened | Medium | High | `DISPATCHED` without completion becomes `UNKNOWN`; three counters reported separately; reconciliation required; no exactly-once claim (AC-mcp-107, AC-mcp-109). **Report format not yet adopted: TBD-34 OPEN, PM decision §23.2** |
| R-29 | Coverage reporting conflates AC-linked tests with non-AC verification, so "all tests map to ACs" is claimed without evidence | Low | Medium | Two-class rule (§14.8), §14.9 obligation table with source/threat/method/evidence, explicit counts in the traceability document; dual or missing classification forbidden. **Checker not adopted: TBD-35 OPEN, PM decision §23.3** |
| R-30 | Crash-window counters are read as cumulative or copied as `1 → 1` where no gate commit occurred, overstating invocations in telemetry or audits | Medium | High | Per-worker/per-epoch delta glossary with invariants (§9.1.1); crash table with explicit subjects and split rows; V128–V134; row state separated from best-effort post-commit telemetry, invariants classified DB-authoritative (D1–D3) / protocol rule (P1) / telemetry-observed (T1–T3), per-metric coverage in §9.1.2. **Telemetry schema not adopted: TBD-36 OPEN, PM decisions §23.4 / §23.5** |
| R-31 | A wall-clock rollback in an idle window, at or above the persisted high-water, is undetectable from persisted state; a surviving pre-restart lease could be resurrected after it expired in real time | Medium | High | Limit stated as C3 (§9.1.4). Mitigated by the run-scoped lease rule: every pre-restart claim is invalidated before the baseline moves (AC-mcp-115/116), so no lease can be resurrected; within a run, Δwall/Δmonotonic detects steps. **Draft normative; PM ratification decision §23.6; implementation TBD-37; status OPEN** |
| R-32 | A backup restore resurrects a pre-snapshot `ADMITTED` row whose effect already ran, and drops post-snapshot admissions/effects, so a normal resume could duplicate or lose an external effect | Medium | Critical | Restore is declared unsupported as recovery; `RESTORE_QUARANTINE` blocks admission, claim, dispatch and completion (§9.1.5; AC-mcp-117/119). Boot classification is an exact-pair state machine with a durable INTENT record and a two-part pristine bootstrap protocol: **`DB_SIDE_PRISTINE` (§9.1.5 §3.2) AND `EXT_CLEAR` (§9.1.5 §3.3)**. SQLite never creates the canonical file: `DB_ABSENT` uses INTENT-bound B1/B2/B3 staging S0–S4/P1–P4 with exclusive create, one transaction, exact `dev`/`ino` identity receipt, both source/destination directory fsyncs and atomic no-replace publish; `DB_BASELINE_EMPTY` uses direct mode; CLEAN carries an authenticated cleanup record so post-CLEAN cleanup is idempotent and foreign artifacts quarantine; missing lease, missing identity receipt, replaced inode, receipt mismatch, foreign empty DB and zero-byte/partial/malformed canonical are row 13 (AC-mcp-121/125/126/127/128, TH-58/59/60/61, V164–V192). H2 completeness needs a local pre-send intent plus a peer chain anchored outside the database (AC-mcp-120/122), mandatory `event_id` identity (AC-mcp-123) and permanent tombstones. **Residual: a restore that also rolls back the anchor is undetectable and unsupported; a Byzantine peer cannot be proven complete (AC-mcp-124); unanchored deployments have no detection; manual reconciliation remains; staging primitives, directory durability, receipt-key handling and filesystem durability are unverified on some platforms; PM decision §23.7; TBD-38; status OPEN** |

---

## 19. PM Approval Checklist

The PM (Aung Myo Kyaw) must explicitly approve each item. Unchecked items block M0 closure.

### 19.1 Scope and status

- [ ] Confirm every module is **PLANNED** and no section implies implementation.
- [ ] Confirm v1.4.3-spec supersedes v1.4.2-spec (and v1.4.1 … v1.1.0) and is the design baseline.
- [ ] Confirm non-goals (§0.3), especially no Rust/Python and no `node-gyp` SQLite.

### 19.2 Runtime

- [ ] Approve Node 24 as primary with CI pinned to 24.24.0 and floor 24.15.0 (D-02).
- [ ] Approve Node 26 as **conditional** until T-COMPAT-01/02 pass (D-01).
- [ ] Acknowledge `node:sqlite` is Stability 1.2 (Release candidate), not Stable.

### 19.3 Persistence

- [ ] Approve the DB worker model and single-writer rule (D-03).
- [ ] Approve `synchronous=FULL` for the primary DB (§8.11).
- [ ] Approve retry/backoff parameters and the `KF_ERR_DB_BUSY` terminal behaviour (§8.5).
- [ ] Approve the worker-termination hard ceiling as the only mid-statement cancellation (§8.6).

### 19.4 Security

- [ ] Approve isolation levels and the fail-closed rule (D-06).
- [ ] Approve that Termux is `BEST_EFFORT`, never a strong sandbox (§9.3).
- [ ] Approve Ed25519 identity + ECDSA P-256 TLS client certs (D-07).
- [ ] Approve the vault key hierarchy, separation rule, and unattended-unlock impossibility (§11.1).
- [ ] Approve the consent schema, fail-closed evaluation, and most-restrictive-wins (§11.2).
- [ ] Approve "scrubbing is not consent" as policy.
- [ ] Approve the update trust model and anti-rollback (D-11).

### 19.5 Accuracy and claims

- [ ] Approve removal of any universal RSS guarantee; adopt the report-only baseline (§15).
- [ ] Approve the MCP revisions supported (`2026-07-28`, `2025-06-18`) and rejection of others (D-13).
- [ ] Approve that no `openat2`-level TOCTOU protection is claimed without a native helper (D-14).
- [ ] Approve that memory zeroization is `BEST_EFFORT` only (§11.1.10).

### 19.6 Process

- [ ] Approve milestones M0–M10 and their entry/exit criteria (§16).
- [ ] Approve the release gates (§14.7).
- [ ] Approve the decision log D-01…D-15 or request changes.
- [ ] Record an explicit decision for **every** risk in the register below. No risk is accepted by default, and
      "recommended" in §23 is advice, not acceptance.

**Risk-acceptance record — reconciled against §18 (authoritative register, R-01…R-32).** Status is `OPEN` until
the PM records an explicit decision; acceptance authority is the PM alone. Reviewer recommendations, this
checklist, and any changelog text do not accept a risk.

| Risk | Status at v1.4.3 | Acceptance authority |
|---|---|---|
| R-01 | `OPEN — not PM-accepted` | PM (recommendation only in §23 #19) |
| R-02 | `OPEN — not PM-accepted` | PM (recommendation only in §23 #19) |
| R-03 | `OPEN — not PM-accepted` | PM |
| R-04 | `OPEN — not PM-accepted` | PM |
| R-05 | `OPEN — not PM-accepted` | PM |
| R-06 | `OPEN — not PM-accepted` | PM |
| R-07 | `OPEN — not PM-accepted` | PM |
| R-08 | `OPEN — not PM-accepted` | PM |
| R-09 | `OPEN — not PM-accepted` | PM (recommendation only in §23 #19) |
| R-10 | `OPEN — not PM-accepted` | PM |
| R-11 | `OPEN — not PM-accepted` | PM |
| R-12 | `OPEN — not PM-accepted` | PM |
| R-13 | `OPEN — not PM-accepted` | PM |
| R-14 | `OPEN — not PM-accepted` | PM |
| R-15 | `OPEN — not PM-accepted` | PM |
| R-16 | `OPEN — not PM-accepted` | PM |
| R-17 | `OPEN — not PM-accepted` | PM |
| R-18 | `OPEN — not PM-accepted` | PM |
| R-19 | `OPEN — not PM-accepted` | PM |
| R-20 | `OPEN — not PM-accepted` | PM |
| R-21 | `OPEN — not PM-accepted` | PM |
| R-22 | `OPEN — not PM-accepted` | PM |
| R-23 | `OPEN — not PM-accepted` | PM |
| R-24 | `OPEN — not PM-accepted` | PM |
| R-25 | `OPEN — not PM-accepted` | PM |
| R-26 | `OPEN — not PM-accepted` | PM |
| R-27 | `OPEN — not PM-accepted` | PM |
| R-28 | `OPEN — not PM-accepted` | PM |
| R-29 | `OPEN — not PM-accepted` | PM |
| R-30 | `OPEN — not PM-accepted` | PM |
| R-31 | `OPEN — not PM-accepted` | PM |
| R-32 | `OPEN — not PM-accepted` | PM |

Register completeness: **32** IDs are defined in §18 and all 32 appear above; §23 #19 and the traceability
document carry the same range. A risk added in a later revision must be appended to all three places in that
same revision.

### 19.7 Sign-off

- [x] Research & Review (Gemini) accuracy review recorded (TRANSMISSION, 2026-12-24; C1–C5).
- [x] GPT-6 technical audit of v1.1.2 recorded as `REQUEST_CHANGES` (F1–F4).
- [x] GPT-6 security review of v1.1.3 recorded as `REQUEST_CHANGES` (B1–B4).
- [x] GPT-6 audit of v1.1.4 recorded as `REQUEST_CHANGES` (B5–B9).
- [x] GPT-6 audit of v1.1.5 recorded as `REQUEST_CHANGES` (B10–B13, round 1).
- [x] GPT-6 audit of v1.1.6 recorded as `REQUEST_CHANGES` (B10–B13, round 2).
- [x] GPT-6 audit of v1.1.7 recorded as `REQUEST_CHANGES` (C1–C5).
- [x] GPT-6 full audit of v1.1.8 recorded as `REQUEST_CHANGES` (C6).
- [x] GPT-6 full audit of v1.1.9 recorded as `REQUEST_CHANGES` (C7–C8).
- [x] GPT-6 audit of v1.2.0 recorded: C7 PASS, C8 PARTIAL (C8-A/C8-B).
- [x] GPT-6 audit of v1.2.1 recorded: C8-A blockers (reclaim SQL, unstable effect token).
- [x] GPT-6 audit of v1.2.2 recorded as `REQUEST_CHANGES`: C8-A.3 (expired lease passing the dispatch gate), C8-A.4 (V93 `claim_token` contradiction).
- [x] GPT-6 audit of v1.2.3 recorded as `REQUEST_CHANGES`: C9 (contradictory handler-invocation guarantee after the durable `DISPATCHED` gate).
- [x] GPT-6 audit of v1.2.4 recorded as `REQUEST_CHANGES`: C9.1 (T-INT-94 wording regression), C9.2 (non-AC test classification missing).
- [x] GPT-6 audit of v1.2.5 recorded as `REQUEST_CHANGES`: C9.3 (crash-window counter semantics).
- [x] GPT-6 audit of v1.2.6 recorded: C9.3 counter semantics and A–G values **accepted**; one stale-worker wording precision outstanding.
- [x] Independent review of v1.2.7 recorded: **PASS** for the C9.3 wording patch (review only, not PM approval).
- [x] GPT-6 review of v1.2.8 recorded as `REQUEST_CHANGES`: R-26 guard interval included lock wait; R-30 telemetry conflicted with authorization durability.
- [x] GPT-6 review of v1.2.9 recorded as `REQUEST_CHANGES`: R-26 clock-regression direction inverted; R-30 `gate_commits` under partial telemetry; R-30 A3 misclassified as authoritative.
- [x] GPT-6 review of v1.3.0 recorded as `REQUEST_CHANGES`: R-26 recovery contract undefined; stale PM Decision 20 text; risk-acceptance checklist incomplete (R-26…R-30 missing).
- [x] Independent review of v1.3.1 recorded as a blocker: persisted high-water cannot detect an idle-window rollback above it.
- [x] Independent review of v1.3.2 recorded as a blocker: a restored backup can resurrect an `ADMITTED` row whose effect already ran, and can lose post-snapshot admissions.
- [x] Independent review of v1.3.3 recorded as a blocker: a local fence rolls back with the data directory; peer attestation is not completeness proof; `clean_shutdown` contradicted AC-mcp-118; safety and policy were conflated.
- [x] Independent review of v1.3.4 recorded as a blocker: a boot retry could misclassify a restored snapshot as an interrupted boot; a signed chain does not prove completeness; optional `admission_id` weakened identity; 90-day tombstones contradicted permanent protection.
- [x] Independent review of v1.3.5 recorded as a blocker: AC-mcp-118 contradicted the §9.1.5 INTENT exception; the algorithm could generate a new run id while an INTENT was pending.
- [x] Independent review of v1.3.6 recorded as a blocker: absent-anchor rows contradicted each other; bootstrap was an undefined jump without a crash-safe protocol; anchor write ordering was stated inconsistently.
- [x] Review of v1.3.7 recorded: §6 emptiness wording, §19.6 header/status and the risks companion title needed correction.
- [x] Review of v1.3.8 recorded as a blocker: the pristine predicate omitted the §9.1.6 ledger/peer stores, and unqualified section references were ambiguous.
- [x] Review of v1.3.9 recorded as a blocker: the absent-database branch bypassed the §9.1.5 §3.3 out-of-database inspection; N-55 used an unqualified top-level section reference.
- [x] Review of v1.4.0 recorded as a blocker: SQLite may create a missing canonical DB on read-write open before `BEGIN IMMEDIATE`, so `DB_ABSENT` could become an unattributable zero-byte file; v1.4.1 replaces it with INTENT-bound staging/direct mode and S0–S4/P1–P3 recovery.
- [x] Review of v1.4.1 recorded as a blocker: `BS_PREPARE` could create a lease around an existing staging DB, and the lease did not bind the DB `dev`/`ino`; v1.4.2 adds B2-before-DB, B3 identity receipt, exact inode verification and missing/mismatched-receipt quarantine.
- [x] Review of v1.4.2 recorded as a blocker: `BS_PUBLISH` did not fsync both source and destination directories, and CLEAN lacked authenticated cleanup evidence; v1.4.3 adds both-directory fsync ordering and CLEAN cleanup recovery.
- [x] Findings applied: F1–F4 (v1.1.3); B1–B4 (v1.1.4); B5–B9 (v1.1.5); B10–B13 r1 (v1.1.6); B10–B13 r2 (v1.1.7); C1–C5 (v1.1.8); C6 (v1.1.9); C7–C8 (v1.2.0); C8-A/C8-B (v1.2.1); C8-A corrections (v1.2.2, §22.14); C8-A.3/C8-A.4 (v1.2.3, §22.15); C9 (v1.2.4, §22.16); C9.1/C9.2 (v1.2.5, §22.17); C9.3 (v1.2.6, §22.18); C9.3 terminology precision (v1.2.7, §22.19); decision-readiness package (v1.2.8, §22.20); R-26/R-30 corrections (v1.2.9, §22.21); clock/coverage/classification corrections (v1.3.0, §22.22); high-water recovery, Decision 20 and risk-record corrections (v1.3.1, §22.23); clock-continuity limits and run-scoped lease rule (v1.3.2, §22.24); restore quarantine, fence and reconciliation (v1.3.3, §22.25); trust anchor, H2 ledger and contradiction fixes (v1.3.4, §22.26); boot state machine, ledger completeness, identity and tombstones (v1.3.5, §22.27); canonical boot table and intent-preservation (v1.3.6, §22.28); absent-anchor split, bootstrap protocol and persistence order (v1.3.7, §22.29); bootstrap-eligibility and register/title consistency (v1.3.8, §22.30); pristine inventory and reference qualification (v1.3.9, §22.31); absent-database / §9.1.5 §3.3 fix (v1.4.0, §22.32); SQLite file-creation staging/publish fix (v1.4.1, §22.33); staging lease and identity receipt fix (v1.4.2, §22.34); publish durability and CLEAN cleanup fix (v1.4.3, §22.35).
- [ ] GPT-6 review of v1.3.9 recorded (currently **`PENDING`**).
- [ ] GPT-6 review of v1.4.0 recorded (currently **`PENDING`**).
- [ ] GPT-6 review of v1.4.1 recorded (currently **`PENDING`**).
- [ ] GPT-6 review of v1.4.2 recorded (currently **`PENDING`**).
- [ ] GPT-6 review of v1.4.3 recorded (currently **`PENDING`**).
- [ ] PM decisions 21–27 recorded (§23.1–§23.7).
- [ ] PM risk record for R-01…R-32 recorded (§19.6).
- [ ] PM confirmation that M0 may close (M1 remains **ON HOLD**).
- [ ] PM signature and date: ______________________


---

## 20. Appendix A — Error Taxonomy

Every error is `KF_ERR_<DOMAIN>_<CONDITION>` with exactly one class: `retryable`, `terminal`, or
`fatal`. `fatal` means the subsystem must stop and enter a degraded state.

| Code | Class | Meaning |
|---|---|---|
| `KF_ERR_WIRE_INVALID` | terminal | Envelope/schema validation failed. |
| `KF_ERR_WIRE_UNSORTABLE` | terminal | Value cannot be canonically serialized. |
| `KF_ERR_CAPABILITY_DENIED` | terminal | Tool/plugin lacks the required capability. |
| `KF_ERR_CONSENT_MALFORMED` | terminal | Grant record failed validation. |
| `KF_ERR_CONSENT_MISSING` | terminal | No grant for provider/host/scope. |
| `KF_ERR_CONSENT_EXPIRED` | terminal | Grant past `expires_at`. |
| `KF_ERR_CONSENT_REVOKED` | terminal | Grant revoked. |
| `KF_ERR_CONSENT_VERSION_MISMATCH` | terminal | `consent_version` ≠ current policy. |
| `KF_ERR_CONSENT_SCOPE` | terminal | Operation outside grant scope. |
| `KF_ERR_CONSENT_DATA_CLASS` | terminal | Requested data class exceeds grant. |
| `KF_ERR_CONSENT_D3_FORBIDDEN` | fatal | Attempt to egress `D3` (never permitted). |
| `KF_ERR_EGRESS_DENIED` | terminal | Egress refused by policy (e.g., `LOCAL_ONLY`). |
| `KF_ERR_DB_OPEN` | fatal | Cannot open database. |
| `KF_ERR_DB_BUSY` | retryable | Contention budget exhausted; caller may retry. |
| `KF_ERR_DB_TIMEOUT` | retryable | UoW deadline/hard ceiling exceeded. |
| `KF_ERR_DB_QUEUE_FULL` | retryable | Worker queue depth exceeded. |
| `KF_ERR_DB_CORRUPT` | fatal | `SQLITE_CORRUPT`/`SQLITE_NOTADB`; degraded mode. |
| `KF_ERR_DB_CONSTRAINT` | terminal | Constraint violation; logic error. |
| `KF_ERR_DB_FULL` | terminal | `SQLITE_FULL`. |
| `KF_ERR_DB_READONLY` | terminal | `SQLITE_READONLY`. |
| `KF_ERR_DB_IO` | retryable | I/O error after limited retries. |
| `KF_ERR_DB_WORKER_DEAD` | retryable | Worker exited; supervisor restarts. |
| `KF_ERR_DB_BACKUP` | terminal | Backup or integrity verification failed. |
| `KF_ERR_DB_CLOSING` | retryable | Shutdown in progress. |
| `KF_ERR_DB_SCHEMA_TOO_NEW` | fatal | Code older than DB `schema_epoch`. |
| `KF_ERR_DB_TX_ABORTED` | retryable | UoW rolled back; safe to resubmit. |
| `KF_ERR_INFERENCE_QUEUE_FULL` | retryable | CPU queue saturated. |
| `KF_ERR_INFERENCE_UNKNOWN_ID` | terminal | Unknown request id. |
| `KF_ERR_INFERENCE_BACKEND` | retryable | Local backend unreachable/error. |
| `KF_ERR_MCP_CONFIG` | terminal | Invalid server config. |
| `KF_ERR_MCP_LIFECYCLE` | retryable | Start/stop failed transiently. |
| `KF_ERR_MCP_PROTOCOL` | terminal | Protocol violation. |
| `KF_ERR_MCP_VERSION_UNSUPPORTED` | terminal | No mutually supported revision. |
| `KF_ERR_MCP_OVERSIZE` | terminal | Frame/body exceeds limit. |
| `KF_ERR_MCP_BACKPRESSURE` | retryable | Per-server queue full. |
| `KF_ERR_MCP_TRANSPORT` | retryable | Transport-level failure. |
| `KF_ERR_MCP_SERVER_EXIT` | retryable | Server process exited. |
| `KF_ERR_MCP_UNKNOWN_ID` | terminal | Unknown request id. |
| `KF_ERR_ISOLATION_UNAVAILABLE` | terminal | Required isolation not supported. |
| `KF_ERR_SANDBOX_KILL` | retryable | Kill signal failed; retry. |
| `KF_ERR_SANDBOX_UNKNOWN` | terminal | Unknown process handle. |
| `KF_ERR_PAIR_REJECTED` | terminal | SAS not confirmed or caps refused. |
| `KF_ERR_PAIR_EXPIRED` | terminal | Pairing nonce expired. |
| `KF_ERR_PAIR_NONCE_REUSED` | terminal | Replayed pairing QR. |
| `KF_ERR_CMD_EXPIRED` | terminal | `expires_at` passed; re-approval required. |
| `KF_ERR_CMD_SIGNATURE` | terminal | Ed25519 verification failed. |
| `KF_ERR_CLOCK_SKEW` | retryable | `issued_at` outside ±Δ; fix clock and retry. |
| `KF_ERR_CHANNEL_BINDING` | terminal | Channel binding mismatch. |
| `KF_ERR_CB_UNAVAILABLE` | terminal | A genuine session binding is required but the exporter is unavailable. |
| `KF_ERR_SESSION_PROOF` | terminal | `SessionProof` invalid: signature, exporter mismatch, or nonce reuse/expiry. |
| `KF_ERR_INTENT_TAMPERED` | terminal | Intent bytes do not match `intent_hash` or its signature. |
| `KF_ERR_MCP_REVISION_SEMANTICS` | terminal | Session/stateless semantics do not match the negotiated MCP revision. |
| `KF_ERR_APPROVAL_STATE` | terminal | Transition is not allowed by the §1.5 state machine. |
| `KF_ERR_APPROVAL_CONTEXT_DRIFT` | terminal | Bound approval context would change; new approval required. |
| `KF_ERR_APPROVAL_REVIVED` | terminal | Attempt to revive, re-bind, or reuse a terminal approval. |
| `KF_ERR_SEQ_TOMBSTONE` | terminal | Tombstone invalid, unsigned, or references a non-expired sequence. |
| `KF_ERR_RESYNC_AUTH` | terminal | Resync challenge/ack invalid or signature mismatch. |
| `KF_ERR_NONCE_REPLAY` | terminal | `daemon_nonce` already consumed, expired, or unknown. |
| `KF_ERR_DEVICE_NEEDS_REPAIR` | terminal | Resync failed beyond policy bounds; re-pair required. |
| `KF_ERR_CONNECTION_REUSE` | terminal | Second command attempted on an already-authenticated connection. |
| `KF_ERR_HEADER_MISMATCH` | terminal | Mirrored MCP header missing, duplicated, malformed, or divergent from the body (`-32020`). |
| `KF_ERR_DUPLICATE_INFLIGHT` | retryable | A duplicate arrived while the first execution is still in progress. |
| `KF_ERR_EXEC_STATE` | terminal | Illegal execution-state transition. |
| `KF_ERR_EXEC_UNKNOWN` | terminal | External effect outcome is unknown; reconciliation required. |
| `KF_ERR_EXEC_RECONCILIATION` | terminal | Outcome could not be determined automatically; human decision required. |
| `KF_ERR_EFFECT_UNCERTAIN` | terminal | Non-idempotent effect has an uncertain outcome; retry refused. |
| `KF_ERR_EXEC_WAIT_TIMEOUT` | terminal | Approval wait exceeded 60 s; execution aborted. |
| `KF_ERR_EXEC_CANCELLED` | terminal | Execution cancelled before dispatch. |
| `KF_ERR_LEASE_FENCED` | terminal | Write rejected because the dispatcher's lease epoch is stale. |
| `KF_ERR_APPROVAL_LATE` | terminal | Approval arrived after the execution wait expired; not applied. |
| `KF_ERR_UI_CONTRACT` | terminal | UI/Core API contract version is incompatible; UI fails closed. |
| `KF_ERR_EFFECT_DUPLICATE` | terminal | Target rejected a duplicate `effect_token`. |
| `KF_ERR_FENCE_UNAVAILABLE` | terminal | No target-enforced fencing is available and the policy forbids retry. |
| `KF_ERR_RESERVATION_STATE` | terminal | Idempotency reservation is in an illegal state for the requested transition. |
| `KF_ERR_NOTIFICATION_PROFILE` | terminal | Notification profile missing, expired, revoked, or invalid. |
| `KF_ERR_NOTIFICATION_METHOD` | terminal | Notification method not allowlisted or invalid for notification context. |
| `KF_ERR_PEER_NOT_ALLOWLISTED` | terminal | Peer is not authorized for this endpoint/profile. |
| `KF_ERR_VERSION_STATE` | terminal | Version header state is malformed, duplicated, or conflicting. |
| `KF_ERR_VERSION_SOURCE` | terminal | Header and `_meta` version sources disagree or `_meta` is malformed. |
| `KF_ERR_ADMISSION_AUDIT` | terminal | Durable admission/audit commit failed; no dispatch performed. |
| `KF_ERR_ADMISSION_STATE` | terminal | Admission state transition is illegal or the row is unknown. |
| `KF_ERR_DEDUP_STATE` | terminal | Dedup key/window state is inconsistent or corrupted. |
| `KF_ERR_RESTORE_QUARANTINE` | terminal | Database is in `RESTORE_QUARANTINE`/`RECONCILING`: no admission, claim, dispatch or completion is accepted until reconciliation completes (§9.1.5). |
| `KF_ERR_CLAIM_LOST` | terminal | Claim CAS affected zero rows; ownership moved. |
| `KF_ERR_CLAIM_STATE` | terminal | Claim is not in a state that permits the requested transition. |
| `KF_ERR_CLAIM_LEASE_EXPIRED` | terminal | Dispatch gate (or renewal) matched zero rows because the claim lease had already expired at the decision; no handler is invoked and the worker is stale. |
| `KF_ERR_EFFECT_KEY` | terminal | Effect idempotency key missing, duplicated, or not persisted before dispatch. |
| `KF_ERR_RECLAIM_STATE` | terminal | Reclaim attempted on an unexpired or non-reclaimable claim. |
| `KF_ERR_SEQ_GAP` | retryable | Gap beyond window; resync required. |
| `KF_ERR_SEQ_DUPLICATE` | terminal | Sequence already applied with a different key. |
| `KF_ERR_SEQ_REGRESSION` | fatal | Sequence below high-water; re-pair/resync. |
| `KF_ERR_IDEMPOTENCY_CONFLICT` | terminal | Same key, different payload hash. |
| `KF_ERR_APPROVAL_CONSUMED` | terminal | Approval already used. |
| `KF_ERR_APPROVAL_MISMATCH` | terminal | Args hash differs from approval binding. |
| `KF_ERR_APPROVAL_EXPIRED` | terminal | Approval TTL elapsed. |
| `KF_ERR_APPROVAL_ABORTED` | terminal | User aborted the prompt. |
| `KF_ERR_VAULT_INIT` | terminal | Initialization failed. |
| `KF_ERR_VAULT_LOCKED` | terminal | Vault locked; unlock required. |
| `KF_ERR_VAULT_AUTH` | terminal | Authentication failed (no oracle). |
| `KF_ERR_VAULT_ROTATE` | terminal | Rotation failed; journal retained. |
| `KF_ERR_VAULT_PLACEMENT` | fatal | Key material placed beside ciphertext; refused. |
| `KF_ERR_UPDATE_SIGNATURE` | terminal | Manifest signature invalid. |
| `KF_ERR_UPDATE_SELF_ANCHOR` | terminal | Bundle supplied its own trust anchor. |
| `KF_ERR_UPDATE_ROLLBACK_BLOCKED` | terminal | Epoch regression without authorization. |
| `KF_ERR_UPDATE_STAGE` | retryable | Staging failed; disk/IO. |
| `KF_ERR_UPDATE_APPLY` | terminal | Swap/health failed; rolled back. |
| `KF_ERR_UPDATE_RECOVER` | fatal | Recovery could not reach a verified state. |
| `KF_ERR_UPDATE_ROLLBACK` | terminal | Rollback target invalid. |
| `KF_ERR_IPC_UNAVAILABLE` | retryable | Daemon socket absent. |
| `KF_ERR_IPC_DENIED` | terminal | Peer UID/credential rejected. |
| `KF_ERR_CLI_USAGE` | terminal | Invalid command usage. |
| `KF_ERR_AUDIT_WRITE` | retryable | Audit sink write failed. |
| `KF_ERR_SHUTDOWN_TIMEOUT` | terminal | Graceful shutdown exceeded deadline. |
| `KF_ERR_TOOL_FAILED` | terminal | Tool execution failed. |
| `KF_ERR_TOOL_DENIED` | terminal | Tool call refused by policy. |
| `KF_ERR_BRIDGE_OFFLINE` | retryable | Device offline; queue retained. |
| `KF_ERR_DEVICE_UNKNOWN` | terminal | Unregistered/revoked device. |

---

## 21. Appendix B — Canonical Default Policy Values

These values are defaults, not guarantees. Each is configurable within policy bounds; the
canonical vocabulary (§1) is fixed.

| Domain | Parameter | Default |
|---|---|---|
| SQLite | `journal_mode` | `WAL` |
| SQLite | `foreign_keys` | `ON` |
| SQLite | `busy_timeout` | `5000` ms |
| SQLite | `synchronous` (primary) | `FULL` |
| SQLite | In-flight requests per worker | 1 |
| SQLite | Pending queue depth | 256 |
| SQLite | UoW soft deadline | 5000 ms |
| SQLite | Statement hard ceiling | 15000 ms |
| SQLite | Max ops per UoW | 1000 |
| SQLite | Max serialized params per UoW | 4 MiB |
| SQLite | Read transaction cap | 5000 ms |
| SQLite retry | Attempts / base / factor / cap / jitter | 5 / 25 ms / 2 / 400 ms / ±20% |
| SQLite | Restart budget | 3 per 60 s |
| Inference | Queue depth / concurrency | 8 / 1 |
| MCP | Max frame/body | 1 MiB |
| MCP | Max header | 8 KiB |
| MCP | Request timeout | 60 s |
| MCP | Concurrency per server | 8 |
| MCP | Per-server queue depth | 64 |
| MCP | Idle session timeout | 10 min |
| MCP | Max tool result | 4 MiB |
| Bridge | Clock skew tolerance Δ | 120 s |
| Bridge | Reorder window W | 64 |
| Bridge | Gap timeout T | 30 s |
| Bridge | Approval pending wait | 60 s |
| Bridge | Idempotency retention | 30 days |
| Bridge | Channel-binding type | `tls-exporter` (RFC 9266) |
| Bridge | Exporter label / context / length | `EXPORTER-Channel-Binding` / zero-length / 32 bytes |
| Bridge | Session-proof challenge TTL | 60 s |
| Bridge | `daemon_nonce` TTL / retention | 60 s / 120 s |
| Bridge | Approval TTL | 5 min |
| Bridge | Tombstone retention | 90 days |
| Bridge | Resync `max_advance` | 64 |
| Bridge | Resync challenge TTL | 60 s |
| Bridge | Max resync attempts / window | 3 / 5 min |
| Bridge | Authenticated commands per TLS connection | 1 |
| Bridge | Exporter lifetime | Connection only (discarded at close) |
| Exec | Outbox lease | 30 s |
| Exec | Dispatch attempts per execution | 3 |
| Exec | Reconciliation timeout | 5 min |
| MCP | Duplicate security header policy | Reject (`-32020`) |
| MCP | `allow_unversioned_notifications` | `false`; relaxes only version-header presence for an allowlisted notification profile; never disables other validation |
| MCP | Notification profiles (default) | none (all notification POSTs rejected) |
| MCP | Notification body limit / rate | 64 KiB / 10 per minute per peer |
| MCP | Notification dedup window | 5 min |
| MCP | Notification admission retention | 90 days |
| MCP | Admission store unavailable | Fail closed (503, no dispatch) |
| MCP | Notification method idempotency | Required for crash re-dispatch eligibility |
| MCP | Recovery claim lease | 30 s |
| MCP | Claim attempts per admission | 3 |
| MCP | Dedup active window | 5 min |
| MCP | Dedup/pruning retention | 90 days after expiry for inactive rows; active keys never pruned |
| MCP | Recovered tombstones | **Permanent**; never pruned while any backup, replay source, peer retry, delayed queue or restored snapshot could reintroduce the event |
| MCP | Effect idempotency key | 128-bit CSPRNG, unique, persisted at admission |
| MCP | Recovery scan interval | 30 s |
| MCP | Reclaim eligibility | `TARGET_ENFORCED_IDEMPOTENT` only |
| MCP | Lease clock and unit | DB worker wall clock, integer Unix epoch ms (UTC); no SQLite clock in lease predicates |
| MCP | `:now` evaluation point | Once per write transaction, inside `BEGIN IMMEDIATE`, immediately before the CAS; re-read after every busy retry |
| MCP | Lease-live predicate | `claim_lease_expires_at > :now + claim_lease_guard_ms` (strict); equality is expired |
| MCP | `claim_lease_guard_ms` | **250 ms = unvalidated candidate default** (permitted 0 … `lease_ms/4`); TBD-32 OPEN |
| MCP | Retry claim identity | New `claim_token`, `claim_epoch+1`, same immutable `effect_idempotency_key` |
| MCP | Handler invocation attempts | At most 1 per admission/`claim_epoch`; **not** guaranteed to occur |
| MCP | Completion after gate commit | Required for `SUCCEEDED`/`FAILED`; absence becomes `UNKNOWN`, never an inferred success |
| MCP | Counter scope | Per worker, per admission, per `claim_epoch` delta; never cumulative |
| MCP | Counter invariant | `invocation_attempts ≤ gate_commits ≤ 1` per worker/epoch |
| MCP | Invocation-accounting schema | Proposed `kf.invocation_accounting/v1` (§9.1.2); not adopted (TBD-34) |
| MCP | Counter telemetry schema | Proposed `kf.counter_event/v1` (§9.1.3); not adopted (TBD-36) |
| MCP | Telemetry emission point | After the authorization transaction returns; never inside the gate transaction |
| MCP | Guarded interval | `t_guard = P − S` (sample → durable commit); lock wait excluded |
| MCP | Clock regression | Fail-closed: gate CAS suspended until `:now ≥ now_high_water` and the clock is stable |
| MCP | `now_high_water` storage / scope | Single row `kf_clock_guard` in the primary DB; database scope; advanced only inside the decision transaction |
| MCP | Startup lease rule | Every pre-restart claim invalidated and `now_high_water` rebaselined in one startup transaction, before any claim or gate CAS |
| MCP | Clock-continuity limit | Detects rollback below the last committed `:now` and within-run steps only; an idle-window rollback at or above the high-water is **undetectable** (C3) |
| MCP | Recovery | A **restart**; no privileged rebaseline path exists or is authorised (PM decision §23.6, TBD-37) |
| MCP | Restore policy | Arbitrary restore **not supported** as recovery; `restore_state ∈ NORMAL/QUARANTINE/RECONCILING` gates all processing (§9.1.5) |
| MCP | Trust anchor | Out-of-rollback `{db_uuid, run_counter, last_run_id, phase, intent{bootstrap, db_path, db_dir_realpath, staging_dir, file_lease, receipt_key}, cleanup{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}?}`; canonical table rows 1–15; absent anchor may bootstrap only when **`DB_SIDE_PRISTINE` (§9.1.5 §3.2 inventory, including §9.1.6 ledger/peer stores) AND `EXT_CLEAR` (§9.1.5 §3.3)** both hold; a `DB_ABSENT` file alone is never eligible, and any O1–O8 location PRESENT/UNKNOWN ⇒ `QUARANTINE`; `DB_ABSENT` uses INTENT-bound B1/B2/B3 staging (S0–S4/P1–P4), a pre-DB lease, a post-DB `dev`/`ino` identity receipt, both source/destination directory fsyncs and atomic no-replace publish; `DB_BASELINE_EMPTY` uses direct mode; CLEAN carries an authenticated cleanup record; SQLite never creates canonical; zero-byte/partial/malformed canonical ⇒ `QUARANTINE`; the only counter exceptions are rows 8–9 and the only bootstrap partial states rows 11–12; no auto-create; no shutdown flag is evidence |
| MCP | Bootstrap file creation | Canonical path inspected read-only; `DB_ABSENT` staging uses B1, B2 lease before the DB, B3 identity receipt after the DB, exclusive create, one transaction, WAL checkpoint/clean close, destination and source directory fsyncs, atomic no-replace publish; `DB_BASELINE_EMPTY` direct mode; missing B2 with existing B1/DB, missing B3, replaced inode, MAC/field mismatch, receipt without DB, foreign empty DB, unsupported exclusive/no-replace/fsync/path primitives ⇒ `BOOTSTRAP_UNAVAILABLE`/`QUARANTINE`; no replacing rename, no `SQLITE_OPEN_CREATE`, no adoption of a zero-byte/foreign file; unkeyed `record_hash` is not authentication |
| MCP | Post-CLEAN cleanup | CLEAN carries `{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}`; row 6 permits no artifacts or a matching subset and cleans idempotently with per-step directory fsync; foreign/mismatched artifacts are row 7 `QUARANTINE`; a crash during authorized cleanup is resumed from CLEAN, not quarantined solely for the crash |
| MCP | Outbound ledger | Pre-send durable intent row with `event_id` + `seq`; outcome row (`2xx`/non-2xx/timeout/reset/`AMBIGUOUS`); ambiguous attempts resolved only by `event_id` |
| MCP | Event identity | Mandatory immutable `event_id`, immutable effect key, canonical payload binding, source identity; dedup scope includes `event_id`; payload hash never an identity |
| MCP | Peer delivery ledger | Signed, hash-chained, per-peer monotonic; completeness = contiguous seqs + chain from checkpoint to head; a bare attestation is not proof |
| MCP | Recovered tombstones | Permanent: a dedup key never expires while any backup, replay source, peer retry, delayed queue or restored snapshot could reintroduce the event; lost rows are never re-dispatched |
| MCP | Restore reconciliation | PM/operator-authorized audited record per admission with target key evidence and chain-verified ledger; no timeout releases service |
| MCP | Metric coverage | Per metric `COMPLETE` / `PARTIAL` / `UNAVAILABLE`; `null` ≠ `0` |
| CI | Test-classification manifest | Proposed `kf.test_classification/v1` (§14.10); not adopted (TBD-35) |
| Exec | Approval wait bound | 60 s |
| Exec | Lease epoch | Monotonic, per outbox row |
| Exec | Operator retry of uncertain non-idempotent effect | New `approval_ref` required |
| Exec | `effect_token` length | 128 bits, unique per execution |
| Exec | Worker termination grace on lease loss | 5 s (best effort) |
| Exec | `NOT_ENFORCEABLE` auto-retry after `EXEC_EFFECT_STARTED` | Forbidden |
| Exec | Idempotency reservation TTL | 10 min (released at abort) |
| Exec | Approval TTL | 5 min (independent of the 60 s wait) |
| Bridge | `allow_tls_only_reads` | `false` (audited; never for `mutate`/`destructive`) |
| Bridge | Command TTL: read / mutate / destructive | 24 h / 15 min / 5 min |
| Pairing | Nonce lifetime | 5 min |
| Pairing | Client cert lifetime | 30 days |
| Vault | KDF | scrypt, N=2^17, r=8, p=1 (low-RAM N=2^15) |
| Vault | Cipher | AES-256-GCM, 96-bit nonce, 128-bit tag |
| Vault | Subkey derivation | HKDF-SHA256 |
| Update | Previous trees retained | 1 (N-1) |
| Update | Epoch | Monotonic integer |
| Daemon | Shutdown deadline | 10 s |
| Performance | Idle phase / sampling | 10 min / 5 s |
| Performance | Load phase / sampling | 30 min / 5 s |

---

## 22. Changes from v1.1.0-spec

### 22.1 Mandatory corrections resolved

| Correction | v1.1.0 defect | v1.1.1 resolution |
|---|---|---|
| COR-01 | Synchronous `node:sqlite` risked the event loop | §8: dedicated DB worker, bounded queue, request/response protocol, transaction ownership, cancellation/timeouts, shutdown, backup |
| COR-02 | Clock skew and expiry conflated | §10.2: separate `issued_at` skew (±Δ) and `expires_at` authorization lifetime; offline queue survives until expiry; expired requires re-approval |
| COR-03 | Ordering/replay underspecified | §10.3: FIFO + bounded reorder window, gap policy, out-of-order approvals, duplicate idempotency keys, reconnect replay, atomic sequence/idempotency persistence |
| COR-04 | Ed25519 and TLS client certs conflated | §10.4: separate identity and channel keys, P-256 TLS default, compatibility matrix, rotation, pinning, revocation, fail-closed fallback |
| COR-05 | `busy_timeout` treated as sufficient | §8.5: bounded retry/backoff, typed terminal errors, transaction constraints, no-loss tests |
| COR-06 | Vault provisioning/limits undefined | §11.1: headless provisioning, AES-256-GCM, HKDF separation, rotation, recovery, backup, key loss, unattended-unlock impossibility, no zeroization promise |
| COR-07 | Consent record incomplete | §11.2: full grant schema, fail-closed evaluation, most-restrictive-wins, scrubbing ≠ consent, revocation/expiry, audit |
| COR-08 | Update trust/rollback undefined | §12: out-of-band anchor, signature+digest order, anti-rollback epoch, atomic swap, recovery journal, rollback integrity, bundle cannot self-anchor |
| COR-09 | Supervision called isolation | §9.2–9.3: `ISO_NONE`/`ISO_PROCESS`/`ISO_NAMESPACE`, Linux vs Termux vs Android matrix, `--max-old-space-size` is heap-only, fail closed |
| COR-10 | MCP claims unverified | §9.1/9.5: revision-specific headers verified against the published spec, transport separation, Origin validation, limits/timeout/backpressure/cancellation/sessions, implementation-specific items labelled |
| COR-11 | Runtime overstated | §3.2: `node:sqlite` is Stability 1.2 (Release candidate), synchronous; Node 24 primary, Node 26 conditional |
| COR-12 | Universal `<100 MB RSS` claim | §15: reproducible ARM64 Termux profile, idle/load durations and sampling, PSS/RSS, report-only baseline, explicit non-claims |

### 22.2 Other changes

| Area | Change |
|---|---|
| Vocabulary | Added §1 canonical terms (tiers, data classes, egress, capabilities, approval states, isolation levels, consent, command, errors); aliases forbidden. |
| Invariants | Consolidated as INV-01…INV-10 with enforcement and platform limitation per invariant. |
| Runtime | Added platform support matrix and the exact `node:sqlite` stability statement. |
| Architecture | Added Mermaid context diagram, trust zones, process/thread topology, acyclic dependency graph with layering rules, and a complete monorepo tree. |
| Modules | Added 13 module specifications with interfaces, dependencies, security boundaries, and measurable acceptance criteria; all marked PLANNED. |
| Testing | Added unit/integration/security/compatibility/performance matrix and release gates. |
| Process | Added milestones M0–M10 with entry/exit criteria, decision log D-01…D-15, risks R-01…R-25 (the register has since grown to R-01…R-31; §18 is authoritative), PM checklist, and error/default appendices. |
| Claims removed | Universal RSS ceiling; any implication of asynchronous SQLite; any implication that Termux is a strong sandbox; any MCP header/behaviour not verified against the spec; any promise of JS memory zeroization. |

### 22.3 Status of implementation

**Unchanged and explicitly zero.** No code, packages, scaffolding, CI runs, deployments, or
measurements were produced for v1.1.1 through v1.4.3. Every module remains `PLANNED`. No acceptance criterion has
been demonstrated. This version is a corrected design baseline only. **M0 remains open**; the patch
is submitted as `PATCH_READY_FOR_GPT6_REVIEW`.

### 22.4 Patch v1.1.2 rev 2 (review patch)

| # | Change | Sections |
|---|---|---|
| C1 | `ffmpeg` declared an optional **external OS executable** (not a TypeScript, Rust, or Python runtime dependency); absence fails closed. Windows/macOS IPC peer-credential tracked under R-13. | §0.3, §7.2, §7.13, §9.3, §17 (D-05), §18 (R-13) |
| C2 | `mcp-servers → contracts` (L2 → L0) edge added; the L2 → L0 rule is stated so T-INT-01 matches §5.1. | §5.1, §5.2 |
| C3 | Channel binding required for all command classes; exporter preferred; certificate binding was treated as a fallback tier. **Superseded by v1.1.3 F1**: RFC 5929 certificate binding is not a session binding and is no longer accepted. | §10.4.3, §20, §21 |
| C4 | Android `minSdk` 26 (tentative); `targetSdk` TBD pending device/toolchain validation. | §10.4.4, §23 #8 |
| C5 | Chief Architect review state recorded as `REQUEST_CHANGES` / `PENDING` full-document audit; no approval claimed. | §0.1, §0.1.1, §16 (M0), §19.7, §23 #20 |

### 22.5 Patch v1.1.3 (GPT-6 audit corrections F1–F4)

| # | Finding | Change | Sections |
|---|---|---|---|
| F1 | Channel binding was not standards-accurate; certificate binding was treated as a session binding | Replaced with RFC 9266 `tls-exporter` (label `EXPORTER-Channel-Binding`, zero-length context, 32 bytes); `tls-server-end-point` explicitly rejected as a session binding; `mutate`/`destructive` fail closed with `KF_ERR_CB_UNAVAILABLE`; reads-only audited opt-in; local probe evidence labelled as a probe | §10.4.3, §10.4.6, §20, §21, §22.4 (C3 note) |
| F2 | Offline queue and session proof were conflated | Split `CommandIntent` (durable, signed) from `SessionProof` (ephemeral, never persisted); defined reconnect rebinding against a fresh exporter and fresh daemon nonce; defined tamper/replay/expiry/duplicate/approval semantics; added acceptance tests | §1.8, §10.2, §10.3, §10.5, §13.4, §14.2, §14.3 |
| F3 | MCP revision history and session semantics were incomplete/incorrect | Added `2025-11-25`; recorded that `2026-07-28` is stateless (no sessions, no `Mcp-Session-Id`, no `initialize`, `server/discover`, no `ping`); separated protocol session, transport connection, and application connection record; revision-keyed lifecycle and cancellation | §9.1, §9.5, §9.6, §9.7, §14.4 |
| F4 | Cross-document consistency and tests | Updated contracts, module interfaces, diagram edge, trust boundary, threat model, error taxonomy, defaults, test matrix, acceptance criteria, TOC, references | §4.1, §7.1, §7.2, §7.7, §7.12, §13.3, §14.2–14.4, §20, §21, §25 |

### 22.6 Patch v1.1.4 (GPT-6 security review corrections B1–B4)

| # | Finding | Change | Sections |
|---|---|---|---|
| B1 | Approval race and context drift | Explicit 7-state machine with allowed transitions and terminal immutability; write-once binding tuple (`command_id`, `device_id`, `daemon_id`, `task_id`, `tool_id`, `canonical_args_hash`, `intent_hash`, `approval_ref`, expiry); compare-and-set single-use consumption (originally written as the effect UoW; corrected in v1.1.6 B10); no revival | §1.5, §7.2, §8.4, §10.3, §10.3.1, §10.5, §13.4, §20, §21 |
| B2 | Sequence gap recovery | Expired intent rejection never advances the watermark; device-signed tombstone and bounded authenticated resync are the only advancement paths; `NEEDS_REPAIR` after policy bounds; unauthorized advancement impossible | §8.4, §10.3.2, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B3 | Nonce atomicity | `daemon_nonce` consumption is a compare-and-set in the same UoW as sequence, idempotency, approval, execution/outbox, and audit (corrected in v1.1.6 B10); concurrent replay has exactly one winner | §8.4, §10.3, §10.3.3, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B4 | Consistency | Stale v1.1.2 self-references updated; R-15 included in every residual-risk range and PM record; cross-references and acceptance-test mappings re-checked | §0.3, §6, §15, §16, §19, §22, §23 |

### 22.7 Patch v1.1.5 (GPT-6 full-document audit corrections B5–B9)

| # | Finding | Change | Sections |
|---|---|---|---|
| B5 | TLS connection lifecycle | One authentication per TLS connection; explicit phase table and state diagram; exporter derived once, memory-only, discarded at close; second command rejected; reconnect always fresh; fail closed; Node documented+probe vs Android unverified | §10.3, §10.3.4, §10.4.3, §10.4.6, §10.4.7, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B6 | MCP 2026-07-28 header contract | Exact `MCP-Protocol-Version` / `Mcp-Method` / `Mcp-Name` / `Mcp-Param-{Name}` applicability; `-32020`/`-32022`; sentinel `=?base64?…?=`; case rules; duplicate/unexpected rejection; older-revision behaviour; negative tests | §9.1, §9.5, §9.7, §14.2–14.4, §20, §21 |
| B7 | DB transaction vs external effects | Durable execution/outbox; ten execution states at v1.1.5 (eleven after v1.1.6); crash-window table; reconciliation; retry policy; no exactly-once external claim; UoW cannot roll back external effects | §8.4, §8.13, §10.3, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B8 | Duplicate replay | Separate first-execution and duplicate-replay paths; no consumption/advance/effect on replay; conflict and in-flight rules; uniqueness and CAS predicates | §10.3.4, §10.3, §10.5, §14.2–14.4, §20 |
| B9 | Approval vs execution state | Separate namespaces; `PENDING` is approval-only; execution states all `EXEC_`; terminal immutability preserved | §1.5, §8.13, §10.3.1, §10.5, §13.4 |

### 22.8 Patch v1.1.6 (GPT-6 audit corrections B10–B13)

| # | Finding | Change | Sections |
|---|---|---|---|
| B10 | SQLite vs external effects contradiction | Approval consumed with durable authorization/dispatch intent, never with the effect; authorization UoW commits before any effect; dispatcher fencing (`lease_epoch`); result in a separate transaction; operator recovery; crash/lease/reconciliation rules | §1.5, §8.4, §8.13, §10.3, §10.3.1, §10.3.3, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B11 | Execution `PENDING` ambiguity | Added `EXEC_WAITING_APPROVAL`; 60 s bound, late approval, cancellation, reconnect resume, terminal immutability; namespaces never compared | §1.5, §8.13, §10.3, §10.3.1, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B12 | MCP header precision | Exact applicability, `Mcp-Param` null/absent matrix, full encoding rules (control/whitespace/sentinel), numeric integer comparison, normative vs KyawForge strict, citations and revision-specific negatives | §9.1, §9.7, §14.2–14.4, §20, §21, §25 |
| B13 | Product UI/UX architecture | New §24: surfaces, desktop/Android IA, design system, components, motion, responsive, accessibility, UI security, UX states, contracts, design-review gate, ACs and tests | §24, §14.7, §18 (R-17), §19 |

### 22.9 Patch v1.1.7 (GPT-6 audit corrections B10–B13, round 2)

The PM re-used labels B10–B13 for this round; §22.8 records the v1.1.6 round. Round-2 IDs are
marked `r2` in this table and in the traceability matrix.

| # | Finding | Change | Sections |
|---|---|---|---|
| B10r2 | Outbox / external effects | DB boundary restated; effect-boundary fencing classes (`TARGET_ENFORCED`/`NOT_ENFORCEABLE`), `effect_token`, stale-worker race analysis, no local-preflight claim, at-most-once tradeoff, crash/race ACs and tests | §7.2, §8.13, §10.3, §13.4, §14.2–14.4, §20, §21 |
| B11r2 | Approval / execution states | Two state machines; two timers (60 s wait vs 5 min TTL); entry/owner/resume; waiting transition table; reservation/consumption timing; late/cancel/restart/duplicate/context rules; ACs and tests | §1.5, §8.13, §10.3, §10.3.1, §10.5, §13.4, §14.2–14.4, §20, §21 |
| B12r2 | MCP headers | Request-vs-notification scope; invalid `x-mcp-header` tool exclusion; precedence as local policy; vectors V1–V20; ACs and tests | §9.1, §9.7, §14.2–14.4, §20, §21, §25 |
| B13r2 | UI/UX and accessibility | Measured token pairs and dual focus ring; audit-vs-recomputation note; PC/Android/CLI screen responsibilities; permission/plugin states; ACs and tests | §24.5, §24.2–24.4, §24.11, §24.14–24.15, §18 (R-18), §19 |

### 22.10 Patch v1.1.8 (GPT-6 audit corrections C1–C5)

| # | Finding | Change | Sections |
|---|---|---|---|
| C1 | TH-34 overclaimed external fencing | TH-34 limited to DB result/state writes; external stale-worker risk remains TH-36 with `TARGET_ENFORCED`/`NOT_ENFORCEABLE` and no false `ENFORCED` claim | §13.4, §8.13, §10.5, §14.3, §20 |
| C2 | Restart/TTL/waiter determinism | Boot recovery checks cancellation, intent expiry, approval terminal, approval TTL, waiter deadline, context in fixed order; precedence, boot CAS, races, no consumption after expiry/terminalization | §8.13, §10.5, §13.4, §14.2–14.4, §20 |
| C3 | Notification header normativity | Normative text quoted; ambiguity labelled; KyawForge requirement moved to local policy with an interop flag (narrowed to a scoped profile by v1.1.9 C6) | §9.1, §9.7, §14.3–14.4, §20, §21, §25 |
| C4 | Error precedence contradiction | Single local order: Origin → version presence (`-32020`) → version support (`-32022`) → method headers; V19/V21/V22 consistent; test added | §9.1, §9.7, §14.3, §20 |
| C5 | Document integrity | Stale self-references corrected; line-count method defined; AC/test totals reconciled across files | §0.3, §6, §10.4.7, §15.3, §16, §19.1, §24.1, companion files |

### 22.11 Patch v1.1.9 (GPT-6 audit correction C6 and full regression)

| # | Finding | Change | Sections |
|---|---|---|---|
| C6 | Notification POST validation bypass | Replaced the blanket `allow_unversioned_notifications` bypass with a profile-scoped admission model: exact peer/endpoint/method binding, default off, only version presence relaxed; full fail-closed pipeline; notification class constraints; privileged methods forbidden; 202 semantics; 25 vectors; ACs/tests/threats | §9.1, §9.1.1, §9.7, §13.4, §14.2–14.4, §20, §21, §25 |
| Regression | C1–C5 re-verified | TH-34 DB-only; restart precedence/CAS; C3 normative/local split (further narrowed by C6); C4 precedence; C5 references and counts | §8.13, §9.1, §13.4, §19, §22 |

### 22.12 Patch v1.2.0 (GPT-6 audit corrections C7–C8 and full regression)

| # | Finding | Change | Sections |
|---|---|---|---|
| C7 | Header/`_meta` version consistency | Two version sources defined; normative request equality vs local notification policy; full state matrix; no coercion; V48–V60 | §9.1.1, §9.7, §14.3, §20 |
| C8 | Admission audit before dispatch | Durable `notification_admissions` row committed before handler; fail-closed 503; separate completion; crash/recovery; dedup; audit content/retention; V61–V70 | §9.1.1, §9.7, §13.4, §14.2–14.4, §20, §21 |
| Regression | C1–C6 re-verified | TH-34 DB-only; restart/TTL; normative/local; precedence; references; C6 no bypass | §8.13, §9.1, §13.4, §19, §22 |

### 22.13 Patch v1.2.1 (GPT-6 audit corrections C8-A/C8-B)

| # | Finding | Change | Sections |
|---|---|---|---|
| C8-A | Recovery claim/single dispatch | Durable claim CAS with unique token + monotonic epoch; claim → DISPATCHED → handler → completion ordering; lease expiry/fencing; crash-window table; idempotent vs non-idempotent recovery; no exactly-once external claim | §9.1.1, §13.4, §14.2–14.4, §20, §21 |
| C8-B | Concurrent duplicate admission | Canonical body hash and dedup key; one `BEGIN IMMEDIATE` tx with expire+insert; partial unique index on active key; conflict → existing `admission_id`/202; bounded busy retry; pruning cannot reopen race | §9.1.1, §13.4, §14.2–14.4, §20, §21 |
| Regression | C1–C7 re-verified | C7 PASS preserved; C1–C6 invariants intact | §8.13, §9.1, §13.4, §19, §22 |

### 22.14 Patch v1.2.2 (GPT-6 audit corrections to C8-A)

| # | Finding | Change | Sections |
|---|---|---|---|
| C8-A.1 | Expired `CLAIMED` could not be reclaimed (SQL only matched `ADMITTED`) | Added a separate reclaim CAS for expired `CLAIMED` with dispatch-not-started and idempotent-contract predicates; non-retryable expiry CAS to `UNKNOWN`; recovery startup algorithm | §9.1.1, §13.4, §14.2–14.4, §20, §21 |
| C8-A.2 | `claim_token` used as effect idempotency key (unstable across attempts) | Added immutable `effect_idempotency_key` per admission, unique and persisted before dispatch; `claim_token` is per-attempt only; `claim_epoch` fences DB writes | §9.1.1, §13.4, §14.2–14.4, §20, §21 |
| Regression | C1–C8 re-verified | C7 PASS; C8-B dedup transaction/index/window/pruning preserved | §8.13, §9.1, §13.4, §19, §22 |

### 22.15 Patch v1.2.3 (GPT-6 audit corrections C8-A.3/C8-A.4)

| # | Finding | Change | Sections |
|---|---|---|---|
| C8-A.3 | Expired lease could pass the dispatch gate: the `CLAIMED → DISPATCHED` CAS omitted `claim_lease_expires_at > :now`, so a worker waking after lease expiry could dispatch before a recovery worker reclaimed | Gate now atomically requires the live-lease predicate plus token/epoch/`dispatch_started_at IS NULL`; one authoritative `:now` read inside `BEGIN IMMEDIATE` (never pre-lock, never carried across a retry); `claim_lease_guard_ms` bound; zero rows = no handler, no effect, stale worker stops; gate/reclaim mutual-exclusion proof; five dispatch races; renewal cannot revive an expired lease; lease never gates completion; no auto-retry after `DISPATCHED`; outbox effect-start gate aligned | §8.13, §9.1.1, §9.7, §13.4, §14.2–14.3, §20, §21 |
| C8-A.4 | V93 said "re-dispatch with same `claim_token`", contradicting fresh-token-per-attempt identity and the immutable `effect_idempotency_key` | V93 and its vector/table/narrative references corrected: a retry uses a **new** `claim_token` and `claim_epoch+1` with the **same** immutable `effect_idempotency_key` and immutable `admission_id`; no retry reuses an old token | §9.1.1, §9.7, §13.4, §14.2–14.3 |
| Regression | C1–C8 re-verified | C6 no-bypass, C7 header/`_meta` consistency, C8-B atomic dedup/index/window/pruning, durable audit-before-dispatch, and every C8-A distinction preserved | §8.13, §9.1, §13.4, §19, §22 |

### 22.16 Patch v1.2.4 (GPT-6 audit correction C9)

| # | Finding | Change | Sections |
|---|---|---|---|
| C9 | The gate success row said the worker "invokes the handler exactly once", while crash window 5 / V89 allow a crash after the `DISPATCHED` commit and before the call, i.e. **zero** invocations. The two statements contradicted each other | Gate commit now **authorizes at most one handler invocation attempt** and performs none by itself; rules A–H and the three-counter model (`gate_commits`, `invocation_attempts`, `external_effects`) added; crash-window table re-columned to "gate commits → invocation attempts" with row 11 (zero-invocation kill); state machine, commit ordering, recovery algorithm, V89/V120, and AC-exec-02 aligned; invocation wording audited across the document; V121–V127, AC-mcp-105…112, T-INT-94…97, T-SEC-79, TH-56, R-28, §21 defaults | §9.1.1, §9.7, §13.4, §14.2–14.3, §18, §20, §21 |
| Regression | C1–C8 re-verified | C8-A.3 live-lease gate/`:now`/zero-row semantics, C8-A.4 token rotation with immutable effect key, C8-B dedup, C7 header/`_meta`, C5 audit-before-dispatch, no retry after `DISPATCHED`, no exactly-once external-effect claim | §8.13, §9.1, §13.4, §19, §22 |

### 22.17 Patch v1.2.5 (GPT-6 audit corrections: C9 test wording, non-AC classification)

| # | Finding | Change | Sections |
|---|---|---|---|
| C9.1 | T-INT-94 said "Gate commit authorizes one attempt; exactly one attempt begins", which implies a guarantee that contradicts C9 and AC-mcp-105/106 | T-INT-94 retitled to the normal path only ("after a successful gate commit, the worker begins one handler invocation attempt") and scoped in the `Proves` cell; V121 marked "normal path only (no crash)"; crash-after-commit (T-INT-95), crash-during-handler/completion-failure (T-INT-96), restart/recovery (T-INT-97), and repeated/concurrent scans (new T-INT-98) remain separate tests; full-document audit found no other test, vector, AC, or prose implying a guaranteed invocation | §9.1.1, §14.2–§14.3 |
| C9.2 | 17 test definitions had no AC reference and no explicit classification, so "all tests map to ACs" was ambiguous | Every test now belongs to exactly one class. T-SEC-20 is genuinely mapped to AC-bridge-19 ("no certificate-only path"); 16 tests are classified as non-AC verification obligations (`ARCH`, `THREAT`, `COMPAT`, `PERF`) with source section, threat/risk/decision, method, and expected evidence in §14.9; §14.8 states both counts and forbids dual or missing classification; definition tables carry `**NON-AC (<CLASS>)**` markers | §14.2–§14.9 |
| Regression | C1–C9 re-verified | C9 at-most-once attempt model unchanged; C8-A.3, C8-A.4, C8-B, C7, C6, C5 preserved | §8.13, §9.1, §13.4, §19, §22 |

### 22.18 Patch v1.2.6 (GPT-6 audit correction C9.3)

| # | Finding | Change | Sections |
|---|---|---|---|
| C9.3 | The crash-window counter column reported `1 → 1` for rows where no successful `DISPATCHED` gate commit occurred (claim commit, reclaim, stale wake), and the counter scope was not defined | Normative counter glossary with per-worker/per-admission/per-epoch deltas, increment/exclusion rules, and invariants `invocation_attempts ≤ gate_commits ≤ 1`, `Σ_w gate_commits ≤ 1`; crash-window table rebuilt with an explicit Subject column, scenario labels A–G, no default `1 → 1`, and split original/replacement worker rows; vectors V89–V91, V111–V114, V117, V119 aligned; V128–V134 added; AC-mcp-113/114, T-INT-99/100, T-SEC-80, TH-57, R-30, §21 counter defaults | §9.1.1, §9.7, §13.4, §14.2–14.3, §18, §21 |
| Regression | C1–C9.2 re-verified | Live-lease gate, token rotation, C8-B dedup, C7 matrix, C6 fail-closed, C9 at-most-once attempt model and two-class test coverage preserved | §8.13, §9.1, §13.4, §19, §22 |

### 22.19 Patch v1.2.7 (C9.3 terminology precision)

| # | Finding | Change | Sections |
|---|---|---|---|
| C9.3-w | "Stale worker **opens** the gate" / "Gate CAS affects 0 rows" could be read as a successful gate open or commit by the stale worker | Every stale-worker gate event now reads **"attempts the dispatch-gate CAS; zero rows affected; no gate commit; no handler invocation; counters `0 → 0`"**: crash-window row 5 (scenario C), row 10 (scenario G), RACE-1…RACE-3, and vectors V100, V111, V112, V113, V131. No counter value, table structure, glossary rule, equation, AC, test, vector ID, or C1–C9.2 requirement changed | §9.1.1, §14.2–§14.3 |
| Regression | C9.3 and C1–C9.2 re-verified | A–G values unchanged; W1/W2 rows separate; `invocation_attempts ≤ gate_commits ≤ 1` and `Σ_w gate_commits ≤ 1`; 317 ACs, 240 tests, 224 AC-linked + 16 non-AC | §9.1.1, §14.2–§14.9, §22 |

### 22.20 Patch v1.2.8 (decision-readiness package; no TBD closed)

| # | Item | Change | Sections |
|---|---|---|---|
| R-26 / TBD-32 | Lease-guard timing assumptions | Guard model stated as unvalidated candidate; three derivations (measured p99.9+margin, static `lease_ms/8`, bounded adaptive) presented without selection; guard bounds and fail-closed rules; measurement protocol introduced (interval definition **superseded by §22.21: the guarded interval is `P − S`, lock wait excluded**); **TBD-32 stays OPEN** | §9.1.1, §15.6, §23.1 |
| R-28 / TBD-34 | Invocation-accounting report format | Proposed `kf.invocation_accounting/v1` with per-worker/epoch fields, `partial`/`null` semantics, redaction, retention, integrity hash; gate commit ≠ invocation ≠ effect enforced; **TBD-34 stays OPEN** | §9.1.2, §23.2 |
| R-29 / TBD-35 | Machine-checkable test classification | Proposed `kf.test_classification/v1` manifest and `KF_CHK_*` checker contract with 11 failure codes, 7 fixtures and 10 acceptance cases as specifications only; **TBD-35 stays OPEN** | §14.10, §23.3 |
| R-30 / TBD-36 | Counter telemetry/audit schema | Proposed `kf.counter_event/v1` with gate attempt vs commit, `cas_affected_rows`, invocation-start, outcome/UNKNOWN, `seq` ordering, dedup, gap handling, retention; invariants I1–I6 (classification superseded by §22.22: D1–D3 / P1 / T1–T3); **TBD-36 stays OPEN** | §9.1.3, §23.4 |
| Dependency | R-23 / R-25 interaction | Guard size drives reclaim rate; reclaims are limited to `TARGET_ENFORCED_IDEMPOTENT` and raise R-23/R-25 exposure; measurement must report reclaim rate; TBD-31 remains a prerequisite | §23.4 |
| Regression | C9.3 + C1–C9.2 | Glossary, equations, A–G values, W1/W2 rows, V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80, 317 ACs / 240 tests / 224 + 16 — all unchanged; no AC, test, vector or error code added | §9.1.1–§9.1.3, §14, §20, §21 |

### 22.21 Patch v1.2.9 (targeted corrections: R-26 interval, R-30 durability split)

| # | Blocker | Change | Sections |
|---|---|---|---|
| R-26 | The guard was measured over `S0 → P`, including pre-sample lock wait, although `:now` is sampled only after the write lock is held | Timeline `S0 → L → S → C → P` defined; **guarded interval is `P − S`**; `t_wait = L − S0` explicitly excluded with the safety argument (long wait ⇒ smaller remaining lease ⇒ 0-row CAS); clock-regression and boundary rules restated; measurement matrix now reports `t_guard` only, with `max` plus p99.9 and a reject-above-cap rule; **TBD-32 stays OPEN** | §9.1.1, §15.6, §21 |
| R-30 | `GATE_ATTEMPT` was specified inside the gate transaction while telemetry failure must not change authorization | Explicit durability split: authoritative row state + admission/audit record in the transaction (fail closed) vs best-effort telemetry emitted **after** the transaction (never rolls back or blocks); attempts are not authoritative; `gate_commits` derived from rows; missing events ⇒ `null`/`partial`, never `0`; invariants split into authoritative A1–A3 and telemetry-only T1–T3 (`NOT_EVALUATED` when incomplete) — classification superseded by §22.22 (D1–D3 / P1 / T1–T3); new **decision 25** for authoritative per-attempt audit; **TBD-36 stays OPEN** | §9.1.2, §9.1.3, §21, §23.5 |
| Regression | C9.3 + C1–C9.2 | No counter meaning, equation, A–G value, W1/W2 row, vector, AC, test or error code changed | §9.1.1–§9.1.3, §14, §20, §21 |

### 22.22 Patch v1.3.0 (three targeted corrections)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | R-26 said a backward wall-clock step makes leases "expire sooner … safe direction" — the opposite is true | Rule 8 added: a smaller `:now` makes a fixed expiry appear **later**, so apparent liveness is **extended**; this is a safety hazard. Detection uses a persisted `now_high_water` plus wall-vs-monotonic delta comparison; on regression, or when it cannot be ruled out, **no gate CAS is attempted** until `:now ≥ now_high_water`; affected attempts affect 0 rows with cause `CLOCK_UNSAFE`; monotonic clocks are never compared with persisted lease timestamps | §9.1.1, §15.6, §21 |
| 2 | R-30 derived `gate_commits` from rows but nulled it whenever telemetry was partial | `gate_commits` defined per `(admission, epoch)` from the row (`dispatch_started_at IS NOT NULL` ⇒ 1; row present with NULL and terminal/closed ⇒ 0; row unavailable ⇒ `null`, never 0); per-worker attribution authoritative only for the row's current epoch; `gate_attempts` remains telemetry-only; **per-metric `coverage`** (`COMPLETE`/`PARTIAL`/`UNAVAILABLE`) with rules R9/R10 so optional telemetry partiality cannot null `gate_commits` | §9.1.2, §18, §21 |
| 3 | A3 labelled `invocation_attempts ≤ gate_commits ≤ 1` "authoritative" although invocation counts come from best-effort events | Invariants reclassified: **D1–D3** DB-authoritative (single `dispatch_started_at`, `Σ_w ≤ 1`, no requeue of `DISPATCHED`, token/epoch completion), **P1** normative protocol rule (invocation only after a durable commit, at most one attempt per worker/epoch, evidence is telemetry), **T1–T3** telemetry-observed and `NOT_EVALUATED` when incomplete; missing invocation events ⇒ `null` + `PARTIAL`, inequality not claimed as verified | §9.1.3, §9.1.2 |
| Regression | C9.3 + C1–C9.2 | No counter meaning, equation, A–G value, W1/W2 row, vector, AC, test or error code changed | §9.1.1–§9.1.3, §14, §20, §21 |

### 22.23 Patch v1.3.1 (consolidated corrections)

| # | Finding | Change | Sections |
|---|---|---|---|
| A | R-26 high-water binding had no storage, scope, restart/restore or recovery contract | §9.1.4 defines `kf_clock_guard` (single row, DB scope), transactional advance-before-CAS, rollback consistency, restart/replacement/restore/rollback/bootstrap behaviour, and a **proposed** rebaseline procedure that invalidates every live claim before the baseline moves; authority left to PM decision §23.6 and tooling to TBD-37. Fail-closed is retained wherever continuity cannot be established. **Superseded by §22.24**: recovery is now a restart under the run-scoped lease rule | §9.1.1, §9.1.4, §15.6, §21, §23.6 |
| B | PM Decision 20 still referenced v1.2.7/v1.2.8 | Decision 20 rewritten: reviewers record findings only, cannot approve, accept risk, close M0 or authorise M1; the current package is v1.3.1; documentation review is explicitly not PM acceptance | §23 (#20) |
| C | §19.6 accepted "R-01…R-25", omitting R-26…R-30 | §19.6 now enumerates every ID in the §18 register (R-01…R-31) with status `OPEN — not PM-accepted` and PM-only authority; §18 adds R-31 (rebaseline misuse); §23 #19 rewords its recommendation as advice | §18, §19.6, §23 (#19) |
| Regression | C9.3 + C1–C9.2 | No counter meaning, equation, A–G value, W1/W2 row, vector, AC, test or error code changed | §9.1.1–§9.1.4, §14, §20, §21 |

### 22.24 Patch v1.3.2 (R-26 clock-continuity correction)

| # | Finding | Change | Sections |
|---|---|---|---|
| C1–C3 | v1.3.1 implied that `now_high_water` plus a monotonic comparison makes clock regression detectable in general. It does not: a rollback to a value **at or above** the persisted high-water, after an idle window, is invisible to persisted state | §9.1.4 states the three detection claims with their proofs and limits, and walks the review's 10:00 → 10:05 idle → 10:03 → restart case step by step, concluding **not detectable**. Rule 8 no longer implies general detection | §9.1.1, §9.1.4 |
| Lease safety without continuity | Safety previously depended on a clock assumption that cannot be discharged | New **run-scoped lease rule**: at DB-worker start, before any claim or gate CAS, invalidate every pre-restart claim (`CLAIMED` reclaimed only for idempotent contracts, else `UNKNOWN`; `DISPATCHED` → `UNKNOWN`), then rebaseline `now_high_water` and increment `rebaseline_count` in the same transaction, audited. No lease can predate the baseline, so no rollback can resurrect one; no trusted time source is needed | §9.1.4, §9.1.1 (crash rows 2–3, startup algorithm), §21 |
| Recovery | The manual rebaseline was unauthorised and could not be proven | Recovery is now a **restart**, not a privileged command. No manual rebaseline path exists. Preserving leases across a restart would need an independent trusted time source, which the baseline does not have | §9.1.4, §23.6 |
| ACs / tests / vectors | The new rule had no coverage | AC-mcp-115 (ordering), AC-mcp-116 (atomic rebaseline + V136 limit), T-INT-101, T-INT-102, V135, V136. Counts move 317→319 ACs and 240→242 tests (224→226 AC-linked, 16 non-AC unchanged) | §9.7, §14.2, §14.8 |
| R-31 | The risk text described a different hazard | R-31 now names the undetectable idle-window rollback and records the mitigation plus its OPEN status | §18 |
| Regression | C9.3 + C1–C9.2 | Counter values, A–G, W1/W2, V128–V134, AC-mcp-113/114, T-INT-99/100, T-SEC-80 unchanged; no new threat or risk ID | §9.1.1–§9.1.4, §14, §20, §21 |

### 22.25 Patch v1.3.3 (restore / anti-rollback correction)

| # | Finding | Change | Sections |
|---|---|---|---|
| A | A restored backup can resurrect a pre-snapshot `ADMITTED` row whose effect already ran, and can drop post-snapshot admissions; startup invalidation proves neither | §9.1.5 states why database-local state cannot prove freshness, enumerates H1–H3, and declares arbitrary restore **not supported** as recovery. `RESTORE_QUARANTINE` (NORMAL/QUARANTINE/RECONCILING) blocks admission, claim, dispatch and completion; POSTs return 503 `KF_ERR_RESTORE_QUARANTINE`; the gate asserts the state before the CAS | §9.1.1, §9.1.5, §20, §21 |
| Fence | No out-of-rollback marker existed | Optional continuity fence `{db_uuid, generation, clean_shutdown}` outside the database and excluded from backups; missing/unreadable/mismatched/older ⇒ quarantine; limitation stated (a full-directory restore defeats it). **Superseded by §22.26**: the anchor lives outside every supported rollback domain and `clean_shutdown` is no longer evidence | §9.1.5, §21 |
| Reconciliation | No safe exit path existed | Audited, PM/operator-authorized reconciliation: target evidence per immutable effect key, peer gap attestation, outcomes `CONFIRMED`/`DENIED`/`UNKNOWN`, release only when nothing is unresolved, no timeout resume | §9.1.5, §23.7 |
| Coverage | The policy had no checks | AC-mcp-117/118/119, T-INT-103/104/105, V137–V140, `KF_ERR_RESTORE_QUARANTINE`, R-32 (register 31→32) | §9.7, §14.2, §14.8, §18, §19.6, §20 |
| Regression | C9.3 + C1–C9.2 | No counter value, A–G row, vector V128–V136, AC-mcp-113/114/115/116, T-INT-99/100/101/102, T-SEC-80, or C8/C7/C6/C9 wording changed | §9.1.1–§9.1.5, §14, §20, §21 |

### 22.26 Patch v1.3.4 (restore safety: anchor, H2 completeness, contradictions)

| # | Finding | Change | Sections |
|---|---|---|---|
| A | A fence inside the data directory is rolled back with it, so a full-directory restore could falsely pass | §9.1.5 now requires an **out-of-rollback trust anchor** (`db_uuid`, `run_counter`, `last_run_id`) with placement, authority, monotonicity, durability, availability, loss and backup/restore rules; the boot protocol compares counters with explicit crash windows; **anchor ahead of the database ⇒ quarantine**; a missing anchor on a non-empty database never auto-creates. Detection is stated as impossible when the anchor is inside the rollback domain, and that configuration is declared unsupported | §9.1.5, §21, AC-mcp-118, V141–V142 |
| B | Peer "gap attestation" was treated as proof for H2 | H2 now requires a signed, hash-chained, contiguous peer ledger from the stored checkpoint to the peer's head; completeness is proven by chain verification, not assertion. Post-checkpoint 2xx entries absent from the database become **recovered tombstones** (`UNKNOWN`, dedup active 90 days) so a re-delivery is 202-without-dispatch; gaps, duplicates, out-of-order records, unavailable or untrusted peers keep quarantine; lost rows are never re-dispatched | §9.1.5, §21, AC-mcp-120, V143–V144 |
| C | §9.1.5 allowed `clean_shutdown=false` to yield `NORMAL`, AC-mcp-118 required a recorded clean shutdown | `clean_shutdown` is removed as evidence; the decision is the anchor counter/run-id comparison, and absent/false/unknown evidence cannot produce `NORMAL`. AC, table, tests and vectors now agree | §9.1.5, §9.7, §14.2 |
| D | Safety text was written as adopted policy while §23.7 said a PM decision was required | §9.1.5 opens with an explicit split: fail-closed safety is normative in this draft; anchor type, unanchored mode and release authority are PM decision 27 and **not adopted**. §23.7 records the split and five anchor options | §9.1.5, §23.7 |
| Regression | C9.3 + C1–C9.2 | No counter value, A–G row, V128–V140, AC-mcp-113…119 semantics, T-INT-99…105, T-SEC-80, C8/C7/C6/C9 changed | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.27 Patch v1.3.5 (boot state machine, ledger completeness, identity, tombstones)

| # | Finding | Change | Sections |
|---|---|---|---|
| A | Equal counters with a different run id could be retried as an "interrupted boot" and authorise processing | Boot is now an **exact-pair** state machine with a durable `phase=INTENT` record: only the recorded `(k+1, run_id)` intent may be resumed; equal counters with a different id, anchor ahead, database ahead without a matching intent, missing/corrupt anchor on a non-empty database, and decreasing counters all `QUARANTINE`. Write ordering, atomicity limits, boot locking, monotonicity, crash windows and operator recovery are specified; DB+anchor rollback is stated as **undetectable** and unsupported. **Refined by §22.28**: the two exact INTENT pairs are the only anchor-ahead/database-ahead exceptions | §9.1.5, §21, AC-mcp-121, V145–V147 |
| B | A signed chain proves integrity of the records presented, not that every outbound attempt was recorded | Added small §9.1.6: a **durable pre-send intent** per attempt (so every attempt is recorded locally), the peer's chain anchored against a **checkpoint stored in the out-of-rollback anchor**, explicit honest-vs-Byzantine threat split, and the rule that an unprovable history keeps quarantine | §9.1.6, §21, AC-mcp-120/122/124, V148, V150 |
| C | `admission_id` was optional in ledger entries; payload hashes risked being treated as identity | `event_id` is now mandatory and immutable on every safety-critical record, with the immutable effect key, canonical payload binding and source identity; inventory dedup scope includes `event_id`; identical payloads remain distinct events; missing or conflicting identity is fail-closed | §9.1.6, AC-mcp-123, V149 |
| D | "dedup active 90 days" contradicted "lost effect can never be dispatched again" | Recovered tombstones are **permanent**: a dedup key never expires while any backup, replay source, peer retry, delayed queue or restored snapshot could reintroduce the event; a bounded horizon is admissible only with enforceable controls and tests, which do not exist | §9.1.6, §21, §23.7 |
| Regression | C9.3 + C1–C9.2 | No counter value, A–G row, V128–V144, AC-mcp-113…120 semantics, T-INT-99…107, T-SEC-80, C8/C7/C6/C9 changed | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.28 Patch v1.3.6 (boot classification reconciled; no intent replacement)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | AC-mcp-118 said `A.run_counter > D.run_counter` always quarantines, contradicting the §9.1.5 INTENT exception for a crash before the database commit | One **canonical boot table** (11 rows) in §9.1.5 §4 is now the only rule: rows 1–2, 4, 7, 9, 10 quarantine; row 3 is `BOOT_FRESH`; row 5 is `BOOT_RECOVERY_PRE_DB_COMMIT`; row 6 is `BOOT_RECOVERY_POST_DB_COMMIT`. §4.1 states the single narrow exception: anchor-ahead is permitted **only** in row 5 and database-ahead **only** in row 6, both with `phase=INTENT` and exact completed+intent pairs. AC-mcp-118 and AC-mcp-121 rewritten to match | §9.1.5, §9.7, §21 |
| 2 | The algorithm could generate a new `run_id` while an INTENT was pending and could overwrite it on retry | §9.1.5 §4.2–§4.5 define three mutually exclusive branches with pseudocode: PRE_DB_COMMIT reuses the persisted intent and performs the pending database transaction once; POST_DB_COMMIT performs **no** database mutation and only marks the same intent CLEAN; BOOT_FRESH generates a run id **only** after a CLEAN exact pair. Prohibitions: no intent replacement, deletion, re-signing or supersession; no fresh boot while INTENT is pending | §9.1.5 |
| 3 | Coverage and references were split between prose and the AC | T-INT-106/108 rewritten, T-INT-111 added (concurrent boot + idempotent retry), V151–V154 added (PRE/POST recovery, wrong pair, concurrency); V145/V146 kept and clarified; §21 anchor row, R-32 mitigation, §22.27 record and AC-118/121 aligned; counts updated 250→251 tests, 234→235 AC-linked | §9.7, §14.2, §14.8, §18, §21, §22.27 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB-authoritative counters, R-30 D/P/T, C1–C3, run-scoped leases, AC-mcp-113…120 (except the two reconciled), T-INT-99…107, T-SEC-80, V128–V150, C8-A.3/A.4, C8-B, C7, C6, C9 and §9.1.6 unchanged | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.29 Patch v1.3.7 (boot blockers: absent anchor, bootstrap, persistence order)

| # | Finding | Change | Sections |
|---|---|---|---|
| B1 | Row 1 (`absent anchor ⇒ QUARANTINE`) contradicted row 8 (`absent anchor + empty DB ⇒ BOOTSTRAP`) | One exhaustive, mutually exclusive table (rows 1–15): absent + **pristine** (`DB_ABSENT` **with §9.1.5 §3.3 `EXT_CLEAR`**, or baseline schema with zero identity/run/admission/claim/lease/audit/idempotency/outbox/tombstone rows **and `EXT_CLEAR`**) ⇒ `BOOTSTRAP_NEW`; absent + non-pristine ⇒ `QUARANTINE`; unreadable/corrupt/unverifiable ⇒ `QUARANTINE` (never bootstrap); §9.1.5 §3.2 defines pristine and refuses to infer it from one empty table; §4.6 forbids silent anchor re-creation after a database initialisation commit | §9.1.5, §21, AC-mcp-118, V155–V158 |
| B2 | Bootstrap was reached by an undefined jump to a non-existent `FRESH` label, and the shared `COMMIT` asserted a prior `(k,q)` pair that an empty database does not have | Bootstrap is now its own branch with complete pseudocode: every label (`BOOTSTRAP_NEW`, `BS_COMMIT`, `NORMAL_COMMIT`, recovery labels) is defined and every path terminates in `READY`/`STOPPED`; `BS_COMMIT` asserts the two-part `DB_SIDE_PRISTINE ∧ EXT_CLEAR` predicate (the earlier "absent or pristine" wording is superseded by §22.32) and performs schema creation, identity, run metadata, invalidation, rebaseline and `BOOTSTRAP` audit in one transaction; `NORMAL_COMMIT` is unreachable from bootstrap rows | §9.1.5 §4.2–§4.4, AC-mcp-125, T-INT-112 |
| B3 | §3 implied every anchor write happens after the database commit, contradicting branch C's INTENT-before-commit ordering | §3.1 is now normative: INTENT is durable **before** the database transaction it protects; the transaction commits only after that INTENT is durable; CLEAN is durable **after** the matching commit. Prose that could be read as "all anchor writes after commit" was removed; branches B/C/E/F and the pseudocode follow the same order | §9.1.5 §3.1, §4.2, §4.3, §4.5 |
| Coverage | — | AC-mcp-118/121 rewritten, AC-mcp-125 added (bootstrap crash-safety), T-INT-106/108 rewritten, T-INT-112 added, V155–V158 added; counts 327→328 ACs, 251→252 tests, 235→236 AC-linked | §9.7, §14.2, §14.8 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V154, AC-mcp-113…124 (except 118/121), T-INT-99…111, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6, C9 unchanged | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.30 Patch v1.3.8 (editorial consistency; no semantic change)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | §6 kept a second, undefined emptiness rule ("any non-empty database") that contradicted the §9.1.5 §3.2 pristine rows 1–2 | §6 now defers entirely to §9.1.5 §3.2: bootstrap is rows 1–2 only; "not pristine" is used as the single negation; an initialised-but-empty database with the baseline schema and zero operational rows is `DB_BASELINE_EMPTY` and is pristine **only with §9.1.5 §3.3 `EXT_CLEAR`**, an unreadable/checksum-invalid/unwritable anchor never bootstraps, and deleting the anchor cannot create a pristine database | §9.1.5 §6, §9.1.5 §3.2 |
| 2 | §19.6 header said R-01…R-31 and its status column still read "at v1.3.1" | Header now R-01…R-32; column renamed to the current revision. The register still lists every ID with `OPEN — not PM-accepted` | §19.6 |
| 3 | The v1.3.7 risks companion's title still read v1.3.6-spec | Title and document line corrected to v1.3.8 | `KYAWFORGE_v1.3.8_RISKS.md` |
| Regression | C9.3 + C1–C9.2 | No state-table row, branch, AC, test, vector, risk or invariant changed; counts unchanged (328 ACs, 252 tests) | §9.1.5, §14, §18, §19.6, §21 |

### 22.31 Patch v1.3.9 (pristine inventory exhaustiveness; reference qualification)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | The pristine predicate named only generic categories and `notification_admissions`, so a propagated §9.1.6 outbound-ledger row (`PENDING` or `AMBIGUOUS`), a `peer_seq_allocations` row, peer reconciliation records or a tombstone could have passed as "pristine" | §9.1.5 §3.2 now carries the **authoritative 16-store inventory** (admissions, notification profiles, `kf_runtime`, `kf_clock_guard`, `executions`/`outbox`/`effect_attempts`, approvals, device registry, `daemon_nonce`, per-device sequence state, idempotency records/reservations, tombstones, `outbound_events`, `peer_seq_allocations`, peer reconciliation records, memory-engine tables, audit records), each requiring **zero rows in every state**; §9.1.5 §3.3 adds the out-of-database check (vault, update/recovery journal, backup marker, exported reconciliation); `UNPROVEN` (unreadable page, missing required table, unknown `schema_epoch`) is treated as not pristine. §6 and the canonical rows point at that inventory | §9.1.5 §3.2–§9.1.5 §3.3, §4 rows 1–3, §6, §21 |
| 2 | Bare "§3.2" was ambiguous: the document also has a top-level §3.2 (`node:sqlite` accuracy, COR-11) | Every bootstrap-related reference now reads **§9.1.5 §3.2**; the top-level §3.2 references (T-COMPAT-02, COR-11) are deliberately unchanged and the nested section states that it is the only intended target | §0.1.1, §9.1.5, §14.4, §21, §22.30 |
| Coverage | — | AC-mcp-118/121/125 extended to the full inventory; T-INT-106 and a new T-INT-113 cover it; V159–V163 added (pristine inventory empty, `PENDING` ledger, `AMBIGUOUS`/peer rows, other durable records, out-of-database state). Counts 252→253 tests, 236→237 AC-linked | §9.7, §14.2, §14.8 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V158, AC-mcp-113…124 (except 118/121), T-INT-99…112, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6, C9 unchanged | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.32 Patch v1.4.0 (absent database must not bypass out-of-database inspection)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | §4.3 asserted "database is absent or pristine", so a `DB_ABSENT` file could reach `BOOTSTRAP_NEW` without the §9.1.5 §3.3 inspection and orphan vault material, an update/recovery journal, a backup marker, an exported reconciliation file or other durable state. §6 and canonical rows 1–3 could be read as treating file absence as sufficient. | Bootstrap is now **`DB_SIDE_PRISTINE ∧ EXT_CLEAR ∧ PROVEN`**. `DB_ABSENT` is only the DB-side half and is never sufficient. §9.1.5 §3.3 defines a closed O1–O8 manifest and tri-state `EXT_CLEAR`/`EXT_PRESENT`/`EXT_UNPROVEN`; PRESENT or UNKNOWN ⇒ row 3 `QUARANTINE`. Rows 1–3, §4.1–§4.6, §6, §21, AC-mcp-118/121/125, T-INT-106/112/113 and V155/V156/V159/V163–V168 are aligned. §4.3 uses explicit `D`/`E` predicates and re-inspects `D2`/`E2` under the boot lock; the unsafe OR assertion is removed. **The `D2`-after-open ordering is superseded by §22.33 (SQLite file creation).** | §9.1.5 §3.2–§9.1.5 §3.3, §4, §6, §9.7, §14.2, §14.8, §18, §21 |
| 2 | N-55 said "§3.2 pristine database" without qualification, and historical patch notes carried bare `§3.2`/`§3.3` references. | Every bootstrap/pristine/inventory reference now reads **§9.1.5 §3.2** or **§9.1.5 §3.3**. Top-level §3.2 remains only for `node:sqlite`/COR-11, and top-level §3.3 only for platform support; those are the intentional exceptions. The risks companion fixes N-55 and adds N-61. | §0.1.1, §9.1.5, §21, §22.29–§22.31, risks N-55/N-61 |
| Coverage | — | AC-mcp-118/121/125 extended; T-INT-114/115 added; V164–V168 added; TH-58 added. Counts: 253→255 tests, 237→239 AC-linked, 163→168 vectors, 57→58 threats; 328 ACs and 32 risks unchanged. | §9.7, §13.4, §14.2, §14.8, §18 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB-authoritative counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V163, AC-mcp-113…124 (except 118/121), T-INT-99…113, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6 and C9 are unchanged. R-01…R-32 remain OPEN and not PM-accepted. | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.33 Patch v1.4.1 (SQLite file creation must not precede bootstrap authorization)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | v1.4.0 §4.3 opened the canonical path with `BEGIN IMMEDIATE` and then sampled `D2`. SQLite may create a missing database file on read-write open, before the transaction; a `DB_ABSENT` state could become an unattributable zero-byte canonical file, leaving the pending INTENT either unrecoverable (row 13) or wrongly adopted. | The canonical path is now inspected **read-only** and never opened read-write before the bootstrap transaction commits. The bootstrap INTENT records `db_path`, `db_dir_realpath`, `staging_dir` and a 128-bit `file_lease`. `DB_ABSENT` uses INTENT-bound B1/B2 staging: exclusive directory/lease/DB creation, SQLite opens only the existing staging file, one bootstrap transaction, WAL checkpoint/clean close, atomic no-replace publish, canonical read-only verification, then CLEAN. `DB_BASELINE_EMPTY` uses direct mode on the existing file. **The single-lease staging order is superseded by §22.34 (B2 before DB, B3 identity receipt).** | §9.1.5 §3, §9.1.5 §3.2–§9.1.5 §3.3, §9.1.5 §4.1–§9.1.5 §4.7 |
| 2 | Crash/recovery classification did not distinguish INTENT-before-file, staging-empty, staging-partial, staging-committed, published-before-CLEAN, unrelated zero-byte DB, malformed DB, path substitution and concurrent boot. | Added S0–S4 pre-commit and P1–P4 post-commit states; row 11 covers S0–S4, row 12 covers P1–P3, and row 13 quarantines P4/zero-byte/partial/malformed/foreign cases. A pending INTENT never authorizes adoption of a foreign file; no second identity, transaction, intent replacement or duplicate publish is permitted. | §9.1.5 §4.1–§9.1.5 §4.7 |
| 3 | Platform/filesystem guarantees were not stated for exclusive create, no-replace publish, no-follow open, file identity or directory fsync. | Added binding primitive requirements and platform scope: Linux/Android/Termux baseline, macOS `UNVERIFIED`, Windows staging `UNAVAILABLE` unless an adapter proves the primitives; unsupported platforms `BOOTSTRAP_UNAVAILABLE`/`QUARANTINE`, with no fallback to SQLite create or replacing rename. | §9.1.5 §4.7, §21 |
| Coverage | — | AC-mcp-126 added; AC-mcp-118/121/125 extended; T-INT-116/117/118 added; V169–V177 added; TH-59 added. Counts: 328→329 ACs, 255→258 tests (242 AC-linked + 16 non-AC), 156→165 vector definition rows (ceiling V177), 58→59 threats; R-01…R-32 remain 32 and OPEN. | §9.7, §13.4, §14.2, §14.8, §18 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB-authoritative counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V168, AC-mcp-113…125 (except 118/121/125), T-INT-99…115, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6 and C9 are unchanged. R-01…R-32 remain OPEN and not PM-accepted. | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.34 Patch v1.4.2 (staging lease and exact identity receipt)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | `BS_PREPARE` could create a new `lease.json` around an already-existing staging DB; a missing lease therefore did not block adoption. | B2 is now written **immediately after B1 is exclusively created and before the staging DB exists**. If B1 already exists, B2 is never created: a missing B2 with an existing B1/DB is `MISSING_LEASE_WITH_EXISTING_STAGING` ⇒ `QUARANTINE`. B2 is created only when B1 is absent and is created by the current recovery operation. | §9.1.5 §3.3, §9.1.5 §4.2–§9.1.5 §4.7, AC-mcp-126/127, V178, V184 |
| 2 | The lease/checksum did not bind the staging DB's filesystem identity; a zero-byte or empty staging DB could be adopted without proof that it was the one created by the INTENT. | B3 (`identity.json`) is written **immediately after the staging DB is exclusively created and before SQLite opens it**, binding `staging_dev`, `staging_ino`, `size_at_creation=0` and the exact INTENT/lease. B2/B3 are HMAC-SHA256 keyed by the anchor-held `receipt_key`; `record_hash` is corruption-only and never claimed as ownership authentication. Missing B3 with an existing DB, B3 without a DB, replaced inode, MAC/field/path/lease mismatch and foreign empty DB are `QUARANTINE`. Publish and P1/P2 require canonical `dev`/`ino` == B3; P3/P4 quarantine. | §9.1.5 §3, §9.1.5 §3.3, §9.1.5 §4.2–§9.1.5 §4.7, AC-mcp-127, V179–V183 |
| Coverage | — | AC-mcp-127 added; AC-mcp-126 extended; T-INT-119 added; V178–V184 added; TH-60 added. Counts: 329→330 ACs, 258→259 tests (243 AC-linked + 16 non-AC), 165→172 vector definition rows (ceiling V184), 59→60 threats; R-01…R-32 remain 32 and OPEN. | §9.7, §13.4, §14.2, §14.8, §18 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB-authoritative counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V177, AC-mcp-113…126 (except 126 extended), T-INT-99…118, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6 and C9 are unchanged. R-01…R-32 remain OPEN and not PM-accepted. | §9.1.1–§9.1.6, §14, §20, §21 |

### 22.35 Patch v1.4.3 (publish directory durability and CLEAN cleanup recovery)

| # | Finding | Change | Sections |
|---|---|---|---|
| 1 | `BS_PUBLISH` did not fsync both directory entries for `renameat2`/`link`+`unlink`, so CLEAN could be written before the source or destination directory entry was durable. | Publish now fsyncs the staging DB, then the destination parent, then the source staging directory (renameat2), or links, fsyncs destination, unlinks, fsyncs source (link+unlink). CLEAN is not written until both fsyncs and canonical inode/identity verification succeed; any failure is `PUBLISH_OR_DIRECTORY_FSYNC_FAILED` ⇒ `QUARANTINE`. Crash windows at every intermediate point are defined. | §9.1.5 §4.4, §9.1.5 §4.7, AC-mcp-126/128, V185–V188 |
| 2 | A CLEAN anchor had no authenticated cleanup evidence; row 6, §4.6 and §4.7 disagreed about stale B1/B2/B3, and CLEAN-before-cleanup could be read as foreign. | CLEAN now carries `{staging_dir, file_lease, receipt_key, b2_hash, b3_hash, db_dev, db_ino}`. Row 6 permits no artifacts or a matching subset and cleans idempotently; row 7 quarantines foreign/mismatched artifacts. `CLEANUP_RECOVERY` resumes a crash during authorized cleanup without quarantining solely for the crash and never adopts/deletes an unproven artifact. | §9.1.5 §3, §9.1.5 §4 row 6/7, §9.1.5 §4.2, §9.1.5 §4.4, §9.1.5 §4.7, AC-mcp-128, V189–V192 |
| Coverage | — | AC-mcp-128 added; AC-mcp-126 extended; T-INT-120 added; V185–V192 added; TH-61 added. Counts: 330→331 ACs, 259→260 tests (244 AC-linked + 16 non-AC), 172→180 vector definition rows (ceiling V192), 60→61 threats; R-01…R-32 remain 32 and OPEN. | §9.7, §13.4, §14.2, §14.8, §18 |
| Regression | C9.3 + C1–C9.2 | C9.3 A–G, W1/W2, DB-authoritative counters, R-30 D/P/T, C1–C3, run-scoped leases, §9.1.6 ledger/identity/permanent tombstones, V128–V184, AC-mcp-113…127 (except 126 extended), T-INT-99…119, T-SEC-80, C8-A.3/A.4, C8-B, C7, C6 and C9 are unchanged. R-01…R-32 remain OPEN and not PM-accepted. | §9.1.1–§9.1.6, §14, §20, §21 |

---

## 23. Decisions Requiring Human PM Approval

The following decisions are **PROPOSED** and block M0 closure until the PM records a decision.
Recommendations are given, but the PM owns the choice.

| # | Decision | Options | Recommendation | Blocks |
|---|---|---|---|---|
| 1 | Node 26 adoption (D-01) | (a) conditional until tested; (b) support now; (c) defer indefinitely | (a) conditional | M1, M10 |
| 2 | Node pin and support floor (D-02) | (a) pin 24.24.0, floor 24.15.0; (b) float latest 24.x | (a) | M1 |
| 3 | DB worker model (D-03) | (a) dedicated worker; (b) separate process; (c) main-thread (rejected) | (a) worker thread | M2 |
| 4 | Primary DB durability (§8.11) | (a) `synchronous=FULL`; (b) `NORMAL` for speed | (a) FULL | M2 |
| 5 | Mid-statement cancellation (§8.6) | (a) terminate worker at hard ceiling; (b) no hard ceiling | (a) terminate | M2 |
| 6 | Isolation levels and fail-closed (D-06) | (a) three levels + fail closed; (b) best-effort everywhere | (a) | M5 |
| 7 | Android crypto split (D-07) | (a) Ed25519 identity + P-256 TLS; (b) Ed25519 for both | (a) | M8 |
| 8 | Android `minSdk`/`targetSdk` | `minSdk` **26 (tentative)** / `targetSdk` **TBD** | Confirm `minSdk` 26; determine `targetSdk` after device/toolchain validation | M8 |
| 9 | Command TTL classes (§10.2) | 24 h / 15 min / 5 min | Approve or tighten | M8 |
| 10 | Reorder window `W` and gap timeout `T` | 64 / 30 s | Approve or adjust | M8 |
| 11 | Vault KDF cost (§11.1.3) | N=2^17 default, 2^15 low-RAM | Approve | M3 |
| 12 | Unattended unlock policy (§11.1.6) | (a) unsupported + locked mode; (b) degraded mode with external secret | (a) with documented degraded option | M3 |
| 13 | Consent version invalidation (D-09) | (a) bump invalidates grants; (b) migrate grants | (a) | M6 |
| 14 | Update key model (D-11) | (a) two-tier root+release; (b) single key | (a) | M9 |
| 15 | Performance targets (D-12) | (a) report-only now; (b) hard gates now | (a), ratify after 3 runs | M10 |
| 16 | Native helper for `openat2` (D-14) | (a) defer, document `BEST_EFFORT`; (b) add native component | (a) defer | M4/M5 |
| 17 | MCP revisions (D-13) | (a) `2026-07-28` + `2025-06-18`; (b) latest only | (a) | M4 |
| 18 | Windows/macOS support level | (a) planned, `BEST_EFFORT`; (b) out of scope | (a) planned | M10 |
| 19 | Residual risk acceptance (R-01…R-32) | Accept / assign owner / block | Recommend owners for R-01, R-02, R-09 — **recommendation only; nothing accepted** | M10 |
| 20 | Architecture review status (reviewers: GPT-6 / OpenHands) | Reviewers record findings only; they cannot approve architecture, accept risk, close M0, or authorise M1. Current package: **v1.4.3-spec** (§0.1.1), superseding v1.4.2; prior review states remain `REQUEST_CHANGES` / `PENDING` | PM reviews v1.4.3 and decides; **documentation review is not PM acceptance** | M0 |
| 21 | Lease-guard value and derivation (TBD-32 / R-26) | (a) measured p99.9 + margin profile per platform; (b) static `lease_ms/8`; (c) bounded adaptive estimate | (a), with (b) as the interim unvalidated default | M0 |
| 22 | Invocation-accounting report schema (TBD-34 / R-28) | (a) DB-derived `kf.invocation_accounting/v1`; (b) telemetry-first independent reporting | (a), telemetry optional | M0 |
| 23 | Test-classification checker (TBD-35 / R-29) | (a) spec-derived manifest + deterministic checker; (b) independently authored manifest | (a) | M0 |
| 24 | Counter telemetry schema (TBD-36 / R-30) | (a) append-only `kf.counter_event/v1` stream, emitted **outside** the gate transaction; (b) derive counters on demand from admission rows only | (a), with (b) as the degraded fallback | M0 |
| 25 | Authoritative per-gate-attempt audit (R-30 follow-on) | (a) none — best-effort telemetry only; (b) authoritative audit row inside the successful gate transaction; (c) authoritative record for every attempt, including rejected ones | (b) if a durable per-gate trail is required; otherwise (a) | M0 |

### 23.1 Decision 21 — lease-guard value and derivation (TBD-32 / R-26) — PM_DECISION_REQUIRED

**Question.** Which derivation method and per-platform value set does `claim_lease_guard_ms` use for the
baseline, and what is the permitted profile table?

**Options.** (a) Measured: `guard = clamp(max(max(t_guard), ceil(p99.9(t_guard)) + 3×MAD), 50, lease_ms/4)`
per platform, where `t_guard = P − S` excludes lock wait, with the static fallback for platforms without a
profile; (b) static: `lease_ms/8` everywhere, no measurement
dependency; (c) bounded adaptive: rolling estimate clamped to `[50, lease_ms/4]`, recomputed at most once
per minute.

**Recommendation.** (a), with (b) as the interim default. Rationale: the guard exists to cover a measured
interval, so tying it to that interval is the only method that can be justified; the static rule keeps every
platform operable and fail-closed before measurements exist.

**Consequences and failure modes.** Too small → an expired lease can still pass the gate (R-26). Too large →
claims expire sooner, reclaims increase, each reclaim requires `TARGET_ENFORCED_IDEMPOTENT`, and the R-23/R-25
exposure grows. (c) risks oscillation and is hardest to audit. Any value above `lease_ms/4` must be refused,
not clamped silently, because a guard near the lease makes dispatch impossible and would look like a stall.

**Evidence required before finalisation.** §15.6 runs on every target platform reporting `t_guard` only
(never lock wait), per-platform p50/p90/p99/p99.9/**max** plus busy-retry counts, a clock-step test, a
reclaim-rate report from the same runs, and a PM-ratified profile table. If `max(t_guard)` exceeds
`lease_ms/4`, no profile can be ratified for that platform and dispatch stays fail-closed there. Until then the 250 ms default is **unvalidated** and TBD-32 stays OPEN.

**Status:** `PM_DECISION_REQUIRED`. No value is selected by this document.

### 23.2 Decision 22 — invocation-accounting report schema (TBD-34 / R-28) — PM_DECISION_REQUIRED

**Question.** Does the baseline adopt `kf.invocation_accounting/v1` (§9.1.2) as the reporting contract, and
with which retention and key-handling rules?

**Options.** (a) DB-derived reports from `notification_admissions` plus the counter stream, with the stream
optional; (b) telemetry-first reports where the stream is authoritative and the DB is a cross-check.

**Recommendation.** (a). Rationale: admission rows already carry the durable state that authorization depends
on; deriving from them cannot invent a counter, and a missing stream degrades to `partial=true` instead of a
second source of truth.

**Consequences and failure modes.** (b) can report a clean bundle while the DB disagrees, which is worse than a
`partial` report. (a) inherits admission-retention limits, so long-horizon analytics are out of scope. If
`partial` is mishandled, a missing stream could be read as zero activity (forbidden by rule R4). Raw
`effect_idempotency_key` must never appear; the report carries `effect_key_hash` only.

**Evidence required.** Field-by-field review against §9.1.1 counters, a redaction corpus plan, retention/pruning
alignment with the 90-day admission window, and PM acceptance of the schema version and key-handling rule.

**Status:** `PM_DECISION_REQUIRED`. The schema is proposed only.

### 23.3 Decision 23 — test-classification checker (TBD-35 / R-29) — PM_DECISION_REQUIRED

**Question.** Does the project adopt the spec-derived manifest `kf.test_classification/v1` and the
`KF_CHK_*` checker contract (§14.10) as the enforcement mechanism for AC-linked vs NON-AC coverage?

**Options.** (a) Spec-derived manifest plus deterministic checker, with `KF_CHK_MANIFEST_DRIFT` tying the two
together; (b) independently authored manifest that the spec must match; (c) documentation-only review with no
machine check.

**Recommendation.** (a). Rationale: the specification is already the normative source; deriving the manifest
removes a second place to drift, and (c) is what produced the v1.2.4 finding.

**Consequences and failure modes.** (b) adds an authoring step and a second truth. (a) requires an extractor
that must itself be deterministic; a parser change can silently reclassify tests, so `CHK-09` and
`KF_CHK_MANIFEST_DRIFT` must gate every change. Failure severity is uniform (`fatal`) because a coverage
miscount is not cosmetic.

**Evidence required.** Extractor determinism evidence (two runs byte-identical), fixture results for
`FX-COV-01…07`, acceptance-case results `CHK-01…10`, and PM choice of severity mapping and gating point.

**Status:** `PM_DECISION_REQUIRED`. No CI job exists.

### 23.4 Decision 24 — counter telemetry schema (TBD-36 / R-30) — PM_DECISION_REQUIRED

**Question.** Does the baseline adopt append-only `kf.counter_event/v1` (§9.1.3) for per-worker/per-admission/
per-claim_epoch counter deltas, and what is the degraded mode when the stream is unavailable?

**Options.** (a) append-only event stream with derived counters, DB as source of truth; (b) derive counters on
demand from admission rows only, no event stream; (c) stream as the authoritative source.

**Recommendation.** (a), with (b) as the degraded fallback. Rationale: the A–G distinctions (gate attempt vs
gate commit vs invocation start vs outcome) cannot be reconstructed from admission rows alone after the fact;
the stream records them at the moment they happen, while the admission rows remain authoritative for state.

**Consequences and failure modes.** (b) cannot distinguish "never attempted" from "attempted and rejected".
(c) makes the stream authoritative and would let a telemetry gap look like no activity — rejected. If the
stream write is on the authorization path, a telemetry outage would block dispatch; therefore the schema keeps
telemetry off the durability path and marks gaps, which in turn requires `partial` handling in §9.1.2.

**Evidence required.** Event-by-event mapping to the C9.3 glossary, the D1–D3 / P1 / T1–T3 classification
exercised on fixtures, per-metric coverage checks (a partial stream must leave `gate_commits` complete and
`invocation_attempts=null`), a queue-overflow/gap drill, ordering tests with clock steps, redaction review,
retention alignment, and PM acceptance of the degraded-mode policy.

**Status:** `PM_DECISION_REQUIRED`. The schema is proposed only.

### 23.5 Decision 25 — authoritative per-gate-attempt audit (R-30 follow-on) — PM_DECISION_REQUIRED

**Question.** Must a durable per-gate-attempt audit record be part of the authorization contract, or is
best-effort telemetry sufficient?

**Options.** (a) None: the authoritative row state plus the admission/audit record already required before
dispatch is sufficient; gate attempts remain best-effort telemetry. (b) Authoritative **for successful
commits only**: an audit row written in the same transaction as the `CLAIMED → DISPATCHED` CAS, so an audit
failure aborts the gate and no dispatch occurs. (c) Authoritative for **every attempt including rejected
ones**: a rejected CAS would then also require a durable audit write, and an audit failure would turn the
rejection into an error path.

**Recommendation.** (b) if the PM wants a durable per-gate trail; otherwise (a). (b) adds one row to a
transaction that already fails closed, so it introduces no new failure class. (c) makes the *reject* path
depend on audit availability, which can stall the very workers that should simply stop.

**Consequences and failure modes.** (b) increases write volume by roughly one row per dispatch and couples
dispatch availability to the audit sink — already true for the admission record, so the marginal change is
small. (c) can convert an expired-lease rejection into a blocked worker and needs its own retry/queue
design. Choosing (a) keeps the honest position that a crashed attempt may be invisible, which §9.1.3 already
states.

**Evidence required.** Write-amplification measurement on the target platforms, audit retention sizing,
proof that the audit row and the CAS share one transaction and one `:now`, and confirmation that the
reject path is unchanged under (b).

**Status:** `PM_DECISION_REQUIRED`. No per-attempt authoritative record is adopted in this revision.

### 23.6 Decision 26 — clock-continuity policy: run-scoped leases vs trusted time (R-26 / R-31) — PM_DECISION_REQUIRED

**Question.** How should the design keep lease safety when persisted state cannot prove clock continuity across
an idle window (limit C3 in §9.1.4)?

**Options.**
- **(a) Run-scoped leases** (§9.1.4 rule 3): at every DB-worker start, invalidate all pre-restart claims
  (`CLAIMED` reclaimed only for `TARGET_ENFORCED_IDEMPOTENT`, otherwise `UNKNOWN`; `DISPATCHED` → `UNKNOWN`),
  then rebaseline `now_high_water` in the same transaction. Safety no longer depends on cross-restart clock
  continuity. Cost: a restart abandons in-flight claims.
- **(b) Trusted time source**: require authenticated time or a hardware monotonic counter with a formally sound
  persistence mapping, and keep leases across restarts. The baseline has no such source; this is a new
  dependency with unverified platform support.
- **(c) v1.3.1 semantics**: keep leases across restarts and rely on high-water alone. This leaves R-31 open:
  an idle-window rollback above the high-water can resurrect an expired lease.

**Recommendation.** (a). It is the only option whose safety argument closes with capabilities the architecture
already has (single DB writer, single process, existing row states). It converts an unprovable clock-continuity
assumption into a bounded availability cost.

**Consequences and failure modes.** (a) abandons in-flight work on restart; idempotent claims are retried under
a new epoch, non-idempotent claims and any `DISPATCHED` row need reconciliation. (b) removes the liveness cost
but adds a trust anchor that cannot be validated in this baseline and could fail in ways the spec cannot test.
(c) keeps liveness and accepts a lease-resurrection hazard under a clock rollback that persisted state cannot
detect.

**Evidence required.** A startup-ordering test plan (no claim or gate CAS before the startup transaction
commits), an invalidation-completeness check (no `CLAIMED`/`DISPATCHED` row survives startup), the audit record
shape (reason `STARTUP_REBASELINE`, row IDs, counts, old/new high-water), V135/V136 results, and PM acceptance of
the liveness cost. **None of this exists or has been executed.**

**Status:** `PM_DECISION_REQUIRED`. The rule is drafted as normative; PM ratification and TBD-37 implementation
are outstanding.

### 23.7 Decision 27 — restore policy: trust anchor, unanchored mode, and release authority (R-32) — PM_DECISION_REQUIRED

**Governance split.** The fail-closed safety behaviour in §9.1.5–§9.1.6 (exact-pair boot classification, quarantine,
no processing, no auto-clear, permanent tombstones) is normative in this draft because it is the only safe
behaviour. Everything **operational** below is policy and is **not adopted**: anchor type, ledger retention and
deployment, whether an unanchored deployment is allowed at all, and who authorizes release. Until the PM records a
decision, no policy is claimed as approved, and the system may only run in the fail-closed mode.

**Note on tombstones.** Permanent tombstones are safety behaviour, not policy: a dedup key must not expire while any
backup, replay source, peer retry, delayed queue or restored snapshot could reintroduce the event. A bounded horizon
would be admissible only with enforceable controls and tests, which do not exist; until then expiry is not
permitted.

**Question.** Which restore-detection anchor and release authority does the baseline adopt, and is an unanchored
deployment permitted?

**Bootstrap filesystem dependency.** Staging mode (§9.1.5 §4.7) also depends on exclusive create, no-follow open,
atomic no-replace publish, directory fsync for **both** source and destination directories, reliable `dev`/`ino`
identity and protected storage for the anchor-held `receipt_key`. CLEAN cleanup depends on per-step directory fsync
and the CLEAN cleanup record. A platform that cannot provide these is `BOOTSTRAP_UNAVAILABLE` for `DB_ABSENT`
bootstrap (direct mode may remain available for an existing baseline-empty file). Whether such a platform is
supported, and whether an operator may use a direct-only deployment, is part of this PM decision; no policy is
selected here.

**Options.**
- **(a) Anchored — OS secure storage** (Keychain / DPAPI / libsecret): outside the data directory, no extra
  hardware, but its own portability and headless availability vary by platform.
- **(b) Anchored — TPM NV counter**: strongest monotonicity, but only where a TPM exists and is accessible; not
  available on Termux/most Android.
- **(c) Anchored — external medium or second host** excluded from backups: portable, but depends on operator
  discipline and is unavailable when the medium is offline (⇒ quarantine).
- **(d) Anchored — opt-in remote witness** (counter-only, consent-gated): survives local rollback entirely, but
  adds a network dependency that contradicts the local-first default and fails closed when unreachable.
- **(e) Unanchored, explicitly acknowledged**: no restore detection; every boot with an uncertain history requires
  an operator attestation, and any restore stays quarantined until out-of-band reconciliation. Permitted only as a
  PM-accepted residual risk.

**Recommendation.** (a) as the default anchor with (e) permitted only where no anchor can exist, and (b)/(c)/(d) as
deployment-specific upgrades. Rationale: (a) is the only anchor that is both outside the data directory and
available on the baseline platforms without new hardware or network.

**Consequences and failure modes.** Any anchor can be unavailable, and unavailability is treated as distrust
(quarantine), so an offline medium or a downed witness costs service. (e) gives no detection at all: it converts
every uncertain boot into a human decision. A restore that also restores the anchor is undetectable in every
option; the supported backup procedure must therefore exclude the anchor, and the spec says so instead of claiming
detection.

**Evidence required.** Platform-by-platform anchor availability survey, durability tests (atomic write, power loss,
corruption, permissions), a restore drill covering V141–V144, the reconciliation record format (ledger proof +
target evidence + tombstones), and a PM-signed runbook. **None of this exists or has been executed.**

**Status:** `PM_DECISION_REQUIRED`. Fail-closed behaviour applies; no policy is approved.

**Dependency check (R-23 / R-25).** The four items are not independent of the retry policy. A larger guard
shortens the usable claim window, so more claims expire and are reclaimed; reclaims are permitted only for
`TARGET_ENFORCED_IDEMPOTENT` targets, and every reclaim raises the R-23 (stale worker duplicates a
non-idempotent effect) and R-25 (target ignores the effect key) exposure. Consequences: the §15.6 runs must
report the reclaim rate alongside latency; the §23.2/§23.4 reports must show `external_effects` distinctly from
`invocation_attempts`; and TBD-31 (per-target idempotency survey) remains a prerequisite for any automatic
reclaim tuning. No other section creates a new dependency for these four items.

## 24. Product Surfaces and UI/UX Architecture (B13)

**Status:** `PLANNED` — requirements only. No UI exists, and no visual, usability, or accessibility
verification has been performed. Nothing in this section is `STUBBED` or `VERIFIED`.

**Design-review gate.** Implementation MUST NOT begin until the design review in §24.13 is passed
and recorded. This section specifies requirements, not a finished design.

### 24.1 Surfaces and scope

| Surface | Role | Technology | Status |
|---|---|---|---|
| PC Desktop Control Center | Primary surface: workspace, approvals, security, diagnostics | TypeScript desktop shell over the local Core API | `PLANNED` |
| Android Companion | Chat/voice, activity, approvals, pairing, capture | Kotlin + Jetpack Compose | `PLANNED` |
| CLI | First-class surface: scripting, automation, recovery, headless | Node CLI over the same Core API | `PLANNED` |
| Optional TUI | Not specified in v1.4.3 | — | Out of scope |

The product MUST NOT be CLI-only. Every safety-critical action available in a GUI MUST also be
possible from the CLI, and every CLI action MUST have a truthful GUI representation.

### 24.2 Desktop information architecture

| Area | Purpose | Primary objects | Key actions | Empty state |
|---|---|---|---|---|
| Overview / System Health | One-screen truth of daemon, model, queue, storage, security | health cards, alerts, recent activity | diagnose, open logs, retry | "All systems nominal" |
| AI Workspace | Chat, plans, runs, tool traces | conversations, plans, runs, artifacts | send, stop, approve, open run | "Start a conversation" |
| Projects / Files / Git | Work rooted in repositories | projects, files, diffs, commits | open, diff, stage, commit | "Add a project folder" |
| MCP & Tools | Server registry, tool catalog, capability grants | servers, tools, grants | enable, inspect, revoke | "No servers configured" |
| Memory / Knowledge | Stored memories, sources, retention | memories, collections, sources | search, forget, export | "No memories yet" |
| Security Center | Permissions, approvals, consent, audit | approvals, grants, audit events | approve, deny, revoke, export | "No pending approvals" |
| Models / Runtime | Local model endpoints, queue, CPU policy | backends, models, queue | select, test, unload | "No local backend detected" |
| Settings / Diagnostics | Preferences, data paths, doctor, updates | settings, diagnostics, backups | edit, run doctor, back up | — |

Navigation depth is at most two levels. No area may hide a destructive action behind an unlabeled
icon.

**Key screens and responsibilities (PC)**

| Screen | Must show | Must allow |
|---|---|---|
| Overview | daemon/model/queue/storage/security health, active alerts, recent audit | diagnose, open logs, retry a safe operation |
| AI Workspace | conversation, plan, run trace, tool calls, approval prompts | send, stop, approve/deny, open artifact |
| Projects / Files / Git | tree, file preview, diff, commit history | open, diff, stage, commit (with approval) |
| MCP & Tools | server list, tool catalog, `x-mcp-header` validity, capability grants | enable/disable, inspect schema, revoke |
| Plugins & Capabilities | installed plugins, requested capabilities, isolation level, degraded status | install review, grant/deny capability, uninstall |
| Memory / Knowledge | memories, sources, retention, export | search, forget, export |
| Security Center | approvals, consent grants, audit, device registry | approve/deny, revoke, export audit |
| Models / Runtime | backends, queue, CPU policy, model state | select, test, unload |
| Settings / Diagnostics | preferences, data paths, doctor, updates, backups | edit, run doctor, back up |

**Safe previews.** Every approval or destructive action opens a preview generated from the canonical
payload: action, target, argument summary, risk class, expiry, capability, and `approval_ref`. The
preview never paraphrases in a way that changes meaning and never hides the target path/repo/device.

**CLI responsibilities (first-class).** The CLI exposes the same safety-critical operations:
`status`, `chat`, `approve`, `deny`, `exec status`, `exec reconcile`, `mcp list/call`,
`plugin grant/revoke`, `audit export`, `doctor`. It supports non-interactive JSON output and stable
exit codes; it never bypasses Core policy and never opens the DB or vault directly.

### 24.3 Navigation and command model

- Persistent left rail with the eight areas; collapsible to icons with accessible names.
- Command palette (`Ctrl/Cmd+K`) searches areas, commands, projects, and recent runs.
- Breadcrumbs on every detail view; browser-style back/forward on desktop.
- Deep links (`kyawforge://area/object/id`) MUST be validated against known routes and never
  auto-execute an action.
- Keyboard map: `Ctrl/Cmd+K` palette, `Ctrl/Cmd+,` settings, `Esc` close overlay, `?` shortcut help,
  `Alt+←/→` history. All shortcuts are discoverable and rebindable.

### 24.4 Android companion information architecture

Bottom navigation with five destinations: **Chat**, **Activity**, **Approvals**, **Device**,
**Settings**.

| Destination | Contents | Notes |
|---|---|---|
| Chat | text/voice chat, attachments, streaming responses | voice requires explicit microphone permission |
| Activity | queued/running/failed/unknown tasks, reconciliation items | mirrors Core execution states truthfully |
| Approvals | approval inbox with exact action preview | high-priority notification; biometric gate optional |
| Device | pairing, connection state, LAN/USB, certificate status | shows pinned/fingerprint state |
| Settings | theme, language, notifications, accessibility, data use | locale + font scaling |

Capture and OCR are authorized per use: camera permission, a visible capture indicator, and a
preview before sending. Android never performs heavy compute, Git, media transcoding, or filesystem
work for the PC.

**Android screen responsibilities**

| Screen | Must show | Must allow |
|---|---|---|
| Chat | messages, streaming, attachments, model state | send, stop, attach, start voice |
| Activity | execution state per task, including unknown/reconciliation | open detail, cancel before dispatch |
| Approvals | exact action preview, risk, expiry, capability | approve, deny, open audit |
| Device | pairing, LAN/USB, certificate/pin state, connectivity | pair, reconnect, revoke |
| Settings | theme, language, text scale, notifications, reduced motion | change, reset |

**Permission states.** Every permission-dependent screen defines: not-requested, denied, granted,
and permanently-denied, with a plain-language explanation and a path to system settings. The app
never re-prompts after permanent denial and never captures without a visible indicator.

### 24.5 Design system

**Direction:** premium and futuristic, but clean and minimal. Dark is primary; a light theme is
supported. No decorative 3D, no glassmorphism that harms contrast, no animated backgrounds behind
text.

**Color tokens (dark, primary)**

| Token | Value | Use |
|---|---|---|
| `bg.base` | `#0A0E14` | Nero / deep navy app background |
| `bg.raised` | `#111823` | Cards, panels |
| `bg.overlay` | `#161F2C` | Dialogs, menus |
| `border.subtle` | `#223041` | Decorative separators only (not a 3:1 boundary) |
| `border.strong` | `#5A6E88` | Input/control boundaries that must meet 3:1 |
| `text.primary` | `#E8EEF7` | Body and headings |
| `text.secondary` | `#A7B4C6` | Metadata |
| `text.muted` | `#8B98A9` | Secondary metadata (still AA) |
| `action.primary.bg` | `#1F6FEB` | Primary button background |
| `action.primary.text` | `#FFFFFF` | Text on primary button |
| `action.primary.hover` | `#1858C4` | Primary hover/pressed |
| `action.danger.bg` | `#B62324` | Destructive button background |
| `action.danger.text` | `#FFFFFF` | Text on destructive button |
| `link` | `#79B8FF` | Inline links |
| `accent.teal` | `#2DD4BF` | Live indicators, non-text accents |
| `focus.inner` | `#0A0E14` | Inner ring adjacent to the control |
| `focus.outer` | `#A5D6FF` | Outer ring adjacent to the page |

**Color tokens (light)**

| Token | Value | Use |
|---|---|---|
| `bg.base` | `#F7F9FC` | App background |
| `bg.raised` | `#FFFFFF` | Cards, panels |
| `border.strong` | `#7A8CA3` | Control boundaries (3:1) |
| `text.primary` | `#0B1220` | Body and headings |
| `text.secondary` | `#44546A` | Metadata |
| `text.muted` | `#5A6B82` | Secondary metadata |
| `action.primary.bg` | `#0B63CE` | Primary button |
| `action.primary.text` | `#FFFFFF` | Text on primary button |
| `action.primary.hover` | `#094FA8` | Primary hover/pressed |
| `action.danger.bg` | `#B42318` | Destructive button |
| `action.danger.text` | `#FFFFFF` | Text on destructive button |
| `link` | `#0B4F9E` | Inline links |
| `focus.inner` | `#FFFFFF` | Inner ring adjacent to the control |
| `focus.outer` | `#0B4F9E` | Outer ring adjacent to the page |

**Focus indicator.** A 2 px inner ring plus a 2 px outer ring with a 1 px offset. The inner ring must
contrast with the control it surrounds; the outer ring must contrast with the page. A single ring
cannot satisfy both when the button color and page color are close.

**Measured contrast (WCAG 2.2)**

Method: sRGB relative luminance with the WCAG 2.2 formula
(`L = 0.2126R + 0.7152G + 0.0722B` on linearized channels; ratio `(L1+0.05)/(L2+0.05)`), computed on
the exact hex values above and rounded to two decimals. The same calculation is required in
T-A11Y-07; this table is the specification's reference result, not a browser screenshot.

| Pair | Requirement | Measured |
|---|---|---|
| `text.primary` on `bg.base` (dark) | ≥ 4.5 | **16.58:1** |
| `text.secondary` on `bg.base` (dark) | ≥ 4.5 | **9.20:1** |
| `text.muted` on `bg.base` (dark) | ≥ 4.5 | **6.60:1** |
| `action.primary.text` on `action.primary.bg` (dark) | ≥ 4.5 | **4.63:1** |
| `action.primary.text` on `action.primary.hover` (dark) | ≥ 4.5 | **6.50:1** |
| `action.danger.text` on `action.danger.bg` (dark) | ≥ 4.5 | **6.45:1** |
| `link` on `bg.base` (dark) | ≥ 4.5 | **9.31:1** |
| `focus.inner` on `action.primary.bg` (dark) | ≥ 3.0 (non-text) | **4.17:1** |
| `focus.outer` on `bg.base` (dark) | ≥ 3.0 (non-text) | **12.58:1** |
| `focus.outer` on `action.primary.bg` (dark) | ≥ 3.0 (non-text) | **3.01:1** |
| `border.strong` on `bg.base` (dark) | ≥ 3.0 (non-text) | **3.70:1** |
| `border.strong` on `bg.raised` (dark) | ≥ 3.0 (non-text) | **3.41:1** |
| `text.primary` on `bg.base` (light) | ≥ 4.5 | **17.75:1** |
| `text.secondary` on `bg.base` (light) | ≥ 4.5 | **7.31:1** |
| `text.muted` on `bg.base` (light) | ≥ 4.5 | **5.16:1** |
| `action.primary.text` on `action.primary.bg` (light) | ≥ 4.5 | **5.69:1** |
| `action.primary.text` on `action.primary.hover` (light) | ≥ 4.5 | **7.79:1** |
| `action.danger.text` on `action.danger.bg` (light) | ≥ 4.5 | **6.57:1** |
| `link` on `bg.base` (light) | ≥ 4.5 | **7.58:1** |
| `focus.inner` on `action.primary.bg` (light) | ≥ 3.0 (non-text) | **5.69:1** |
| `focus.outer` on `bg.base` (light) | ≥ 3.0 (non-text) | **7.58:1** |
| `border.strong` on `bg.base` (light) | ≥ 3.0 (non-text) | **3.26:1** |
| `border.strong` on `bg.raised` (light) | ≥ 3.0 (non-text) | **3.44:1** |

**Correction of the v1.1.6 failures.** The v1.1.6 audit reported the blue-button pair at **3.21:1**
and the focus-ring/button pair at **1.48:1**. An independent WCAG recomputation of the old tokens
(`#FFFFFF` on `#2F81F7`, and `#58A6FF` on `#2F81F7`) gives **3.75:1** and **1.48:1** respectively.
Both fail the required thresholds, so the tokens are replaced: primary is now `#1F6FEB` (4.63:1) and
the focus indicator is the dual ring above (4.17:1 inner, 3.01:1 outer against the button, 12.58:1
against the page). The audit figure and the recomputation are both recorded because they differ
slightly; either way the old pair fails.

**No unmeasured claim.** A color pair may be used only if its measured ratio is recorded here and
recomputed by T-A11Y-07. "Looks accessible" is not evidence.

**Typography**

| Role | Font | Weight | Size / line height |
|---|---|---|---|
| Display | Inter or Manrope | 600 | 32 / 40 |
| H1 | Inter or Manrope | 600 | 24 / 32 |
| H2 | Inter or Manrope | 600 | 20 / 28 |
| H3 | Inter or Manrope | 600 | 16 / 24 |
| Body | Inter or Manrope | 400 | 14 / 22 |
| Body strong | Inter or Manrope | 600 | 14 / 22 |
| Small | Inter or Manrope | 400 | 12 / 18 |
| Burmese body | Noto Sans Myanmar | 400 | 14 / 24 |
| Burmese heading | Noto Sans Myanmar | 600 | 20 / 30 |
| Code / logs | JetBrains Mono | 400 | 13 / 20 |

- Stack: `Inter, Manrope, "Noto Sans Myanmar", "Noto Sans", system-ui, sans-serif`.
- Burmese text MUST use Noto Sans Myanmar with line height increased by at least 2 px; no faux bold,
  no synthetic italics; Unicode normalization before rendering.
- Mixed-script runs render per glyph via fallback; a missing glyph must show a visible fallback
  indicator in diagnostics, not a silent box.
- No text may be truncated without an accessible full-value affordance.

**Spacing, grid, radius, elevation**

| Token | Value |
|---|---|
| Spacing scale | 4, 8, 12, 16, 24, 32, 48, 64 px |
| Base grid | 8 px |
| Desktop columns | 12 columns, 24 px gutter, max content 1200 px |
| Radius | 4 (inputs), 8 (cards), 12 (panels), 16 (dialogs) |
| Elevation | 0 flat; 1 `0 1px 2px rgba(0,0,0,.35)`; 2 `0 4px 12px rgba(0,0,0,.40)`; 3 `0 12px 32px rgba(0,0,0,.45)` |

**Icons:** 20/24 px line icons, 1.5 px stroke, always paired with a text label for primary actions.

### 24.6 Components and interaction rules

- **Buttons:** primary (one per view), secondary, ghost, danger. Every button has a visible label;
  icon-only is permitted only for universally understood controls (close, search) and must carry an
  accessible name and tooltip.
- **States:** default, hover, focus-visible, pressed, disabled, loading. Loading preserves layout and
  blocks double submission.
- **Inputs:** visible label, optional helper text, inline error with text (not color alone), required
  marker, and paste-safe handling.
- **Menus:** grouped, shallow, keyboard navigable, with type-ahead; destructive items are separated
  and labeled.
- **Dialogs:** title, body, primary/secondary actions, focus trap, `Esc` closes non-destructive
  dialogs; destructive dialogs require an explicit verb.
- **Badges:** text plus color; never color-only status.
- **Empty/loading/error:** each list has a designed empty state, skeleton loading, and an error state
  with a retry and a support reference.

### 24.7 Motion

- Durations 120–200 ms for state changes, 240 ms for overlays; easing standard ease-out.
- Motion explains change (panel slide, list reorder), never decorates.
- `prefers-reduced-motion` and the in-app setting disable non-essential motion, parallax, and
  autoplay.
- No 3D effects, no continuous background animation behind reading surfaces.

### 24.8 Responsive layout

| Breakpoint | Width | Layout |
|---|---|---|
| Compact | < 600 px | single column; bottom navigation (Android); stacked cards |
| Medium | 600–1023 px | two-pane (list + detail); collapsible rail |
| Expanded | 1024–1439 px | rail + content + optional inspector |
| Large | ≥ 1440 px | rail + content + inspector + activity panel |

- Touch targets: ≥ 48×48 dp on Android, ≥ 44×44 px on desktop pointer surfaces.
- Safe areas: respect Android insets and display cutouts; no controls under system bars.
- Keyboard: full traversal, no keyboard traps, `Esc` exits overlays.
- Offline/low bandwidth: explicit offline banner, queued actions, stale-data timestamps, and no
  spinner that never resolves.

### 24.9 Accessibility

- Target **WCAG 2.2 AA**: 4.5:1 for body text, 3:1 for large text and UI boundaries; focus ring
  contrast ≥ 3:1.
- Text scales to 200% without loss of content or function; layouts reflow rather than clip.
- Every control has an accessible name, role, and state; decorative images are hidden from assistive
  technology.
- Desktop: full keyboard operation, logical focus order, visible focus.
- Android: TalkBack labels, switch access, and touch-target compliance.
- Status is never conveyed by color alone; icons and text accompany it.
- Reduced motion honored at OS and app level.
- Localization: English and Burmese at minimum; no hard-coded strings; pluralization and date/number
  formatting via locale; Myanmar font fallback verified per §24.5.

### 24.10 UI security requirements

- The UI is a client. It MUST NOT bypass Core policy, approvals, consent, or capability checks, and
  MUST NOT open the database or vault directly.
- Approval preview MUST show: canonical action, target (path/repo/device/tool), arguments summary,
  risk class, expiry, capability requested, and `approval_ref`. The preview is generated from the
  canonical payload, not from a UI-side paraphrase.
- Status MUST be truthful: no optimistic "completed" before Core confirms; `EXEC_UNKNOWN` and
  `EXEC_RECONCILIATION_REQUIRED` are shown explicitly with the allowed actions.
- Secrets are masked by default, revealed only on explicit user action, and never written to logs,
  clipboard history, or crash reports.
- Audit is visible: every approval, denial, revocation, and operator recovery is reachable from the
  Security Center.
- Deep links and pasted content are validated; the UI never auto-executes an action from a link.

### 24.11 UX states

| Domain | States | Required presentation |
|---|---|---|
| Daemon | disconnected, connecting, connected, degraded | banner with reason and retry; degraded lists which capability is unavailable |
| Model | unavailable, loading, ready, error | inline state on Models and in chat composer |
| Execution | queued, running, awaiting approval, succeeded, failed, unknown, reconciliation required | exact state label, timestamp, and permitted actions |
| Network | online, offline, stale | offline banner; queued actions; last-sync time |
| Approval | pending, granted, consumed, expired, denied, revoked, superseded | distinct labels; terminal states immutable |
| Permission | not requested, denied, granted, permanently denied | explanation plus settings path |
| Plugin/capability | not installed, installed, granted, denied, degraded isolation, revoked | capability and isolation level always visible |

### 24.12 Contracts and separation

- The UI consumes a **versioned local Core API** and shared contracts; it does not embed business
  logic or duplicate policy.
- API version negotiation is explicit; an incompatible UI fails closed with a clear message rather
  than guessing.
- A UI crash MUST NOT stop the daemon; the CLI MUST remain usable.
- Platform-specific layouts share contracts and design tokens, not code paths that fork policy.

### 24.13 Design-review gate

Before any implementation:

1. IA review against §24.2–§24.4.
2. Token and typography review against §24.5.
3. Accessibility review against §24.9 (contrast, focus, scaling, screen reader plan).
4. State review against §24.11 (including unknown/reconciliation).
5. Security review against §24.10 (approval preview, truthful status, masking).
6. Sign-off by the PM and a design reviewer; the record is stored with the spec.

Implementation before this gate is a scope violation.

### 24.14 Acceptance criteria

| ID | Criterion | Tests |
|---|---|---|
| AC-ui-01 | Surfaces are defined; CLI is first-class; TUI is explicitly out of scope. | T-UX-01 |
| AC-ui-02 | Desktop IA contains all eight areas with purpose, actions, and empty states. | T-UX-01 |
| AC-ui-03 | Navigation is at most two levels, searchable, and fully keyboard reachable. | T-UX-01, T-A11Y-04 |
| AC-ui-04 | Android IA contains the five destinations and an exact approval preview. | T-UX-09 |
| AC-ui-05 | Color, type, spacing, radius, and elevation tokens are defined and contrast-checked. | T-UX-02, T-A11Y-01 |
| AC-ui-06 | Font stack, weights, sizes, line heights, and mixed-script fallback are specified. | T-UX-03, T-A11Y-06 |
| AC-ui-07 | Components define default/hover/focus/pressed/disabled/loading/error states. | T-UX-04 |
| AC-ui-08 | No ambiguous icon-only primary action; labels and accessible names are required. | T-UX-04, T-A11Y-03 |
| AC-ui-09 | Motion is bounded, purposeful, and disabled under reduced-motion. | T-UX-05, T-A11Y-05 |
| AC-ui-10 | Responsive breakpoints, touch targets, safe areas, and keyboard behavior are defined. | T-UX-06, T-RESP-01, T-RESP-02, T-RESP-03 |
| AC-ui-11 | Accessibility targets WCAG 2.2 AA: contrast, scaling, labels, focus, reduced motion. | T-A11Y-01, T-A11Y-02, T-A11Y-03, T-A11Y-04, T-A11Y-05 |
| AC-ui-12 | English and Burmese localization with Myanmar font fallback and no clipping. | T-A11Y-06 |
| AC-ui-13 | UI cannot bypass Core policy and never opens the database or vault directly. | T-SEC-39 |
| AC-ui-14 | Approval preview shows canonical action, target, args summary, risk, expiry, capability, and ref. | T-SEC-39, T-UX-09 |
| AC-ui-15 | Status is truthful; unknown and reconciliation-required states are explicit. | T-UX-08 |
| AC-ui-16 | All daemon, model, execution, network, and approval states have defined presentations. | T-UX-07 |
| AC-ui-17 | UI uses a versioned Core API; a UI failure does not stop the daemon and the CLI stays usable. | T-INT-45, T-INT-46 |
| AC-ui-18 | The design-review gate is passed and recorded before implementation. | T-UX-10 |
| AC-ui-19 | Dark and light token pairs meet 4.5:1 text, 3:1 large text, and 3:1 non-text/focus, with measured values recorded. | T-A11Y-07 |
| AC-ui-20 | The dual focus indicator meets 3:1 against both the control and the page in both themes. | T-A11Y-07, T-A11Y-04 |
| AC-ui-21 | Plugins/capabilities have review, grant, deny, revoke, and degraded-isolation screens with safe previews. | T-UX-13 |
| AC-ui-22 | CLI covers every safety-critical action with JSON output and stable exit codes. | T-UX-11 |
| AC-ui-23 | Long Burmese strings and 200% text scale do not clip or overlap. | T-A11Y-08 |
| AC-ui-24 | Loading, empty, error, offline, permission, and unknown/reconciliation states exist per screen. | T-UX-12 |

### 24.15 UI test IDs

| Test | Scope | AC |
|---|---|---|
| T-UX-01 | IA and navigation: eight desktop areas, depth ≤ 2, search, keyboard | AC-ui-01, AC-ui-02, AC-ui-03 |
| T-UX-02 | Design tokens: color, spacing, radius, elevation, contrast | AC-ui-05 |
| T-UX-03 | Typography and mixed-script rendering | AC-ui-06 |
| T-UX-04 | Component states and label/icon rules | AC-ui-07, AC-ui-08 |
| T-UX-05 | Motion durations and reduced-motion behavior | AC-ui-09 |
| T-UX-06 | Responsive layouts and breakpoints | AC-ui-10 |
| T-UX-07 | UX state matrix | AC-ui-16 |
| T-UX-08 | Truthful status and unknown/reconciliation presentation | AC-ui-15 |
| T-UX-09 | Android IA and approval preview | AC-ui-04, AC-ui-14 |
| T-UX-10 | Design-review gate record | AC-ui-18 |
| T-A11Y-01 | Contrast ratios | AC-ui-05, AC-ui-11 |
| T-A11Y-02 | 200% text scaling and reflow | AC-ui-11 |
| T-A11Y-03 | Accessible names, roles, and screen-reader order | AC-ui-08, AC-ui-11 |
| T-A11Y-04 | Keyboard traversal and visible focus | AC-ui-03, AC-ui-11 |
| T-A11Y-05 | Reduced-motion compliance | AC-ui-09, AC-ui-11 |
| T-A11Y-06 | Localization and Myanmar font fallback | AC-ui-06, AC-ui-12 |
| T-RESP-01 | Breakpoint behavior | AC-ui-10 |
| T-RESP-02 | Touch target sizes | AC-ui-10 |
| T-RESP-03 | Safe areas, insets, and cutouts | AC-ui-10 |
| T-SEC-39 | UI policy separation, approval preview, secret masking | AC-ui-13, AC-ui-14 |
| T-INT-45 | UI/Core API version compatibility | AC-ui-17 |
| T-INT-46 | UI failure isolation and CLI availability | AC-ui-17 |
| T-UX-11 | Screen responsibilities and CLI parity | AC-ui-22 |
| T-UX-12 | Loading/empty/error/offline/permission/unknown states | AC-ui-24 |
| T-UX-13 | Plugin/capability management and safe preview | AC-ui-21 |
| T-A11Y-07 | Token contrast matrix (dark and light) | AC-ui-19, AC-ui-20 |
| T-A11Y-08 | Long Burmese strings and 200% scaling | AC-ui-23 |
---

## 25. Appendix C — Authoritative References

All URLs were retrieved on **2026-12-24**. "Specification verification" means the document text was
checked against the source. It does **not** mean any implementation test was run, and no external
test suite was executed for this revision.

| Ref | Source | Used for |
|---|---|---|
| RFC 8446 | TLS 1.3, §7.5 Exporters | TLS 1.3 exporter construction (`Derive-Secret` + `exporter` label) |
| RFC 9266 | Channel Bindings for TLS 1.3 | `tls-exporter`: label `EXPORTER-Channel-Binding`, zero-length context, 32 bytes; TLS-version and renegotiation conditions |
| RFC 5705 | Keying Material Exporters for TLS | Exporter interface for TLS ≤ 1.2 |
| RFC 5929 | Channel Bindings for TLS | `tls-server-end-point` definition (certificate binding, **not** session binding) |
| RFC 7627 | Extended Master Secret | Condition for exporter use with TLS < 1.3 |
| RFC 9110 | HTTP Semantics, sections 5.1 (field names) and 5.5 (field values) | Header name/value syntax and safe characters |
| Node.js v24 | `tls.html` → `tlsSocket.exportKeyingMaterial(length, label[, context])` | API name, arguments, OpenSSL backing |
| OpenSSL | `SSL_export_keying_material` | Semantics behind the Node API |
| MCP `2026-07-28` | https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/transports/streamable-http.mdx (Request Metadata, Protocol Version Header, Standard Request Headers, Schema Extension, Value Encoding, Client Behavior, Server Behavior for Custom Headers, Case Sensitivity, Server Validation); https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx (SEP-2243; error-code renumbering) | Stateless model; session removal; `server/discover`; `subscriptions/listen`; MRTR; `ping` removal; `MCP-Protocol-Version`; `Mcp-Method`; `Mcp-Name`; `Mcp-Param-{Name}`; `-32020`/`-32022`; sentinel encoding |
| MCP `2025-11-25` | Transports; changelog | Session model; `MCP-Protocol-Version` on subsequent requests; Origin 403 |
| MCP `2025-06-18` | Transports | `MCP-Protocol-Version` on subsequent requests; session model |
| MCP `2025-03-26` | Transports | Streamable HTTP introduction; sessions; GET stream; resumability |
| MCP `2024-11-05` | Transports | HTTP+SSE legacy transport |
| SQLite | Transaction control (`BEGIN IMMEDIATE`, `SQLITE_BUSY`, `sqlite3_busy_timeout`) | Write-lock acquisition before a decision timestamp; bounded retry of busy/locked errors |
| SQLite | `sqlite3_changes()` | Exactly-one-row requirement for every CAS |
| ECMAScript / Node.js | `Date.now()` (integer Unix epoch milliseconds) | Single lease clock; unit and boundary semantics |

**Evidence classification**

| Evidence | Class | Scope |
|---|---|---|
| RFC / MCP text comparison | Specification verification | Document accuracy only |
| Node TLS 1.3 exporter probe (§10.4.3) | Local API probe | Node 24.22.3 / OpenSSL 3.5.10 on this host only |
| Any AC-* or T-* result | **Not run** | All modules remain `PLANNED`; no acceptance test has been executed |

**End of specification.**

