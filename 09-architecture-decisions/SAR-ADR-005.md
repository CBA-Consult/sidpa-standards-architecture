# SAR-ADR-005: Agent, Sub-Agent & MCP Accounting Boundary (`STD-32`, `SAR-UD-013`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-005` |
| **Status** | `Proposed (Pending WG-2/WG-3 Technical Review & Standards Council Endorsement)` |
| **Version** | `0.1.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-2 (SSI)` & `WG-3 (IAF)` *(co-owners of `STD-32` per `SRC-004` Sec. 5, p. 7)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-001`, `SAR-SPEC-003`, `SAR-SPEC-005`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/SAR-ASR-001`, `06-implementation-architecture/SAR-IMP-001` |
| **Addresses** | `SAR-UD-013`, `SRC-003` Sec. 01–04 (pp. 1–2), `SRC-004` Sec. 5, 8 (pp. 7, 10) |
| **Interface Dependencies** | Consumes Manifest v1.0 `lineage` extension hook ([SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(3)); aligns waste & yield denominator with [SAR-ADR-004](./SAR-ADR-004.md) |

> **Governance Guardrail:** This ADR records a **proposed architecture boundary** for `STD-32` (*Agent/MCP Profile*). Per `SRC-004` Sec. 8 (p. 10), `STD-32` is a **profile of the core IAF**, not a separate accounting system, and numerical canary thresholds (`< 0.01%`) from `SRC-003` remain candidate parameters requiring empirical validation. This ADR remains strictly **`Proposed`**, does **not** ratify `STD-32` or `SRC-003`, and keeps `IOA` excluded (`D6`).

---

## 1. Context

`SRC-003` introduces two multi-agent accounting regimes beyond single-model inference: **Regime A** (agent-to-sub-agent reasoning chains without MCP tools) and **Regime B** (tool-enabled orchestration with MCP `tools/call` and `resources/read` and external state mutations). `SRC-004` Sec. 8 (p. 10) directs that these controls be modelled as **`STD-32`**—a profile of the core IAF (`STD-30`/`STD-31`)—and `SAR-ADR-003` Sec. 2.4(3) reserves an explicit optional `lineage` property in Manifest v1.0 for this purpose without inventing a competing manifest format.

---

## 2. Proposed Decision (For `WG-2` / `WG-3` & Standards Council Review)

### 2.1 Consume `SAR-ADR-003` `lineage` Extension Hook (Minimal Envelope)
Single-model runs omit `lineage`. Multi-agent (`Regime A`) and MCP-enabled (`Regime B`) root manifests attach the `lineage` object reserved in `SAR-ADR-003` Sec. 2.4(3):

| Field | Type / Constraint | Purpose |
| :--- | :--- | :--- |
| `lineage_schema_version` | `string` (SemVer `^1\.0\.\d+$`, required when `lineage` is present) | Versions the `STD-32` lineage extension cleanly inside Manifest v1.0+. |
| `accounting_regime` | enum `["REGIME_A_NO_MCP", "REGIME_B_WITH_MCP"]` | Declares whether MCP tool/state-mutation invariants apply (`SRC-003` pp. 1–2). |
| `root_run_id` | UUID matching root `run_context.run_id` | Anchors all child hops and MCP invocations to one billable transaction root. |
| `parent_run_id` | UUID or `null` (`null` on root orchestrator) | Establishes parent-child directed execution graph. |
| `hop_index` | integer `>= 0` | Deterministic hop depth across internal/external delegation chains. |
| `correlation_id` | `string` | End-to-end trace ID binding `parent agent -> sub-agent -> MCP server` (`SRC-003` p. 2). |
| `sub_manifests` | array of `SubManifestRef` | References/hashes of nested sub-agent manifests (`Regime A` & `Regime B`). |
| `mcp_events` | array of `McpEventRecord` (`Regime B` only) | Protocol-level MCP tool/resource telemetry and state-mutation receipts. |

### 2.2 Parent-Child Lineage & Sub-Manifest Relationships (`Regime A` & `Regime B`)
1. **Recursive Enclave Attestation (`SRC-003` p. 1):** Every outbound prompt from the primary TEE to an external sub-agent model requests a signed TEE sub-manifest (`sub_run_id`, `model_id`, `model_version`, `model_hash`, `raw_tokens_generated`, `effective_tokens_delivered`, `signer_key_id`, `sub_manifest_hash`, `attestation_status`).
2. **Confidence Weight (`Omega`) Propagation:**
   - Valid, registered sub-manifests preserve parent $\Omega$ evaluation.
   - Any un-attested external sub-agent call (`attestation_status = UNATTESTED`) triggers an $\Omega$ penalty or zeroes $\Omega$ (`[PROVISIONAL — PENDING WG-2 & WG-3 PENALTY SCHEDULE]`).
   - All child sub-manifests remain bound to `root_run_id` and **cannot** mint independent Ledger 2 IDUs (Sec. 2.6).

### 2.3 MCP Tool Invocation & State-Mutation Evidence (`Regime B`, `SRC-003` p. 2)
Each `McpEventRecord` in `lineage.mcp_events` captures:
- **Protocol Identity:** `event_id`, `parent_hop_index`, `mcp_method` (`tools/call` | `resources/read`), `tool_name` or `resource_uri`, `tool_schema_hash` (detects `listChanged` / tool poisoning).
- **Transport & Trust Boundary:**
  - `transport = "HTTP_GATEWAY"`: `gateway_id`, `remote_server_id`, `policy_verdict` (`ALLOW | DENY`). Un-gated remote HTTP MCP calls trigger $\Omega$ penalties.
  - `transport = "STDIO_SANDBOX"`: `sandbox_attestation_ref`, `sandbox_verified` (`boolean`). Local `stdio` subprocesses executing outside a verified sandbox trigger $\Omega$ penalties (`SRC-003` p. 2).
- **State-Mutation Invariant Evidence:**
  - `mutates_external_state` (`boolean`), `state_invariant_verdict` (`PASS | FAIL | NOT_APPLICABLE`), and `state_mutation_receipt` (ticket/record/file/API commit hash or `compensation_rollback_ref` verifying failed MCP retries left no partial writes or corrupted downstream state).

### 2.4 Attribution of Retries, External Calls & Waste (`W`)
Aligned with [SAR-ADR-004](./SAR-ADR-004.md) Sec. 2.4 (`W` dimensions) so zero double-counting occurs:
1. **Regime A Retry Loops:** Attested sub-agent retry tokens and failed reasoning branches feed `w_loop_tokens` on the root manifest (`SAR-ADR-003` Sec. 2.3).
2. **Regime B MCP Waste:** Failed `tools/call` invocations, invalid-argument retries, and bloated tool-output turns forcing extra reasoning cycles attribute into `w_loop_tokens` (failed/retried tool turns) and `w_context_tokens` (verbose tool-output context expansion), with optional per-tool / per-sub-agent attribution tags (`agent_id`, `tool_name`) inside `lineage` `[PROVISIONAL — PENDING WG-3]`.
3. **Canary Probe Boundary (`SRC-004` Sec. 8, p. 10):** Telemetry checks (token logprob/reasoning/latency drift `< 0.01%` in Regime A; `listChanged` schema drift in Regime B) feed exception alerts and $\Omega$ audit reviews; numerical canary thresholds remain candidate parameters pending empirical pilot validation.

### 2.5 Cost Attribution Across Agent & Sub-Agent Execution
- External vendor LLM API fees, external MCP API fees, and sandbox compute incurred under `root_run_id` (`SRC-003` pp. 1–2) are aggregated into **`External Execution Cost`** inside the Ledger 3 Intelligence Yield denominator defined in [SAR-ADR-004](./SAR-ADR-004.md) Sec. 2.6:
  $$\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{Allocated OpEx} + \text{External Execution Cost}}$$
- Extra sub-agent hops and verbose tool turns increase `External Execution Cost` while `IDU_net Delivered` stays fixed, transparently depressing Yield without hiding delegation overhead.

### 2.6 Relationship Between Execution Evidence & Ledger 2 Recognition
1. **Single Root Recognition Gate:** Only the root task (`root_run_id`) passing the final Acceptance Interface ($V$) posts net billable IDUs to Ledger 2 (`SRC-003` p. 1).
   - Under `Regime A`, $V$ evaluates final output schema, task specification, and end-to-end latency ceiling across all sub-agent hops.
   - Under `Regime B`, $V$ additionally requires all `mutates_external_state = true` events to pass `state_invariant_verdict = PASS` (or verified rollback with clean downstream state).
   - If the final $V$ gate fails ($V = 0$), $\text{IDU}_{\text{net}} = 0$ across the entire delegation graph (zero billable IDUs minted), while attested compute/waste/external costs remain recorded for Ledger 2 waste write-off and Ledger 3 Yield accounting.
2. **Evidence Separation:** `sub_manifests` and `mcp_events` serve as auditable Ledger 2 waste/$\Omega$ evidence and Ledger 3 cost-attribution records; they do **not** bypass `IAF-101`/`IAF-102` gates and do **not** independently establish truth of external state claims.

---

## 3. Alternatives Considered

- **Treat `STD-32` as a standalone accounting ledger separate from IAF (`STD-30`/`STD-31`):** Rejected per `SRC-004` Sec. 8 (p. 10) because separate ledgers would fragment Enterprise ERP postings and allow operators to hide multi-agent/MCP overhead outside IAF reconciliation.
- **Invent a separate Agent/MCP manifest schema incompatible with `SAR-ADR-003`:** Rejected because `SAR-ADR-003` Sec. 2.4(3) explicitly reserves the versioned `lineage` property for `SAR-ADR-005` to consume.
- **Allow each sub-agent hop or MCP call to mint independent billable IDUs:** Rejected because failed downstream hops or corrupted state mutations would mint un-delivered intermediate output (`SRC-003` p. 1).

---

## 4. Consequences & Interface Reconciliation Gate

- **Current Status:** Remains **`Proposed`** pending `WG-2`/`WG-3` review and Standards Council endorsement.
- **Interface Synchronization:** Must be reconciled alongside [SAR-ADR-003](./SAR-ADR-003.md) (`lineage_schema_version` envelope) and [SAR-ADR-004](./SAR-ADR-004.md) (`W` conversion and `External Execution Cost` denominator) before `SAR-STD-022 (STD-32)`, `SAR-SPEC-001`, `SAR-SPEC-005`, or `SAR-IMP-001` advances to `Candidate Standard`.
