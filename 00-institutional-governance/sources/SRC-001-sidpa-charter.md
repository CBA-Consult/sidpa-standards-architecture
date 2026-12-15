# SRC-001: Consortium Charter of the SIDPA Standards Foundation

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-001` |
| **Original Filename** | `CONSORTIUM CHARTER OF THE SIDPA STANDARDS FOUNDATION_ INSTITUTIONAL GOVERNANCE, OPERATIONAL TRACKS, AND STANDARDIZATION PROTOCOLS.docx` |
| **Page Count** | 17 pages |
| **Classification** | `Source-Extracted` (Faithful Source Record — Unratified) |
| **Ingestion Date** | `2026-12-15` |

---

## Section-by-Section Faithful Extraction

### Section 1 — Preamble and Institutional Purpose (pp. 1–3)
- **Institutional Actors (pp. 1–2):** *SIDPA Standards Foundation* ("operating through the *SIDPA Measurement Authority (SMA)*").
- **Section 1.1 — The Intelligence Accounting Gap & Structural Market Failure (pp. 1–2):**
  - Contrast between precision-metered inputs (GPU operational hours, cloud CapEx/OpEx spend, grid power consumption in MW, raw token throughput) and unaccounted cognitive outputs (reasoning utility & yield, task completion integrity, standardized delivery units, balance sheet value realization).
  - Identifies four systemic market failures (p. 2):
    1. *No Standardized Output Measure*
    2. *Inconsistent Financial Reporting Frameworks* (lack of GAAP-aligned accounting/capitalization rules)
    3. *Unvalidated Vendor Claims* (asymmetric information, lack of cryptographic proof of model provenance, execution integrity, data sovereignty, SLA compliance)
    4. *Inefficient Capital Allocation & Debt Risk*
- **Section 1.2 — Institutional Mission and Foundation Objectives (pp. 2–3):**
  1. *Universal Units of Account:* Formulate and maintain hardware-agnostic **Intelligence Production Capacity (IPC)** and metered **Intelligence Delivery Units (IDU)**.
  2. *Methodological Neutrality & Transparency:* Independent, auditability, vendor neutrality.
  3. *Cross-Ecosystem Trust and Interoperability:* Cryptographic attestation protocols via Trusted Execution Environments (TEEs).
  4. *Adherence to Measurement Before Monetization:* Measurement, attestation, and accounting standards operational before financial instruments, capacity derivatives, or securitized products.

### Section 2 — Constitutional Governance & Core Doctrines (pp. 3–4)
- **Section 2.1 — The Five Constitutional Principles (p. 3):**
  1. **Principle 1: Measurement Before Monetization**
  2. **Principle 2: Vendor Neutrality**
  3. **Principle 3: Attestation Before Trust**
  4. **Principle 4: Accounting Before Finance**
  5. **Principle 5: Open Measurement**
- **Section 2.2 — Sovereign and International Regulatory Alignment (p. 4):**
  - EU AI Act (risk management, transparency, model provenance, regional processing location tracking, execution manifests).
  - NIST AI RMF (trustworthiness, explainability, security, systemic risk monitoring via SSI).
  - ISO/IEC Standards (interoperates with ISO/IEC 42001, ISO/IEC 27001, ISO/IEC 19770).
  - Sector-Specific Governance Regulations (HIPAA, GDPR, Basel III, Sarbanes-Oxley).

### Section 3 — Multi-Stakeholder Organizational Architecture (pp. 4–7)
- **Tri-Partite Governance Structure (p. 4):** Board of Governors, Standards Council, Certification Division.
- **Section 3.1 — Board of Governors (p. 5):** 8 explicit seats ("voting and non-voting"):
  - Cloud Providers: 2 Seats (Hyperscalers, GPU Clouds, AI Factories)
  - Enterprise Consumers: 2 Seats (Fortune 500 Enterprise Buyers, Financial Institutions)
  - Hardware Vendors: 1 Seat (Silicon Manufacturers, TEE Enclave Developers)
  - Independent Auditors: 1 Seat (Big Four Accounting & Global Assurance Firms)
  - Academic Research: 1 Seat (AI Research Institutes, Economic Governance Faculties)
  - Regulatory Observer: 1 Seat, Non-Voting (Sovereign AI & Data Protection Authorities)
- **Section 3.2 — Standards Council and Specialized Working Groups (pp. 5–6):**
  - **WG-1: Compute Capacity Standards (SCIP)** — IPC, Instruction-Per-Cycle (IPC) normalization *(note acronym reuse)*, PUE & energy PPAs into wholesale input cost indices.
  - **WG-2: Trust & Attestation Standards (SSI)** — TEE enclave measurement formats (AMD SEV-SNP, Intel TDX, NVIDIA Confidential Computing), JSON Attestation Manifest schemas, TCB validation rules.
  - **WG-3: Intelligence Accounting Framework (IAF)** — IDU, algorithmic waste filters, three-ledger reconciliation engine.
  - **WG-4: Market Infrastructure (SII)** — Intelligence Yield metrics, standardized capacity index pricing (`SII`), contract clearing rules.
- **Section 3.3 — Certification Division and Appeals Escalation (pp. 6–7):**
  - Independent from Standards Council; accredits testing labs, monitors auditor credentials, issues badges (`SIDPA-A`, `SIDPA-B`, `SIDPA-C`).
  - **Three-Tier Dispute & Appeal Structure:** Tier 1 Technical Appeal (`Standards Council Review Panel`) -> Tier 2 Governance Appeal (`Board of Governors Review Committee`) -> Tier 3 Certification Appeal (`Independent External Review Panel` — final and binding).

### Section 4 — Multi-Stakeholder Participation Model & Operational Tracks (pp. 7–8)
- **Section 4.1 — Operational Tracks (p. 7):**
  - **Track A:** Compute & Node Providers (node-side telemetry daemons, TEE enclave isolation, hardware capacity instrumentation).
  - **Track B:** Enterprise Consumers (enterprise workflow integration, prompt routing, quality scoring, SLA fulfillment auditing, utility weights $U$).
  - **Track C:** Attestation & Governance Partners (audit open-source SIA engine, verify cryptographic signatures, certify three-ledger outputs).
- **Section 4.2 — Stakeholder Incentive Matrix (pp. 7–8):** Maps Cloud & Hardware Providers, Enterprise Consumers, Independent Auditors, Regulators & Policy Bodies, and Infrastructure Investors (`DSCR`, `LLCR`, `PLCR`, `CFADS`, Capacity Reservation Agreements).

### Section 5 — Technical Standardization & Auditing Protocols (pp. 8–14)
- **Section 5.1 — Normalized Units of Account (pp. 8–9):**
  1. **Intelligence Production Capacity (IPC):**
     $$\text{IPC} = \text{Reasoning Capacity (RC)} \times \text{Accuracy Factor (AF)} \times \text{Availability Factor (AV)} \times \text{Confidence Factor (CF)}$$
  2. **Intelligence Delivery Units (IDU) & Additive Reconciliation:**
     $$\text{IDU}_{\text{gross}} = \text{Verified Outcome (V)} \times \text{Confidence Weight (\Omega)} \times \text{Utility Multiplier (U)}$$
     $$\text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - \text{Intermediary Waste (W)}$$
     - $V$: "A binary or scalar indicator proving structural completion..." (p. 9).
     - $\Omega$: Enclave-derived cryptographic attestation score ($0.0 \le \Omega \le 1.0$).
     - $U$: Domain-specific complexity weight.
     - $W = W_{\text{loop}} + W_{\text{context}} + W_{\text{spec}}$ (p. 9):
       - $W_{\text{loop}} = \sum_{i=1}^{k} T_{\text{retry}, i} \times (1 - S_{\text{progress}, i})$
       - $W_{\text{context}} = T_{\text{recompute}} \times \left(\frac{\text{Context Padding Tokens}}{\text{Total Prompt Tokens}}\right)$
       - $W_{\text{spec}} = T_{\text{speculative\_generated}} \times (1 - \alpha_{\text{acceptance\_rate}})$
- **Section 5.2 — Cryptographic Trust Architecture & Attestation Schema (pp. 10–12):**
  - JSON Schema (`draft/2020-12`, `$id`: `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`).
  - Required top-level objects: `meta`, `run_context`, `model_provenance`, `hardware_attestation`, `payload_metrics`, `sla_and_pricing`, `security_signature`.
  - Key field constraints:
    - `model_hash`, `container_digest`, `input_hash`, `output_hash`: `^sha256:[a-f0-9]{64}$`
    - `tcb_measurement`: `^0x[a-f0-9]{40,96}$`
    - `enclave_platform`: enum `["AMD_SEV_SNP", "INTEL_TDX", "NVIDIA_CONFIDENTIAL_COMPUTE"]`
    - `payload_metrics` requires `["input_hash", "output_hash", "idu_gross_count", "idu_net_count", "waste_metrics"]` (and also defines `"quality_score"` as an optional `number` property in `[0.0, 1.0]` on p. 11)
    - `waste_metrics` requires `["raw_tokens_generated", "effective_tokens_delivered", "waste_breakdown"]` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`).
- **Section 5.3 — GAAP-Aligned Intelligence Accounting Framework (IAF) (p. 13):**
  - Ledger 1 — Capacity (`IPC`), Ledger 2 — Delivery (`IDU`), Ledger 3 — Value (`Intelligence Yield`).
  - $$\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{Allocated OpEx}}$$
- **Section 5.4 — Worked Numerical Example (p. 14):**
  - `1,000` NIU-hours reserved; `$200,000` total operating cost (`$110,000` SCIP CapEx + `$40,000` power + `$30,000` depreciation + `$20,000` OpEx).
  - Gross = `308,642` raw delivery units; circuit-breaker deduction = `19%` (`58,642` IDUs) -> Net = `250,000` IDUs; Yield = `1.25 net IDUs/$`; Unit Cost = `$0.00080/IDU`.

### Section 6 — Standards Lifecycle, IP Policy, and Dispute Resolution (pp. 14–15)
- **Section 6.1 — Five-Stage Standards Lifecycle (pp. 14–15):** `Draft` -> `Candidate Standard` -> `Ratified Standard` (>66% Board supermajority + $\ge 2$ independent clouds) -> `Deprecated Standard` (12-month migration window) -> `Archived Standard`.
- **Section 6.2 — IP & Licensing Framework (p. 15):** Apache 2.0 / MIT reference implementations; mandatory CLAs; Royalty-Free / FRAND Essential Patent Commitments.

### Section 7 — Phase-1 Proof-of-Concept (PoC) & Roadmap (pp. 15–17)
- **Section 7.1 — PoC Scope & Milestones (p. 15):** Title reads *90-Day PoC Scope and Technical Milestones*, body specifies a *22-week timeline* across Phase 1A (Weeks 1–6), Phase 1B (Weeks 7–14), Phase 1C (Weeks 15–22) *(internal conflict logged as `SAR-UD-007`)*.
- **Section 7.2 — Progressive Conformance & Certification Tiers (pp. 16–17):** `SIDPA-A: Attested Infrastructure`, `SIDPA-B: Verified Accounting`, `SIDPA-C: Institutional Market Ready`.
- **Section 7.3 — Year-1 Mandatory Deliverables Checklist (p. 17):** (1) SIDPA Charter v1.0, (2) IPC Specification v1.0, (3) IDU Specification v1.0, (4) TEE Attestation Manifest v1.0, (5) GAAP-Aligned IAF v1.0, (6) Reference Telemetry Implementation.
