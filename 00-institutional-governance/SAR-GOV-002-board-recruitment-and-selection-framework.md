# SAR-GOV-002: SIDPA Standards Foundation — Board Recruitment and Governor Selection Framework v1.0

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-GOV-002` *(Distinct from [GOVERNANCE.md](../GOVERNANCE.md) Structural Baseline `SAR-GOV-001`)* |
| **Object Type** | `Governance Rule / Policy` (`SAR-GOV`) — *Not registered as a domain standard (`SAR-STD-*`)* |
| **Classification** | `Proposed` (`Draft` — Institutional Governance Proposal; Non-Normative) |
| **Charter Lifecycle Stage** | `N/A — Institutional Governance Instrument` (`Draft` pending Founding Governance Authority approval) |
| **Source Provenance** | [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 2.1, 3.1–3.3, 4.1, 6.1 (pp. 3–7, 14–15); [SRC-004](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) Sec. 5 (`STD-00`), 10, 11, 15 `D5`/`D9` (pp. 7, 12–13, 17); [SRC-005](./sources/SRC-005-future-recommendations-executive-summary.md) Sec. 03 Decision 2 (p. 3) |
| **Version** | `0.1.0-proposed` *(Framework v1.0 — Proposed Governance Package)* |
| **Owner / Working Group** | `Founding Governance Authority / Interim Repository Custodian` *(Subject to `SAR-UD-002` & `D9`)* |
| **Last Updated** | `2026-12-15` |
| **Companion Governance Objects** | [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md) (*Board Composition & Governance Evolution Options*), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) (*Governor Independence & Conflict Policy*) |

> **Institutional & Technical Freeze Guardrail:** This document is a **`Proposed`** institutional governance artefact inside `00-institutional-governance/` and is **not** registered as a SIDPA domain standard. It does **not** amend [SRC-001](./sources/SRC-001-sidpa-charter.md) (whose **8-seat Board composition — Model A** remains the documented Charter baseline), does **not** establish that the SIDPA Standards Foundation or `SMA` is legally constituted or operationally established (`SAR-UD-002`, `SAR-UD-018` `D9`), and preserves the **frozen technical baseline at `d40d9f1` (`0.7.4-phase3.4`)** (`WP-4`, `SAR-ADR-003`–`005`, schemas, technical specifications, and `SAR-TST-001`–`002` remain untouched, with `SAR-TST-002-03` **BLOCKED** and `0` domain standards `Ratified`).

---

## 1. Purpose & Scope

This framework establishes a structured recruitment, assessment, conflict-screening, and staged appointment procedure for initial Governors of the proposed **SIDPA Standards Foundation**. Its objective is to build an independent multi-stakeholder Board capable of protecting technical standards neutrality while overseeing the transition from a standards-development initiative into an internationally recognized measurement and assurance institution.

- **Retained Immediate Recruitment Baseline (`Model A`):** Immediate recruitment proceeds strictly within the eight-seat Charter composition extracted in [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1 (7 voting seats + 1 non-voting `Regulatory Observer`).
- **Separate Governance Evolution Proposal (`Model B`):** The proposed nine-voting-Governor structure (with an option to expand to eleven seats) is documented separately in [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md) and Profile Section 6 below as a candidate evolution requiring formal founding authority review and Charter amendment (`SAR-UD-002`, `SAR-UD-022`).

---

## 2. Epistemic Basis: Explicit Source vs. Proposed vs. Unresolved

| Epistemic Layer | Exact Basis in SAR | Implications for This Recruitment Framework |
| :--- | :--- | :--- |
| **Explicitly Stated in Source Baseline** | [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1 (p. 5) defines 8 Board seats (`Cloud Providers 2`, `Enterprise Consumers 2`, `Hardware Vendors 1`, `Independent Auditors 1`, `Academic Research 1`, `Regulatory Observer 1 non-voting`). Sec. 3.3 (pp. 6–7) separates the `Certification Division` and `Three-Tier Dispute & Appeal Structure`. Sec. 6.1 (p. 15) requires `>66%` Board supermajority for standard ratification. [SRC-004](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) Sec. 11 (p. 13) adds `Secretariat (proposed)` and Sec. 15 `D5`/`D9` (p. 17) assign certification independence and institutional-model decisions to the Board. [SRC-005](./sources/SRC-005-future-recommendations-executive-summary.md) Sec. 03 Decision 2 (p. 3) reinforces separating standards ownership from commercial implementation and certification decisions. | Model A (`C-01`–`C-08`) maps directly onto the verbatim `SRC-001` seat structure and preserves `Certification Division` separation and the `>66%` ratification threshold as source-extracted design anchors. |
| **Proposed Governance Extensions** | Multi-stakeholder executive Chair independence, expanded functional specialties (`Finance & Audit`, `Standards & Institutional Governance`, `Energy & Infrastructure Economics`, `Capital Markets & Investment`, voting `Public Interest & Regulatory Governance`), 100-point structured candidate evaluation, three-wave onboarding, staggered 2–4 year terms, and conflict/recusal rules ([SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md)). | All Model B seat profiles (`E-01`–`E-09`), competency weightings, term tranches, and procedural safeguards remain **`Proposed`** until approved by the competent founding governance authority. |
| **Unresolved Decisions (`SAR-UD-*`)** | `SAR-UD-001` (SIDPA acronym), `SAR-UD-002` (named founding signatories, quorum rules, Charter amendment mechanics, lab accreditation, legal seat), `SAR-UD-018` (`D5`, `D9`), and `SAR-UD-022` (Model A 8-seat Charter vs. Model B 9-to-11 voting evolution) in [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md). | Founding selector composition, voting rules during recusal, and any transition from Model A to Model B remain explicitly open. |

---

## 3. Institutional Recruitment Objectives

The recruitment programme targets five governance outcomes ahead of formal institutional constitution or certification market launch:

1. **Prevent Industry & Vendor Capture:** Ensure no single cloud hyperscaler, silicon vendor, buyer bloc, or financial sponsor can control Board supermajority outcomes or influence `SCIP`/`SSI`/`IAF`/`SII` methodologies.
2. **Balance Institutional Rigor With Domain Competence:** Pair corporate/foundation governance, IFRS/US GAAP accounting discipline, and ANSI/ISO-calibre standards leadership with operational knowledge of AI infrastructure, distributed agent architectures, electricity markets, and cryptographic assurance.
3. **Protect Certification Independence (`D5` / `SRC-001` Sec. 3.3):** Maintain an absolute boundary between Board-level strategic/fiduciary oversight and individual certification determinations, laboratory accreditations, or binding Tier 3 appeals.
4. **Prevent Premature Financialisation (`SRC-001` Sec. 2.1 Principle 1 & 4; `SRC-004` Sec. 2):** Anchor Board oversight in *Measurement Before Monetization* and *Accounting Before Finance* — requiring measurement reproducibility and auditable controls before market derivatives or capacity securitization.
5. **Establish International & Public-Interest Credibility:** Ensure cross-jurisdictional regulatory literacy (EU AI Act, NIST AI RMF, ISO/IEC frameworks cited in `SRC-001` Sec. 2.2) without concentration in one country or economic bloc.

---

## 4. Board Composition & Target Competency Matrix

### 4.1 Model A Baseline vs. Model B Evolution Summary (Analyzed in [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md))

| Model | Epistemic Status | Composition | Regulatory / Public Seat | Immediate Recruitment Status |
| :--- | :--- | :--- | :--- | :--- |
| **Model A — Charter Baseline** | `Source-Extracted` (`SRC-001` Sec. 3.1, p. 5) | **8 Seats** (`7 Voting` + `1 Non-Voting` Observer) | Non-Voting `Regulatory Observer` (`C-08`) | Active source-extracted Charter structure; immediate recruitment proceeds within `C-01`–`C-08`. |
| **Model B — Governance Evolution** | `Proposed` *(Requires Founding Authority Approval & Charter Amendment)* | **9 Voting Governors** *(option to expand to 11 at maturity)* | Voting `Public Interest & Regulatory Governance` (`E-09`) | Non-binding evolution option; informs candidate pipeline planning and future Charter amendment proposals. |

### 4.2 Target Board-Wide Competency Coverage

> **Proposed Recruitment Target:** The matrix below expresses a **proposed Board recruitment target**, not a requirement already established by `SRC-001`. Not every Governor is expected to hold every competency; the Board must collectively cover all 11 areas.

| # | Competency Domain | Target Board Coverage | Primary Coverage in `Model A` (`C-01`–`C-08`) | Primary Coverage in `Model B` (`E-01`–`E-09`) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | International institutional governance | `Strong` | Presiding governance-calibre appointments inside `C-03`/`C-07` | `E-01` (Independent Chair), `E-03`, `E-09` |
| 2 | Accounting & financial reporting | `Strong` | `C-06` (Independent Auditors) + Institutional CFO buyer in `C-03`/`C-04` | `E-02` (Finance & Audit), `E-07` |
| 3 | Standards development (`SDO` / `ISO` / `ANSI`) | `Strong` | Standards-experienced appointee sourced inside `C-07` / `C-03` | `E-03` (Standards & Institutional Governance), `E-01` |
| 4 | AI & compute infrastructure (`DCs`, GPUs, CapEx) | `Strong` | `C-01`, `C-02` (Cloud Providers), `C-05` (Hardware Vendors) | `E-04` (AI Infrastructure) |
| 5 | AI systems architecture (models, agents, `MCP`, interoperability) | `Strong` | `C-01`/`C-02` + `C-03`/`C-04` + `C-07` | `E-05` (AI Systems & Architecture) |
| 6 | Independent assurance & conformity assessment | `Strong` | `C-06` (Independent Auditors) | `E-07` (Assurance & Certification), `E-02` |
| 7 | Energy economics, grid tariffs & `PPAs` | `Strong` | Targeted energy/infra operator or buyer expertise inside `C-03`/`C-04` or `C-01` | `E-06` (Energy & Infrastructure Economics) |
| 8 | Capital markets & project finance | `Strong` | Financial-institution buyer inside `C-03`/`C-04` (`SRC-001` p. 5) | `E-08` (Capital Markets & Investment) |
| 9 | Public policy & regulatory governance | `Strong` | `C-08` (Regulatory Observer) + `C-07` | `E-09` (Public Interest & Regulatory Governance) |
| 10 | Cybersecurity & hardware technical attestation (`TEE` / `TCB`) | `At least one Governor` | `C-05` (Hardware / TEE Vendor) or `C-07` | `E-04`, `E-05`, or `E-07` |
| 11 | International & multi-jurisdictional representation | `Strong` | Balanced across `C-01`–`C-08` | Balanced across `E-01`–`E-09` |

---

## 5. Detailed Role Profiles — Model A Charter Baseline (`C-01` to `C-08`)

These eight profiles govern immediate recruitment within [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1 (p. 5). Under Model A, voting Governors elect a presiding Chair (ideally from a non-supplier seat `C-06`, `C-07`, or `C-03`) unless Charter amendment establishes Model B's dedicated Independent Chair (`E-01`).

### Seat `C-01` & `C-02` — Cloud Provider Governors (`2 Voting Seats`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Cloud Providers: 2 Seats (Hyperscalers, GPU Clouds, AI Factories)*.
- **Seat Differentiation Strategy:** Recruit one global hyperscale compute executive and one specialist GPU cloud / sovereign AI factory executive so neither hyperscaler incumbents nor specialized neocloud providers hold an unchallenged monopoly voice.
- **Ideal Background:** SVP Infrastructure Engineering, Cloud Compute General Manager, or AI Factory Chief Architect with direct oversight of multi-region GPU/accelerator clusters, PUE metering, and capacity contracting.
- **Required Competencies:** Accelerator operations, data-centre energy/cooling telemetry, compute capacity measurement (`IPC`/`SCIP`), hardware/vendor neutrality, multi-tenant TEE isolation (`AMD SEV-SNP`, `Intel TDX`, NVIDIA CC).
- **Specific Mandate & Independence Guardrail:** Ensure operational feasibility of telemetry/capacity standards at scale. Strictly recused from votes favouring their employer's proprietary stack and barred from any involvement in `Certification Division` decisions concerning their own infrastructure.

### Seat `C-03` & `C-04` — Enterprise Consumer Governors (`2 Voting Seats`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Enterprise Consumers: 2 Seats (Fortune 500 Enterprise Buyers, Financial Institutions)*.
- **Seat Differentiation Strategy:** Dedicate one seat to a **Financial Institution CFO / Infrastructure Finance Executive** (anchoring accounting and capital-markets discipline ahead of Model B `E-02`/`E-08`) and one seat to a **Fortune 500 Chief AI Architect / CTO** deploying multi-agent workflows (`E-05` coverage).
- **Ideal Background:** Group CTO/CIO, Chief AI Architect, or Institutional CFO/MD Infrastructure Finance at a major regulated enterprise buyer **not** selling commercial AI hosting.
- **Required Competencies:** Enterprise AI procurement & internal transfer pricing, multi-agent / MCP risk governance, IFRS/US GAAP IT cost allocation or project-finance cash-flow risk, SLA verifiability.
- **Specific Mandate & Independence Guardrail:** Champion buyer need for reproducible `IDU` accounting and cross-cloud portability without demanding premature financial instruments (`SRC-001` Principle 1).

### Seat `C-05` — Hardware & Enclave Vendor Governor (`1 Voting Seat`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Hardware Vendors: 1 Seat (Silicon Manufacturers, TEE Enclave Developers)*.
- **Ideal Background:** Silicon Security Fellow, VP Confidential Computing, or Chief Platform Architect at a semiconductor manufacturer or TEE enclave developer.
- **Required Competencies:** Hardware root-of-trust, remote attestation, TCB measurement formats (`MRTD`/`RTMR`, SEV-SNP reports, GPU CC RIM), silicon performance normalization, cross-vendor hardware portability *(fulfilling Competency #10: Cybersecurity & technical attestation)*.
- **Specific Mandate & Independence Guardrail:** Maintain architectural rigor and multi-vendor neutrality across `SSI` / `IAF-101` hardware profiles; recused from profile approval votes creating exclusive single-vendor hardware locks.

### Seat `C-06` — Independent Auditor Governor (`1 Voting Seat`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Independent Auditors: 1 Seat (Big Four Accounting & Global Assurance Firms)*.
- **Priority Founding Role:** Anchors Finance, Accounting, Audit & Assurance governance under Model A prior to any Model B split into `E-02` and `E-07`.
- **Ideal Background:** Senior Partner or former Head of Technical Accounting / IT Assurance at a global audit network, or senior executive from an assurance/accreditation body.
- **Required Competencies:** IFRS/US GAAP asset/cost recognition boundaries, ISAE 3000 / SOC / ISO 17021 conformity assessment, immutable evidence trails, Audit Committee governance, not-for-profit financial controls.
- **Specific Mandate & Independence Guardrail:** Enforce `Control Note` discipline against overclaiming GAAP/IFRS recognition (`SRC-004` Sec. 7.1, p. 9) and protect `Certification Division` operational independence; recused from lab accreditation rules or commercial disputes affecting their own firm.

### Seat `C-07` — Academic Research & Standards Governance Governor (`1 Voting Seat`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Academic Research: 1 Seat (AI Research Institutes, Economic Governance Faculties)*.
- **Strategic Model A Priority:** Prioritize a senior AI/economics researcher with proven senior committee leadership inside international SDOs (`ANSI`, `ISO/IEC`, `IEEE`, `NIST`) to bridge `Standards & Institutional Governance` (`E-03`) within Model A.
- **Ideal Background:** Director of an AI governance or computing systems institute, or professor of infrastructure economics / computer architecture experienced in formal standardization and open-IP rules.
- **Required Competencies:** Experimental reproducibility, statistical confidence methodologies (`RC`, `NIU`, `CF`, waste calibration), SDO consensus rules, energy-economics externalities, open-standard IP stewardship.
- **Specific Mandate & Independence Guardrail:** Defend methodological neutrality against commercial expediency; must disclose corporate research funding, endowed chairs, and advisory equity from `Track A/B` firms.

### Seat `C-08` — Regulatory Observer (`1 Non-Voting Seat in Model A`)
- **Charter Basis:** `SRC-001` Sec. 3.1 (p. 5): *Regulatory Observer: 1 Seat, Non-Voting (Sovereign AI & Data Protection Authorities)*.
- **Ideal Background:** Seconded or former senior official from a sovereign AI office, data protection authority, competition regulator, or public standards agency.
- **Required Competencies:** Sovereign AI/data regulation (EU AI Act, NIST AI RMF, GDPR, competition law), cross-border data sovereignty, public-interest institutional oversight.
- **Specific Mandate & Independence Guardrail:** Contribute regulatory scrutiny and public-interest challenge in Board sessions strictly in a **non-voting** observer capacity under Model A; conversion to a voting seat (`E-09`) requires formal Model B Charter approval.

---

## 6. Proposed Additional & Evolved Governor Profiles — Model B (`E-01` to `E-09`)

> **Governance Evolution Notice (`Proposed` — Not Active Charter Seats):** Profiles `E-01`–`E-09` constitute the proposed **nine-voting-Governor evolution (`Model B`, expandable to 11)**. They do **not** amend [SRC-001](./sources/SRC-001-sidpa-charter.md) and **cannot be filled as voting positions outside Model A** without formal founding/Charter amendment approval (`SAR-UD-002`, `SAR-UD-022`).

### Profile `E-01` — Independent Chair of the Board *(Priority Model B Appointment)*
- **Ideal Background:** Former chair, board director, or chief executive of an international standards body, financial utility, regulatory authority, or independent foundation with multi-stakeholder governance record.
- **Required Competencies:** Corporate and foundation governance, independence & conflict adjudication, strategic institutional development, stakeholder consensus building, international representation.
- **Mandate & Independence Condition:** Establish SIDPA as an independent international institution rather than an industry-controlled consortium; strictly barred from executive, officer, board, or major financial roles at any organization seeking SIDPA certification ([SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) Sec. 2).

### Profile `E-02` — Finance, Accounting and Audit Governor *(Evolved from Model A `C-06`)*
- **Ideal Background:** Former CFO, audit partner, accounting standards specialist, or senior controller experienced in IFRS, US GAAP, and infrastructure asset accounting.
- **Required Competencies:** Financial governance & internal controls, cost allocation methodologies (`SCIP`/Yield), asset depreciation & CapEx, Audit Committee leadership, not-for-profit financial sustainability.
- **Mandate:** Ensure SIDPA's three-ledger accounting architecture remains financially coherent, auditable, and strictly qualified in its external GAAP/IFRS claims.

### Profile `E-03` — Standards and Institutional Governance Governor *(Evolved from Model A `C-07`/`C-03`)*
- **Ideal Background:** Senior executive or board member from an international standards organization, accreditation body, or recognized SDO (`ANSI`, `ISO/IEC`, `IEEE`).
- **Required Competencies:** Standards lifecycle management, consensus-based technical decision-making, accreditation & recognition processes, open-source / FRAND IP governance, institutional independence.
- **Mandate:** Steward SIDPA's standardization processes and external SDO liaison pathways without eroding consensus neutrality.

### Profile `E-04` — AI Infrastructure Governor *(Evolved from Model A `C-01`/`C-02`/`C-05`)*
- **Ideal Background:** Executive from a hyperscaler, data-centre operator, semiconductor vendor, or large-scale AI infrastructure provider.
- **Required Competencies:** GPU & accelerator infrastructure, data-centre operations, compute capacity measurement (`IPC`), fleet utilization & depreciation, cloud capacity contracting.
- **Mandate & Independence Condition:** Ensure `IPC`, `SCIP`, and related infrastructure specifications reflect real operating constraints; strictly barred from influencing certification determinations on their own infrastructure.

### Profile `E-05` — AI Systems and Architecture Governor *(Evolved from Model A `C-03`/`C-05`/`C-07`)*
- **Ideal Background:** CTO, Chief Architect, AI research leader, or enterprise AI platform executive.
- **Required Competencies:** AI model inference & execution, agent and sub-agent orchestration, MCP & external tool boundaries, cryptographic provenance/manifests, distributed systems interoperability.
- **Mandate:** Keep SIDPA's technical architecture strictly model-, vendor-, and hardware-neutral.

### Profile `E-06` — Energy and Infrastructure Economics Governor *(New Dedicated Seat in Model B)*
- **Ideal Background:** Senior executive from an electricity utility, grid/market operator, infrastructure investment institution, or energy-intensive data-centre organization.
- **Required Competencies:** Electricity markets & tariffs, Power Purchase Agreements (`PPAs`) & grid constraints, data-centre PUE/efficiency, workload flexibility & demand response, infrastructure investment economics.
- **Mandate:** Connect intelligence production accounting (`SCIP`, `STD-60`) directly to verifiable energy consumption and infrastructure economics.

### Profile `E-07` — Assurance and Certification Governor *(Separated from `E-02` in Model B)*
- **Ideal Background:** Former audit partner, certification-body director, technical conformity executive, or lab accreditation specialist (`ISO/IEC 17021`/`17025`/`17065`).
- **Required Competencies:** Independent assurance methodologies, control frameworks & evidence chains (`SAR-TST` / `SAR-TER` / `SAR-ASR`), certification governance, audit impartiality, technical conformity assessment.
- **Mandate:** Protect `Certification Division` credibility (`D5`) and ensure conformity claims are independently verifiable without Board case-level interference.

### Profile `E-08` — Capital Markets and Investment Governor *(New Dedicated Seat in Model B)*
- **Ideal Background:** Senior investment banker, infrastructure fund executive, project-finance underwriter, or institutional credit investor.
- **Required Competencies:** Non-recourse project finance, debt structuring (`DSCR`/`LLCR`/`PLCR`), contractual cash-flow underwriting, asset valuation, institutional investment governance.
- **Mandate & Restraint Condition:** Assess disciplined preconditions under which verified intelligence production supports capital underwriting (`STD-70`). Explicitly **not** recruited to promote premature tokenization or speculative financialization of unvalidated SIDPA metrics.

### Profile `E-09` — Public Interest and Regulatory Governance Governor *(Converts Model A `C-08` to Voting)*
- **Ideal Background:** Former regulator, public-sector policy executive, public-interest foundation director, or senior academic in technology governance.
- **Required Competencies:** Regulatory institutions & public policy, data governance & sovereignty, AI accountability, competition neutrality, public-interest governance.
- **Mandate:** Ensure SIDPA operates in the broader public interest rather than functioning as a private market-foreclosure cartel.

*(Expansion Option to **11 Seats**: Triggered post-demonstrator under Model B supermajority to reinforce international sovereign/enterprise-buyer balance once Phase 3 multi-party interoperability is proven.)*

---

## 7. Candidate Eligibility & Independence Criteria

Every Governor candidate under Model A or Model B must clear three **pass/fail eligibility conditions** anchored in companion policy [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md):
1. **Institutional & Professional Standing:** Clean regulatory, audit, and fiduciary record with zero unresolved sanctions or debarments.
2. **Seat-Appropriate Independence Clearance:** Compliance with `SAR-GOV-004` Section 2 (Chair non-certification-entity rule + `24-month` lookback) and Section 3 (complete pre-appointment financial/institutional conflict disclosure).
3. **Anti-Concentration Eligibility (`SAR-GOV-004` Sec. 6):** No single corporate parent/group may hold >1 concurrent voting Governor seat, and geographic distribution must respect single-country/single-bloc concentration ceilings.

---

## 8. Nomination and Appointment Procedure

Pending formal designation of founding signatories and bylaws (`SAR-UD-002`, `D9`), the **Interim Nominations & Governance Committee (`INGC`)** authorized by the Founding Governance Authority executes a five-step procedure:

1. **Mandate & Seat Call:** Founding Authority resolves active seat baseline (`Model A` `C-01`–`C-08`), specifies differentiated role priorities (`Sec. 5`), and publishes diversity and conflict criteria.
2. **Multi-Channel Sourcing:** Open global nominations solicited across `Track A`/`B`/`C` stakeholders (`SRC-001` Sec. 4.1), recognized SDOs (`ISO`/`ANSI`/`IEEE`), assurance institutes, academia, and public-interest bodies; independent seats permit sponsored self-nominations backed by two institutional endorsements.
3. **Conflict & Eligibility Screening:** Governance Secretariat / Ethics Reviewer audits disclosures against `SAR-GOV-004`, verifies single-group seat limits, and documents written disqualifications before technical interviews.
4. **Structured Panel Interviews & Reference Checks:** A three-to-five person panel (including an independent governance advisor and audit/standards specialist) conducts scored interviews (`Sec. 9–10`) and confidential institutional reference verification.
5. **Formal Appointment & Execution of Undertakings:** Founding Authority approves the slate (`>66%` threshold once constituted under `SAR-UD-002`); appointees sign Charter adherence, conflict disclosures, IP/NDA undertakings, and Governor Terms of Reference before seating.

---

## 9. Candidate Assessment, Weighted Scoring Methodology & Evaluation Matrix

### 9.1 Weighted Scoring Rubric (`100-Point Composite + Hard Independence Floor`)

Each panellist scores candidates independently (`1–5` per pillar) prior to panel moderation:
*(1 = Unsuitable · 2 = Below Standard · 3 = Competent · 4 = Strong · 5 = Institutional Benchmark)*

| Evaluation Dimension | Weight | Assessment Evidence | Minimum Qualifying Floor |
| :--- | :--- | :--- | :--- |
| **1. Core Domain & Role Competence** | `35%` | Demonstrated executive/technical record matching seat specification (`Sec. 5`/`Sec. 6`) | `>= 3.5 / 5.0` average |
| **2. Institutional & Standards Governance** | `25%` | Board fiduciary discipline, consensus rule-making, SDO/foundation leadership | `>= 3.0 / 5.0` average |
| **3. Independence Posture & Anti-Capture Integrity** | `20%` | Candour in disclosures, willingness to recuse, history of resisting commercial capture | `>= 4.0 / 5.0` + **`Pass` on `SAR-GOV-004`** |
| **4. Multi-Stakeholder Judgment & Restraint** | `20%` | Commitment to *Measurement Before Monetization* and regulatory/GAAP humility | `>= 3.0 / 5.0` average |
| **Total Weighted Composite** | `100%` | $\text{Composite} = \sum_{i=1}^{4}(w_i \times \text{Score}_i) \times 20$ *(Max `100`)* | **`>= 75 / 100` AND all pillar floors + Pass Conflict Gate** |

> **Hard Disqualification Gate:** Any candidate scoring `< 4.0` on Independence or receiving `Fail` on `SAR-GOV-004` conflict clearance is automatically ineligible regardless of domain expertise or composite score.

### 9.2 Structured Candidate Evaluation Matrix

| Candidate ID / Name | Target Seat (`C-*` / `E-*`) | Jurisdiction & Track | Domain (`35%`) | Inst. Gov (`25%`) | Indep. (`20%`) | Restraint (`20%`) | Composite (`/100`) | Conflict Verdict | Documented Strengths / Risks | Panel Action & Sign-Off |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<CAND-001>` | `<C-06 / E-02>` | `<Region / Track C>` | `<1–5>` | `<1–5>` | `<1–5>` | `<1–5>` | `<0–100>` | `<Pass / Cond / Fail>` | `<Key evidence & red flags>` | `<Shortlist / Reserve / Reject + Panellists + Date>` |

---

## 10. Structured Interview Questions & Evaluation Criteria

### 10.1 Universal Core Prompts *(Asked of All Candidates)*
1. **Resisting Commercial Pressure on Standards:** *"Tell us about a decision where a major customer, funder, or employer urged weakening a measurement, audit, or compliance standard for commercial speed. What position did you take, how was dissent recorded, and what resulted?"*
   - *Strong (`4–5`):* Concrete case preserving methodological integrity with transparent escalation/recusal. *Red flag (`1–2`):* Minimizes conflict or prioritizes sponsor velocity over rule integrity.
2. **Qualifying External Claims (`SRC-004` Discipline):** *"SIDPA's Blueprint and Roadmap warn that hashes do not equal regulatory compliance and Intelligence Yield is not a recognized GAAP/IFRS metric. If a consortium sponsor publicly markets a `Draft` specification as regulator-approved or bankable, how should a Governor respond?"*
   - *Strong (`4–5`):* Immediate corrective governance escalation citing `SRC-004` Sec. 7.1 & 17 disclaimers. *Red flag (`1–2`):* Treats aspirational blueprints as de facto market proof.
3. **Protecting Certification Independence (`D5`):** *"If an infrastructure member asks you informally to review why a third-party accredited lab withheld a `SIDPA-B` badge, what must you do and decline to do?"*
   - *Strong (`4–5`):* Absolute refusal of ex-parte review, referral strictly to published `Tier 1–3 Appeals` channels, immediate conflict log entry. *Red flag (`1–2`):* Offers back-channel inquiry with the `Certification Division`.

### 10.2 Role-Specific Assessment Prompts
- **Chair / Institutional Governance (`E-01` / `C-07` / `C-03`):** Resolving `>66%` supermajority stalemates across rival hyperscalers vs. public-interest seats; shielding Secretariat operations from founding-donor capture.
- **Finance & Audit (`C-06` / `E-02`):** Distinguishing operational management accounting (`Ledger 1–3`) from `IAS 38` / `ASC 350` balance-sheet capitalization; managing audit scope for not-for-profit sustainability.
- **Standards Governance (`E-03` / `C-07`):** Managing 12-month deprecation windows (`SRC-001` Sec. 6.1), multi-cloud interoperability requirements, and non-conflicted `ANSI`/`ISO/IEC` liaison.
- **AI Infrastructure & Hardware (`C-01`, `C-02`, `C-05`, `E-04`):** Explaining why hardware-agnostic `IPC` (`NIU-hours`) and multi-platform TEE profiles (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA CC`) require symmetrical attestation contracts without vendor lock-in.
- **AI Systems & Architecture (`C-03`, `C-04`, `E-05`):** Enforcing single-root attribution in agent hierarchies (`STD-32`) while keeping semantic `IOA` separated from cryptographic execution proof (`D6`).
- **Energy & Capital Markets (`E-06`, `E-08`, `C-03` Institutional):** Separating metered facility power/PPAs from workload cost allocation; gating `STD-70` infrastructure underwriting strictly on verified measurement stability (`SAR-UD-015`).
- **Assurance & Public Interest (`E-07`, `C-08`, `E-09`):** Enforcing three-layer verification separation (`SAR-TST` design vs. `SAR-TER` execution vs. `SAR-ASR` assessment) and preventing overstatement of EU AI Act / GDPR legal compliance.

---

## 11. Initial Staged Appointment Sequence & Staggered Terms

Governors are appointed across **three sequential onboarding waves** (never all seats concurrently) anchored into **three staggered initial term lengths** (`4`, `3`, and `2` years, converting to uniform `3-year` renewal terms capped at two consecutive full terms under [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) Sec. 7):

| Onboarding Wave | Model B Target Appointments | Model A Charter Seats Operationalizing Wave | Governance Objective | Initial Term Tranche |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 1 — Founding Institutional Core** | `E-01` Independent Chair, `E-02` Finance & Audit, `E-03` Standards Governance | `C-06` Independent Auditor + `C-07` Academic/Standards *(Chair-calibre)* + `C-03` Institutional/Financial Buyer | Establishes conflict policy, audit/budget controls, Foundation bylaws, and Standards Council/WG oversight prior to sector appointments. | `4 years` |
| **Wave 2 — Technical & Assurance Core** | `E-04` AI Infrastructure, `E-05` AI Systems & Architecture, `E-07` Assurance & Certification | `C-01` Cloud Provider + `C-05` Hardware/TEE Vendor + `C-04` Enterprise CTO Buyer | Validates multi-cloud/hardware neutrality, `WG-1`–`WG-4` candidate pipelines, and `Certification Division` operational firewall (`D5`). | `3 years` |
| **Wave 3 — Economic & Public-Interest Broadening** | `E-06` Energy Economics, `E-08` Capital Markets, `E-09` Public Interest & Regulatory | `C-08` Regulatory Observer + `C-02` Specialized Cloud / AI Factory *(staggered onboarding)* | Connects validated accounting metrics to grid/energy economics, disciplined capital evaluation, and cross-jurisdictional regulatory oversight. | `2 years` |

---

## 12. Board Induction & Ongoing Performance Assessment

1. **Mandatory 30-Day Induction Programme:** All seated Governors complete structured briefings covering: `SRC-001` Five Constitutional Principles (p. 3), SAR epistemic status discipline (`Draft` vs. `Candidate` vs. `Ratified` in [GOVERNANCE.md](../GOVERNANCE.md)), accounting/legal disclaimers (`SRC-004` Sec. 7.1 & 17), `Certification Division` non-interference (`D5`), and baseline conflict filings ([SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md)).
2. **Annual Accountability & Removal:**
   - Annual written conflict re-affirmation, disclosure audit, and attendance/recusal compliance review;
   - Annual collective Board effectiveness assessment auditing geographic balance, WG responsiveness, and adherence to anti-capture limits;
   - Formal for-cause removal procedures executed strictly under [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) Sec. 7 (`>= 75%` disinterested voting Governors).

---

## 13. Decisions Required From the Founding Governance Authority

Recruitment offers, Charter modifications, and public appointments remain blocked until the competent **Founding Governance Authority** executes written resolutions on:

| Decision Item | Repository Decision Link | Required Resolution |
| :--- | :--- | :--- |
| **1. Confirm Active Seat Baseline (`Model A` vs. `Model B`)** | `SAR-UD-002`, `SAR-UD-022`, [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md) | Authorize Wave 1–3 onboarding strictly inside existing **Model A (8 seats)** OR initiate formal Charter amendment procedures toward **Model B (9–11 voting Governors)**. |
| **2. Constitute Founding Signatories & `INGC` Quorum** | `SAR-UD-002` | Name founding institutional signatories, define Charter amendment thresholds, establish `INGC` selection authority, and fix voting-denominator handling during recusals (`>66%`). |
| **3. Ratify Independence & Conflict Policy** | `SAR-UD-018` (`D5`), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) | Adopt lookback periods (`24` months proposed), single-entity seat caps, geographic diversification ceilings, and annual disclosure schedules. |
| **4. Establish Legal Entity, Domicile & Secretariat Budget** | `SAR-UD-018` (`D9`), `SRC-004` Sec. 11 | Incorporate Foundation vehicle, lock sponsor funding caps preventing donor capture, and allocate operational Secretariat resourcing. |
| **5. Lock `Certification Division` Firewall** | `SAR-UD-018` (`D5`), `SRC-005` Decision 2 | Adopt binding Charter/bylaw barrier prohibiting Governors from adjudicating individual `SIDPA-A`/`B`/`C` badges or accredited testing lab selection. |

---

## 14. Traceability & Revision History

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `governed_by` | `SAR-GOV-001` | [GOVERNANCE.md](../GOVERNANCE.md) | `Structural Baseline` *(Three-tier SAR governance & non-ratification rules)* |
| `references` | `SRC-001` | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) | `Explicit` *(Sec. 2.1, 3.1–3.3, 4.1, 6.1–6.2 institutional design)* |
| `references` | `SRC-004` | [SRC-004-master-architecture-and-standards-roadmap-v2.md](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) | `Explicit` *(Sec. 5 `STD-00`, Sec. 11 Secretariat, Sec. 15 `D5`/`D9`)* |
| `references` | `SRC-005` | [SRC-005-future-recommendations-executive-summary.md](./sources/SRC-005-future-recommendations-executive-summary.md) | `Explicit` *(Sec. 03 Decision 2 institutional independence)* |
| `tracks_open` | `SAR-GOV-UD-001` | [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) | `Explicit` *(`SAR-UD-002`, `SAR-UD-018`, `SAR-UD-022`)* |
| `complemented_by` | `SAR-GOV-003`, `SAR-GOV-004` | [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) | `Proposed` *(Comparative Board evolution & independence policy)* |

| Version | Date | Author / Steward | Summary of Change |
| :--- | :--- | :--- | :--- |
| `0.1.0-proposed` | `2026-12-15` | Institutional Governance Track | Initial `SIDPA Standards Foundation — Board Recruitment and Governor Selection Framework v1.0` (`Proposed` / `Draft`; technical baseline `d40d9f1` untouched). |
