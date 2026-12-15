# SAR-ASR-004: Phase 3.3 Interface-Consistency Review (`SAR-ADR-003`, `SAR-ADR-004`, `SAR-ADR-005`)

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-ASR-004` |
| **Object Type** | `Assurance / Certification Object` (Phase 3.3 Interface-Consistency Review) |
| **Classification** | `Proposed` (Cross-ADR Consistency Assessment — Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` |
| **Scope Reviewed** | [SAR-ADR-003](../09-architecture-decisions/SAR-ADR-003.md) (`0.3.0-proposed`), [SAR-ADR-004](../09-architecture-decisions/SAR-ADR-004.md) (`0.2.0-proposed`), [SAR-ADR-005](../09-architecture-decisions/SAR-ADR-005.md) (`0.2.0-proposed`) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `Architecture Authority`, `WG-1`, `WG-2`, `WG-3`, & `Certification Division` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Governance Guardrail:** This review synthesizes interface consistency across the three `Proposed` Phase 3 contracts (`SAR-ADR-003`, `SAR-ADR-004`, `SAR-ADR-005`). It introduces **no new normative baseline obligations**, keeps `SAR-ADR-003`–`005` in **`Proposed`** status, keeps `SAR-SPEC-001`–`005` in `Draft`, keeps `SAR-TST-002-03` **blocked**, preserves `IOA` exclusion (`D6`), and leaves test vectors unmodified until semantics are formally agreed.

---

## 1. Consolidated Cross-ADR Interface Matrix (`ADR-003` ↔ `ADR-004` ↔ `ADR-005`)

| Interface Domain | `SAR-ADR-003` (Evidence Contract) | `SAR-ADR-004` (Accounting Contract) | `SAR-ADR-005` (Execution Attribution Contract) | Interface Alignment & Open Sync Items |
| :--- | :--- | :--- | :--- | :--- |
| **Identity & Replay** | Canonical `$id` (`idu-attestation-manifest.json`), unique `run_id` per `(provider_id, accounting_scope)`, unique `nonce` per `(signer_key_id, key_epoch)`, `seq_no` ordering, `timestamp` skew & late-arrival queue. | Requires closed reporting-period boundaries and period-end reconciliation consistency. | Binds all child hops (`sub_manifests`) and `mcp_events` to root `run_context.run_id` via `root_run_id`, `parent_run_id`, `hop_index`, `correlation_id`. | **Aligned**; `WG-2` must finalize `seq_no` epoch continuity/reset and late-arrival restatement handling. |
| **Hardware Trust (`SSI` / `IAF-101`)** | `measurement_profile_id` + `tcb_hash_alg`, `revoked_effective_at`, `SAR-UD-020`. | Separates `CF` (runtime statistical confidence) from `SSI Adjustment` (TEE cryptographic admissibility) so trust is not double-counted. | Extends $\Omega$ evaluation to external sub-agent `sub_manifests` and `HTTP_GATEWAY` / `STDIO_SANDBOX` checks; leaves $\Omega$ aggregation formula open for pilot data. | **Open Sync:** TDX multi-measurement JSON representation (`MRTD`/`RTMR`), NVIDIA CC SKU profile, and $\Omega$ aggregation across sub-agents. |
| **Outcome & Acceptance (`V`)** | `payload_metrics` carries `input_hash`, `output_hash`, optional `quality_score`. | Proposes binary `V` (`{0, 1}`) bound to a versioned **`acceptance_profile_id`** (`REQUIRED` vs. `OPTIONAL`/`NOT_APPLICABLE` rules for `quality_score`); separates `quality_score` from complexity scalar `U`. | Root `V` gate requires `STATE_CHANGING` MCP events to satisfy `postcondition_verification` (`PASS`) or verified `rollback_evidence_ref`; child hops cannot mint IDUs. | **Sync Required:** Add `acceptance_profile_id` placement explicitly to Manifest v1.0 (`sla_and_pricing` or `payload_metrics`) when `ADR-003`/`004` converge. |
| **Waste (`W`)** | `waste_metrics` requires `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`); optional `cache_hit_flag`, `agent_loop_overhead_pct`. | Distinguishes token-denominated $W_{\text{tokens}}$ from IDU deduction $W_{\text{IDU}} = \text{convert}_{\text{tok}\to\text{IDU}}(\dots)$ with calibration window and anti-double-deduction rules. | Maps Regime A retries and Regime B failed tool calls / verbose tool outputs into root `w_loop_tokens` / `w_context_tokens` with per-agent/tool attribution tags. | **Sync Required:** `WG-3` must calibrate $\text{convert}_{\text{tok}\to\text{IDU}}$ and verify per-tool sub-tags inside `lineage` reconcile identically to `waste_breakdown`. |
| **Cost & Intelligence Yield** | `sla_and_pricing` carries `sla_id`, `price_index_ref`, `attestation_ref`. | Defines 5 mutually exclusive denominator categories (`SCIP Cost`, `Energy`, `Depreciation`, `Allocated OpEx`, `External Execution Cost`). | Supplies 6-field `External Execution Cost` attribution (`root_run_id`, provider/service ID, invoice/metering ref, period/currency, allocation method, GL/OpEx reconciliation). | **Aligned**; GAAP/IFRS non-recognition disclaimer preserved (`SRC-004` Sec. 7.1). |
| **Lineage Extension** | `additionalProperties: false` on root; reserves explicit optional `lineage` object with `lineage_schema_version`. | Consumes root recognition only (no child IDU double-counting). | Defines `lineage` envelope (`lineage_schema_version`, `accounting_regime`, DAG invariants, `sub_manifests`, `mcp_events`). | **Sync Required:** Finalize minimal `lineage_schema_version` regex & envelope fields in Manifest v1.0 schema. |

---

## 2. Common Working Definitions (Cross-Contract Vocabulary)

These harmonized working definitions reconcile `SAR-ADR-003`, `SAR-ADR-004`, and `SAR-ADR-005` (`Proposed` — pending `WG-1`/`WG-2`/`WG-3` and Board sign-off):

1. **Execution (`root_run_id` vs. Child Hop):** An atomic attested inference transaction (`Single Run`) or a bounded multi-agent / MCP-tool DAG rooted at `root_run_id`. Cryptographic signatures prove key provenance and payload commitment since signing—not factual truth or business-outcome correctness (`IOA` excluded).
2. **Lineage (`lineage`):** A cryptographically bound, acyclic parent-child graph anchored to exactly one `root_run_id` (`single-root`, `acyclic`, `deduplicated`, `reconciliation-complete`), recording nested sub-manifests (`Regime A`/`B`) and MCP protocol/state events (`Regime B`).
3. **Waste (`W`):** Non-productive compute and token consumption (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`, plus attributed agent retries and failed/verbose MCP tool turns) isolated as $W_{\text{tokens}}$ in Manifest evidence and converted via a calibrated, non-double-deducted function $\text{convert}_{\text{tok}\to\text{IDU}}$ into $W_{\text{IDU}}$ deductions on Ledger 2.
4. **Cost Attribution:** Assignment of period costs across five mutually exclusive Intelligence Yield denominator categories (`SCIP Cost`, `Energy`, `Depreciation`, `Allocated OpEx`, `External Execution Cost`), where third-party LLM/MCP/sandbox API expenses link to `root_run_id` via metered/invoiced evidence and are verified excluded from `Allocated OpEx` and `SCIP Cost`.

---

## 3. Manifest v1.0 Field Classification (Proposed Interface Inventory)

| Section | Field(s) | Classification | Origin ADR | Open Dependency |
| :--- | :--- | :--- | :--- | :--- |
| **`meta`** | `spec_version`, `authority` | **Required (v1.0)** | `SRC-001` / `ADR-003` | — |
| **`run_context`** | `run_id`, `timestamp`, `provider_id`, `consumer_id` | **Required (v1.0)** | `SRC-001` / `ADR-003` | — |
| **`run_context`** | `nonce`, `seq_no`, `key_epoch`, `accounting_scope` | **Required (v1.0.x / Pre-Candidate)** | `ADR-003` Sec. 2.4 | `WG-2` skew window & epoch reset rule |
| **`model_provenance`** | `model_id`, `model_version`, `model_hash`, `container_digest` | **Required (v1.0)** | `SRC-001` / `ADR-003` | — |
| **`hardware_attestation`** | `hardware_id`, `enclave_platform`, `tcb_measurement` | **Required (v1.0)** | `SRC-001` / `ADR-003` | — |
| **`hardware_attestation`** | `measurement_profile_id`, `tcb_hash_alg`, structured TDX `MRTD`/`RTMR` object | **Required (Pre-Candidate)** | `ADR-003` Sec. 2.2 | `WG-2` platform profiles & `SAR-UD-020` |
| **`payload_metrics`** | `input_hash`, `output_hash`, `idu_gross_count`, `idu_net_count`, `waste_metrics` | **Required (v1.0)** | `SRC-001` / `ADR-003` | `ADR-004` conversion invariant |
| **`payload_metrics`** | `quality_score`, `idu_type` | **Optional (`Conditional` on profile)** | `ADR-003` / `ADR-004` | `SAR-UD-014` |
| **`payload_metrics` / `sla_and_pricing`** | `acceptance_profile_id` | **Proposed Required (`Pre-Candidate`)** | `ADR-004` Sec. 2.2 | Final field placement (`ADR-003` + `004` sync) |
| **`waste_metrics`** | `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`) | **Required (v1.0)** | `SRC-001` / `ADR-003` | `ADR-004` `W_tokens -> W_IDU` |
| **`waste_metrics`** | `cache_hit_flag`, `agent_loop_overhead_pct` | **Optional (Derived metadata)** | `SRC-002` / `ADR-003` | — |
| **`sla_and_pricing`** | `sla_id`, `price_index_ref`, `attestation_ref` | **Required (v1.0)** | `SRC-001` / `ADR-003` | `SCIP`/`SII` oracle specs (`SAR-UD-012`) |
| **`security_signature`** | `signer_key_id`, `signature`, `anchor_tx_id` | **Required (v1.0)** | `SRC-001` / `ADR-003` | `revoked_effective_at` registry rule |
| **`lineage`** | `lineage_schema_version`, `accounting_regime`, `root_run_id`, `parent_run_id`, `hop_index`, `correlation_id`, `sub_manifests`, `mcp_events` | **Conditional (`Required` for `Regime A/B`; omitted for single-run)** | `ADR-003` / `ADR-005` | `WG-2` + `WG-3` schema envelope & `Omega` aggregation |

---

## 4. Mathematical Consistency Review (`IPC`, `TIPC`, `IDU`, `W`, `Yield`)

| Formula / Relationship | Consistency Check Result | Remaining Unresolved Dependencies |
| :--- | :--- | :--- |
| $\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$ (`NIU-hours`) | **Structurally consistent** once `IPC` is disambiguated from `IPC_hw` (`SAR-UD-011`) and `CF` is scoped to runtime statistical confidence. | `SRC-001` vs. `SRC-002` definitions of `RC` and `CF` (`WG-1` canonical method open). |
| $\text{TIPC} = \text{IPC} \times \text{SSI Adjustment}$ | **Consistent & non-overlapping** when hardware TEE trust acts solely through `SSI Adjustment` $\in [0.0, 1.0]$. | Intermediate `SSI Adjustment` values in `(0, 1)` unspecified (`SAR-UD-009`). |
| $\text{IDU}_{\text{gross}} = V \times \Omega \times U$ | **Consistent under Option A** (binary `V` fed by `acceptance_profile_id` + `quality_score`; `U` complexity-only). Prevents double weighting `quality_score`. | Board `D3` choice between binary vs. scalar `V` (`SAR-UD-014`); `Omega` multi-agent aggregation (`ADR-005`). |
| $\text{IDU}_{\text{net}} = \max(0,\, \text{IDU}_{\text{gross}} - W_{\text{IDU}})$ | **Dimensionally sound only with explicit $\text{convert}_{\text{tok}\to\text{IDU}}$**; raw $W_{\text{tokens}}$ cannot be subtracted directly from IDUs. | `WG-3` conversion calibration, `effective_tokens_delivered` guard, and reconciliation of `SAR-UD-010` (`58,642` vs. `38,000`) & `SAR-UD-021` (`1,000x` unit-cost discrepancy). **`SAR-TST-002-03` remains blocked.** |
| $\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP} + \text{Energy} + \text{Depr} + \text{OpEx} + \text{ExtExec}}$ | **Consistent & mutually exclusive** when `External Execution Cost` is explicitly reconciled against `Allocated OpEx` and `SCIP Cost`. | Period-close GL mapping rules (`WG-3`); GAAP/IFRS non-recognition warning preserved (`SRC-004` Sec. 7.1). |

---

## 5. Proposed Future Architectural Extension: Common Accounting Event Model (`Not Added to Baseline`)

> **Evaluation Proposal Only (`Not in Baseline`):** Consistent with Phase 3.3 guidance, the event taxonomy below is documented here for evaluation ahead of `Candidate Standard` work and is **not** added to `METAMODEL.md` or `SAR-ADR-006` without an explicit governance decision.

Defining a canonical **Intelligence Execution Event** as the shared unit linking Manifest v1.0, agent lineage, waste deductions, cost attribution, `SAR-TST`/`SAR-TER` verification, and ERP close would unify the ecosystem across eight event categories:

| Event Category | Example | Primary Ledger / Verification Consequence |
| :--- | :--- | :--- |
| **Capacity event** | `IPC` / `TIPC` capacity reservation | Ledger 1 (`NIU-hours`) |
| **Execution event** | Primary model execution or sub-agent invocation (`sub_manifests`) | Evidence & `External Execution Cost` attribution |
| **Tool event** | MCP `tools/call` or `resources/read` | Execution evidence, policy verdict & possible tool cost |
| **State event** | External state mutation (`STATE_CHANGING` + postcondition / rollback evidence) | Acceptance (`V`) & integrity evidence (`Regime B`) |
| **Waste event** | Agent loop retries, context padding/recomputation, failed speculation, bloated MCP turns | Ledger 2 deduction ($W_{\text{tokens}} \to W_{\text{IDU}}$) |
| **Delivery event** | Accepted root-task output (`root_run_id`, $V = 1.0$) | Ledger 2 net IDU recognition |
| **Cost event** | `SCIP`, energy, depreciation, allocated OpEx, external API/sandbox cost | Ledger 3 Intelligence Yield denominator |
| **Reconciliation event** | Period close, restatement, and audit sign-off | Three-ledger reconciliation & ERP export |

---

## 6. Readiness Disposition & Test-Vector Freeze Rule

- **ADRs (`SAR-ADR-003`, `004`, `005`):** Retain **`Proposed`** pending `WG-1`/`WG-2`/`WG-3` technical resolution, Standards Council endorsement, and Board `D3`/`D4` approvals.
- **Specifications (`SAR-SPEC-001`–`005`):** Retain **`Draft` / `Source-Extracted`**; do not promote until `[PROVISIONAL]` interface sync items in Section 1–4 are closed.
- **Test Vectors (`SAR-TST-001`, `SAR-TST-002`):** **Do not update test vectors prematurely** while accounting and manifest semantics remain `Proposed`; keep `SAR-TST-002-03` explicitly **blocked** (`SAR-UD-010`, `SAR-UD-021`).
- **Exclusions Preserved:** `IOA` (`SAR-STD-080`) remains excluded (`D6`); document-generation automation remains deferred (`SAR-ADR-001`).
