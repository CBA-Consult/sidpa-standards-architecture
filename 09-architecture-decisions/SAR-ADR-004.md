# SAR-ADR-004: IPC, IDU, Validity, Waste Units, and Accounting Semantics (`SAR-UD-010`, `011`, `012`, `014`, `021`, Board Decision `D3`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-004` |
| **Status** | `Proposed (Pending WG-1/WG-3 Technical Review, Mathematical Audit & Board Decision D3 Approval)` |
| **Version** | `0.2.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-1 (SCIP)` & `WG-3 (IAF)` *(Approval Authority: Standards Council → Board `D3`)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-002`, `SAR-SPEC-003`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/tests/SAR-TST-002` |
| **Addresses** | `SAR-UD-010`, `SAR-UD-011`, `SAR-UD-012`, `SAR-UD-014`, `SAR-UD-021`, `SRC-004` Sec. 7 & 15 `D3` (pp. 9, 17) |
| **Interface Dependencies** | Consumes Manifest v1.0 `payload_metrics` / `waste_metrics` ([SAR-ADR-003](./SAR-ADR-003.md)); aligns waste & cost denominator with [SAR-ADR-005](./SAR-ADR-005.md); synthesized in [SAR-ASR-004](../05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md) |

> **Governance Guardrail:** This ADR records a **proposed semantic and mathematical reconciliation** for Workstream A (`D3`). It remains strictly **`Proposed`** until `WG-1`/`WG-3` complete dimensional analysis and independent mathematical/accounting review (`SRC-004` Sec. 15 `D3`, p. 17) and the Board resolves `D3`. It does **not** ratify `STD-10`, `STD-30`, or `STD-31`, does **not** establish US GAAP or IFRS accounting recognition (`SRC-004` Sec. 7.1, p. 9), and keeps `SAR-TST-002-03` **blocked** until `SAR-UD-010` and `SAR-UD-021` are resolved.

---

## 1. Context

Phase 1–2 analysis and `SRC-004` Sec. 7 (p. 9) identified unresolved terminology collisions, undefined parameter linkages, dimensional mismatches between token-based waste and IDU-based net delivery, and a factor-of-1,000 unit/decimal inconsistency across the worked examples in `SRC-001` and `SRC-002`. Revision `0.2.0-proposed` incorporates follow-up review clarifications on `acceptance_profile_id` governance, `quality_score` absence handling, `W_tokens -> W_IDU` calibration rules, `CF` vs. `SSI Adjustment` measurement boundaries, `RC`/`CF` source divergences, and mutually exclusive yield cost categorization.

---

## 2. Proposed Semantic & Mathematical Reconciliation (For `WG-1`/`WG-3` & Board `D3`)

### 2.1 `IPC` Terminology, Measurement Boundaries & Source Alternatives (`SAR-UD-011`, `SAR-UD-012`)
1. **Symbol Disambiguation (`SAR-UD-011`):**
   - **`IPC`** is reserved exclusively for **Intelligence Production Capacity** (Ledger 1 rated cognitive capacity, measured in **`NIU-hours`** per `SRC-001` p. 8 & `SRC-002` p. 8).
   - **`IPC_hw`** (or explicit phrase *Instruction-Per-Cycle normalization*) designates hardware silicon instruction throughput referenced in `SRC-001` Sec. 3.2 (p. 5), preventing symbol collision in `WG-1` specs.
2. **Source Definition Divergences for `RC` and `CF` (`[PROVISIONAL — PENDING WG-1]`):**
   - **`RC` (Reasoning Capacity):** `SRC-001` p. 8 defines `RC` as *"Normalized instruction-per-cycle compute throughput capability"*, whereas `SRC-002` p. 9 defines `RC` as *"raw floating-point operations and token generation potential per unit of time, normalized for model parameter scale."* Both alternatives are preserved; `WG-1` must define one canonical measurement method and reference workload corpus in `SAR-SPEC-002` (`STD-10`).
   - **`CF` (Confidence Factor):** `SRC-001` p. 9 defines `CF` as *"Cryptographic hardware enclave attestation integrity score"*, whereas `SRC-002` p. 9 defines `CF` as *"Statistical confidence bound of the execution runtime environment."*
3. **Measurement Boundary Between `CF` and `SSI Adjustment` (`[PROVISIONAL — PENDING WG-1 & WG-2]`):**
   - Under `0.2.0-proposed`, **`CF`** is scoped exclusively to **statistical runtime/benchmark confidence** (derived from repeated capacity benchmark variance and execution stability inputs over the measurement window, `SRC-002` p. 9), whereas **`SSI Adjustment`** (`TIPC = IPC * SSI Adjustment`) is scoped exclusively to **hardware TEE cryptographic admissibility** (`IAF-101` / `SAR-SPEC-004` inputs: enclave registry status and verified TCB measurement).
   - Hardware enclave trust must never be counted in both `CF` and `SSI Adjustment`. `WG-1` and `WG-2` must publish exact calculation inputs for each factor before `Candidate Standard` promotion.
4. **`SCIP` & `SII` Naming (`SAR-UD-012`):**
   - Standardize `SCIP` as **SIDPA Compute Input Price Index** (`WG-1`), and `SII` as **SIDPA Intelligence Index** (`WG-4`), pending formal oracle specifications in `STD-11` / `STD-40`.

### 2.2 `V` (Verified Outcome), `acceptance_profile_id` & `quality_score` Governance (`SAR-UD-014`)
1. **Recommended Option (Option A — Strict Binary Gate):** Adopt `V` strictly as a binary gate $V \in \{0.0, 1.0\}$ (`SRC-002` p. 10, `SRC-003` p. 1): $V = 1.0$ iff all bound acceptance checks pass; $V = 0.0$ on any failure, forcing $\text{IDU}_{\text{gross}} = 0$ and zero billable $\text{IDU}_{\text{net}}$.
   - **Preserved Source Alternative (Option B — Scalar `V`):** `SRC-001` Sec. 5.1 (p. 9) permits `"binary or scalar"` `V`. Any scalar option requires `WG-3` partial-credit thresholds that cannot bypass `V = 0` failure gates (`SRC-003` p. 1) `[PROVISIONAL — PENDING WG-3 & D3]`.
2. **Versioned Acceptance Profile (`acceptance_profile_id`):**
   - Because `quality_score` is optional in Manifest v1.0 (`SAR-ADR-003`) while `quality_threshold` cannot float without governance, every metered workload/SLA MUST bind to a version-controlled **`acceptance_profile_id`** (e.g., maintained by the workload owner / `WG-3` domain benchmark registry and referenced in `sla_and_pricing` or `payload_metrics` `[PROVISIONAL — PENDING ADR-003/004 INTERFACE SYNC]`).
   - An `acceptance_profile_id` specifies: (a) required schema & SLA latency bounds, (b) whether `quality_score` is `REQUIRED`, `OPTIONAL`, or `NOT_APPLICABLE`, (c) exact `quality_threshold` and scoring method when `REQUIRED`, and (d) required `STD-32` state-invariant checks when Regime B applies.
3. **Rule When `quality_score` Is Absent, Unavailable or Not Applicable (`[PROVISIONAL — PENDING WG-3]`):**
   - If bound `acceptance_profile_id` declares `quality_score` **`REQUIRED`**: absent or unavailable `quality_score` forces $V = 0.0$ (`ACCEPTANCE_SCORE_MISSING`).
   - If bound `acceptance_profile_id` declares `quality_score` **`OPTIONAL` or `NOT_APPLICABLE`** (e.g., deterministic JSON-schema or exact state-invariant tasks): `V` is evaluated strictly from structural schema conformance, SLA latency ceiling, and external state invariants without requiring `quality_score`.
4. **Separation From `U` (No Double-Weighting):**
   - `quality_score` feeds only the acceptance gate determining `V`; **`U` (Utility Multiplier)** remains strictly an ex-ante domain/tier task-complexity scalar (plus prompt cache-hit adjustment per `SRC-002` p. 9), independent of run-specific output quality.

### 2.3 Waste Terminology, Units & Token-to-IDU Conversion (`SAR-UD-014`)
1. **Canonical Naming:** Use **Intermediary / Algorithmic Waste (`W`)** as the canonical Ledger 2 accounting term (`SRC-001` p. 9, `SRC-002` p. 9), mapping `Intelligence Waste` (`SRC-003` pp. 1–2) as the equivalent multi-agent/MCP profile alias (`SAR-ADR-005`).
2. **Dimensional Separation (`W_tokens` vs. `W_IDU`):**
   - Manifest v1.0 (`SAR-ADR-003` Sec. 2.3) records raw token-count waste in `waste_metrics.waste_breakdown`:
     $$W_{\text{tokens}} = w_{\text{loop\_tokens}} + w_{\text{context\_tokens}} + w_{\text{spec\_tokens}}$$
     *(aligned with `SRC-001` p. 9 equations for $W_{\text{loop}}, W_{\text{context}}, W_{\text{spec}}$).*
   - Ledger 2 subtraction requires an **IDU-denominated deduction** $W_{\text{IDU}}$ (`idu_waste_count`):
     $$W_{\text{IDU}} = \text{convert}_{\text{tok}\to\text{IDU}}\!\left(W_{\text{tokens}},\, \text{effective\_tokens\_delivered},\, U,\, \Omega,\, \text{calibration\_profile}\right)$$
   - **Required Conversion Governance (`[PROVISIONAL — PENDING WG-3 CALIBRATION]`):** Before `Candidate Standard` promotion, `WG-3` must specify:
     - **Calibration method:** Exact deterministic conversion rule (e.g., effective-token baseline ratio vs. workload-class tokens-per-IDU factor);
     - **Reporting window:** Whether conversion evaluates per-run or over a closed accounting period;
     - **Effective-token basis:** How `effective_tokens_delivered` (`> 0` guard when `V = 0`) scales waste without divide-by-zero or arbitrary inflation;
     - **Anti-double-deduction rule:** Tokens already excluded by $V = 0$ (`IDU_gross = 0`), cache-hit adjustments in $U$, or `Agent Loop Overflow` circuit-breakers (`W > 15%`) must not be deducted twice from Ledger 2 net IDUs.
3. **Floor & Overflow Accounting:**
   - Billable delivery is floored at zero: $\text{IDU}_{\text{net}} = \max(0.0,\, \text{IDU}_{\text{gross}} - W_{\text{IDU}})$.
   - Excess waste beyond $\text{IDU}_{\text{gross}}$ or circuit-breaker overflow is isolated to a non-billable **Operational Waste / Loss** account `[PROVISIONAL — PENDING WG-3]`.

### 2.4 Gross-to-Net Reconciliation & `SAR-UD-010` / `SAR-UD-021` Resolution Path
- **Manifest-to-Ledger Invariant:** Once `WG-3` fixes $\text{convert}_{\text{tok}\to\text{IDU}}$, Ledger 2 enforces $\text{idu\_net\_count} = \max(0,\, \text{idu\_gross\_count} - W_{\text{IDU}})$, keeping `idu_gross_count`, $W_{\text{IDU}}$, `idu_net_count`, and circuit-breaker deductions as separate auditable fields (`SRC-004` Sec. 7.2, p. 9).
- **Mandatory `WG-3` Audit Resolution (`SAR-TST-002-03` Remains Blocked):**
  1. **`SAR-UD-010`:** Reconcile `308,642 - 58,642 = 250,000` (`SRC-001` p. 14) vs. `288,000 (derived) - 38,000 = 250,000` (`SRC-002` pp. 11, 14) and `SIA-J03` unit-to-dollar impairment mapping.
  2. **`SAR-UD-021`:** Reconcile the factor-of-1,000 arithmetic discrepancy across `SRC-001` p. 14 and `SRC-002` pp. 11, 15 (`$200,000 / 250,000 = $0.80/IDU` vs. printed `$0.00080/IDU`; `250,000 * $0.00120 = $300` vs. printed `$300,000`) without guessing.

### 2.5 Intelligence Yield, Unit Cost & Mutually Exclusive Cost Categories
- **Canonical Formula:**
  $$\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{Allocated OpEx} + \text{External Execution Cost}}$$
  - Numerator standardized as **`IDU_net Delivered`**; $\text{Unit Cost} = \frac{\text{Total Period Denominator Cost}}{\text{IDU}_{\text{net Delivered}}}$.
- **Mutually Exclusive Cost Categories & Anti-Double-Counting (`[PROVISIONAL — PENDING WG-3]`):**
  Every dollar of period cost enters **at most one** denominator bucket under published allocation rules:
  1. **`SCIP Cost`:** Amortized wholesale compute-infrastructure capacity reservation / internal silicon lease allocation (excluding external third-party APIs).
  2. **`Energy`:** Direct metered or allocated compute + cooling electrical power tariffs (distinct from facilities OpEx).
  3. **`Depreciation`:** Scheduled silicon and data-center PP&E/intangible amortization (not already embedded in `SCIP Cost` lease rates).
  4. **`Allocated OpEx`:** Internal facilities maintenance, network transit, software licensing, and operational staffing (explicitly **excluding** pass-through external model/MCP API fees).
  5. **`External Execution Cost`:** External third-party LLM API fees, external MCP API fees, and external sandbox compute incurred per `SAR-ADR-005` Sec. 2.5 (reconciled against enterprise GL/AP records so no API invoice appears in both `Allocated OpEx` and `External Execution Cost`).
- **Accounting Recognition Caveat (`SRC-004` Sec. 7.1, p. 9):** Neither Intelligence Yield nor `SIA-J01`–`SIA-J04` establishes US GAAP or IFRS accounting recognition.

---

## 3. Alternatives Considered

- **Allow optional `quality_score` without an explicit `acceptance_profile_id`:** Rejected because different providers would evaluate `V` under unversioned, non-reproducible thresholds.
- **Add `External Execution Cost` without mutually exclusive bucket rules:** Rejected because third-party API invoices already booked under corporate IT `OpEx` would be double-counted in the Intelligence Yield denominator.
- **Guess a correction for `SAR-UD-010` / `SAR-UD-021`:** Rejected to preserve source fidelity until `WG-3` resolves the discrepancy formally.

---

## 4. Consequences & Interface Reconciliation Gate

- **Current Status:** Remains **`Proposed`** pending `WG-1`/`WG-3` review, mathematical/dimensional audit, and Board Decision `D3`.
- **Interface Synchronization:** Reconciled across [SAR-ADR-003](./SAR-ADR-003.md), [SAR-ADR-005](./SAR-ADR-005.md), and [SAR-ASR-004](../05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md) before any specification advances to `Candidate Standard`.
