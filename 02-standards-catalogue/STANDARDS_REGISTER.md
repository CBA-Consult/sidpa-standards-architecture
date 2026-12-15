# Initial SIDPA Standards Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-STD-REG-001` |
| **Classification** | `Repository Structural Baseline` (Register Schema & SAR Structural Anchors) / `Source-Extracted` (Domain Entries) |
| **Version** | `0.2.0` |
| **Last Updated** | `2026-12-15` |
| **Related Documents** | [SOURCE_REGISTER.md](../00-institutional-governance/SOURCE_REGISTER.md), [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Ratification Boundary

Per [GOVERNANCE.md](../GOVERNANCE.md) and `SRC-001` Sec. 6.1 (p. 15):
- **Section 2** below lists the SAR's own repository governance/metamodel anchors (`Structural Baseline` only).
- **Section 3** lists all domain standards, specifications, and controls extracted from `SRC-001`, `SRC-002`, and `SRC-003`. Every domain entry is classified **`Source-Extracted` (`Candidate` / unratified)**. **Zero domain standards are marked `Ratified` in Phase 1.**

---

## 2. SAR Repository Structural Anchors (`Structural Baseline` Only)

| ID | Title | Domain | Classification | Version | Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-000` | SAR Repository Governance & Three-Tier Classification Standard | `00` Governance | `Structural Baseline` | `0.2.0` | [GOVERNANCE.md](../GOVERNANCE.md) |
| `SAR-STD-001` | SAR Controlled Object Metamodel & Identifier Standard | `01` Architecture | `Structural Baseline` | `0.2.0` | [METAMODEL.md](../01-architecture/METAMODEL.md) |
| `SAR-STD-002` | SAR Requirements & Standards Traceability Standard | `08` Traceability | `Structural Baseline` | `0.2.0` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) |

---

## 3. Source-Extracted SIDPA Domain Standards (`Source-Extracted` — Non-Ratified)

| ID | Title | Charter WG / Owner | Classification | Source Provenance | Downstream Objects | Open Conflicts / Decisions |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-010` | **Normalized Inference Unit (`NIU-hours`) & Intelligence Production Capacity (`IPC` / `TIPC`) Standard** | `WG-1 (SCIP)` | `Source-Extracted` (`Draft` / Year-1 Mandatory) | `SRC-001` Sec. 3.2 (p. 5), Sec. 5.1 (pp. 8–9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.2 (pp. 8–9) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-011` (`IPC` acronym collision) |
| `SAR-STD-011` | **SIDPA Compute Input Price Index (`SCIP`) & Energy/Depreciation Normalization** | `WG-1 (SCIP)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (pp. 5–6), Sec. 5.3 (p. 13); `SRC-002` Sec. 3.2 (p. 8), Sec. 4.2 (p. 13) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-012` (`SCIP` naming & oracle spec) |
| `SAR-STD-020` | **Hardware TEE Root-of-Trust & Sovereign Security Index (`SSI`) Attestation (`IAF-101`)** | `WG-2 (SSI)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (p. 6), Sec. 5.2 (p. 10); `SRC-002` Sec. 2.1–2.2 (pp. 4–5), Sec. 3.2 (p. 9) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-009` (`IAF-101` standalone spec missing) |
| `SAR-STD-021` | **Cryptographic IDU Execution & Attestation Manifest Schema (`IAF-102`)** | `WG-2 (SSI)` | `Source-Extracted` (`Draft` / Year-1 Mandatory) | `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.3 (pp. 6–7) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md) | `SAR-UD-008` (JSON schema & TCB regex mismatch), `SAR-UD-009` (`IAF-102`) |
| `SAR-STD-022` | **Agent & Sub-Agent Recursive Enclave Attestation, MCP Sandbox & Canary Probe Control** | `WG-2 (SSI)` / `WG-3 (IAF)` *(inferred WG assignment)* | `Source-Extracted` | `SRC-003` Sec. 01–04 (pp. 1–2) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-013` (MCP / Regime A–B integration into `SRC-001`/`SRC-002` schema) |
| `SAR-STD-030` | **Intelligence Delivery Unit (`IDU`) Metering & Additive Waste Isolation (`W`) Standard** | `WG-3 (IAF)` | `Source-Extracted` (`Draft` / Year-1 Mandatory) | `SRC-001` Sec. 5.1 (p. 9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.3 (pp. 9–10); `SRC-003` Sec. 01–04 (pp. 1–2) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-014` (`V` binary vs scalar, `W` token-to-IDU conversion, waste naming) |
| `SAR-STD-031` | **SIA Three-Ledger GAAP-Aligned Accounting & Month-End Reconciliation Standard (`IAF`)** | `WG-3 (IAF)` | `Source-Extracted` (`Draft` / Year-1 Mandatory) | `SRC-001` Sec. 5.3–5.4 (pp. 13–14), Sec. 7.3 (p. 17); `SRC-002` Sec. 3–5 (pp. 7–15) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `SAR-UD-010` (worked example & journal `SIA-J03` valuation discrepancy) |
| `SAR-STD-040` | **Intelligence Yield, Reference Output Grading (`IPCA`–`IPCD`), & AI Spark Spread (`SII`)** | `WG-4 (SII)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (p. 6), Sec. 5.3 (p. 13); `SRC-002` Sec. 3.4 (pp. 10–11); `SRC-003` (pp. 1–2) | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-013` (external LLM/MCP & sandbox API cost allocation in denominator) |
| `SAR-STD-050` | **SMA Progressive Conformance & Certification Tiers (`SIDPA-A`, `SIDPA-B`, `SIDPA-C`)** | `Certification Division` | `Source-Extracted` | `SRC-001` Sec. 3.3 (p. 6), Sec. 7.2 (pp. 16–17); `SRC-002` Sec. 5.5 (pp. 17–18) | [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `SAR-UD-002` (accreditation procedures & auditor sign-off rules) |
| `SAR-STD-051` | **Inter-Company Transfer Pricing & Dual-Tranche AI Project Finance Covenants** | `WG-4 (SII)` *(inferred WG assignment)* | `Source-Extracted` | `SRC-001` Sec. 4.2 (p. 8); `SRC-002` Sec. 5.3–5.4 (pp. 15–17) | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-015` (illustrative vs normative status of `DSCR`/`LLCR`/LTV figures) |

---

## 4. Promotion Gate to `Ratified`

No entry in Section 3 may be changed to `Ratified` until:
1. All referenced `SAR-UD-*` conflicts for that standard are resolved via controlled ADR or specification update;
2. Interoperability testing across $\ge 2$ independent cloud environments completes (`SRC-001` Sec. 6.1, p. 15);
3. Formal $>66\%$ Board of Governors supermajority approval is recorded (`SRC-001` Sec. 6.1, p. 15).
