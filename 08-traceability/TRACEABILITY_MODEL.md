# Requirements & Standards Traceability Model

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-TRC-001` |
| **Classification** | `Repository Structural Baseline` (Model & Rules) / `Source-Extracted` (Domain Traceability Entries) |
| **Version** | `0.2.0` |
| **Last Updated** | `2026-12-15` |
| **Metamodel Reference** | [01-architecture/METAMODEL.md](../01-architecture/METAMODEL.md) |
| **Source Register** | [00-institutional-governance/SOURCE_REGISTER.md](../00-institutional-governance/SOURCE_REGISTER.md) |

---

## 1. Purpose

This document links institutional and operational **requirements (`SAR-REQ-*`)** to authoritative **sources (`SRC-*`)**, **standards (`SAR-STD-*`)**, and downstream domain artefacts (`SAR-SPEC-*`, `SAR-EVM-*`, `SAR-ASR-*`, `SAR-IMP-*`, `SAR-APP-*`, `SAR-ADR-*`).

---

## 2. Traceability Chain & Epistemic Rules

```text
[SRC-*] ──evidences──► [SAR-REQ-*] ──satisfied_by──► [SAR-STD-*] ──► [03..07 Domain Objects]
```

1. **No Unbacked Ratification:** Linking a `Source-Extracted` requirement to a `Source-Extracted` standard establishes provenance only, not formal ratification.
2. **Explicit vs. Inferred Links:** Source-direct citations are marked `Explicit`; architectural mappings across directories (`03`–`07`) are marked `Inferred` in the domain objects.
3. **Preserve Conflicts:** Contradictions and gaps map to explicit `SAR-UD-*` IDs in [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md).

---

## 3. Repository Structural Traceability (`Structural Baseline` Only)

| Requirement ID | Requirement Summary | Status | Standard (`02`) | Governance / ADR (`00` / `09`) | Downstream Artefacts |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-REQ-001` | Maintain strict separation between structural baseline, source-extracted entries, ratified standards, and unresolved decisions. | `Structural Baseline` | `SAR-STD-000` | [GOVERNANCE.md](../GOVERNANCE.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) | [SOURCE_REGISTER.md](../00-institutional-governance/SOURCE_REGISTER.md), [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) |
| `SAR-REQ-002` | Standardize controlled architecture objects, identifiers, provenance, and lifecycle states. | `Structural Baseline` | `SAR-STD-001` | [METAMODEL.md](../01-architecture/METAMODEL.md) | [Object Template](../10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md) |
| `SAR-REQ-003` | Provide auditable end-to-end linkage from sources and requirements to standards and downstream objects. | `Structural Baseline` | `SAR-STD-002` | [TRACEABILITY_MODEL.md](./TRACEABILITY_MODEL.md) | Section 4 below |
| `SAR-REQ-004` | Defer document-generation automation until Phase 1 baseline and standards catalogue stabilize. | `Structural Baseline` | `SAR-STD-000` | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) | `SAR-UD-005` |

---

## 4. Phase 1 Source-Extracted Traceability Matrix (`Source-Extracted` — Non-Ratified)

| Req ID | Extracted Requirement / Control | Source Provenance | Standard (`02`) | Downstream Objects (`03`–`07`) | Open Items (`SAR-UD-*`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-REQ-010` | Enforce Five Constitutional Principles (*Measurement Before Monetization*, *Vendor Neutrality*, *Attestation Before Trust*, *Accounting Before Finance*, *Open Measurement*) and tri-partite governance. | `SRC-001` Sec. 2.1 (p. 3), Sec. 3 (pp. 4–7); `SRC-002` Sec. 1.2 (p. 2) | `SAR-STD-000` *(Charter anchor)* | [GOVERNANCE.md](../GOVERNANCE.md) | `SAR-UD-001`, `SAR-UD-002`, `SAR-UD-006` |
| `SAR-REQ-011` | Quantify hardware-agnostic rated compute capacity via `IPC` and `NIU-hours`, incorporating `SSI Adjustment` (`TIPC`). | `SRC-001` Sec. 5.1 (pp. 8–9); `SRC-002` Sec. 3.2 (pp. 8–9) | `SAR-STD-010` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-011` |
| `SAR-REQ-012` | Normalize regional energy tariffs, PUE, and silicon depreciation via `SCIP`. | `SRC-001` Sec. 3.2 (pp. 5–6), Sec. 5.3 (p. 13); `SRC-002` Sec. 3.2 (p. 8), Sec. 4.2 (p. 13) | `SAR-STD-011` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-012` |
| `SAR-REQ-013` | Execute AI workloads inside hardware TEEs (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential`) with TCB validation; reject uncertified enclaves (`IAF-101`). | `SRC-001` Sec. 5.2 (pp. 10–11); `SRC-002` Sec. 2.1–2.2 (pp. 4–5), Sec. 3.2 (p. 9) | `SAR-STD-020` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-009` |
| `SAR-REQ-014` | Emit signed JSON Execution Manifests binding `model_hash`, `container_digest`, `tcb_measurement`, and `payload_metrics`; block unverified ledger posts (`IAF-102`). | `SRC-001` Sec. 5.2 (pp. 10–12); `SRC-002` Sec. 2.3 (pp. 6–7) | `SAR-STD-021` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md) | `SAR-UD-008`, `SAR-UD-009` |
| `SAR-REQ-015` | Enforce recursive TEE sub-manifests (`Regime A`) and MCP server/sandbox attestation, `tools/call` & `resources/read` telemetry, and external state invariants (`Regime B`). | `SRC-003` Sec. 01–04 (pp. 1–2) | `SAR-STD-022` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-013` |
| `SAR-REQ-016` | Meter `IDU_gross = V * Omega * U` and isolate additive waste `W` (`W_loop`, `W_context`, `W_spec`, cache hits, failed MCP/agent turns) to compute `IDU_net`. | `SRC-001` Sec. 5.1 (p. 9); `SRC-002` Sec. 3.3 (pp. 9–10); `SRC-003` (pp. 1–2) | `SAR-STD-030` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-014` |
| `SAR-REQ-017` | Maintain synchronized double-entry Ledgers 1 (`IPC`), 2 (`IDU`), and 3 (`Intelligence Yield`) with GAAP journal postings (`SIA-J01`..`SIA-J04`). | `SRC-001` Sec. 5.3–5.4 (pp. 13–14); `SRC-002` Sec. 3 (pp. 7–11), Sec. 5.2 (pp. 14–15) | `SAR-STD-031` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-010` |
| `SAR-REQ-018` | Execute sequential 5-step month-end reconciliation and ERP export (`SAP/Oracle/Workday`). | `SRC-002` Sec. 4.2 (pp. 12–13) | `SAR-STD-031` | [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | — |
| `SAR-REQ-019` | Trigger automated circuit-breakers on TCB mismatch (`>0%`), SLA latency (`>120 ms`), agent loop overflow (`W > 15%`), and unverified prompt drops (`>0.01%`). | `SRC-002` Sec. 4.3 (pp. 13–14) | `SAR-STD-031` | [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md) | — |
| `SAR-REQ-020` | Run SMA Canary Probes for logprob/reasoning/latency drift (`<0.01%`) and MCP tool-schema drift (`listChanged` / tool poisoning). | `SRC-003` Sec. 02–04 (p. 2) | `SAR-STD-022` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-013` |
| `SAR-REQ-021` | Certify adopters progressively across `SIDPA-A`, `SIDPA-B`, and `SIDPA-C` with three-tier dispute appeals. | `SRC-001` Sec. 3.3 (pp. 6–7), Sec. 7.2 (pp. 16–17); `SRC-002` Sec. 5.5 (pp. 17–18) | `SAR-STD-050` | [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `SAR-UD-002` |
| `SAR-REQ-022` | Classify delivered IDUs into `IPCA`–`IPCD` tiers, compute `Intelligence Yield` and `AI Spark Spread`, and support inter-company transfer pricing & dual-tranche debt covenants (`DSCR`/`LLCR`/`PLCR`). | `SRC-001` Sec. 4.2 (p. 8); `SRC-002` Sec. 3.4 (pp. 10–11), Sec. 5.3–5.4 (pp. 15–17); `SRC-003` (pp. 1–2) | `SAR-STD-040`, `SAR-STD-051` | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-013`, `SAR-UD-015` |
| `SAR-REQ-023` | Publish open-source reference telemetry daemons/schemas (Apache 2.0/MIT), enforce contributor CLAs, and require RF/FRAND patent licensing for ratified standards. | `SRC-001` Sec. 6.2 (p. 15), Sec. 7.3 (p. 17) | `SAR-STD-000` *(IP & open measurement)* | [GOVERNANCE.md](../GOVERNANCE.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-002` |
| `SAR-REQ-024` | Maintain alignment with EU AI Act, NIST AI RMF, ISO/IEC 42001/27001/19770, HIPAA, GDPR, Basel III, and Sarbanes-Oxley. | `SRC-001` Sec. 2.2 (p. 4); `SRC-002` Sec. 2.2 (p. 5) | `SAR-STD-020`, `SAR-STD-051` | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | — |
