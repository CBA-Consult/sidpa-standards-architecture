# SAR-APP-001: Reference Grading Tiers, Transfer Pricing, Project Finance & Regulatory Alignment

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-APP-001` |
| **Object Type** | `Market / Institutional Profile` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` |
| **Source Provenance** | `SRC-001` Sec. 2.2 (p. 4), Sec. 4.2 (p. 8); `SRC-002` Sec. 3.4 (pp. 10–11), Sec. 5.3–5.4 (pp. 15–17) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `WG-4 (Market Infrastructure / SII)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Purpose & Scope

Consolidates the market pricing tiers (`IPCA`–`IPCD`), AI Spark Spread economics, enterprise inter-company transfer pricing rules, dual-tranche AI infrastructure project finance structures, and sovereign regulatory alignment extracted from `SRC-001` and `SRC-002`.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** `IPCA`–`IPCD` benchmark prices (`SRC-002` p. 10), AI Spark Spread (`SRC-002` p. 11), inter-company transfer pricing (`SRC-002` p. 15), 50 MW AI factory dual-tranche debt metrics (`SRC-002` pp. 15–17), and EU AI Act / NIST AI RMF / ISO / sector regulations (`SRC-001` p. 4).
- **Inferred Structural Mappings:** Grouping commercial/financial and regulatory profiles under `07-market-and-institutional-applications`.
- **Unresolved Decisions:** `SAR-UD-015` (distinguishing illustrative underwriting example parameters from normative `WG-4` covenants).

---

## 3. Extracted Institutional & Market Profiles

### 3.1 Standardized Reference Output Grading (`IPCA`–`IPCD`, `SRC-002` p. 10)

| Tier | Profile | Reference Benchmark Price |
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
- **Cross-Border Tax Compliance:** SSI manifests record physical node jurisdiction (`hardware_id`, data center location) for transfer-pricing auditability.

### 3.3 Dual-Tranche Project Finance Underwriting (`SRC-002` Sec. 5.4, pp. 15–17)
Illustrative 50 MW AI Factory (`$850M` CapEx):
- **Tranche A — Physical Data Center Infrastructure (`$350M` CapEx):** 20-year amortization, `65%–75%` LTV, secured by real property and power PPA.
- **Tranche B — GPU Silicon Fleet (`$500M` CapEx):** 3-year amortization, `30%–50%` LTV, secured by contracted IDU off-take covenants + mandatory `$150M` Year-4 GPU Refresh Reserve.
- **Coverage Covenants:** `Min. DSCR: 1.20x`, `Min. LLCR: 1.35x`, plus `PLCR`:
  $$\text{DSCR} = \frac{\text{CFADS}}{\text{Debt Service (Principal + Interest)}} \qquad \text{LLCR} = \frac{\text{NPV of CFADS over Loan Tenor}}{\text{Outstanding Debt Principal}}$$
  $$\text{PLCR} = \frac{\text{NPV of CFADS over Asset Lifecycle} + \text{NPV of Residual Asset Value}}{\text{Outstanding Debt Principal}}$$

### 3.4 Regulatory Alignment (`SRC-001` Sec. 2.2, p. 4; `SRC-002` Sec. 2.2, p. 5)
- **EU AI Act:** Risk management, transparency, model provenance, regional processing location tracking, execution manifests.
- **NIST AI RMF:** Trustworthiness, explainability, security, systemic risk monitoring via `SSI`.
- **ISO/IEC & Sectoral:** Interoperates with `ISO/IEC 42001`, `ISO/IEC 27001`, `ISO/IEC 19770`, plus `HIPAA`, `GDPR`, `Basel III`, and `Sarbanes-Oxley`.

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `applies` | `SAR-STD-040`, `SAR-STD-051` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` |
| `satisfied_by` | `SAR-REQ-021`, `SAR-REQ-022`, `SAR-REQ-024` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Explicit` |
