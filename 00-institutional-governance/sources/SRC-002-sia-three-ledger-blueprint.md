# SRC-002: Standard Operational Blueprint — SIA Three-Ledger Accounting Model

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-002` |
| **Original Filename** | `Standard Operational Blueprint_ SIA Three-Ledger Accounting Model for Enterprise AI Consumption.docx` |
| **Page Count** | 18 pages |
| **Classification** | `Source-Extracted` (Faithful Source Record — Unratified) |
| **Ingestion Date** | `2026-12-15` |

---

## Section-by-Section Faithful Extraction

### Section 1 — Operational Scope & Institutional Framework (pp. 1–4)
- **1.1 Context & Strategic Importance (pp. 1–2):** SMA mandates the GAAP-aligned Intelligence Accounting Framework (IAF) to bridge the Intelligence Accounting Gap between input metrics and cryptographically attested output metrics.
- **1.2 Five Constitutional Principles of Measurement Governance (p. 2):** *Measurement Before Monetization*, *Vendor Neutrality*, *Attestation Before Trust*, *Accounting Before Finance*, *Open Measurement* (with operational definitions, control mechanisms, and corporate financial risk impact).
- **1.3 Historical Analogues (pp. 3–4):** Double-entry bookkeeping, kWh & PPAs, ISO shipping containers (TEU), Mbps/Gbps wavelength IRUs, Power-by-the-Hour aviation leasing -> Enterprise AI (`NIU` / `IDU` enabling Capacity-Backed Project Debt & AI ABS).

### Section 2 — Cryptographic Attestation & Hardware Root-of-Trust Baseline (SSI Layer) (pp. 4–7)
- **2.1–2.2 Hardware-Enforced Execution & TEE Architecture (pp. 4–5):** Unattested telemetry is non-admissible for general ledger entry. Pipeline: Physical Silicon (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential Computing`) -> Enclave Isolation (TCB measurement extraction) -> Cryptographic Sign (Hardware HSM Enclave Key) -> Manifest Emission (JSON manifest to SIA Accounting Daemon). Records `hardware_id`, data center location, and parameters for EU AI Act and NIST AI RMF compliance.
- **2.3 Cryptographic Execution Manifest Schema (pp. 6–7):**
  - Cites **IAF Standard 102** (p. 6): no transaction may be posted to Ledger 1, 2, or 3 without a validated signature matching a registered enclave public key.
  - Sample JSON instance uses `"$schema": "https://sidpa.org/schemas/v1/idu-manifest.json"`, `"tcb_measurement": "0x1abc2345de6789f0123456789abcdef012345678"` (39 hex chars), and `payload_metrics` fields `"idu_count"`, `"idu_type"`, `"quality_score"`, and `waste_metrics` (`raw_tokens_generated`, `effective_tokens_delivered`, `agent_loop_overhead_pct`, `cache_hit_flag`) *(schema discrepancies vs. `SRC-001` Sec. 5.2 logged under `SAR-UD-008`)*.

### Section 3 — Architecture of the SIA Three-Ledger Accounting Model (pp. 7–11)
- **3.1 Overview (pp. 7–8):** Three synchronized double-entry ledgers: Ledger 1 (`IPC`), Ledger 2 (`IDU`), Ledger 3 (`Intelligence Yield`).
- **3.2 Ledger 1 — Rated Capacity Accounting (`IPC` & `NIU`) (pp. 8–9):**
  - Unit of account: **Normalized Inference Units per hour (`NIU-hours`)**.
  - Balance Sheet Classification: Capitalized under PP&E or Intangible Software Assets; depreciated over 3–4 years with power/cooling costs from **SIDPA Compute Input Price Index (`SCIP`)**.
  - $\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$
  - $\text{TIPC} = \text{IPC} \times \text{SSI Adjustment}$ (`SSI Adjustment` $\in [0.0, 1.0]$).
  - Cites **IAF Standard 101** (p. 9): uncertified enclave or failed TCB signature sets $\text{SSI Adjustment} = 0$, $\text{TIPC} = 0$, making provisioned capacity non-admissible for asset capitalization (immediate OPEX treatment required).
- **3.3 Ledger 2 — Metered Output & Waste Isolation Accounting (`IDU`) (pp. 9–10):**
  - Deduces intermediary waste $W$ (redundant agent-loop retries, speculative context overflow, context padding) and applies cache-hit reduced utility scalar $U$ or zero-execution deduction.
  - $\text{IDU}_{\text{Gross}} = V \times \Omega \times U$; $\text{IDU}_{\text{Net}} = \text{IDU}_{\text{Gross}} - W$.
  - Table (p. 10) defines $V$ strictly as a *binary* metric (`1.0` success, `0.0` failure).
- **3.4 Ledger 3 — Value & Yield Accounting (`Intelligence Yield`) (pp. 10–11):**
  - Reference Output Grading Tiers (`IPCA`–`IPCD`):
    - `IPCA` (Frontier Reasoning): `$0.00120` per IDU
    - `IPCB` (Advanced Analytical): `$0.00080` per IDU
    - `IPCC` (Standard Operational): `$0.00040` per IDU
    - `IPCD` (Basic Execution): `$0.00015` per IDU
  - $\text{AI Spark Spread} = \text{Net Realized IDU Off-Take Revenue} - (\text{SCIP Cost} + \text{Energy Tariffs} + \text{Silicon Amortization} + \text{Allocated OPEX})$
  - $\text{Intelligence Yield} = \frac{\text{IDU Delivered}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{OPEX Allocated}}$
  - Worked example (p. 11): `1,000` NIU-hours, `$200,000` input cost, `38,000 IDUs` waste filtered, `250,000` net IDUs delivered (Tier `IPCA`), Unit cost = `$0.00080/IDU`, Yield = `1.25 IDUs/$1.00`, Gross revenue = `$300,000`, AI Spark Spread Margin = `$100,000`.

### Section 4 — Operational Reconciliation & Month-End Audit Workflows (pp. 11–14)
- **4.2 Sequential 5-Step Month-End Workflow (pp. 12–13):**
  1. Telemetry Ingestion & TEE Signature Verification
  2. Algorithmic Waste Filtering
  3. Ledger Matching & Variance Analysis
  4. Oracle Benchmarking & SCIP Cost Indexing
  5. General Ledger Posting & ERP Export (`SAP/Oracle/Workday`)
- **4.3 Exception Handling & Discrepancy Resolution Protocol (pp. 13–14):**
  - `TCB Signature Mismatch` (>0.0% / Zero-tolerance): immediate node quarantine, manifest rejection, 100% deduction of unverified capacity.
  - `SLA Latency Breach` (>120 ms or contract bound): re-route queues, tag SLA violation, tiered billing discount scalar.
  - `Agent Loop Overflow` ($W > 15.00\%$ of gross payload): automated termination signal to supervisor daemon, 100% deduction of unconverged loop tokens; expense to operational loss.
  - `Unverified Prompt Drops` (missing output hashes >0.01% of batch volume): audit probe and re-execution protocol; deduct unverified NIU capacity hours from provider payouts.

### Section 5 — Enterprise Balance Sheet Integration & Conformance Certification (pp. 14–18)
- **5.2 Financial Statement Mapping & Double-Entry Journal Postings (pp. 14–15):**
  - Balance Sheet (`IPC` PP&E/Intangible less depreciation & waste impairment), Income Statement (`IDU` under COGS/OPEX; waste as operational loss), Cash Flow Statement.
  - Standard journal entries `SIA-J01` (`$200,000` IPC asset creation), `SIA-J02` (`$162,000` cognitive delivery COGS/OPEX), `SIA-J03` (`$38,000` impairment loss on compute waste), `SIA-J04` (`$300,000` accrued revenue / `$200,000` COGS / `$100,000` net yield accrual). *(Note on unit/valuation basis between `38,000 IDUs` and `$38,000` logged under `SAR-UD-010`.)*
- **5.3 Inter-Company Transfer Pricing & SLA Cost Allocation (p. 15):** Eliminates headcount allocation; isolates central deployment waste ($W$) at corporate IT level; records node jurisdiction for cross-border tax compliance.
- **5.4 Project Finance, Dual-Tranche Underwriting, and Capital Unlock (pp. 15–17):** Illustrative 50 MW AI Factory (`$850M` CapEx): Tranche A Physical Data Center Infrastructure (`$350M`, 20-year amortization, 65–75% LTV, security: real property & power PPA) + Tranche B GPU Silicon Fleet (`$500M`, 3-year amortization, 30–50% LTV, security: IDU off-take covenants + mandatory `$150M` Year-4 GPU Refresh Reserve). Covenants: `Min. DSCR: 1.20x`, `Min. LLCR: 1.35x`, plus `PLCR` formula.
- **5.5 Institutional Conformance & Certification Tiers (pp. 17–18):** `SIDPA-A: Attested Infrastructure`, `SIDPA-B: Verified Accounting`, `SIDPA-C: Institutional Market Ready` (with mandatory requirements, audit criteria, and unlocked capabilities).
