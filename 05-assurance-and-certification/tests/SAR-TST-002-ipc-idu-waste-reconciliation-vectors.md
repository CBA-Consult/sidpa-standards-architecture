# SAR-TST-002: Conformance Test Vectors for IPC, IDU, Waste Isolation & Circuit-Breakers

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-TST-002` |
| **Object Type** | `Test Case / Conformance Test Vector` |
| **Classification** | `Proposed` (`Draft` — Provisional Pending `SAR-UD-010`, `SAR-UD-014`) |
| **Target Standard(s)** | `SAR-STD-010` (`STD-10`), `SAR-STD-030` (`STD-30`), `SAR-STD-031` (`STD-31`) |
| **Target Specification(s)** | [SAR-SPEC-002](../../03-technical-specifications/SAR-SPEC-002-ipc-specification-v1.md), [SAR-SPEC-003](../../03-technical-specifications/SAR-SPEC-003-idu-specification-v1.md) |
| **Source Provenance** | `SRC-001` Sec. 5.1, 5.4 (pp. 8–9, 14), Sec. 6.1 (p. 15); `SRC-002` Sec. 3.2–3.4, 4.3 (pp. 8–11, 13–14); `SRC-003` Sec. 02 (p. 1) |
| **Version** | `0.1.2` |
| **Owner / Working Group** | `Certification Division`, `WG-1 (SCIP)`, & `WG-3 (IAF)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../../09-architecture-decisions/SAR-ADR-002.md) |

---

## 1. Verification Scope & Provisional Dependencies

- **Scope:** Provides deterministic reference test vectors for `IPC`/`TIPC` calculation, `IDU_gross`/`IDU_net` outcome gates, and `Agent Loop Overflow` (`W > 15.00%`) circuit-breakers.
- **Test Design vs. Execution Separation:** `SAR-TST-002` defines **test design and expected vectors only**; observed run results and evidence hashes belong in `SAR-TER-*` records ([TEST_EXECUTION_RECORD_TEMPLATE.md](../../10-templates/TEST_EXECUTION_RECORD_TEMPLATE.md)), and conformance evaluations belong in `SAR-ASR-*` assessments.
- **Cross-Provider Interoperability Scope (`SRC-001` Sec. 6.1, p. 15):** Independent ledger/daemon implementations across $\ge 2$ environments must compute identical net IDUs and trigger identical circuit-breakers on the same manifest inputs.
- **Provisional Dependencies:**
  - `[PROVISIONAL — PENDING SAR-UD-014 / D3]`: `V` binary vs. scalar, `W` token-to-IDU dimensional conversion.
  - `[PROVISIONAL — PENDING SAR-UD-010]`: Worked example gross/waste reconciliation (`308,642` / `58,642` in `SRC-001` vs. `38,000` in `SRC-002`).

### Provisional Threshold Governance (Not De Facto Standards)

> **Guardrail:** Inclusion of the thresholds below in test vectors does **not** establish technical justification or formal approval; every threshold remains provisional until approved by the designated authority.

| Threshold / Rule in Vector | Source | Source Rationale | Decision Dependency | Approval Authority |
| :--- | :--- | :--- | :--- | :--- |
| `V = 0 -> IDU_net = 0` (`SAR-TST-002-01`) | `SRC-002` Sec. 3.3 (p. 10), `SRC-003` Sec. 02 (p. 1) | Prevents minting billable IDUs across failed multi-hop reasoning chains. | `SAR-UD-014`, `D3` (binary vs. scalar `V`) | `WG-3 (IAF)` → Standards Council → Board (`D3`) |
| `W > 15.00%` `Agent Loop Overflow` (`SAR-TST-002-02`) | `SRC-002` Sec. 4.3 (p. 13) | Blueprint circuit-breaker halting runaway non-converging loops and expensing tokens as loss. | `SAR-UD-014` (dimensional alignment), `SRC-004` Sec. 8 empirical validation | `WG-3 (IAF)` → Standards Council → Board |
| `250,000` net IDU reconciliation (`SAR-TST-002-03`) | `SRC-001` Sec. 5.4 (p. 14) vs. `SRC-002` Sec. 3.4, 5.2 (pp. 11, 14) | Worked numerical example illustrating yield `1.25 IDUs/$` (`$0.00080/IDU`). | `SAR-UD-010` (`58,642` vs. `38,000` / `$38,000` `SIA-J03`) | `WG-3 (IAF)` → Standards Council → Board (`D2`, `D3`) |

---

## 2. Test Cases & Deterministic Test Vectors

### `SAR-TST-002-01`: Multi-Hop Acceptance Gate Failure (`V = 0 -> IDU_net = 0`)

- **Verifies:** `SAR-REQ-015`, `SAR-REQ-016`, `SAR-SPEC-003` (`SRC-003` p. 1)
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-002-01",
  "sub_agent_hops": 10,
  "external_model_calls": 5,
  "final_output_schema_valid": false,
  "verified_outcome_V": 0.0,
  "confidence_weight_omega": 1.0,
  "utility_multiplier_U": 1.5,
  "waste_W": 0.0
}
```
- **Expected Deterministic Output / State Transition:**
  - `idu_gross = 0.0`
  - `idu_net = 0.0`
  - `billable_idus_minted = 0` (`SRC-003` p. 1: zero billable `IDU_net` minted when final `V` gate fails).
- **Required Evidence Artefact & Acceptance Criteria:** Ledger 2 reconciliation record confirming `0` billable IDUs and recording failed-hop compute tokens in waste/cost denominator.
- **Pass / Fail Rule:** Pass iff `idu_net == 0.0` and `billable_idus_minted == 0`.

---

### `SAR-TST-002-02`: `Agent Loop Overflow` Circuit-Breaker (`W > 15.00%` of Gross Payload)

- **Verifies:** `SAR-REQ-019`, `SAR-SPEC-003` Sec. 3.3, `SAR-ASR-001` Sec. 3.3 (`SRC-002` p. 13)
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-002-02",
  "provisional_note": "Assumes W and gross_payload are in aligned units [PROVISIONAL — PENDING SAR-UD-014]",
  "gross_payload_units": 1000.0,
  "unconverged_loop_waste_W": 190.0,
  "waste_ratio_pct": 19.0
}
```
- **Expected Deterministic Output / State Transition:**
  - `circuit_breaker_triggered = true` (`19.0% > 15.00%` threshold)
  - `supervisor_daemon_signal = "TERMINATE_EXECUTION"`
  - `unconverged_loop_deduction_pct = 100.0` (`SRC-002` p. 13)
  - `accounting_treatment = "OPERATIONAL_LOSS_EXPENSE"`
- **Required Evidence Artefact & Acceptance Criteria:** Supervisor termination event log plus Ledger 2 deduction entry removing 100% of unconverged loop units from billable IDU count.
- **Pass / Fail Rule:** Pass iff `circuit_breaker_triggered == true` and `supervisor_daemon_signal == "TERMINATE_EXECUTION"`.

---

### `SAR-TST-002-03`: Period-End Reconciliation Example (`[PROVISIONAL — PENDING SAR-UD-010]`)

- **Verifies:** `SAR-REQ-017`, `SAR-REQ-018`, `SAR-EVM-001` Sec. 3.4
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-002-03",
  "provisional_status": "PENDING SAR-UD-010",
  "reserved_niu_hours": 1000.0,
  "total_input_cost_usd": 200000.0,
  "branch_a_src001_gross_idus": 308642.0,
  "branch_a_src001_waste_idus": 58642.0,
  "branch_b_src002_gross_idus": 288000.0,
  "branch_b_src002_waste_idus": 38000.0,
  "expected_net_idus_delivered": 250000.0
}
```
- **Expected Deterministic Output (`Provisional`):**
  - Branch A (`SRC-001` p. 14): `308,642 - 58,642 = 250,000` net IDUs.
  - Branch B (`SRC-002` pp. 11, 14): `288,000 - 38,000 = 250,000` net IDUs (`288,000` is the implied gross IDU volume corresponding to `250,000` net + `38,000` waste in `SRC-002` Sec. 3.4).
  - Both source branches yield `unit_cost_usd_per_idu = 0.00080` and `intelligence_yield = 1.25 net IDUs / $1.00`.
  - `[PROVISIONAL — PENDING SAR-UD-010]`: Cannot pass final automated reconciliation until `SRC-001` (`308,642 - 58,642`) vs. `SRC-002` (`288,000 - 38,000` / `$38,000` `SIA-J03`) is formally reconciled by `WG-3`.

---

## 3. Cross-Provider Interoperability Matrix (`SRC-001` Sec. 6.1)

| Test Case ID | Implementation Environment A | Implementation Environment B | Reproducibility Tolerance | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| `SAR-TST-002-01` | `Pending (Ledger Engine A)` | `Pending (Ledger Engine B)` | `Exact IDU_net == 0.0` | `Not Executed (Draft)` |
| `SAR-TST-002-02` | `Pending (Daemon A)` | `Pending (Daemon B)` | `Exact circuit-breaker trigger` | `Not Executed (Draft)` |
| `SAR-TST-002-03` | `Pending (Ledger Engine A)` | `Pending (Ledger Engine B)` | `Blocked by SAR-UD-010` | `Not Executed (Provisional)` |

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `verifies` | `SAR-SPEC-002`, `SAR-SPEC-003`, `SAR-EVM-001`, `SAR-ASR-001` | [SAR-SPEC-002](../../03-technical-specifications/SAR-SPEC-002-ipc-specification-v1.md), [SAR-SPEC-003](../../03-technical-specifications/SAR-SPEC-003-idu-specification-v1.md), [SAR-EVM-001](../../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), [SAR-ASR-001](../SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `Inferred (Phase 3 verification mapping grounded in SRC-001..003)` |
| `verifies` | `SAR-REQ-011`, `SAR-REQ-015`, `SAR-REQ-016`, `SAR-REQ-017`, `SAR-REQ-018`, `SAR-REQ-019` | [TRACEABILITY_MODEL.md](../../08-traceability/TRACEABILITY_MODEL.md) | `Inferred` |
