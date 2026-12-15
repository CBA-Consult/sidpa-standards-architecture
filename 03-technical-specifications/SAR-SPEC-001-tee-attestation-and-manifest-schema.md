# SAR-SPEC-001: Hardware TEE Attestation, Execution Manifest Schema & Multi-Agent MCP Controls

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-001` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` (`SRC-001` Sec. 7.3 Year-1 Deliverable: TEE Attestation Manifest v1.0) |
| **Source Provenance** | `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 7.3 (p. 17); `SRC-002` Sec. 2.1–2.3 (pp. 4–7), Sec. 3.2 (p. 9); `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5, 8, 15 `D4` (pp. 7, 10, 17) |
| **Version** | `0.1.1` |
| **Owner / Working Group** | `WG-2 (Trust & Attestation Standards / SSI)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) *(Reconciliation proposals: [SAR-ADR-003](../09-architecture-decisions/SAR-ADR-003.md), [SAR-ADR-005](../09-architecture-decisions/SAR-ADR-005.md))* |

> **Non-Ratified Source-Derived Material:** Extracted from unratified source documents (`SRC-001`–`SRC-003`) and annotated with strategic review notes from `SRC-004` (`Proposed`). Requirements stated below reflect source specifications only and do not represent ratified SIDPA obligations or legal/regulatory compliance certification.

---

## 1. Purpose & Scope

Consolidates the source-extracted technical attestation requirements, Trusted Execution Environment (TEE) constraints, JSON Execution Manifest schema, and multi-agent / MCP execution boundary specifications across `SRC-001`, `SRC-002`, and `SRC-003`.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** Hardware TEE platforms (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential Computing`), TCB measurement checks, `IAF-101` / `IAF-102` gates, JSON manifest structures (`SRC-001` pp. 10–12; `SRC-002` pp. 6–7), and Regime A/B agent & MCP controls (`SRC-003` pp. 1–2).
- **Inferred Structural Mappings:** Consolidating `SRC-001` Sec. 5.2, `SRC-002` Sec. 2.3, and `SRC-003` into a single `03-technical-specifications` artefact under `WG-2 (SSI)`, plus mapping extracted prose to SAR-curated requirement IDs (`SAR-REQ-*`).
- **Unresolved Decisions:**
  - `SAR-UD-008`: Schema URL, `tcb_measurement` hex length, and `payload_metrics` / `waste_metrics` field divergence between `SRC-001` Sec. 5.2 and `SRC-002` Sec. 2.3 (`D4`).
  - `SAR-UD-009`: Standalone specification text for referenced `IAF Standard 101` and `IAF Standard 102`.
  - `SAR-UD-013`: Integration of `SRC-003` Regime A/B fields (sub-manifests, MCP `tools/call`, `resources/read`, `stdio` sandbox attestation) into the JSON manifest schema.
  - `SAR-UD-020`: `NVIDIA_CONFIDENTIAL_COMPUTE` vs. `NVIDIA H100` hardware scope clarification.

---

## 3. Extracted Technical Requirements & Controls (`Source-Derived`, Non-Ratified)

### 3.1 Hardware TEE & TCB Root-of-Trust (`SRC-001` Sec. 5.2; `SRC-002` Sec. 2.1–2.2, 3.2)
- Supported enclaves listed in `SRC-001` p. 11 and `SRC-002` p. 4: `AMD_SEV_SNP`, `INTEL_TDX`, `NVIDIA_CONFIDENTIAL_COMPUTE` *(see `SAR-UD-020`)*.
- Per `SRC-002` p. 5, upon enclave initialization the processor measures hardware state, hypervisor build, container digest, and `model_hash`, emitting a TCB measurement signed by an enclave-specific HSM private key.
- **Source-Derived Control `IAF Standard 101` (`SRC-002` p. 9):** An uncertified enclave or failed TCB signature sets `SSI Adjustment = 0` (`TIPC = 0`), rendering capacity non-admissible for asset capitalization in the blueprint model.
- **Source-Derived Control `IAF Standard 102` (`SRC-002` p. 6):** Transactions are specified as non-postable to Ledger 1, 2, or 3 without a validated signature matching a registered enclave public key.

### 3.2 Cryptographic Manifest Schema — Source Comparison (`SRC-001` vs `SRC-002`)
- **Common top-level sections:** `meta` (`spec_version`, `authority`), `run_context` (`run_id`, `timestamp`, `provider_id`, `consumer_id`), `model_provenance` (`model_id`, `model_version`, `model_hash`, `container_digest`), `hardware_attestation` (`hardware_id`, `tcb_measurement`, `enclave_platform`), `payload_metrics`, `sla_and_pricing` (`sla_id`, `price_index_ref`, `attestation_ref`), `security_signature` (`signer_key_id`, `signature`, `anchor_tx_id`).
- **Preserved Divergence (`SAR-UD-008`):**
  - `SRC-001` (pp. 10–12) defines `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`, specifies `tcb_measurement` matching `^0x[a-f0-9]{40,96}$`, requires `idu_gross_count`, `idu_net_count`, and `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`), and also defines `quality_score` (`[0.0, 1.0]`) as an optional property under `payload_metrics` (p. 11).
  - `SRC-002` (pp. 6–7) illustrates `"$schema": "https://sidpa.org/schemas/v1/idu-manifest.json"`, uses a 39-hex-char `tcb_measurement` example, and uses `idu_count`, `idu_type`, `quality_score`, `agent_loop_overhead_pct`, and `cache_hit_flag`.

### 3.3 Agent & Sub-Agent Governance Controls (`SRC-003` Sec. 02–04, pp. 1–2)
- **Regime A (Without MCP Tools):**
  - Per `SRC-003` p. 1, the Final Acceptance Interface ($V$) evaluates the final synthesized output payload (schema conformance, task specification, latency ceiling); failure across sub-agent hops sets $V = 0$ and mints zero `IDU_net`.
  - Per `SRC-003` p. 1, outbound prompts from the primary TEE to an external sub-agent model are specified to return a cryptographically signed sub-manifest verifying model parameters and token counts; un-attested external calls penalize or zero out $\Omega$.
- **Regime B (With MCP Tools):**
  - Per `SRC-003` p. 2, Acceptance Interface ($V$) additionally validates external state-mutation invariants (tickets, records, files, APIs) against partial writes or corrupted downstream state.
  - Per `SRC-003` p. 2, correlation chains are specified to bind `parent agent -> sub-agent -> MCP server` calls.
  - Per `SRC-003` p. 2, remote HTTP MCP servers sit behind policy gateways, whereas local `stdio` subprocess MCP servers executing outside a verified sandbox trigger $\Omega$ penalties.
  - Protocol-level telemetry captures `tools/call`, `resources/read`, tool name, resource URI, and policy verdict (`SRC-003` p. 2).

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-020`, `SAR-STD-021`, `SAR-STD-022` (`STD-32`) | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001`, `SRC-002`, `SRC-003`; `STD-32` alias per `SRC-004`) |
| `satisfies` | `SAR-REQ-013`, `SAR-REQ-014`, `SAR-REQ-015`, `SAR-REQ-020` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001..003)` |
| `realized_by` | `SAR-IMP-001` | [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | `Inferred` |
