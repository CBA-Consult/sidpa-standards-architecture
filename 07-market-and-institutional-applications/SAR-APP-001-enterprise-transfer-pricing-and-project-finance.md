# SAR-APP-001: Reference Grading Tiers, Transfer Pricing, Project Finance & Regulatory Alignment

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-APP-001` |
| **Object Type** | `Market / Institutional Profile` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` |
| **Source Provenance** | `SRC-001` Sec. 2.2 (p. 4), Sec. 4.2 (p. 8); `SRC-002` Sec. 3.4 (pp. 10–11), Sec. 5.3–5.4 (pp. 15–17); `SRC-004` Sec. 5, 6, 9.2, 17 (pp. 7, 8, 11, 19) |
| **Version** | `0.1.1` |
| **Owner / Working Group** | `WG-4 (Market Infrastructure / SII)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Non-Ratified Source-Derived & Financial/Legal Caution:** Extracted from unratified source documents (`SRC-001`, `SRC-002`) with explicit scope qualifications from `SRC-004` (`Proposed`). Per `SRC-004` Sec. 6, 9.2, and 17 (pp. 8, 11, 19): (1) illustrative project-finance models do **not** establish debt bankability; (2) cryptographic hashes/SSI manifests do **not** independently establish legal compliance with GDPR, the EU AI Act, or sectoral regulations; and (3) reference pricing and covenant figures are non-ratified source claims or pilot-specific illustrations.

---

## 1. Purpose & Scope

Consolidates the market pricing tiers (`IPCA`–`IPCD`), AI Spark Spread economics, enterprise inter-company transfer pricing rules, illustrative dual-tranche AI infrastructure project finance structures, and sovereign regulatory alignment intent extracted from `SRC-001` and `SRC-002`, qualified by `SRC-004`.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** `IPCA`–`IPCD` benchmark prices (`SRC-002` p. 10), AI Spark Spread (`SRC-002` p. 11), inter-company transfer pricing (`SRC-002` p. 15), 50 MW AI factory dual-tranche debt illustration (`SRC-002` pp. 15–17), EU AI Act / NIST AI RMF / ISO / sector regulatory alignment intent (`SRC-001` p. 4), and `SRC-004` disclaimers on bankability & legal compliance (`SRC-004` pp. 8, 11, 19).
- **Inferred Structural Mappings:** Grouping commercial/financial and regulatory profiles under `07-market-and-institutional-applications`, and mapping extracted prose to SAR-curated requirement IDs (`SAR-REQ-*`).
- **Unresolved Decisions:** `SAR-UD-015` (normative vs. illustrative status of `50 MW` / `DSCR` / `LLCR` figures), `SAR-UD-018` (`D7` Infrastructure Finance Reporting Profile `STD-70`), `SAR-UD-004` (clause-level regulatory mapping).

---

## 3. Extracted Institutional & Market Profiles (`Source-Derived`, Non-Ratified)

### 3.1 Standardized Reference Output Grading (`IPCA`–`IPCD`, `SRC-002` p. 10)

| Tier | Profile | Reference Benchmark Price (`SRC-002` Source Claim) |
| :--- | :--- | :--- |
| `IPCA` | Frontier Reasoning (multi-modal reasoning, autonomous code architecture, dynamic proofs) | `$0.00120` per IDU |
| `IPCB` | Advanced Analytical (structured financial analysis, complex legal parsing, multi-agent orchestration) | `$0.00080` per IDU |
| `IPCC` | Standard Operational (standard NLP, API translation, routine data extraction) | `$0.00040` per IDU |
| `IPCD` | Basic Execution (simple text classification, lightweight sentiment analysis, basic tagging) | `$0.00015` per IDU |

- **AI Spark Spread (`SRC-002` p. 11):**
  $$\text{AI Spark Spread} = \text{Net Realized IDU Off-Take Revenue} - (\text{SCIP Cost} + \text{Energy Tariffs} + \text{Silicon Amortization} + \text{Allocated OPEX})$$

### 3.2 Enterprise Inter-Company Transfer Pricing (`SRC-002` Sec. 5.3, p. 15)
- Replaces arbitrary headcount-based IT cost allocation with metered `IDU` consumption per subsidiary/division.
- **Waste Isolation Rule:** Intermediary waste ($W$) from flawed central model deployments stays at the corporate IT level as unallocated operational loss rather than passing through to subsidiary P&Ls.
- **Cross-Border Tax Context:** SSI manifests record physical node jurisdiction (`hardware_id`, data center location) as transfer-pricing audit evidence.

### 3.3 Illustrative Dual-Tranche Project Finance Structure (`SRC-002` Sec. 5.4, pp. 15–17; `SRC-004` Sec. 9.2, p. 11)
Illustrative 50 MW AI Factory (`$850M` CapEx — *pilot-specific example; does not establish debt bankability per `SRC-004` Sec. 9.2, p. 11*):
- **Tranche A — Physical Data Center Infrastructure (`$350M` CapEx):** 20-year amortization, `65%–75%` LTV, secured by real property and power PPA.
- **Tranche B — GPU Silicon Fleet (`$500M` CapEx):** 3-year amortization, `30%–50%` LTV, secured by contracted IDU off-take covenants plus a source-described `$150M` Year-4 GPU Refresh Reserve.
- **Source-Described Debt Coverage Metrics (Illustrative):** `Min. DSCR: 1.20x`, `Min. LLCR: 1.35x`, plus `PLCR`:
  $$\text{DSCR} = \frac{\text{CFADS}}{\text{Debt Service (Principal + Interest)}} \qquad \text{LLCR} = \frac{\text{NPV of CFADS over Loan Tenor}}{\text{Outstanding Debt Principal}}$$
  $$\text{PLCR} = \frac{\text{NPV of CFADS over Asset Lifecycle} + \text{NPV of Residual Asset Value}}{\text{Outstanding Debt Principal}}$$

### 3.4 Regulatory Alignment Intent (`SRC-001` Sec. 2.2, p. 4; `SRC-002` Sec. 2.2, p. 5; `SRC-004` Sec. 6, 17, pp. 8, 19)
- **EU AI Act:** Design intent to support risk management, transparency, model provenance, regional processing location tracking, and execution manifests.
- **NIST AI RMF:** Design intent to support trustworthiness, explainability, security, and systemic risk monitoring via `SSI`.
- **ISO/IEC & Sectoral:** Interoperability intent with `ISO/IEC 42001`, `ISO/IEC 27001`, `ISO/IEC 19770`, plus `HIPAA`, `GDPR`, `Basel III`, and `Sarbanes-Oxley`.
- **Control Disclaimer (`SRC-004` Sec. 6, p. 8 & Sec. 17, p. 19):** Cryptographic hashes prove commitment to a prior value only; legal compliance with GDPR, the EU AI Act, or financial regulation requires broader technical, organisational, and legal controls and is not independently established by SIDPA artefacts.

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `applies` | `SAR-STD-040`, `SAR-STD-041`, `SAR-STD-070` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001`, `SRC-002`, `SRC-004` `STD-40`/`41`/`70`) |
| `satisfies` | `SAR-REQ-022`, `SAR-REQ-024`, `SAR-REQ-026` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001, SRC-002, SRC-004)` |
