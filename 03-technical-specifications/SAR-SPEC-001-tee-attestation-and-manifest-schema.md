# SAR-SPEC-001: Hardware TEE Attestation, Execution Manifest Schema & Multi-Agent MCP Controls

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-001` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` (Year-1 Mandatory Deliverable: TEE Attestation Manifest v1.0) |
| **Source Provenance** | `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.1–2.3 (pp. 4–7), Sec. 3.2 (p. 9); `SRC-003` Sec. 01–04 (pp. 1–2) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `WG-2 (Trust & Attestation Standards / SSI)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Purpose & Scope

Consolidates the source-extracted technical attestation requirements, Trusted Execution Environment (TEE) constraints, JSON Execution Manifest schema, and multi-agent / MCP execution boundary specifications across `SRC-001`, `SRC-002`, and `SRC-003`.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** Hardware TEE platforms (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential Computing`), TCB measurement checks, `IAF-101` / `IAF-102` gates, JSON manifest structures (`SRC-001` pp. 10–12; `SRC-002` pp. 6–7), and Regime A/B agent & MCP controls (`SRC-003` pp. 1–2).
- **Inferred Structural Mappings:** Consolidating `SRC-001` Sec. 5.2, `SRC-002` Sec. 2.3, and `SRC-003` into a single `03-technical-specifications` artefact under `WG-2 (SSI)` is an architectural grouping for Phase 1.
- **Unresolved Decisions:**
  - `SAR-UD-008`: Schema URL, `tcb_measurement` hex length, and `payload_metrics` / `waste_metrics` field divergence between `SRC-001` Sec. 5.2 and `SRC-002` Sec. 2.3.
  - `SAR-UD-009`: Standalone specification text for referenced `IAF Standard 101` and `IAF Standard 102`.
  - `SAR-UD-013`: Integration of `SRC-003` Regime A/B fields (sub-manifests, MCP `tools/call`, `resources/read`, `stdio` sandbox attestation) into the JSON manifest schema.

---

## 3. Extracted Technical Requirements & Controls

### 3.1 Hardware TEE & TCB Root-of-Trust (`SRC-001` Sec. 5.2; `SRC-002` Sec. 2.1–2.2, 3.2)
- Supported enclaves: `AMD_SEV_SNP`, `INTEL_TDX`, `NVIDIA_CONFIDENTIAL_COMPUTE` (`SRC-001` p. 11; `SRC-002` p. 4).
- Upon enclave initialization, processor measures hardware state, hypervisor build, container digest, and `model_hash`, emitting a TCB measurement signed by an enclave-specific HSM private key (`SRC-002` p. 5).
- **IAF Standard 101 (`SRC-002` p. 9):** Uncertified enclave or failed TCB signature sets `SSI Adjustment = 0` (`TIPC = 0`), rendering capacity non-admissible for asset capitalization.
- **IAF Standard 102 (`SRC-002` p. 6):** No transaction may post to Ledger 1, 2, or 3 without a validated signature matching a registered enclave public key.

### 3.2 Cryptographic Manifest Schema — Source Comparison (`SRC-001` vs `SRC-002`)
- **Common top-level sections:** `meta` (`spec_version`, `authority`), `run_context` (`run_id`, `timestamp`, `provider_id`, `consumer_id`), `model_provenance` (`model_id`, `model_version`, `model_hash`, `container_digest`), `hardware_attestation` (`hardware_id`, `tcb_measurement`, `enclave_platform`), `payload_metrics`, `sla_and_pricing` (`sla_id`, `price_index_ref`, `attestation_ref`), `security_signature` (`signer_key_id`, `signature`, `anchor_tx_id`).
- **Preserved Divergence (`SAR-UD-008`):**
  - `SRC-001` (pp. 10–12) defines `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`, requires `tcb_measurement` matching `^0x[a-f0-9]{40,96}$`, and requires `idu_gross_count`, `idu_net_count`, and `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`).
  - `SRC-002` (pp. 6–7) illustrates `"$schema": "https://sidpa.org/schemas/v1/idu-manifest.json"`, uses a 39-hex-char `tcb_measurement` example, and uses `idu_count`, `idu_type`, `quality_score`, `agent_loop_overhead_pct`, and `cache_hit_flag`.

### 3.3 Agent & Sub-Agent Governance Controls (`SRC-003` pp. 1–2)
- **Regime A (Without MCP Tools):**
  - Final Acceptance Interface ($V$) evaluates final synthesized output payload (schema conformance, task specification, latency ceiling); failure across sub-agent hops sets $V = 0$ and mints zero `IDU_net`.
  - Every outbound prompt from primary TEE to an external sub-agent model must return a cryptographically signed sub-manifest verifying model parameters and token counts; un-attested external calls penalize or zero out $\Omega$.
- **Regime B (With MCP Tools):**
  - Acceptance Interface ($V$) additionally validates external state-mutation invariants (tickets, records, files, APIs) against partial writes or corrupted downstream state.
  - Correlation chains must bind `parent agent -> sub-agent -> MCP server` calls.
  - Remote HTTP MCP servers must sit behind policy gateways; local `stdio` subprocess MCP servers executing outside a verified sandbox trigger $\Omega$ penalties.
  - Protocol-level telemetry captures `tools/call`, `resources/read`, tool name, resource URI, and policy verdict.

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-020`, `SAR-STD-021`, `SAR-STD-022` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001`, `SRC-002`, `SRC-003`) |
| `satisfied_by` | `SAR-REQ-013`, `SAR-REQ-014`, `SAR-REQ-015`, `SAR-REQ-020` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Explicit` |
| `realized_by` | `SAR-IMP-001` | [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `Inferred` |
