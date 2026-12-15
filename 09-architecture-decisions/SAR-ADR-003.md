# SAR-ADR-003: Manifest v1.0 Schema Reconciliation (`SAR-UD-008`, Board Decision `D4`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-003` |
| **Status** | `Proposed (Pending WG-2/WG-3 Review & Board Decision D4 Approval)` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-2 (SSI)` & `WG-3 (IAF)` *(Approval Authority: Standards Council → Board `D4`)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-001`, `SAR-SPEC-005`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/tests/SAR-TST-001` |
| **Addresses** | `SAR-UD-008`, `SRC-004` Sec. 15 `D4` (p. 17) & Sec. 16 Days 30–60 (p. 18) |

> **Governance Guardrail:** This ADR records a **proposed technical reconciliation** for `SAR-UD-008` and Board Decision `D4`. It does **not** ratify `STD-21` (`IAF-102`), does **not** resolve `D3` formula semantics (`SAR-ADR-004`) or `STD-32` MCP lineage (`SAR-ADR-005`), and keeps `IOA` excluded (`D6`).

---

## 1. Context

The Execution Manifest is the evidence interface connecting hardware execution (`IAF-101` / `SSI`), verification (`SAR-TST-001`), and three-ledger accounting (`IAF-102` / Ledgers 1–3). Currently, `SRC-001` Sec. 5.2 (pp. 10–12) and `SRC-002` Sec. 2.3 (pp. 6–7) conflict across schema URI, `tcb_measurement` hex length, and `payload_metrics` / `waste_metrics` structure (`SAR-UD-008`). In addition, `SRC-004` Sec. 6 (p. 8) and Sec. 15 `D4` (p. 17) identify replay protection, key-status/revocation checks, and timestamp/ordering semantics as required Manifest v1.0 completeness items.

---

## 2. Proposed Decision (For `WG-2` / `WG-3` & Board `D4` Approval)

### 2.1 Canonical Schema URI & JSON Schema Version
- **Adopt `SRC-001` Sec. 5.2 (p. 10):** JSON Schema Draft `2020-12` with canonical `$id`:
  `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`
- **Retire Variant URI:** Treat `https://sidpa.org/schemas/v1/idu-manifest.json` (`SRC-002` p. 6) as an early draft alias, non-conformant for Manifest v1.0 validation.

### 2.2 `tcb_measurement` Format
- **Adopt `SRC-001` Sec. 5.2 (p. 11):** Enforce pattern `^0x[a-f0-9]{40,96}$` (40 to 96 lowercase hex characters after `0x`).
- **Classify `SRC-002` p. 6 Example:** Treat `"0x1abc2345de6789f0123456789abcdef012345678"` (39 hex chars) as a sample typo in the blueprint document; do not relax the minimum 40-hex-character constraint.

### 2.3 Unified `payload_metrics` & `waste_metrics` Structure
Preserve additive auditability required by Ledger 2 (`SRC-004` Sec. 7.2, p. 9) while accommodating useful descriptive metadata from `SRC-002`:

1. **`payload_metrics` Required Properties (`SRC-001` p. 11):**
   `input_hash`, `output_hash`, `idu_gross_count`, `idu_net_count`, `waste_metrics`.
2. **`payload_metrics` Optional / Metadata Properties:**
   - `quality_score` (`number`, `[0.0, 1.0]`, already defined as optional in `SRC-001` p. 11 and illustrated in `SRC-002` p. 6; semantic linkage to $V$/$U$ deferred to `SAR-ADR-004`).
   - `idu_type` (`string`, e.g., `"verified_structured_reasoning"`, adopted as optional descriptive metadata from `SRC-002` p. 6).
   - Deprecate standalone `idu_count` (`SRC-002` p. 6) in favor of explicit `idu_gross_count` and `idu_net_count` so waste deductions are never hidden.
3. **`waste_metrics` Required Properties (`SRC-001` p. 12):**
   `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`).
4. **`waste_metrics` Optional Derived Properties (`SRC-002` p. 7):**
   - `cache_hit_flag` (`boolean`) and `agent_loop_overhead_pct` (`number`, `[0.0, 100.0]`) may be included as optional fields, provided `waste_breakdown` remains mandatory whenever `waste_metrics` is validated.

### 2.4 Completeness Items Required Before `Candidate Standard` (`SRC-004` `D4`, p. 17)
Before Manifest v1.0 (`SAR-SPEC-005` / `STD-21`) advances from `Draft` to `Candidate Standard`, `WG-2` and `WG-3` should specify in schema v1.0.x / `1.1`:
1. **Replay Protection & Ordering (`SRC-004` Sec. 6, p. 8):** Add a required unique `nonce` (or `run_id` uniqueness + monotonic sequence) and clock-skew / late-telemetry acceptance window under `run_context`.
2. **Key Lifecycle & Hardware Scope:** Define key-status verification (`registered`, `active`, `revoked`) at `timestamp` against the enclave public-key registry and resolve `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` vs. `H100`).
3. **Reserved Extension Hooks for `STD-32` (`SAR-ADR-005`):** Reserve optional `lineage` (`parent_run_id`, `sub_manifests[]`, `mcp_events[]`) so `SRC-003` multi-agent / MCP telemetry attaches cleanly without breaking v1.0 single-run manifests.

---

## 3. Alternatives Considered

- **Adopt `SRC-002` (`idu-manifest.json` / `idu_count`) as canonical:** Rejected because omitting `idu_gross_count`, `idu_net_count`, and `waste_breakdown` breaks Ledger 2 additive auditability (`SRC-001` p. 9, `SRC-004` Sec. 7.2) and relaxing `tcb_measurement` to 39 hex chars weakens digest validation.
- **Maintain two incompatible schemas indefinitely:** Rejected because cross-provider interoperability (`SRC-001` Sec. 6.1) and deterministic `SAR-TST-001` verification require one canonical Manifest v1.0 schema.

---

## 4. Consequences & Next Dependencies

- **If Approved (`D4`):** Update `SAR-SPEC-001`, `SAR-SPEC-005` (`IAF-102`), and `SAR-TST-001` to prune `[PROVISIONAL — PENDING SAR-UD-008]` branches, publish deterministic JSON Schema `draft/2020-12` test vectors, and mark `SAR-UD-008` `Resolved`.
- **Downstream Dependency:** Enables `SAR-ADR-004` (`IPC`/`IDU`/`W` definitions, `D3`) and `SAR-ADR-005` (Agent/Sub-Agent/MCP `STD-32` lineage extensions) to reference one stable manifest interface.
