# SAR-IMP-001: TEE Telemetry Pipeline, Accounting Daemon & MCP Execution Boundaries

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-IMP-001` |
| **Object Type** | `Implementation Pattern` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` (Year-1 Mandatory Deliverable: Reference Telemetry Implementation) |
| **Source Provenance** | `SRC-001` Sec. 4.1 (p. 7), Sec. 6.2 (p. 15), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.2 (p. 5), Sec. 4.2 (pp. 12–13); `SRC-003` Sec. 01–04 (pp. 1–2) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `WG-2 (SSI)` / `WG-3 (IAF)` *(inferred co-ownership)* |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Purpose & Scope

Documents the source-extracted runtime execution pipeline, node-side telemetry daemons, accounting engine boundaries, ERP export interfaces, and multi-agent / MCP orchestration topologies.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** Hardware TEE pipeline (`SRC-002` p. 5), Track A node telemetry daemon (`SRC-001` p. 7), permissive open-source reference license (`SRC-001` p. 15), ERP export targets (`SAP/Oracle/Workday`, `SRC-002` p. 13), and Regime A vs Regime B boundaries (`SRC-003` pp. 1–2).
- **Inferred Structural Mappings:** Mapping `SRC-003` MCP gateway/sandbox architecture onto `SRC-002`'s TEE -> SIA Accounting Daemon pipeline.
- **Unresolved Decisions:** `SAR-UD-013` (integration of `SRC-003` telemetry events into the SIA Accounting Daemon ingestion pipeline).

---

## 3. Extracted Implementation Architecture

### 3.1 Node Telemetry & SIA Accounting Pipeline (`SRC-002` pp. 5, 12–13; `SRC-001` pp. 7, 15)
1. **Physical Silicon Layer:** `AMD SEV-SNP`, `Intel TDX`, or `NVIDIA Confidential Computing` enclave.
2. **Enclave Isolation & Signing:** Extract TCB measurement and `model_hash`; sign execution manifest using HSM-derived enclave private key.
3. **SIA Accounting Daemon / Reconciliation Engine:** Ingests immutable JSON manifests, verifies enclave public key registry, filters waste (`W`), applies `SCIP` cost oracles, and exports GAAP double-entry journals to ERP systems (`SAP`, `Oracle`, `Workday`).
4. **Open-Source Licensing:** Reference telemetry daemons, schemas, and test suites MUST be released under permissive open-source licenses (`Apache 2.0` or `MIT` equivalent per `SRC-001` p. 15).

### 3.2 Multi-Agent & MCP Execution Topologies (`SRC-003` pp. 1–2)
- **Regime A (Pure Multi-Agent Reasoning Without MCP Tools):**
  - Primary TEE orchestrator -> internal sub-agent hops or external vendor LLM calls returning nested signed TEE sub-manifests.
- **Regime B (Tool-Enabled Orchestration With MCP Tools):**
  - Correlation chain binds `parent agent -> sub-agent -> MCP server`.
  - **Remote HTTP MCP servers** MUST operate behind policy gateways logging `tools/call`, `resources/read`, tool name, resource URI, and policy verdict.
  - **Local `stdio` MCP servers** MUST run inside a verified sandbox; un-sandboxed `stdio` subprocesses trigger Confidence Weight ($\Omega$) penalties.

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `realizes` | `SAR-STD-020`, `SAR-STD-022`, `SAR-STD-031` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` / `Inferred` |
| `implements` | `SAR-SPEC-001` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md) | `Inferred` |
| `satisfied_by` | `SAR-REQ-013`, `SAR-REQ-015`, `SAR-REQ-020`, `SAR-REQ-023` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Explicit` |
