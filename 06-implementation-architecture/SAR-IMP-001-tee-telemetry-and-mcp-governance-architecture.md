# SAR-IMP-001: TEE Telemetry Pipeline, Accounting Daemon & MCP Execution Boundaries

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-IMP-001` |
| **Object Type** | `Implementation Pattern` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` (`SRC-001` Sec. 7.3 Year-1 Deliverable: Reference Telemetry Implementation) |
| **Source Provenance** | `SRC-001` Sec. 4.1 (p. 7), Sec. 6.2 (p. 15), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.2 (p. 5), Sec. 4.2 (pp. 12–13); `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5, 8 (pp. 7, 10) |
| **Version** | `0.1.1` |
| **Owner / Working Group** | `WG-2 (SSI)` / `WG-3 (IAF)` *(explicit co-ownership in `SRC-004` p. 7 for `STD-32`; inferred for broader pipeline grouping)* |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Non-Ratified Source-Derived Material:** Extracted from unratified source documents (`SRC-001`–`SRC-003`) with `SRC-004` (`Proposed`) annotations. Implementation patterns and licensing/MCP rules below reflect source specifications only and do not constitute ratified SIDPA mandates.

---

## 1. Purpose & Scope

Documents the source-extracted runtime execution pipeline, node-side telemetry daemons, accounting engine boundaries, ERP export interfaces, and multi-agent / MCP orchestration topologies.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** Hardware TEE pipeline (`SRC-002` p. 5), Track A node telemetry daemon (`SRC-001` p. 7), permissive open-source reference license (`SRC-001` p. 15), ERP export targets (`SAP/Oracle/Workday`, `SRC-002` p. 13), `WG-2 + WG-3` assignment for `STD-32` (`SRC-004` p. 7), and Regime A vs Regime B boundaries (`SRC-003` pp. 1–2).
- **Inferred Structural Mappings:** Mapping `SRC-003` MCP gateway/sandbox architecture onto `SRC-002`'s TEE -> SIA Accounting Daemon pipeline, and mapping extracted prose to SAR-curated requirement IDs (`SAR-REQ-*`).
- **Unresolved Decisions:** `SAR-UD-013` (integration of `SRC-003` telemetry events into the SIA Accounting Daemon ingestion pipeline), `SAR-UD-017` (`SAR-STD-022` vs. `STD-32` ID alignment).

---

## 3. Extracted Implementation Architecture (`Source-Derived`, Non-Ratified)

### 3.1 Node Telemetry & SIA Accounting Pipeline (`SRC-002` pp. 5, 12–13; `SRC-001` pp. 7, 15)
1. **Physical Silicon Layer:** `AMD SEV-SNP`, `Intel TDX`, or `NVIDIA Confidential Computing` enclave.
2. **Enclave Isolation & Signing:** Extract TCB measurement and `model_hash`; sign execution manifest using HSM-derived enclave private key.
3. **SIA Accounting Daemon / Reconciliation Engine:** Ingests immutable JSON manifests, verifies enclave public key registry, filters waste (`W`), applies `SCIP` cost oracles, and exports source-described double-entry journals to ERP systems (`SAP`, `Oracle`, `Workday`).
4. **Source-Specified Open-Source Licensing:** Per `SRC-001` Sec. 6.2 (p. 15, `Draft`), reference telemetry daemons, schemas, and test suites are specified to be distributed under permissive open-source licenses (`Apache 2.0` or `MIT` equivalent).

### 3.2 Multi-Agent & MCP Execution Topologies (`SRC-003` Sec. 02–04, pp. 1–2)
- **Regime A (Pure Multi-Agent Reasoning Without MCP Tools):**
  - Primary TEE orchestrator -> internal sub-agent hops or external vendor LLM calls returning nested signed TEE sub-manifests (`SRC-003` p. 1).
- **Regime B (Tool-Enabled Orchestration With MCP Tools):**
  - Per `SRC-003` p. 2, correlation chains bind `parent agent -> sub-agent -> MCP server`.
  - **Remote HTTP MCP servers** are specified to operate behind policy gateways logging `tools/call`, `resources/read`, tool name, resource URI, and policy verdict (`SRC-003` p. 2).
  - **Local `stdio` MCP servers** are specified to execute inside a verified sandbox; un-sandboxed `stdio` subprocesses trigger Confidence Weight ($\Omega$) penalties (`SRC-003` p. 2).

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `realizes` | `SAR-STD-020`, `SAR-STD-022` (`STD-32`), `SAR-STD-031` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`STD-020`/`031`) / `Inferred` (`SRC-003` -> `SRC-002` pipeline) |
| `implements` | `SAR-SPEC-001` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md) | `Inferred` |
| `satisfies` | `SAR-REQ-013`, `SAR-REQ-015`, `SAR-REQ-020`, `SAR-REQ-023` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001..003)` |
