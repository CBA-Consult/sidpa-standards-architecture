# SAR-ADR-004: IPC, IDU, Validity, Waste Units, and Accounting Semantics (`SAR-UD-010`, `011`, `012`, `014`, `021`, Board Decision `D3`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-004` |
| **Status** | `Proposed (Pending WG-1/WG-3 Technical Review, Mathematical Audit & Board Decision D3 Approval)` |
| **Version** | `0.1.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-1 (SCIP)` & `WG-3 (IAF)` *(Approval Authority: Standards Council → Board `D3`)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-002`, `SAR-SPEC-003`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/tests/SAR-TST-002` |
| **Addresses** | `SAR-UD-010`, `SAR-UD-011`, `SAR-UD-012`, `SAR-UD-014`, `SAR-UD-021`, `SRC-004` Sec. 7 & 15 `D3` (pp. 9, 17) |
| **Interface Dependencies** | Consumes Manifest v1.0 `payload_metrics` / `waste_metrics` ([SAR-ADR-003](./SAR-ADR-003.md)); aligns waste & cost denominator with [SAR-ADR-005](./SAR-ADR-005.md) |

> **Governance Guardrail:** This ADR records a **proposed semantic and mathematical reconciliation** for Workstream A (`D3`). It remains strictly **`Proposed`** until `WG-1`/`WG-3` complete dimensional analysis and independent mathematical/accounting review (`SRC-004` Sec. 15 `D3`, p. 17) and the Board resolves `D3`. It does **not** ratify `STD-10`, `STD-30`, or `STD-31`, does **not** establish US GAAP or IFRS accounting recognition (`SRC-004` Sec. 7.1, p. 9), and keeps `SAR-TST-002-03` **blocked** until `SAR-UD-010` and `SAR-UD-021` are resolved.

---

## 1. Context

Phase 1–2 analysis and `SRC-004` Sec. 7 (p. 9) identified unresolved terminology collisions, undefined parameter linkages, dimensional mismatches between token-based waste and IDU-based net delivery, and a factor-of-1,000 unit/decimal inconsistency across the worked examples in `SRC-001` and `SRC-002`. Without resolving these semantics, `SAR-SPEC-002` (`IPC v1.0`), `SAR-SPEC-003` (`IDU v1.0`), `SAR-EVM-001` (`IAF Three-Ledger`), and `SAR-TST-002` cannot produce deterministic, cross-provider-reproducible Ledger 1–3 outputs.

---

## 2. Proposed Semantic & Mathematical Reconciliation (For `WG-1`/`WG-3` & Board `D3`)

### 2.1 `IPC` Terminology & Measurement (`SAR-UD-011`, `SAR-UD-012`)
1. **Symbol Disambiguation (`SAR-UD-011`):**
   - **`IPC`** is reserved exclusively for **Intelligence Production Capacity** (Ledger 1 rated cognitive capacity, measured in **`NIU-hours`** per `SRC-001` p. 8 & `SRC-002` p. 8).
   - **`IPC_hw`** (or explicit phrase *Instruction-Per-Cycle normalization*) designates hardware silicon instruction throughput referenced in `SRC-001` Sec. 3.2 (p. 5), preventing symbol collision in `WG-1` specs.
2. **Factor Boundary & Anti-Double-Counting (`IPC` vs. `TIPC`):**
   - $\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$, and $\text{TIPC} = \text{IPC} \times \text{SSI Adjustment}$ (`SRC-002` pp. 8–9).
   - **`CF` (Confidence Factor)** represents runtime/statistical capacity confidence (`SRC-002` p. 9) and is distinct from **`SSI Adjustment`** (hardware TEE cryptographic admissibility under `IAF-101` / `SAR-SPEC-004`). Hardware enclave trust is applied once via `SSI Adjustment`, never double-counted in `CF` `[PROVISIONAL — PENDING WG-1 & WG-2]`.
3. **`SCIP` & `SII` Naming (`SAR-UD-012`):**
   - Standardize `SCIP` as **SIDPA Compute Input Price Index** (oracle input cost normalization for silicon, PUE, and regional power tariffs under `WG-1`), and `SII` as **SIDPA Intelligence Index** (output benchmark pricing & settlement indices under `WG-4`), pending formal oracle methodology in `STD-11` / `STD-40`.

### 2.2 `V` (Verified Outcome) Binary vs. Scalar Semantics (`SAR-UD-014`)
- **Recommended Option (Option A — Strict Binary Gate):** Adopt `V` strictly as a binary gate $V \in \{0.0, 1.0\}$ (`SRC-002` p. 10, `SRC-003` p. 1):
  - $V = 1.0$ iff output schema conformance, task specification, latency ceiling, and (under Regime B / `SAR-ADR-005`) external state-mutation invariants all pass.
  - $V = 0.0$ on any gate failure, forcing $\text{IDU}_{\text{gross}} = 0$ and zero billable $\text{IDU}_{\text{net}}$ minted.
- **Preserved Source Alternative (Option B — Scalar `V`):** `SRC-001` Sec. 5.1 (p. 9) permits `"binary or scalar"` `V`. If `WG-3` selects scalar $V \in [0.0, 1.0]$, `WG-3` must publish deterministic partial-credit thresholds and demonstrate that partial credit cannot bypass `V = 0` acceptance gates (`SRC-003` p. 1) `[PROVISIONAL — PENDING WG-3 & D3]`.

### 2.3 Relationship of `quality_score` to `V` and `U` (`SAR-UD-014`)
- **Proposed Rule (No Double-Weighting):**
  - `quality_score` $\in [0.0, 1.0]$ (optional in `SAR-ADR-003` `payload_metrics`) measures task-acceptance evaluation against declared acceptance criteria.
  - Under Option A (`V` binary), `quality_score` feeds the deterministic acceptance threshold test: $V = 1.0$ requires `quality_score >= quality_threshold` (alongside schema, SLA, and state-mutation checks), and **is not multiplied separately into `U`**.
  - **`U` (Utility Multiplier)** remains strictly an ex-ante domain/tier task-complexity scalar (plus prompt cache-hit adjustment per `SRC-002` p. 9), independent of run-specific output quality so `quality_score` is never double-counted in $V \times \Omega \times U$ `[PROVISIONAL — PENDING WG-3]`.

### 2.4 Waste Terminology, Units & Token-to-IDU Conversion (`SAR-UD-014`)
1. **Canonical Naming:** Use **Intermediary / Algorithmic Waste (`W`)** as the canonical Ledger 2 accounting term (`SRC-001` p. 9, `SRC-002` p. 9), mapping `Intelligence Waste` (`SRC-003` pp. 1–2) as the equivalent multi-agent/MCP profile alias (`SAR-ADR-005`).
2. **Dimensional Separation (`W_tokens` vs. `W_IDU`):**
   - Manifest v1.0 (`SAR-ADR-003` Sec. 2.3) records raw token-count waste in `waste_metrics.waste_breakdown`:
     $$W_{\text{tokens}} = w_{\text{loop\_tokens}} + w_{\text{context\_tokens}} + w_{\text{spec\_tokens}}$$
     *(aligned with `SRC-001` p. 9 equations for $W_{\text{loop}}, W_{\text{context}}, W_{\text{spec}}$).*
   - Ledger 2 subtraction requires an **IDU-denominated deduction** $W_{\text{IDU}}$ (`idu_waste_count` derived under `SAR-ADR-003` Sec. 2.3(5)):
     $$W_{\text{IDU}} = \text{convert}_{\text{tok}\to\text{IDU}}\!\left(W_{\text{tokens}},\, \text{effective\_tokens\_delivered},\, U,\, \Omega\right)$$
     `[PROVISIONAL — PENDING WG-3 CALIBRATION]`: `WG-3` must specify the exact deterministic conversion formula (e.g., token-ratio scaling against $\text{IDU}_{\text{gross}}$ or benchmark tokens-per-IDU rate) so `W_tokens` in Manifest v1.0 maps reproducibly to `idu_net_count`.
3. **Floor & Overflow Accounting:**
   - Billable delivery is floored at zero: $\text{IDU}_{\text{net}} = \max(0.0,\, \text{IDU}_{\text{gross}} - W_{\text{IDU}})$.
   - Any excess waste beyond $\text{IDU}_{\text{gross}}$ (or $W > 15.00\%$ circuit-breaker overflow per `SRC-002` p. 13) is isolated to a non-billable **Operational Waste / Loss** account rather than creating negative billable IDUs `[PROVISIONAL — PENDING WG-3]`.

### 2.5 Gross-to-Net Reconciliation & `SAR-UD-010` / `SAR-UD-021` Resolution Path
- **Manifest-to-Ledger Invariant:** Consistent with `SAR-ADR-003` Sec. 2.3(5), once `WG-3` fixes $\text{convert}_{\text{tok}\to\text{IDU}}$, Ledger 2 enforces:
  $$\text{idu\_net\_count} = \max(0,\, \text{idu\_gross\_count} - W_{\text{IDU}})$$
  with `idu_gross_count`, $W_{\text{IDU}}$, `idu_net_count`, and exception/circuit-breaker deductions retained as separate auditable Ledger 2 fields (`SRC-004` Sec. 7.2, p. 9).
- **Mandatory `WG-3` Audit Resolution for `SAR-UD-010` & `SAR-UD-021` (No Guessing):**
  - `SAR-TST-002-03` remains **blocked** until `WG-3` formally reconciles:
    1. **`SAR-UD-010`:** Whether the worked example uses `308,642 - 58,642 = 250,000` (`SRC-001` p. 14, `19%` waste) or `288,000 (derived) - 38,000 = 250,000` (`SRC-002` pp. 11, 14), and how `SIA-J03` maps physical IDU waste counts to monetary impairment write-offs.
    2. **`SAR-UD-021`:** The factor-of-1,000 arithmetic discrepancy across `SRC-001` p. 14 and `SRC-002` pp. 11, 15 (`$200,000 / 250,000 = $0.80/IDU` vs. printed `$0.00080/IDU`; `250,000 * $0.00120 = $300` vs. printed `$300,000`), determining whether the intended baseline is `250,000,000` IDUs, `kIDU` (`1,000`-IDU) units, `$200` run-batch cost, or `$0.80`/`$1.20` per-IDU pricing.

### 2.6 Intelligence Yield & Unit-Cost Denominator Semantics
- **Canonical Formula:**
  $$\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{Allocated OpEx} + \text{External Execution Cost}}$$
  - Numerator standardized as **`IDU_net Delivered`** (reconciling `SRC-001` p. 13, `SRC-002` p. 11, `SRC-003` p. 1).
  - **Denominator Cost Boundary (`SRC-004` Sec. 7.1, p. 9 & `SRC-003` pp. 1–2):** All denominator terms must share one reporting period and currency; **`External Execution Cost`** reserves the explicit accounting interface for external vendor LLM API fees, external MCP API fees, and sandbox compute governed under [SAR-ADR-005](./SAR-ADR-005.md).
  - **Unit Cost:** $\text{Unit Cost per Delivered IDU} = \frac{\text{Total Period Denominator Cost}}{\text{IDU}_{\text{net Delivered}}}$ (exact reciprocal of Intelligence Yield).
  - **Accounting Recognition Caveat (`SRC-004` Sec. 7.1, p. 9):** Neither Intelligence Yield nor `SIA-J01`–`SIA-J04` establishes US GAAP or IFRS accounting recognition.

---

## 3. Alternatives Considered

- **Retain token-unit $W_{\text{tokens}}$ directly in $\text{IDU}_{\text{gross}} - W$ without conversion:** Rejected because subtracting tokens from utility-weighted IDUs is dimensionally invalid.
- **Guess a correction for `SAR-UD-010` / `SAR-UD-021` in `SAR-ADR-004`:** Rejected because modifying source-printed `$0.00080` / `$300,000` / `58,642` vs. `38,000` figures without `WG-3` & Board resolution would fabricate unverified baseline numbers.

---

## 4. Consequences & Interface Reconciliation Gate

- **Current Status:** Remains **`Proposed`** pending `WG-1`/`WG-3` review, mathematical/dimensional audit, and Board Decision `D3`.
- **Interface Synchronization:** Must be reconciled with [SAR-ADR-003](./SAR-ADR-003.md) (`payload_metrics` / `waste_metrics`) and [SAR-ADR-005](./SAR-ADR-005.md) (`W` multi-agent attribution and `External Execution Cost` denominator) before any of `SAR-SPEC-002`, `SAR-SPEC-003`, or `SAR-EVM-001` advances to `Candidate Standard`.
