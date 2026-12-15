# SAR-GOV-004: Governor Independence, Conflict-of-Interest and Institutional Safeguards Policy

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-GOV-004` *(Distinct from [GOVERNANCE.md](../GOVERNANCE.md) Structural Baseline `SAR-GOV-001`)* |
| **Object Type** | `Governance Rule / Policy` (`SAR-GOV`) — *Not registered as a domain standard (`SAR-STD-*`)* |
| **Classification** | `Proposed` (`Draft` — Institutional Governance Policy) |
| **Charter Lifecycle Stage** | `N/A — Internal Board Integrity Policy` |
| **Source Provenance** | [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 2.1, 3.1, 3.3, 6.1 (pp. 3–7, 15); [SRC-004](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) Sec. 10, 14, 15 `D5`/`D9` (pp. 12, 16–17); [SRC-005](./sources/SRC-005-future-recommendations-executive-summary.md) Sec. 03 Decision 2 (p. 3) |
| **Version** | `0.1.1-proposed` |
| **Owner / Working Group** | `Founding Governance Authority / Proposed Audit & Governance Committee` *(Subject to `SAR-UD-002` & `D9`)* |
| **Last Updated** | `2026-12-15` |
| **Related Governance Objects** | [SAR-GOV-002](./SAR-GOV-002-board-recruitment-and-selection-framework.md), [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md), [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) |

> **Institutional & Non-Ratification Guardrail:** This policy defines **proposed** integrity and independence rules applicable to initial Board recruitment and ongoing Governor conduct under both `Model A` (8-seat Charter baseline) and any approved `Model B` expansion. It remains strictly **`Proposed`** until formally adopted by the Founding Governance Authority (`SAR-UD-002`, `SAR-UD-018` `D5`/`D9`), does **not** establish that the Foundation or `SMA` is legally constituted, and preserves the frozen technical baseline at `d40d9f1` (`0.7.4-phase3.4`).

---

## 1. Purpose & Scope

This policy establishes binding-once-adopted rules governing Chair eligibility, pre-appointment and annual interest disclosures, voting recusals, certification firewalls (`D5`), sectoral/geographic balance, anti-capture budget insulation, term staggering, and removal procedures across the proposed Board of Governors.

---

## 2. Independent Chair Qualification & Lookback Standard

1. **Non-Certification-Entity Rule (`Model B E-01` & `Model A` Presiding Officer):** The Chair of the Board must **not** serve as an active executive, officer, employee, director, >5% direct/beneficial owner, or compensated advisor of any entity that:
   - Holds or seeks `SIDPA-A`, `SIDPA-B`, or `SIDPA-C` certification ([SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 7.2);
   - Operates commercial AI compute hosting (`Track A`) or proprietary telemetry/clearing infrastructure assessed under SIDPA rules; or
   - Seeks or holds `Certification Division` accreditation as an approved testing laboratory or external conformity assessor (`Track C`).
2. **Lookback & Cooling-Off Period *(Proposed Parameter Pending `SAR-UD-002`)*:** The Chair independence condition applies across a **24-month lookback** preceding nomination, continuously throughout Chair service, and a **12-month cooling-off period** after stepping down before accepting compensated leadership or certification advisory mandates at previously overseen applicants.

---

## 3. Structured Declarations of Interest

Every Governor candidate, sitting Governor, non-voting `Regulatory Observer` (to the extent compatible with sovereign statutory rules), and committee member files a written **Declaration of Interests**:

| Disclosure Category | Required Particulars | Submission Cadence |
| :--- | :--- | :--- |
| **1. Employment & Board Offices** | Current and `24-month` historical employment, directorships, partnerships, or trusteeships across cloud, silicon, AI software, audit, energy, or infrastructure finance | Pre-appointment + Annual + `15-business-day` material-change update |
| **2. Material Financial Interests** | Equity `> 1%`, carried interest, stock options, debt instruments, or commercial licensing royalties in `Track A/B/C` participants *(excluding diversified passive index funds)* | Pre-appointment + Annual |
| **3. Advisory, Consulting & Sponsored Research** | Paid advisory boards, sponsored academic chairs/grants (`>= $25,000` annual threshold proposed), or speaking retainers funded by commercial stakeholders | Pre-appointment + Annual + Prior to impacted agenda item |
| **4. Certification & Testing Firm Ties** | Audit engagements, independence agreements, or commercial links involving the `Certification Division` or accredited laboratories | Pre-appointment + Continuous |
| **5. Public / Sovereign Statutory Constraints** | Statutory confidentiality duties, sovereign conflict bars, or legal constraints affecting voting eligibility | Pre-appointment + Annual |

- **Public Register:** An annual non-confidential affiliation & sectoral track disclosure register is published by the proposed Secretariat (`SAR-UD-002` / `D9`).

---

## 4. Recusal Triggers, Deliberation Firewall & Open Supermajority Quorum (`SAR-UD-002`)

### 4.1 Automatic Recusal Triggers
A Governor declares a conflict and **recuses from both deliberation and voting** whenever an agenda item:
1. Confers a direct or disproportionate commercial, regulatory, or competitive benefit or burden on the Governor's employer, controlled affiliate, equity holding, or major research sponsor;
2. Concerns technical promotion (`Candidate Standard` or `Ratified`) of a hardware attestation profile, protocol extension, or benchmark predominantly controlled by the Governor's organization;
3. Reviews accreditation criteria, fee disputes, disciplinary sanctions, or **Tier 2 Governance Appeals** ([SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.3) involving any firm with which the Governor has an institutional, audit, or financial tie; or
4. Concerns procurement, vendor selection, or external audit engagement involving a connected entity.

### 4.2 Recusal Mechanics & Quorum Numerator/Denominator Gap
- **Session Exclusion:** Recused Governors absent themselves from closed-session debate and receive redacted confidential minutes on conflicted commercial procurements/appeals.
- **Unresolved Supermajority Denominator Rule (`Flagged Under SAR-UD-002`):** `SRC-001` Sec. 6.1 specifies a `>66%` Board supermajority for standard ratification without specifying how recusals affect the denominator. Under this policy proposal:
  - Recused Governors **cannot** vote by proxy;
  - Founding bylaws (`SAR-UD-002`) must lock a non-manipulable rule (recommended dual threshold: affirmative votes must meet both **`>= 5` under Model A / `>= 6` under Model B** *and* **`>66%` of non-recused voting Governors present**, preventing artificial approval via small quorum counts).

---

## 5. `Certification Division` & Three-Tier Appeals Independence Firewall (`D5`)

Operationalizing `SRC-001` Sec. 3.3 (pp. 6–7), `SRC-004` Sec. 10 & `D5` (pp. 12, 17), and `SRC-005` Decision 2 (p. 3):

1. **Zero Individual Case Intervention:** The Board sets general governance budgets and impartiality policies for the `Certification Division`, **but holds zero authority to issue, upgrade, downgrade, suspend, or revoke any individual applicant's `SIDPA-A`/`B`/`C` certification or specific testing laboratory accreditation**.
2. **Tier 2 / Tier 3 Escalation Separation (`SRC-001` Sec. 3.3):** Any procedural governance appeal escalated to Tier 2 (`Board of Governors Review Committee`) excludes Governors affiliated with the appellant, directly affected supply competitors, or original assessors; final binding adjudication of contested certification rulings rests strictly with **Tier 3 (`Independent External Review Panel`)**.
3. **Private Contact Disclosure Rule:** Any Governor approached off-record regarding a live certification review or laboratory accreditation application must decline comment and log the contact with the Ethics/Governance Officer.

---

## 6. Stakeholder Balance, Geographic Ceilings & Funding Insulation

| Safeguard Dimension | Proposed Rule *(Pending `SAR-UD-002` & `D9` Ratification)* | Rationale |
| :--- | :--- | :--- |
| **Single-Corporate-Group Limit** | Maximum **1 voting Governor** from any parent corporate group or controlled subsidiary chain at any time | Prevents multi-seat voting concentration across cloud, hardware, or audit seats |
| **Supply-Bloc Ceiling** | Under `Model B`, commercial supply-side infrastructure/hardware Governors (`E-04`) may not exceed **one-third (`<= 33.3%`)** of voting seats; under `Model A` (`3/7 = 42.9%`), `>66%` ratification preserves `3`-vote consumer/independent blocking rights | Protects buyer, assurance, and public-interest balance |
| **Geographic / Sovereign Concentration Limit** | Target ceiling: no single country or integrated single economic bloc exceeds **`40%`** of seated voting Governors (strictly **`<= 2/7` (`28.6%`)** in `Model A`, **`<= 3/9` (`33.3%`)** in `9`-seat `Model B`, and **`<= 4/11` (`36.4%`)** in `11`-seat `Model B`; note `3/7` (`42.9%`) or `4/9` (`44.4%`) would exceed the `40%` target) | Preserves international neutrality across global cloud and regulatory jurisdictions |
| **Funding & Budget Insulation (`D9`)** | Membership dues, certification fees, and grants enter general Board-audited funds; **no sponsor, fee contributor, or donor receives weighted votes, veto privileges, or standards agenda control** | Directly mitigates `Funding Dependence` and `Vendor Capture` risks (`SRC-004` Sec. 14, p. 16) |

---

## 7. Terms, Staggered Rotation, Cooling-Off & For-Cause Removal

1. **Term Duration & Staggering:** Standard **3-year** term, staggered via initial onboarding tranches (`Wave 1: 4 yrs`, `Wave 2: 3 yrs`, `Wave 3: 2 yrs` per [SAR-GOV-002](./SAR-GOV-002-board-recruitment-and-selection-framework.md) Sec. 11) so approximately one-third of seats rotate per cycle.
2. **Consecutive Term Cap:** Limited to **two consecutive full terms** (with optional 1-year transition extension solely if needed for Independent Chair continuity across Charter revisions).
3. **Post-Board Confidentiality & Cooling-Off:** Former Governors remain permanently bound by non-public member/certification confidentiality and observe a **12-month cooling-off period** before appearing as advocate or certification consultant before the `Standards Council`, `Certification Division`, or `Appeals Panel`.
4. **Suspension & Removal for Cause:** Early removal occurs strictly for documented cause (material conflict non-disclosure, repeated refusal to recuse, violation of the `Certification Division` firewall, loss of legal/fiduciary fitness, or sustained absence across >= 3 consecutive Board meetings without excuse) following written notice, right of defence, and a **`>= 75%` vote of disinterested voting Governors**.

---

## 8. Traceability & Revision History

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `governed_by` | `SAR-GOV-001` | [GOVERNANCE.md](../GOVERNANCE.md) | `Structural Baseline` |
| `references` | `SRC-001` | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) | `Explicit` *(Sec. 2.1, 3.1, 3.3, 6.1)* |
| `references` | `SRC-004` | [SRC-004-master-architecture-and-standards-roadmap-v2.md](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) | `Explicit` *(Sec. 10, 14, 15 `D5`/`D9`)* |
| `addresses_open` | `SAR-GOV-UD-001` | [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) | `Explicit` *(`SAR-UD-002`, `SAR-UD-018` `D5`/`D9`, `SAR-UD-022`)* |
| `supports` | `SAR-GOV-002`, `SAR-GOV-003` | [SAR-GOV-002](./SAR-GOV-002-board-recruitment-and-selection-framework.md), [SAR-GOV-003](./SAR-GOV-003-board-composition-and-governance-evolution-options.md) | `Proposed` |

| Version | Date | Author / Steward | Summary of Change |
| :--- | :--- | :--- | :--- |
| `0.1.0-proposed` | `2026-12-15` | Institutional Governance Track | Initial `Governor Independence, Conflict-of-Interest and Institutional Safeguards Policy` (`Proposed` / `Draft`). |
| `0.1.1-proposed` | `2026-12-15` | Institutional Governance Track | Corrected Model A/B seat-fraction caps (`<= 2/7 = 28.6%` in `Model A`, `<= 3/9 = 33.3%` in `Model B`, `<= 4/11 = 36.4%` at 11 seats) to match the stated `<= 40%` geographic ceiling. |
