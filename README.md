<div align="center">

<img src="https://github.com/amkyawdev.png" width="96" height="96" alt="Aung Myo Kyaw (amkyawdev) GitHub avatar" />

# KyawForge

**Local-first၊ CPU-first AI agent ecosystem အတွက် ဗိသုကာ သတ်မှတ်ချက် ပရောဂျက်**

[GitHub Profile](https://github.com/amkyawdev) · [Repository](https://github.com/amkyawdev/kyawforge)

</div>

> **အရေးကြီးသော အခြေအနေ။** ဤ repository တွင် လက်ရှိ **ဗိသုကာ သတ်မှတ်ချက် (specification) စာရွက်စာတမ်းများသာ** ပါဝင်သည်။
> source code၊ package၊ build သို့မဟုတ် deployment မရှိပါ။ စာရွက်စာတမ်းထဲရှိ module အားလုံးသည် `PLANNED` ဖြစ်သည်။
> မည်သည့် လုပ်ဆောင်ချက်ကိုမျှ "ပြီးစီးပြီ"၊ "ထုတ်လုပ်ရန် အသင့်" သို့မဟုတ် "စမ်းသပ်ပြီး" ဟု မဆိုနိုင်ပါ။

<a id="overview"></a>
## အကျဉ်းချုပ် (Overview)

KyawForge သည် အသုံးပြုသူ၏ ကိုယ်ပိုင်စက်ပေါ်တွင် အလုပ်လုပ်သော **local-first၊ CPU-first** AI agent ပတ်ဝန်းကျင်တစ်ခုအတွက်
ဗိသုကာ သတ်မှတ်ချက် ပရောဂျက်ဖြစ်သည်။ သတ်မှတ်ချက်တွင် TypeScript monorepo၊ CLI၊ long-running local daemon၊
MCP server များနှင့် ပါးလွှာသော Android companion တစ်ခုကို အစိတ်အပိုင်းများအဖြစ် ဖော်ပြထားသည်။

ဤအစိတ်အပိုင်းများအားလုံးသည် **ဒီဇိုင်း သတ်မှတ်ချက်များ** သာဖြစ်ပြီး အကောင်အထည်ဖော်ထားခြင်း မရှိပါ။
လက်ရှိ အခြေအနေကို အောက်ပါဇယားတွင် အတိအကျ ဖော်ပြထားသည်။

| အချက် | လက်ရှိ အတည်ပြုနိုင်သော အခြေအနေ |
|---|---|
| နောက်ဆုံး သတ်မှတ်ချက် | `KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md` |
| သတ်မှတ်ချက် အမျိုးအစား | `DRAFT — ARCHITECTURE SPECIFICATION ONLY` |
| အကောင်အထည်ဖော်မှု | မရှိပါ — module အားလုံး `PLANNED` |
| Milestone M0 | **OPEN** |
| Milestone M1 | **ON HOLD** (PM ညွှန်ကြားချက်အရ) |
| PM အတည်ပြုချက် | **မရသေးပါ** — §19 checklist မပြီးစီး |
| Architecture review | v1.3.3 အတွက် review ပေးပို့ထားသည်; ရလဒ်သည် `PENDING` ဖြစ်ပြီး အတည်ပြုချက် မဟုတ်ပါ |
| အန္တရာယ် မှတ်တမ်း | R-01 မှ R-32 အထိ; တစ်ခုမျှ PM လက်ခံခြင်း မရသေးပါ (`OPEN`) |
| လိုက်လျောညီထွေ စစ်ဆေးမှု | AC **၃၂၂** ခု (၃၂၂/၃၂၂ ချိတ်ဆက်ပြီး), test definition **၂၄၅** ခု (AC-linked ၂၂၉ + non-AC ၁၆) |
| စမ်းသပ်မှု / benchmark | မရှိပါ — acceptance test နှင့် benchmark တစ်ခုမျှ မ run ရသေးပါ |

<a id="vision"></a>
## ရည်မှန်းချက် (Vision)

သတ်မှတ်ချက်က ဦးတည်ထားသည့် ရည်မှန်းချက်များမှာ အောက်ပါအတိုင်း ဖြစ်သည်။

- **Local-first:** cloud ကို မဖြစ်မနေ မလိုအပ်ဘဲ အသုံးပြုသူ၏ စက်ပေါ်တွင် အလုပ်လုပ်နိုင်ရန်။
- **CPU-first:** GPU ကို အခြေခံအဖြစ် မမှီခိုဘဲ လုပ်ဆောင်နိုင်ရန်။
- **Policy နှင့် approval:** လုပ်ဆောင်ချက်တိုင်းကို ထင်ရှားသော မူဝါဒနှင့် အတည်ပြုချက်ဖြင့် ထိန်းချုပ်ရန်။
- **ရိုးသားသော ကန့်သတ်ချက်များ:** platform တစ်ခုချင်းစီတွင် အကာအကွယ် အားနည်းသည့်နေရာများကို ဖုံးကွယ်မနေဘဲ
  `ENFORCED`၊ `BEST_EFFORT` သို့မဟုတ် `UNAVAILABLE` ဟု တိတိကျကျ ဖော်ပြရန်။
- **Cloud ကို ရွေးချယ်ခွင့်သာ ပေးရန်:** cloud ကို opt-in၊ consent-gated BYOK လမ်းကြောင်းအဖြစ်သာ ထားရှိရန်။

ဤရည်မှန်းချက်များသည် **သတ်မှတ်ချက်ထဲတွင် ဖော်ပြထားသည့် လိုအပ်ချက်များ** ဖြစ်ပြီး လက်ရှိ ထုတ်ကုန်၏
အလုပ်လုပ်နိုင်စွမ်းကို ဖော်ပြခြင်း မဟုတ်ပါ။

<a id="architecture"></a>
## စာရွက်စာတမ်းဖော်ပြထားသော ဗိသုကာ (Documented Architecture)

အောက်ပါအကြောင်းအရာများသည် v1.3.3-spec ၏ **လိုအပ်ချက်များ** ဖြစ်သည်။ အကောင်အထည်ဖော်မှု အခြေအနေမှာ
အားလုံး `PLANNED` ဖြစ်သည်။

### Runtime နှင့် နည်းပညာ ရွေးချယ်မှုများ (အဆိုပြုထားသည်)

| အချက် | သတ်မှတ်ချက်ထဲတွင် ဖော်ပြထားသည့် ရွေးချယ်မှု |
|---|---|
| Primary runtime | Node.js 24 LTS; CI pin `v24.24.0`; support window `>=24.15.0 <25.0.0` |
| Conditional runtime | Node.js 26 LTS — compatibility matrix မအောင်မြင်မချင်း မပံ့ပိုးပါ |
| Language | TypeScript၊ ESM၊ `strict` mode |
| Package manager | pnpm workspaces၊ lockfile တစ်ခုတည်း |
| Persistence | built-in `node:sqlite` သာ; `better-sqlite3`၊ `sqlite3` နှင့် `node-gyp` မပါ |
| Crypto | `node:crypto` နှင့် WebCrypto သာ; third-party crypto မပါ |
| Android | Kotlin + Jetpack Compose; device ပေါ်တွင် native inference မရှိ |

ဤရွေးချယ်မှုများနှင့် ဆက်စပ်သော ဆုံးဖြတ်ချက် D-01 မှ D-15 အထိကို သတ်မှတ်ချက်တွင် `PROPOSED` ဟု
သတ်မှတ်ထားပြီး PM အတည်ပြုချက် မရသေးပါ။

### Package များ (အားလုံး `PLANNED`)

| Layer | Package | သတ်မှတ်ချက်ထဲတွင် ဖော်ပြထားသည့် တာဝန် |
|---|---|---|
| L0 | `contracts` | types၊ schemas၊ wire formats၊ error codes |
| L1 | `observability` | structured logs၊ redaction၊ metrics၊ audit sink |
| L2 | `secret-vault` | AES-256-GCM vault၊ HKDF subkeys၊ rotation |
| L2 | `plugin-sandbox` | `ISO_NONE` / `ISO_PROCESS` / `ISO_NAMESPACE` supervision |
| L2 | `bridge-protocol` | pairing၊ offline queue၊ replay၊ device registry |
| L2 | `inference-adapters` | llama.cpp/Ollama client၊ bounded CPU queue |
| L2 | `memory-engine` | SQLite schema၊ DB worker၊ migration၊ backup |
| L2 | `update-manager` | trust anchors၊ verify၊ anti-rollback၊ atomic swap |
| L2 | `mcp-servers/*` | bundled `fs`၊ `git`၊ `sqlite-eval`၊ `media-srt` server များ |
| L3 | `mcp-host` | server lifecycle၊ transport policy၊ limits |
| L4 | `core-daemon` | policy engine၊ orchestration၊ egress broker |
| L5 | `cli` | commands၊ local IPC client |
| L5 | `apps/android-bridge` | Kotlin/Compose companion |

Dependency စည်းမျဉ်းမှာ အောက်ဘက်သို့သာ ညွှန်ရမည်။ `contracts` သည် မည်သည့် package ကိုမျှ import မလုပ်ရပါ။
`node:sqlite` ကို `memory-engine` ၏ driver adapter တစ်ခုတည်းကသာ ထိကိုင်ခွင့်ရှိသည်။ ဤစည်းမျဉ်းများကို
စစ်ဆေးမည့် dependency-cycle check ကိုလည်း သတ်မှတ်ထားသည်; လက်ရှိတွင် run ထားခြင်း မရှိပါ။

### Trust zone များ

| Zone | အကြောင်းအရာ | သတ်မှတ်ထားသည့် အကာအကွယ် |
|---|---|---|
| Z0 | CLI | same-UID local IPC peer credential |
| Z1 | daemon၊ DB worker၊ vault၊ memory၊ update-manager | process separation; DB worker တစ်ခုတည်း SQLite writer |
| Z2 | bundled MCP servers | parent-owned stdio; network မရှိ |
| Z3 | third-party plugins | sandbox isolation level + capability grant |
| Z4 | Android companion | pairing၊ device identity၊ mTLS၊ signed commands |
| Z5 | cloud provider | egress broker + live consent grant |

### ထည့်သွင်းမည် မဟုတ်သည့် အရာများ (Non-goals)

- လက်ရှိ version တွင် အကောင်အထည်ဖော်မှု မပါဝင်ခြင်း။
- Cloud-first သို့မဟုတ် cloud မဖြစ်မနေ လိုအပ်သော လမ်းကြောင်း မထားရှိခြင်း။
- GPU-first inference မဟုတ်ခြင်း။
- Rust/Python ကို default module အဖြစ် မထည့်သွင်းခြင်း။
- `node-gyp` SQLite addon များ မသုံးခြင်း။
- Multi-tenant သို့မဟုတ် hosted server mode မထားရှိခြင်း။
- Plugin marketplace၊ remote plugin fetch သို့မဟုတ် third-party code auto-install မပြုလုပ်ခြင်း။
- Termux/Android တွင် ခိုင်မာသော OS isolation ရှိသည်ဟု မဆိုခြင်း။
- Universal memory ceiling သို့မဟုတ် အာမခံထားသော performance ကို မကြေညာခြင်း။

<a id="repository"></a>
## Repository မြေပုံ (Repository Map)

ဤဇယားသည် **လက်ရှိ repository တွင် အမှန်တကယ် ရှိနေသော ဖိုင်များ** ကို ဖော်ပြသည်။
သတ်မှတ်ချက် §6 ထဲရှိ `packages/`၊ `apps/`၊ `docs/` နှင့် `.github/workflows/` တို့သည်
**အနာဂတ်အတွက် အစီအစဉ်များသာ** ဖြစ်ပြီး ဤ repository တွင် မရှိသေးပါ။

| လမ်းကြောင်း | အကြောင်းအရာ | အခြေအနေ |
|---|---|---|
| `README.md` | ဤစာရွက်စာတမ်း | Documentation |
| `KYAWFORGE_FINAL_ARCHITECTURE_v1.1.1-spec.md` … `…v1.3.3-spec.md` | ဗိသုကာ သတ်မှတ်ချက် ဗားရှင်း ၂၃ ခု | DRAFT specification |
| `KYAWFORGE_v1.1.3_CHANGELOG.md` … `…v1.3.3_CHANGELOG.md` | ဗားရှင်း ၂၁ ခု၏ changelog | Documentation |
| `KYAWFORGE_v1.1.4_RISKS.md` … `…v1.3.3_RISKS.md` | ဗားရှင်း ၂၀ ခု၏ အန္တရာယ် မှတ်တမ်း | Documentation |
| `KYAWFORGE_v1.1.4_TRACEABILITY.md` … `…v1.3.3_TRACEABILITY.md` | ဗားရှင်း ၂၀ ခု၏ traceability | Documentation |
| `KYAWFORGE_v1.1.2_VERIFICATION.md`၊ `KYAWFORGE_v1.1.3_VERIFICATION.md` | စာရွက်စာတမ်း စစ်ဆေးမှု မှတ်တမ်း ၂ ခု | Documentation checks only |
| `KYAWFORGE_v1.1.2_PATCH_NOTES.md` | v1.1.2 patch မှတ်စု | Documentation |

လက်ရှိ root တွင် Markdown ဖိုင် **၈၈ ဖိုင်** ရှိပြီး ၎င်းတို့အားလုံးသည် စာရွက်စာတမ်းများ ဖြစ်သည်။
`package.json`၊ `pnpm-workspace.yaml`၊ `tsconfig.base.json`၊ `LICENSE`၊ `SECURITY.md`၊ `AGENTS.md`၊
source directory သို့မဟုတ် CI workflow မရှိပါ။

သတ်မှတ်ချက်၏ ဖော်ပြချက်အရ v1.3.3 သည် v1.3.2 နှင့် ၎င်းမတိုင်မီ ဗားရှင်းများကို supersede လုပ်သည်။
v1.3.3 သည် restore လုပ်ခြင်းကို ပုံမှန် recovery အဖြစ် မထားတော့ဘဲ `RESTORE_QUARANTINE` အခြေအနေဖြင့်
စစ်ဆေးမှု မပြီးမချင်း ဝန်ဆောင်မှု အားလုံးကို ရပ်တန့်ထားသည်။ Database အတွင်းမှ marker များဖြင့်
restore freshness ကို မသက်သေနိုင်ကြောင်း ရိုးသားစွာ ဖော်ပြထားသည်။ TBD များ မပိတ်သေးပါ။
ဗားရှင်း တစ်ခုချင်းစီ၏ ပြောင်းလဲမှုနှင့် စစ်ဆေးမှု အသေးစိတ်ကို သက်ဆိုင်ရာ `CHANGELOG`၊ `RISKS` နှင့်
`TRACEABILITY` ဖိုင်များတွင် ကြည့်နိုင်သည်။

<a id="development"></a>
## ဖွံ့ဖြိုးတိုးတက်ရေး လမ်းညွှန် (Development Guidance)

လက်ရှိ repository သည် **စာရွက်စာတမ်းများသာ** ဖြစ်သောကြောင့် အောက်ပါတို့ကို အတည်ပြုထားသည်။

- `pnpm install`၊ build၊ lint၊ type-check သို့မဟုတ် test command များ **မရှိပါ**။
- package များ၊ dependency များ သို့မဟုတ် lockfile များ **မရှိပါ**။
- CI workflow များ **မရှိပါ**။
- သတ်မှတ်ချက်ထဲရှိ လုပ်ဆောင်ချက်များကို အလုပ်လုပ်နိုင်သော command အဖြစ် မယူဆရပါ။

စာရွက်စာတမ်းများကို ဖတ်ရှုရန် repository ကို clone လုပ်နိုင်သည်။

```bash
git clone https://github.com/amkyawdev/kyawforge.git
cd kyawforge
```

ပထမဆုံး ဖတ်ရန် အကြံပြုသော အစီအစဉ်မှာ-

1. [`KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md`](KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md) — နောက်ဆုံး သတ်မှတ်ချက်။
2. [`KYAWFORGE_v1.3.3_CHANGELOG.md`](KYAWFORGE_v1.3.3_CHANGELOG.md) — နောက်ဆုံး ပြောင်းလဲမှု။
3. [`KYAWFORGE_v1.3.3_RISKS.md`](KYAWFORGE_v1.3.3_RISKS.md) — ကျန်ရှိနေသော အန္တရာယ်များ။
4. [`KYAWFORGE_v1.3.3_TRACEABILITY.md`](KYAWFORGE_v1.3.3_TRACEABILITY.md) — လိုက်လျောညီထွေ စစ်ဆေးနိုင်မှု။

သတ်မှတ်ချက်တွင် acceptance criteria **၃၂၂** ခုနှင့် test definition **၂၄၅** ခုကို ဖော်ပြထားသည်
(AC-linked ၂၂၉ ခု၊ non-AC verification ၁၆ ခု)။
၎င်းတို့သည် **သတ်မှတ်ချက်များသာ** ဖြစ်ပြီး မ run ရသေးပါ။ မည်သည့် AC သို့မဟုတ် test မျှ
အောင်မြင်သည်ဟု မဆိုနိုင်ပါ။

<a id="governance"></a>
## အုပ်ချုပ်မှုနှင့် အတည်ပြုချက် နယ်မြေ (Governance)

| အခန်း | တာဝန် |
|---|---|
| Product Manager | **Aung Myo Kyaw (AmkyawDev)** — scope၊ priorities၊ milestone approval၊ acceptance sign-off၊ risk acceptance |
| Architecture reviewer | **GPT-6 / OpenHands** — စစ်ဆေးမှု ရလဒ်များကိုသာ မှတ်တမ်းတင်သည်; အတည်ပြုပိုင်ခွင့် မရှိပါ |
| Research & Review | **Gemini** — စံနှုန်း တိကျမှုနှင့် threat-model ပြန်လည် စစ်ဆေးခြင်း |

**အတည်ပြုပိုင်ခွင့် (Approval authority):** PM သည် တစ်ဦးတည်းသော လက်ခံအတည်ပြုပိုင်ခွင့်ရှိသူ ဖြစ်သည်။
Reviewer များ (GPT-6၊ OpenHands) သည် စစ်ဆေးမှု ရလဒ်ကို မှတ်တမ်းတင်နိုင်သည်သာ ဖြစ်ပြီး ဗိသုကာ အတည်ပြုခြင်း၊
အန္တရာယ် လက်ခံခြင်း၊ M0 ပိတ်ခြင်း သို့မဟုတ် M1 ခွင့်ပြုခြင်းကို မပြုနိုင်ပါ။ စာရွက်စာတမ်း review ပြီးစီးခြင်းသည်
PM လက်ခံခြင်း မဟုတ်ပါ။
သတ်မှတ်ချက် §19 တွင် "PM ကိုယ်တိုင် အချက်တိုင်းကို အတည်ပြုရမည်; မပြီးသော အချက်များက M0 ကို ပိတ်ဆို့သည်"
ဟု ဖော်ပြထားသည်။ GPT-6 သည် reviewer ဖြစ်ပြီး အတည်ပြုပိုင်ခွင့် မဟုတ်ပါ။

လက်ရှိ အုပ်ချုပ်မှု အခြေအနေ-

- **M0 OPEN** — v1.3.3 အတွက် review မပြီးသေးပါ; PM ဆုံးဖြတ်ချက် ၂၁–၂၆ လည်ပတ် မပြီးပါ။
- **M1 ON HOLD** — PM ညွှန်ကြားချက်အရ ရပ်ထားသည်။
- **PM approval pending** — §19 checklist ကို PM က လက်မှတ် မထိုးရသေးပါ။
- ဆုံးဖြတ်ချက် D-01 မှ D-15 နှင့် §23 ရှိ ဆုံးဖြတ်ချက်များသည် `PROPOSED` သာ ဖြစ်သည်။
- ဤ README သည် PM အတည်ပြုချက်၊ M0 ပိတ်ခြင်း၊ M1 ခွင့်ပြုချက် သို့မဟုတ် ထုတ်လုပ်ရန် အသင့်ဖြစ်မှုကို
  မကြေညာပါ။

<a id="limitations"></a>
## ကန့်သတ်ချက်များ (Current Limitations)

- **အကောင်အထည်ဖော်မှု မရှိပါ။** source code၊ package၊ build သို့မဟုတ် deployment မရှိပါ။
- **စမ်းသပ်မှု မရှိပါ။** unit၊ integration၊ security၊ compatibility နှင့် performance test များ မ run ရသေးပါ။
- **Benchmark မရှိပါ။** performance ကို report-only baseline အဖြစ်သာ သတ်မှတ်ထားပြီး တိုင်းတာမှု မရှိပါ။
- **UI မရှိပါ။** desktop နှင့် Android မျက်နှာပြင်များသည် `PLANNED` ဖြစ်ပြီး design-review gate မပြီးသေးပါ။
- **Platform ကန့်သတ်ချက်များ။** Termux/Android တွင် `ISO_NAMESPACE` နှင့် cgroup cap များသည်
  `UNAVAILABLE` ဖြစ်ပြီး process isolation သည် `BEST_EFFORT` သာ ဖြစ်သည်။
- **`node:sqlite` အန္တရာယ်။** Node 24.24.0 တွင် `node:sqlite` သည် Stability 1.2 (Release candidate) ဖြစ်ပြီး
  minor release တွင် API ပြောင်းနိုင်သည်။
- **ဖွင့်ထားသော အန္တရာယ်များ။** R-01 မှ R-31 အထိ ကျန်ရှိနေပြီး PM က လက်ခံခြင်း သို့မဟုတ် ပိုင်ရှင် သတ်မှတ်ခြင်း
  မပြုရသေးပါ။ TBD-32၊ TBD-34၊ TBD-35၊ TBD-36 နှင့် TBD-37 တို့သည် ဖွင့်ထားဆဲ ဖြစ်သည်။
- **Clock continuity ကန့်သတ်ချက်။** သိမ်းဆည်းထားသော `now_high_water` သည် နောက်သို့ ရွေ့သော နာရီကို
  အကန့်အသတ်ဖြင့်သာ စစ်ဆေးနိုင်သည်။ တိတ်ဆိတ်နေသော အချိန်အတွင်း high-water အထက် သို့ ပြန်ရွေ့ခြင်းကို
  မစစ်ဆေးနိုင်ပါ။ ထို့ကြောင့် lease အားလုံးကို restart တွင် invalid လုပ်သည့် run-scoped rule ကို
  အဆိုပြုထားပြီး PM အတည်ပြုချက် (ဆုံးဖြတ်ချက် ၂၆) မရသေးပါ။
- **လက်ခံနိုင်မှု ကုန်ကျစရိတ်။** Run-scoped rule အရ restart တစ်ခုစီသည် လုပ်ဆောင်နေဆဲ claim များကို စွန့်လွှတ်မည်
  ဖြစ်ပြီး `DISPATCHED` အလုပ်များသည် `UNKNOWN` ဖြစ်ကာ reconciliation လိုအပ်မည်။
- **Font မရရှိပါ။** ပရောဂျက်အတွက် ရည်ရွယ်ထားသော `Akkhayar-Robo-Regular.ttf` ဖိုင်သည် ဤ repository တွင်
  မပါဝင်ပါ။ GitHub README Markdown သည် custom font ကို အတင်းအကြပ် သတ်မှတ်နိုင်ခြင်း မရှိပါ။
  ထို့ကြောင့် placeholder သို့မဟုတ် ကျိုးနေသော လင့်ခ် မထည့်ထားပါ။
- ဤ README သည် သတ်မှတ်ချက်၏ အစားထိုး မဟုတ်ပါ။ ကွဲလွဲမှုရှိပါက သတ်မှတ်ချက် စာရွက်စာတမ်းက ဦးစားပေးသည်။

<a id="contribution"></a>
## ပံ့ပိုးမှုနှင့် ပြောင်းလဲမှု မူဝါဒ (Proposed Change Policy)

အောက်ပါမူဝါဒသည် **အဆိုပြုထားခြင်း** ဖြစ်ပြီး လက်ရှိ အတည်ပြုထားသော လုပ်ငန်းစဉ် မဟုတ်ပါ။

- M0 မပိတ်မချင်း နှင့် M1 ခွင့်ပြုချက် မရမချင်း **အကောင်အထည်ဖော်မှု PR များ** မဖွင့်ရန် အကြံပြုသည်။
- ဗိသုကာ သတ်မှတ်ချက် ပြောင်းလဲလိုပါက အကြောင်းပြချက်၊ သက်ရောက်မှုနှင့် traceability အချက်အလက်များ
  ပါဝင်သော PR အဖြစ် တင်သွင်းရန်။
- သမိုင်းဝင် စာရွက်စာတမ်းများကို ပြန်လည် မပြင်ဆင်ဘဲ ဗားရှင်းအသစ်နှင့် သက်ဆိုင်ရာ `CHANGELOG`၊ `RISKS`၊
  `TRACEABILITY` ဖိုင်များ ထည့်သွင်းရန်။
- ဗိသုကာ သို့မဟုတ် milestone အပေါ် သက်ရောက်သော ဆုံးဖြတ်ချက်တိုင်းအတွက် PM အတည်ပြုချက် လိုအပ်သည်။
- လုံခြုံရေး ပြဿနာများကို public issue တွင် အသေးစိတ် မရေးဘဲ repository owner ထံ တိုက်ရိုက်
  ဆက်သွယ်ရန် အကြံပြုသည်။
- Token၊ key သို့မဟုတ် အခြား လျှို့ဝှက်ချက်များကို ဤ repository တွင် မထည့်သွင်းရပါ။

<a id="links"></a>
## လင့်ခ်များ (Links)

### Repository စာရွက်စာတမ်းများ

- [နောက်ဆုံး ဗိသုကာ သတ်မှတ်ချက် (v1.3.3)](KYAWFORGE_FINAL_ARCHITECTURE_v1.3.3-spec.md)
- [v1.3.3 Changelog](KYAWFORGE_v1.3.3_CHANGELOG.md)
- [v1.3.3 Risks](KYAWFORGE_v1.3.3_RISKS.md)
- [v1.3.3 Traceability](KYAWFORGE_v1.3.3_TRACEABILITY.md)
- [v1.1.2 Verification](KYAWFORGE_v1.1.2_VERIFICATION.md)
- [v1.1.3 Verification](KYAWFORGE_v1.1.3_VERIFICATION.md)

### ပြင်ပလင့်ခ်များ

- [amkyawdev GitHub profile](https://github.com/amkyawdev)
- [KyawForge repository](https://github.com/amkyawdev/kyawforge)
- [Profile avatar](https://github.com/amkyawdev.png)

---

**စာရွက်စာတမ်း အခြေအနေ:** ဤ README ကို `2026-12-24` တွင် v1.3.3 စာရွက်စာတမ်းများနှင့်
repository အတွင်း ဖိုင်/လင့် တည်ရှိမှုအပေါ် အခြေခံ၍ ပြင်ဆင်ထားသည်။ ၎င်းသည် စာရွက်စာတမ်း စစ်ဆေးမှုသာ
ဖြစ်ပြီး build၊ runtime၊ benchmark သို့မဟုတ် ထုတ်ကုန် စမ်းသပ်မှု မဟုတ်ပါ။ M0 ပိတ်ခြင်း၊ M1 ခွင့်ပြုခြင်း
သို့မဟုတ် PM အတည်ပြုချက်ကို ဤ README က မကြေညာပါ။
