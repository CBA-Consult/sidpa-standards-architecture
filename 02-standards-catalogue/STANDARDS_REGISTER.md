# Initial SIDPA Standards Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-STD-REG-001` |
| **Classification** | `Repository Structural Baseline` (Register Schema & SAR Structural Anchors) / `Source-Extracted` & `Proposed` (Domain Entries) |
| **Version** | `0.3.0` |
| **Last Updated** | `2026-12-15` |
| **Related Documents** | [SOURCE_REGISTER.md](../00-institutional-governance/SOURCE_REGISTER.md), [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Ratification Boundary

Per [GOVERNANCE.md](../GOVERNANCE.md) and `SRC-001` Sec. 6.1 (p. 15):
- **Section 2** lists the SAR's own repository governance/metamodel anchors (`Structural Baseline` only).
- **Section 3** lists domain standards extracted from `SRC-001`–`SRC-003` (`Source-Extracted` — non-ratified) alongside cross-references to `SRC-004` Sec. 5 portfolio IDs (`STD-*`).
- **Section 4** lists strategic extensions explicitly labelled `Proposed` in `SRC-004` (`Master Architecture & Standards Roadmap v2.0`).
- **Zero domain standards are marked `Ratified` in Phase 1.**

---

## 2. SAR Repository Structural Anchors (`Structural Baseline` Only)

| ID | Title | Domain | Classification | Version | Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-000` | SAR Repository Governance & Three-Tier Classification Standard | `00` Governance | `Structural Baseline` | `0.2.0` | [GOVERNANCE.md](../GOVERNANCE.md) |
| `SAR-STD-001` | SAR Controlled Object Metamodel & Identifier Standard | `01` Architecture | `Structural Baseline` | `0.2.0` | [METAMODEL.md](../01-architecture/METAMODEL.md) |
| `SAR-STD-002` | SAR Requirements & Standards Traceability Standard | `08` Traceability | `Structural Baseline` | `0.2.0` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) |

---

## 3. Source-Extracted SIDPA Domain Standards (`Source-Extracted` — Non-Ratified)

| SAR ID | `SRC-004` Portfolio Ref | Title | Charter WG / Owner | Classification | Source Provenance | Downstream Objects | Open Conflicts / Decisions |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-010` | `STD-10` (`P0`) | **Normalized Inference Unit (`NIU-hours`) & Intelligence Production Capacity (`IPC` / `TIPC`) Standard** | `WG-1 (SCIP)` | `Source-Extracted` (`Draft`; `SRC-001` Sec. 7.3 Year-1 Deliverable) | `SRC-001` Sec. 3.2 (p. 5), Sec. 5.1 (pp. 8–9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.2 (pp. 8–9); `SRC-004` Sec. 5 (p. 7) | [SAR-SPEC-002](../03-technical-specifications/SAR-SPEC-002-ipc-specification-v1.md), [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) | `SAR-UD-011` |
| `SAR-STD-011` | `STD-11` (`P1`) | **SIDPA Compute Input Price Index (`SCIP`) & Energy/Depreciation Normalization** | `WG-1 (SCIP)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (pp. 5–6), Sec. 5.3 (p. 13); `SRC-002` Sec. 3.2 (p. 8), Sec. 4.2 (p. 13); `SRC-004` Sec. 5 (p. 7) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `SAR-UD-012` |
| `SAR-STD-020` | `STD-20` (`P0`) | **Hardware TEE Root-of-Trust & Sovereign Security Index (`SSI`) Attestation (`IAF-101`)** | `WG-2 (SSI)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (p. 6), Sec. 5.2 (p. 10); `SRC-002` Sec. 2.1–2.2 (pp. 4–5), Sec. 3.2 (p. 9); `SRC-004` Sec. 5 (p. 7) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-SPEC-004](../03-technical-specifications/SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md), [SAR-TST-001](../05-assurance-and-certification/tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md) | `SAR-UD-009` |
| `SAR-STD-021` | `STD-21` (`P0`) | **Cryptographic IDU Execution & Attestation Manifest Schema (`IAF-102`)** | `WG-2 (SSI)` (+ `WG-3` per `SRC-004`) | `Source-Extracted` (`Draft`; `SRC-001` Sec. 7.3 Year-1 Deliverable) | `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.3 (pp. 6–7); `SRC-004` Sec. 5 (p. 7) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-SPEC-005](../03-technical-specifications/SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md), [SAR-TST-001](../05-assurance-and-certification/tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md) | `SAR-UD-008`, `SAR-UD-009`, `SAR-UD-018` (`D4`) |
| `SAR-STD-022` | `STD-32` (`P1`) | **Agent & Sub-Agent Recursive Enclave Attestation, MCP Sandbox & Canary Probe Profile** | `WG-2 (SSI)` + `WG-3 (IAF)` | `Source-Extracted` | `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5 (p. 7), Sec. 8 (p. 10) | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `SAR-UD-013`, `SAR-UD-017` (`SAR-STD-022` vs `STD-32` ID alignment) |
| `SAR-STD-030` | `STD-30` (`P0`) | **Intelligence Delivery Unit (`IDU`) Metering & Additive Waste Isolation (`W`) Standard** | `WG-3 (IAF)` | `Source-Extracted` (`Draft`; `SRC-001` Sec. 7.3 Year-1 Deliverable) | `SRC-001` Sec. 5.1 (p. 9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.3 (pp. 9–10); `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5, 7 (pp. 7, 9) | [SAR-SPEC-003](../03-technical-specifications/SAR-SPEC-003-idu-specification-v1.md), [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) | `SAR-UD-014`, `SAR-UD-018` (`D3`) |
| `SAR-STD-031` | `STD-31` (`P0`) | **SIA Three-Ledger GAAP-Aligned Accounting & Period-Close Standard (`IAF`)** | `WG-3 (IAF)` | `Source-Extracted` (`Draft`; `SRC-001` Sec. 7.3 Year-1 Deliverable) | `SRC-001` Sec. 5.3–5.4 (pp. 13–14), Sec. 7.3 (p. 17); `SRC-002` Sec. 3–5 (pp. 7–15); `SRC-004` Sec. 5, 7 (pp. 7, 9) | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) | `SAR-UD-010`, `SAR-UD-018` (`D2`) |
| `SAR-STD-040` | `STD-40` (`P2`) | **SII Benchmark Methodology, Reference Grading (`IPCA`–`IPCD`), & Intelligence Yield** | `WG-4 (SII)` | `Source-Extracted` | `SRC-001` Sec. 3.2 (p. 6), Sec. 5.3 (p. 13); `SRC-002` Sec. 3.4 (pp. 10–11); `SRC-004` Sec. 5 (p. 7) | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-012`, `SAR-UD-013` |
| `SAR-STD-041` | `STD-41` (`P2`) | **SLA Settlement & Inter-Company Transfer Pricing Standard** | `WG-4 (SII)` | `Source-Extracted` | `SRC-002` Sec. 5.3 (p. 15); `SRC-004` Sec. 5 (p. 7) | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-017` |
| `SAR-STD-050` | `STD-50` (`P1`) | **SMA Progressive Conformance & Certification Scheme (`SIDPA-A`, `SIDPA-B`, `SIDPA-C`)** | `Certification Division` | `Source-Extracted` | `SRC-001` Sec. 3.3 (p. 6), Sec. 7.2 (pp. 16–17); `SRC-002` Sec. 5.5 (pp. 17–18); `SRC-004` Sec. 5, 10 (pp. 7, 12) | [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `SAR-UD-002`, `SAR-UD-018` (`D5`) |

---

## 4. Proposed Extensions (`Proposed` — From `SRC-004` Strategic Roadmap)

| SAR ID | `SRC-004` Portfolio Ref | Title | Proposed Owner | Classification | Source Provenance | Downstream Objects | Open Decisions |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-060` | `STD-60` (`proposed`) | **Energy Accounting Profile** (facility/IT/node metering, kWh per gross/net IDU, uncertainty & flexibility pilots) | `WG-1 + WG-3` | `Proposed` | `SRC-004` Sec. 5 (p. 7), Sec. 9.1 (p. 11) | `TBD` (`03`/`04` profile pending `D7`) | `SAR-UD-018` (`D7`), `SAR-UD-016` (WEF mapping) |
| `SAR-STD-070` | `STD-70` (`proposed`) | **Infrastructure Finance Reporting Profile** (contracted capacity, utilisation, energy/cost, cash flow & `DSCR`/`LLCR`/`PLCR` diligence layers) | `WG-4 + finance specialists` | `Proposed` | `SRC-001` Sec. 4.2 (p. 8); `SRC-002` Sec. 5.4 (pp. 15–17); `SRC-004` Sec. 5 (p. 7), Sec. 9.2 (p. 11) | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) | `SAR-UD-015`, `SAR-UD-018` (`D7`) |
| `SAR-STD-080` *(slot)* | `IOA` (`10.1 unresolved`) | **Intelligence Output Assurance (`IOA`) Boundary** (semantic quality/factual consistency — explicitly outside core baseline) | `Unassigned (Board Decision D6)` | `Unresolved` | `SRC-004` Sec. 4 (p. 6), Sec. 10.1 (p. 12) | None (kept outside core baseline) | `SAR-UD-018` (`D6`), `SAR-UD-019` |

---

## 5. Promotion Gate to `Ratified`

No entry in Sections 3 or 4 may be changed to `Ratified` until:
1. All referenced `SAR-UD-*` conflicts for that standard are resolved via controlled ADR or Board/Standards Council resolution;
2. Interoperability testing across $\ge 2$ independent cloud environments completes (`SRC-001` Sec. 6.1, p. 15);
3. Formal $>66\%$ Board of Governors supermajority approval is recorded (`SRC-001` Sec. 6.1, p. 15).
