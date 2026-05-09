# KVASI · US Incubator & Capital Strategy — Master Synthesis

**Compiled:** 2026-05-09
**Subject:** KVASI.ai — real-world evaluation infrastructure for embodied AI policies
**Founder:** Anuj Zore (UMD MEng Robotics; Founding Research Engineer, Lucky Robots Austin; RSS '24, IROS '24)
**Co-founders:** Niketan Waghule (Automation), Shreyas Somnathe (Operations)
**Stage:** Pre-seed; raise target $2.4M; pilot program live
**Source documents:** 17 parallel research agents (`01_*.md` … `17_*.md` in this folder)

---

## 1 · The 60-second answer

KVASI sits at the bullseye of three 2026 capital tailwinds: **YC's robotics RFS**, **DoD T&E modernization (NIST AI RMF + CDAO Tradewinds + DIU MYSTIC DEPOT)**, and **the embodied-AI infra wedge** that Encord/Scale/Surge already validated. The right play is **not** "pick one accelerator" — it's a **stacked, parallel campaign** across four lanes:

| Lane | Why it matters | Top targets |
|---|---|---|
| **Equity accelerator (signal + leadership $)** | Brand + cohort + investor day | YC F26, Capital Factory CDI, NVIDIA Inception, MassRobotics |
| **Strategic equity / fellowship** | Better terms + AI-infra peers | SPC Founder Fellowship, Neo Residency, Unshackled Ventures |
| **Non-dilutive runway** | $3–5M addressable in 18 months | NSF SBIR, NIST AISI, AFWERX, DIU CSO, TEDCO Builder |
| **Credits + GTM partnerships** | $600K–$900K in cloud/GPU + customer intros | NVIDIA Inception, MS Founders Hub/Pegasus, GCP AI Tier, HuggingFace/LeRobot |

Stack value if executed cleanly: **~$1.2–1.8M dilutive equity (15–22% total) + $3–5M non-dilutive + $600–900K credits**. That's the entire $2.4M ask covered by non-dilutive capital alone, with equity rounds reserved for category-defining leads (Lux, CRV, a16z American Dynamism, Founders Fund FF Science, Toyota Ventures Frontier).

---

## 2 · The full landscape (by tier)

### TIER 1 — Apply within 30 days

| Program | Type | Terms | Why now |
|---|---|---|---|
| **NVIDIA Inception** | Credits + ecosystem | Free; up to $100K DGX Cloud + GTC demo + Cap Connect VC intros | Direct fit w/ Cosmos/Isaac/GR00T narrative; rolling, low-friction. *(See `06_big_tech.md`)* |
| **Capital Factory** Austin (All Access + CDI) | Membership + Defense network | $250K credits for 1% (or stay membership-only) | Anuj is in Austin; 8th-floor Center for Defense Innovation co-locates DIU + AFWERX + AAL — the single largest DoD innovation node under one roof. *(See `13_texas.md`)* |
| **Y Combinator F26** | Accelerator | $125K @ 7% + $375K MFN; ~0.6–1% accept | F26 deadline ~Aug; YC's Robotics RFS targets exactly KVASI. **Co-founder gap is the #1 silent kill.** *(See `01_ycombinator.md`, `15_yc_robotics_alumni.md`)* |
| **NSF SBIR Project Pitch** | Non-dilutive | $305K Phase I, then $1.25M Phase II + $500K matched IIb | 3-week response on pitch; robotics is a named topic. *Confirm 51% US-citizen ownership rule before applying.* *(See `11_sbir_grants.md`)* |
| **Z Fellows** | Fellowship | $10K @ $1B cap + network | Weekly cohorts, fast yes/no, no opportunity cost. *(See `10_fellowships.md`)* |
| **Emergent Ventures** (Mercatus / Tyler Cowen) | Non-dilutive grant | $5K–$50K, 3-question app | Fast, signal-positive, non-dilutive. *(See `10_fellowships.md`)* |
| **Unshackled Ventures** | VC w/ visa support | $300–750K pre-seed, employer-of-record for O-1/H1B | Anuj's visa runway; 100/100 visa filings success; robotics in portfolio (Daxo, Apolink). *(See `17_immigrant_diversity.md`)* |
| **MS Founders Hub** + **GCP AI Tier** | Credits | $150–350K Azure + $250–350K GCP | Stack on Inception. Self-serve. *(See `06_big_tech.md`)* |
| **Hugging Face / LeRobot partnership** | Distribution | Co-branded dataset + blog | Anuj's lineage; cheapest credibility win. *(See `06_big_tech.md`)* |

### TIER 2 — Apply Q3 2026

| Program | Type | Terms | Notes |
|---|---|---|---|
| **MassRobotics Accelerator** (Boston) | Equity-free cohort | $100K, no dilution, 13 wks | Cohort = your customer base. *(See `04_robotics_hardware.md`)* |
| **HAX (Newark)** | Hardware accelerator | $250K–$550K, 6-mo residency | 33–50% portfolio is robotics; supply-chain unmatched. *(See `04_robotics_hardware.md`)* |
| **Berkeley SkyDeck** | Accelerator | $200K @ 7.5%, BAIR network | Apply Jan 13–Feb 13 window. *(See `04_robotics_hardware.md`, `05_university.md`)* |
| **SPC Founder Fellowship** | Fellowship | $400K @ 7% + guaranteed $600K next round | Strongest cultural fit for research→founder pivot; SPC ran an Embodied AI hackathon May '26. *(See `03_ai_accelerators.md`, `10_fellowships.md`)* |
| **Neo Residency** (Ali Partovi) | Fellowship | $750K uncapped SAFE, equity scales 0.75–5% | Cleanest terms in market; explicitly hunts technical founders. *(See `10_fellowships.md`)* |
| **Alchemist Accelerator** | Pure-B2B accelerator | $25K + ~5%, 6 mo | Only accelerator with explicit enterprise-monetization mandate. *(See `09_regional_network.md`)* |
| **AFWERX Open Topic** | DoD non-dilutive | $75K Phase I → $1.7M Phase II → $1–15M STRATFI | Requires US-citizen majority owners. *(See `07_defense_dualuse.md`, `11_sbir_grants.md`)* |
| **DIU CSO / MYSTIC DEPOT lineage** | DoD contract (OT) | Variable, no citizenship gate | DIU + ODNI literally solicited "vendor-agnostic AI eval harness" — KVASI is the answer. Submit unsolicited follow-on. *(See `07_defense_dualuse.md`)* |
| **NIST AI Safety Institute / AI RMF** | Non-dilutive | $10M congressional appropriation for eval frameworks | KVASI's product *is* what they fund. *(See `11_sbir_grants.md`)* |
| **TEDCO Pre-Seed Builder Fund** (Maryland) | Convertible note | Up to $750K | Requires MD entity (easy via UMD Discovery District). *(See `11_sbir_grants.md`, `12_east_coast.md`)* |
| **Newlab Brooklyn + NYCEDC Founder Fellowship** | Hardware platform + grant | Membership; up to $75K grant | 84,000 sq ft pilot space; Kyber Labs (peer) is a member. *(See `12_east_coast.md`)* |
| **NSF I-Corps National Teams** | Non-dilutive | $50K, 100 customer interviews | Sponsor via UMD or UT Austin. *(See `05_university.md`)* |

### TIER 3 — Defer or skip

| Program | Why skip |
|---|---|
| **Techstars** | Austin closed; only Space Accelerator (LA, Fall '26) is a fit, but defer to Spring '27 with paying design partner. *(See `02_techstars.md`)* |
| **a16z Speedrun SR007** | Apps closed May 17, 2026 — target SR008. *(See `03_ai_accelerators.md`)* |
| **OpenAI Converge 3** | Not announced; portfolio (Figure, 1X, PI) is the customer base — pursue Startup Fund directly. *(See `03_ai_accelerators.md`)* |
| **Thiel Fellowship** | Age 22 cap — Anuj ineligible. *(See `10_fellowships.md`)* |
| **Pioneer.app** | Shut down mid-2024. |
| **Stanford StartX, MIT delta v, Harvard i-lab, CMU Olympus** | Current-student gates. *(See `05_university.md`)* |
| **500 Global, Founders Factory US, gener8tor, MassChallenge generalist, Tech Wildcatters, DreamIt, Founder Institute** | Stage/vertical mismatch. *(See `09_regional_network.md`)* |
| **ERA NYC** | SaaS-skewed, 6% dilution not justified. |
| **Activate / Cyclotron Road** | $2M non-government raise cap — KVASI's $2.4M ask is over the line. **Diligence with Activate staff before assuming a hard skip.** *(See `08_deeptech.md`)* |
| **Backstage Capital, Harlem Capital** | In transition / post-product+rev gate. *(See `17_immigrant_diversity.md`)* |
| **GEIR Texas** | Gov. Abbott froze H-1B at TX public universities Jan '26. |
| **MassChallenge generalist** | <$1M raised eligibility; KVASI exceeds. |

---

## 3 · Direct competitive precedent inside YC (must read before pitching)

KVASI's wedge is **already inside the YC portfolio**. Differentiation must be sharp:

- **One Robot (W26)** — explicitly "world models for robot evals and training" (closest direct comp, sim-side)
- **Cortex AI (F25)** — "physical world becomes the next training and evaluation set"; HITL evals + marketplace (data-side)
- **Qualia, Asimov, Ember, Miru, Saphira, Sensei, K-Scale, Mbodi** — adjacent picks-and-shovels
- **K-Scale Labs** — raised $4.75M from Lux/Pioneer/AI Grant, **shut down Nov '25** (cautionary tale: open-source humanoid wedge without commercial traction)

**Open whitespace KVASI owns**: standardized **benchmark-based scoring + auditable reliability grading for VLAs on real rigs**. One Robot is sim. Cortex is data. Nobody is *physical instrumentation + standards-aligned reporting*. Pitch this exactly.

*(Full list in `15_yc_robotics_alumni.md`)*

---

## 4 · Application playbook — distilled

From `16_playbooks_tactics.md`, `01_ycombinator.md`, `14_case_studies.md`:

**Narrative framing (use everywhere):** "Cloudflare for robot evals" or "AWS for embodied AI validation" — mirrors Snorkel/Scale/Encord arc. **Do not** pitch as "robotics company"; pitch as **infrastructure**. Garry Tan's S26 RFS framing supports this.

**1-minute video formula:**
1. Live robot-arm-on-rig footage (5s)
2. All 3 founders speaking briefly + spontaneously (15s) — solves the "are these people real" question
3. The customer pain in one quote ("$150K–$500K rig per company") (10s)
4. The wedge ("plug in your policy, leave with a reliability fingerprint") (10s)
5. Traction proof — pilot logos / LOI count (15s)
6. Closing why-now ("VLA models shipping every quarter; T&E doesn't exist") (5s)

**Founder narrative:** Covariant template (Abbeel-Chen-Duan-Zhang) — "left research because the constraint moved from models to validation." Lucky Robots shipping artifact = more leverage than papers alone. Cite RSS '24 / IROS '24 by name.

**Pre-empt the 6 kill-questions:**
1. Tiny market → cite TAM stack ($1B+) and pull Anduril/Saronic comps
2. NVIDIA will absorb this → counter with neutrality + standards alignment moat (NIST AI RMF, UL/ISO emerging)
3. Hardware doesn't scale → counter with World Augmentation Engine (one rig × N variants)
4. CAC → land $150–300K ARR contracts; expand to $500K+
5. Team gap → solo-CEO + clear functional cofounder roles (Niketan: rigs/automation, Shreyas: ops/GTM)
6. Why now → VLA model release cadence + insurance/regulator pressure on physical AI

**Traction stack to assemble before applying (60 days):**
- 3–5 LOIs from frontier robotics labs (Skild, PI, Figure, 1X, Standard Bots, Diligent — many are NVIDIA Inception members; use that as warm intro path)
- 1 paid pilot ($25–75K) — even a single one moves YC interview odds materially
- North-Star metric: # rig-hours of policy evaluation delivered, growing 30–50% MoM
- 200+ ⭐ on a public eval-harness repo + LeRobot integration

---

## 5 · Visa & ownership realities (do not skip)

*(See `17_immigrant_diversity.md`, `11_sbir_grants.md`, `07_defense_dualuse.md`)*

- **SBIR/STTR/AFWERX/STRATFI** require ≥51% US citizen/LPR ownership. **Blocker if all three founders are non-citizens.** Two paths:
  1. Add a US-citizen co-founder/CTO with majority equity-on-paper (functional founder retains control via voting agreement)
  2. Restructure cap table after first US-citizen exec hire
- **No citizenship gate**: DIU CSO/OT, DARPA BAA/AIE, In-Q-Tel, NSIN, NSF SBIR (some topics — verify), Catalyst, H4D
- **File O-1A within 90 days.** RSS + IROS + Lucky Robots role + accelerator SAFE valuation peg = strong petition. Premium processing ~15 days. Counsel options: Alma, Manifest Law, Stelmakh, Colombo Hurd.
- **Skip GEIR Texas** — Abbott froze H-1B at TX public universities Jan '26.
- **EB-1A is the real green-card route** given India EB-2/3 backlog. RSS/IROS pubs + national-press coverage of TOPGN/Convoi help meet criteria.

---

## 6 · Investor sequence (when ready to raise priced round)

*(See `14_case_studies.md`)*

| Role | Top targets | Rationale |
|---|---|---|
| **Lead** | Lux Capital, CRV | CRV backed both Encord (closest pitch comp) and Skild (closest customer) — single highest-leverage VC outreach |
| **Strategic** | Toyota Ventures Frontier Fund, NVIDIA NVentures, OpenAI Startup Fund | Frontier Fund explicitly funds embodied AI; OpenAI portfolio = customer pipeline |
| **Defense lane** | Founders Fund, a16z American Dynamism, 8VC, Shield Capital | Required co-pilot if T&E pivot becomes the GTM |
| **Angels** | Elad Gil, Lachy Groom, Naval, Andrej Karpathy, Trae Stephens, Pieter Abbeel, Sergey Levine, Chelsea Finn | Karpathy + Abbeel + Levine carry uniquely high signal in embodied AI infra |

---

## 7 · 90-day execution plan

**Week 1–2:**
- File NVIDIA Inception, MS Founders Hub, GCP AI Tier (parallel, self-serve)
- Submit NSF Project Pitch
- File Z Fellows + Emergent Ventures
- Engage immigration counsel for O-1A intake
- Capital Factory: book public tour, start mentor coffees
- Confirm Activate $2M cap interpretation

**Week 3–6:**
- Submit YC F26 application (3–4 weeks before deadline; use update feature for traction drops)
- Apply Unshackled Ventures (warm intro via TiE Austin + portfolio founders)
- Submit MassRobotics, HAX applications
- File AFWERX Open Topic (after cap-table check)
- Submit unsolicited follow-on referencing DIU MYSTIC DEPOT AOI
- File O-1A with premium processing

**Week 7–12:**
- Apply SPC Founder Fellowship + Neo Residency next cohort
- TEDCO Pre-Seed Builder application (after MD entity setup)
- Apply Berkeley SkyDeck (Jan window)
- Stack LOIs + 1 paid pilot to $25–75K
- Begin Lux + CRV warm-intro sequence via robotics professor advisor + ex-Lucky Robots network

**Risk-adjusted realistic outcome (12 mo)**: 1–2 accelerator yeses (most likely Capital Factory + 1 of YC/MassRobotics/SkyDeck), $1–2M non-dilutive secured (NSF SBIR I + NIST or AFWERX), $400–700K in stacked credits, O-1A approved, Series-Seed term sheet conversations open by month 9 with pilot revenue + DoD LOI in hand.

---

## 8 · File index

| # | File | Topic |
|---|---|---|
| 01 | `01_ycombinator.md` | Y Combinator deep dive |
| 02 | `02_techstars.md` | Techstars network (mostly skip) |
| 03 | `03_ai_accelerators.md` | a16z Speedrun, AI Grant, SPC, Neo, Sequoia Arc, OpenAI |
| 04 | `04_robotics_hardware.md` | HAX, MassRobotics, Bolt, SkyDeck, Lemnos, Engine |
| 05 | `05_university.md` | UMD/UT Austin/StartX/SkyDeck/I-Corps |
| 06 | `06_big_tech.md` | NVIDIA Inception, MS, GCP, AWS, HF/LeRobot |
| 07 | `07_defense_dualuse.md` | DIU, AFWERX, In-Q-Tel, NSIN, DARPA, H4D, CDAO |
| 08 | `08_deeptech.md` | Engine, Activate, ORNL Innovation Crossroads |
| 09 | `09_regional_network.md` | 500 Global, Plug and Play, Alchemist, Capital Factory |
| 10 | `10_fellowships.md` | Z Fellows, Thiel, Emergent, SPC, Neo, HF0 |
| 11 | `11_sbir_grants.md` | NSF/NIST/AFWERX/CDAO/TEDCO non-dilutive playbook |
| 12 | `12_east_coast.md` | Newlab, TEDCO, NYCEDC, Robotics Factory Pittsburgh |
| 13 | `13_texas.md` | Capital Factory, ATX VP, Goose, Gigafund, TVL |
| 14 | `14_case_studies.md` | Skild/PI/Figure/Anduril/Saronic/Encord/Scale/Surge |
| 15 | `15_yc_robotics_alumni.md` | All YC robotics/AI-infra alumni W22–F26 |
| 16 | `16_playbooks_tactics.md` | Application tactics, deck patterns, founder narrative |
| 17 | `17_immigrant_diversity.md` | Unshackled, O-1A, EB-1A, TiE, AAPI VC |
