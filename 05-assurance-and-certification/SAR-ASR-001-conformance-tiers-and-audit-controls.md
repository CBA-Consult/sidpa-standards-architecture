# SAR-ASR-001: SMA Conformance Tiers, Audit Workflows, Circuit-Breakers & Canary Probes

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-ASR-001` |
| **Object Type** | `Assurance / Certification Object` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` |
| **Source Provenance** | `SRC-001` Sec. 3.3 (pp. 6–7), Sec. 7.2 (pp. 16–17); `SRC-002` Sec. 4.2–4.3 (pp. 12–14), Sec. 5.5 (pp. 17–18); `SRC-003` Sec. 02–04 (p. 2); `SRC-004` Sec. 8, 10, 15 `D5` (pp. 10, 12, 17) |
| **Version** | `0.1.1` |
| **Owner / Working Group** | `Certification Division` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Non-Ratified Source-Derived Material:** Extracted from unratified source documents (`SRC-001`–`SRC-003`) and annotated with `SRC-004` (`Proposed`). Conformance tiers, threshold values, and canary limits below are source-derived or candidate parameters and do not constitute ratified certification rules or established audit accreditation.

---

## 1. Purpose & Scope

Defines the source-extracted assurance tiers, sequential month-end audit reconciliation steps, automated exception circuit-breakers, SMA Canary Probes, and appeals escalation rules.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** `SIDPA-A`/`B`/`C` tiers (`SRC-001` pp. 16–17; `SRC-002` pp. 17–18), 5-step month-end workflow and exception thresholds (`SRC-002` pp. 12–14), 3-tier appeals (`SRC-001` pp. 6–7), and `< 0.01%` canary drift / `listChanged` monitoring (`SRC-003` p. 2).
- **Inferred Structural Mappings:** Combining financial month-end audit controls (`SRC-002`) with runtime canary probes (`SRC-003`) into one `05-assurance-and-certification` artefact, and mapping extracted prose to SAR-curated requirement IDs (`SAR-REQ-*`).
- **Unresolved Decisions:** `SAR-UD-002` (formal lab accreditation & auditor onboarding rules), `SAR-UD-013` (canary probe enforcement within `SIDPA-A`/`B`/`C` tiers), `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` vs. `H100` scope).

---

## 3. Extracted Assurance & Certification Controls (`Source-Derived`, Non-Ratified)

### 3.1 Progressive SMA Conformance Tiers (`SRC-001` pp. 16–17; `SRC-002` pp. 17–18)

| Tier | Name | Source-Specified Operational Criteria (`Draft`, Non-Ratified) | Source-Specified Audit Criteria |
| :--- | :--- | :--- | :--- |
| `SIDPA-A` | **Attested Infrastructure** | Hardware TEE enclave deployment across compute nodes (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential`); active TCB extraction; baseline SSI protocol conformance. | Verification of enclave cryptographic signatures and hardware root-of-trust registries by an accredited auditor. |
| `SIDPA-B` | **Verified Accounting** | Full three-ledger IAF implementation (`IPC` / `IDU` / `Yield`); automated agentic waste filtering ($W$); immutable ledger anchor integration; 5-step month-end closing. | Execution of 5-step month-end workflow; zero unverified telemetry entries in Ledgers 1 & 2. |
| `SIDPA-C` | **Institutional Market Ready** | Real-time Intelligence Yield reporting; inter-company transfer pricing integration; independent operational review. | Annual third-party financial and technical audit certification by an accredited global assurance firm. |

### 3.2 Sequential 5-Step Month-End Accounting Workflow (`SRC-002` pp. 12–13)
1. **Telemetry Ingestion & TEE Signature Verification**
2. **Algorithmic Waste Filtering**
3. **Ledger Matching & Variance Analysis**
4. **Oracle Benchmarking & SCIP Cost Indexing**
5. **General Ledger Posting & ERP Export** (`SAP/Oracle/Workday`)

### 3.3 Automated Exception & Circuit-Breaker Thresholds (`SRC-002` pp. 13–14)

| Variance Anomaly | Source Threshold | Automated Action | Financial Adjustment Rule |
| :--- | :--- | :--- | :--- |
| **TCB Signature Mismatch** | `> 0.0%` (Zero-tolerance) | Immediate node quarantine; manifest rejection | `100%` deduction of unverified capacity |
| **SLA Latency Breach** | `> 120 ms` (or contract bound) | Re-route active prompt queues; tag SLA violation | Tiered billing discount scalar per SLA |
| **Agent Loop Overflow** | `W > 15.00%` of gross payload | Dispatch termination signal to supervisor daemon | `100%` deduction of unconverged loop tokens; expense to operational loss |
| **Unverified Prompt Drops** | Missing output hashes `> 0.01%` of batch | Trigger automated audit probe & re-execution | Deduct unverified NIU capacity hours from provider payouts |

### 3.4 SMA Canary Probes (`SRC-003` p. 2; `SRC-004` Sec. 8 p. 10)
- **Regime A (Without MCP):** Verify token logprobs, reasoning depth, and latency against canonical baselines (candidate threshold: **drift $< 0.01\%$** per `SRC-003` p. 2) to detect silent routing to smaller quantized sub-agent models or masked retries. Per `SRC-004` Sec. 8 (p. 10), numerical canary thresholds in `SRC-003` are candidate parameters requiring empirical validation, not universal normative thresholds.
- **Regime B (With MCP):** Detect tool-description drift (`listChanged` / tool poisoning) and runaway tool-retry storms.

### 3.5 Three-Tier Dispute & Appeals Structure (`SRC-001` pp. 6–7)
- **Tier 1 (Technical Appeal):** Standards Council Review Panel
- **Tier 2 (Governance Appeal):** Board of Governors Review Committee
- **Tier 3 (Certification Appeal):** Independent External Review Panel (Legal & Audit Experts — final and binding per `SRC-001` p. 7)

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `assures` | `SAR-STD-022` (`STD-32`), `SAR-STD-031`, `SAR-STD-050` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001`, `SRC-002`, `SRC-003`; `STD-32` alias per `SRC-004`) |
| `satisfies` | `SAR-REQ-018`, `SAR-REQ-019`, `SAR-REQ-020`, `SAR-REQ-021` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001..003)` |
