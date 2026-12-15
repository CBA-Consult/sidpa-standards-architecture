# SAR-ADR-005: Agent, Sub-Agent & MCP Accounting Boundary (`STD-32`, `SAR-UD-013`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-005` |
| **Status** | `Proposed (Pending WG-2/WG-3 Technical Review & Standards Council Endorsement)` |
| **Version** | `0.2.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-2 (SSI)` & `WG-3 (IAF)` *(co-owners of `STD-32` per `SRC-004` Sec. 5, p. 7)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-001`, `SAR-SPEC-003`, `SAR-SPEC-005`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/SAR-ASR-001`, `06-implementation-architecture/SAR-IMP-001` |
| **Addresses** | `SAR-UD-013`, `SRC-003` Sec. 01–04 (pp. 1–2), `SRC-004` Sec. 5, 8 (pp. 7, 10) |
| **Interface Dependencies** | Consumes Manifest v1.0 `lineage` extension hook ([SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(3)); aligns waste & cost attribution with [SAR-ADR-004](./SAR-ADR-004.md); synthesized in [SAR-ASR-004](../05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md) |

> **Governance Guardrail:** This ADR records a **proposed architecture boundary** for `STD-32` (*Agent/MCP Profile*). Per `SRC-004` Sec. 8 (p. 10), `STD-32` is a **profile of the core IAF**, not a separate accounting system, and numerical canary thresholds (`< 0.01%`) from `SRC-003` remain candidate parameters requiring empirical validation. A complete lineage and valid signatures establish execution evidence—they do **not** independently establish output truth or business-outcome correctness (`IOA` remains excluded under `D6`). This ADR remains strictly **`Proposed`**.

---

## 1. Context

`SRC-003` introduces two multi-agent accounting regimes beyond single-model inference: **Regime A** (agent-to-sub-agent reasoning chains without MCP tools) and **Regime B** (tool-enabled orchestration with MCP `tools/call` and `resources/read` and external state mutations). `SRC-004` Sec. 8 (p. 10) directs that these controls be modelled as **`STD-32`**—a profile of the core IAF (`STD-30`/`STD-31`)—and `SAR-ADR-003` Sec. 2.4(3) reserves an explicit optional `lineage` property in Manifest v1.0. Revision `0.2.0-proposed` strengthens parent-child lineage graph invariants, marks confidence aggregation open for empirical pilot design, separates read-only from state-changing MCP operations with verifiable postconditions, and adds auditable cost-attribution controls.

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

### 2.2 Parent-Child Lineage Integrity & Open Confidence (`Omega`) Rules (`Regime A` & `Regime B`)
1. **Structural Lineage Graph Invariants (Mandatory for Admissibility):**
   - **Single-Root Invariant:** Every child sub-manifest and MCP event belongs to exactly one `root_run_id`.
   - **Acyclicity Invariant:** The parent-child execution graph (`parent_run_id -> sub_run_id`) must form a valid directed acyclic graph (DAG); self-references (`sub_run_id == parent_run_id`) and lineage cycles fail validation.
   - **Cryptographic Binding:** Every parent-child edge is cryptographically bound inside signed manifests (`parent` signs/commits to child `sub_manifest_hash` or shared `correlation_id` + `root_run_id` covered by `security_signature`).
   - **Deduplication Invariant:** Duplicate `sub_run_id` or `sub_manifest_hash` entries must never be counted twice in delivered tokens, waste, or external costs.
   - **Reconciliation Completeness:** Total `lineage` records under `root_run_id` must reconcile all billable and non-billable sub-agent/MCP execution activity before Ledger 2 close.
2. **Recursive Enclave Attestation & Open `Omega` Aggregation Questions (`[PROVISIONAL — PENDING WG-2 & WG-3]`):**
   - External sub-agent model calls return signed TEE sub-manifests (`sub_run_id`, `model_id`, `model_version`, `model_hash`, `raw_tokens_generated`, `effective_tokens_delivered`, `signer_key_id`, `sub_manifest_hash`, `attestation_status`) (`SRC-003` p. 1).
   - **Open Aggregation Rule (Deferred Until Pilot Data `D8`):** `WG-2` and `WG-3` must still specify without premature formula lock-in:
     1. How $\Omega$ is aggregated across multiple heterogeneous sub-agent calls and MCP servers;
     2. Whether one un-attested child zeroes the entire root execution (`Omega = 0`) or applies a bounded confidence haircut;
     3. How multi-level nested delegation (grandchild sub-agents) propagates trust;
     4. Whether confidence penalties are additive, multiplicative, or gate-based.

### 2.3 MCP Operations: Read-Only vs. State-Changing & Postcondition Evidence (`Regime B`, `SRC-003` p. 2)
Each `McpEventRecord` in `lineage.mcp_events` explicitly distinguishes operation class:
- **Common Protocol & Transport Fields:**
  - `event_id`, `parent_hop_index`, `mcp_method` (`tools/call` | `resources/read`), `tool_name` / `resource_uri`, `tool_schema_hash` (detects `listChanged` / tool poisoning).
  - `operation_class`: enum `["READ_ONLY", "STATE_CHANGING"]`.
  - `transport = "HTTP_GATEWAY"` (`gateway_id`, `remote_server_id`, `policy_verdict` = `ALLOW | DENY`) vs. `transport = "STDIO_SANDBOX"` (`sandbox_attestation_ref`, `sandbox_verified` boolean; un-sandboxed `stdio` triggers $\Omega$ review/penalty).
- **Class A — `READ_ONLY` Operations (`resources/read`, non-mutating queries):**
  - Captures protocol identity, response byte/token size (for verbose context attribution in $W$), and policy verdict; `state_invariant_verdict = "NOT_APPLICABLE"`.
- **Class B — `STATE_CHANGING` Operations (tickets, DB updates, file writes, API transactions):**
  - A tool receipt or transaction commit hash **does not by itself prove** that external state is valid or uncorrupted.
  - Requires **`postcondition_verification`**: a verifiable postcondition check or independent state-observation record (`expected_state_invariant`, `observed_state_evidence_ref`, `state_invariant_verdict` = `PASS | FAIL`).
  - **Rollback / Compensation Evidence:** Where rollback or compensation is claimed after a failed MCP retry, requires verifiable **`rollback_evidence_ref`** demonstrating that the external system state was actually restored (not merely that a rollback call was attempted) `[PROVISIONAL — PENDING WG-2 & WG-3]`.

### 2.4 Attribution of Retries, External Calls & Waste (`W`)
Aligned with [SAR-ADR-004](./SAR-ADR-004.md) Sec. 2.3 (`W` dimensions) so zero double-counting occurs:
1. **Regime A Retry Loops:** Attested sub-agent retry tokens and failed reasoning branches feed `w_loop_tokens` on the root manifest (`SAR-ADR-003` Sec. 2.3).
2. **Regime B MCP Waste:** Failed `tools/call` invocations, invalid-argument retries, and bloated tool-output turns forcing extra reasoning cycles attribute into `w_loop_tokens` and `w_context_tokens`, with per-tool / per-sub-agent attribution tags (`agent_id`, `tool_name`) inside `lineage` `[PROVISIONAL — PENDING WG-3]`.
3. **Canary Probe Boundary (`SRC-004` Sec. 8, p. 10):** Logprob/reasoning/latency drift (`< 0.01%`) and `listChanged` schema drift thresholds remain candidate empirical parameters feeding exception logs, not ratified norms.

### 2.5 External Execution Cost Attribution & Enterprise Reconciliation (`[PROVISIONAL — PENDING WG-3]`)
External vendor LLM API fees, external MCP API fees, and external sandbox compute (`SRC-003` pp. 1–2) feed **`External Execution Cost`** inside the Ledger 3 Intelligence Yield denominator ([SAR-ADR-004](./SAR-ADR-004.md) Sec. 2.5). Every attributed cost record MUST carry:
1. **`root_run_id`** (linking cost directly to the root execution graph);
2. **Provider & service identifier** (external LLM vendor, MCP service endpoint, or sandbox cluster);
3. **Invoice or metering evidence reference** (provider billing/usage ID);
4. **Reporting period & currency** (matching the Ledger 3 close period);
5. **Allocation method** (direct per-call metering vs. documented period allocation for shared sandboxes/subscriptions);
6. **Reconciliation against enterprise cost records** (verifying exclusion from `Allocated OpEx` and `SCIP Cost` per `SAR-ADR-004` Sec. 2.5 so the same API cost is never counted twice in the Yield denominator).

### 2.6 Relationship Between Execution Evidence and Ledger 2 Recognition
1. **Single Root Recognition Gate:** Only the root task (`root_run_id`) passing final Acceptance Interface ($V$) posts net billable IDUs to Ledger 2 (`SRC-003` p. 1). Under `Regime B`, $V = 1.0$ requires every `STATE_CHANGING` event to satisfy `state_invariant_verdict = PASS` (or verified state restoration via `rollback_evidence_ref`).
2. **Evidence Separation:** `sub_manifests` and `mcp_events` serve as auditable Ledger 2 waste/$\Omega$ evidence and Ledger 3 cost-attribution records; they do **not** mint independent IDUs and do **not** establish semantic truth or business-outcome correctness (`IOA` excluded under `D6`).

---

## 3. Alternatives Considered

- **Treat `STD-32` as a separate ledger or separate manifest format:** Rejected per `SRC-004` Sec. 8 (p. 10) and `SAR-ADR-003` Sec. 2.4(3).
- **Specify a fixed $\Omega$ aggregation formula before pilot testing:** Rejected because `SRC-001`–`003` do not supply empirical sub-agent penalty weights (`SRC-004` Sec. 8, p. 10).
- **Treat raw MCP tool HTTP `200`/receipts as sufficient state-mutation proof:** Rejected because partial writes or unverified rollbacks can corrupt downstream state despite a tool returning success.

---

## 4. Consequences & Interface Reconciliation Gate

- **Current Status:** Remains **`Proposed`** pending `WG-2`/`WG-3` review and Standards Council endorsement.
- **Interface Synchronization:** Reconciled across [SAR-ADR-003](./SAR-ADR-003.md), [SAR-ADR-004](./SAR-ADR-004.md), and [SAR-ASR-004](../05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md) before `SAR-STD-022 (STD-32)` or downstream specs advance to `Candidate Standard`.
