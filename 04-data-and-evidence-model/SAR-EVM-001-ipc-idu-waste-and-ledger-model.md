# SAR-EVM-001: IPC, IDU, Algorithmic Waste & Three-Ledger Accounting Model

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-EVM-001` |
| **Object Type** | `Data & Evidence Object` |
| **Classification** | `Source-Extracted` (Non-Ratified) |
| **Charter Lifecycle Stage** | `Draft` (Year-1 Mandatory Deliverables: IPC Spec v1.0, IDU Spec v1.0, IAF v1.0) |
| **Source Provenance** | `SRC-001` Sec. 5.1 (pp. 8–9), Sec. 5.3–5.4 (pp. 13–14), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.1–3.5 (pp. 7–11), Sec. 5.2 (pp. 14–15); `SRC-003` (pp. 1–2) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `WG-1 (SCIP)` & `WG-3 (IAF)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

---

## 1. Purpose & Scope

Captures the canonical units of account, additive waste isolation equations, three-ledger double-entry structure, and GAAP-aligned journal posting model extracted from `SRC-001`, `SRC-002`, and `SRC-003`.

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** All formulas for `IPC`, `TIPC`, `IDU_gross`, `IDU_net`, `W` decomposition, `Intelligence Yield`, and `SIA-J01`..`SIA-J04` (`SRC-001` pp. 8–14; `SRC-002` pp. 7–15).
- **Inferred Structural Mappings:** Grouping Ledger 1–3 data models with `SRC-003` MCP waste categories into `04-data-and-evidence-model`.
- **Unresolved Decisions:**
  - `SAR-UD-010`: Unit/dollar valuation discrepancy in `SRC-001` Sec. 5.4 (`58,642 IDUs` / `308,642 gross`) vs `SRC-002` Sec. 3.4 & `SIA-J03` (`38,000 IDUs` / `$38,000` impairment).
  - `SAR-UD-014`: $V$ binary vs scalar definition, token-to-IDU conversion for $W$, and "Intermediary Waste" vs "Intelligence Waste" terminology.

---

## 3. Extracted Quantitative & Ledger Model

### 3.1 Ledger 1 — Rated Capacity (`IPC` & `NIU-hours`)
- **Unit of Account:** Normalized Inference Units per hour (`NIU-hours`) (`SRC-002` p. 8; `SRC-001` p. 14).
- **Baseline Capacity (`SRC-001` p. 8; `SRC-002` p. 8):**
  $$\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$$
- **Trusted Capacity (`SRC-002` p. 9):**
  $$\text{TIPC} = \text{IPC} \times \text{SSI Adjustment} \quad (\text{SSI Adjustment} \in [0.0, 1.0])$$
- **Balance Sheet Treatment (`SRC-002` p. 8):** Capitalized under PP&E or Intangible Software Assets; depreciated over 3–4 years with power/cooling costs from `SCIP`.

### 3.2 Ledger 2 — Metered Output & Waste Isolation (`IDU` & `W`)
- **Core Valuation (`SRC-001` p. 9; `SRC-002` pp. 9–10; `SRC-003` p. 1):**
  $$\text{IDU}_{\text{gross}} = V \times \Omega \times U \qquad \text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - W$$
- **Additive Waste Decomposition (`SRC-001` p. 9):**
  $$W = W_{\text{loop}} + W_{\text{context}} + W_{\text{spec}}$$
  - $W_{\text{loop}} = \sum_{i=1}^{k} T_{\text{retry}, i} \times (1 - S_{\text{progress}, i})$
  - $W_{\text{context}} = T_{\text{recompute}} \times \left(\frac{\text{Context Padding Tokens}}{\text{Total Prompt Tokens}}\right)$
  - $W_{\text{spec}} = T_{\text{speculative\_generated}} \times (1 - \alpha_{\text{acceptance\_rate}})$
- **Additional Waste Mechanisms:**
  - `SRC-002` p. 9: Cache-hit responses use reduced utility scalar $U$ or zero-execution deduction.
  - `SRC-003` pp. 1–2: Multi-agent/MCP `Intelligence Waste (W)` includes attested retry tokens (Regime A), failed MCP tool calls, invalid arguments, and bloated tool-output turns (Regime B).

### 3.3 Ledger 3 — Value & Yield (`Intelligence Yield`)
- $$\text{Intelligence Yield} = \frac{\text{IDU}_{\text{net Delivered}}}{\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{Allocated OpEx}}$$

### 3.4 Double-Entry Financial Statement Mapping (`SRC-002` Sec. 5.2, pp. 14–15)
- `SIA-J01`: `DR` Capitalized Cognitive Capacity Asset (`PP&E / Intangible`) / `CR` Accounts Payable / Lease Liability (`$200,000`).
- `SIA-J02`: `DR` Operating Expense: Cognitive Delivery (`COGS / OPEX`) / `CR` Capitalized Cognitive Capacity Asset (`IPC`) (`$162,000`).
- `SIA-J03`: `DR` Impairment Loss on Compute Waste / `CR` Capitalized Cognitive Capacity Asset (`IPC`) (`$38,000` — *see `SAR-UD-010`*).
- `SIA-J04`: `DR` Accounts Receivable / Accrued Off-Take Revenue (`$300,000`), `CR` Earned Cognitive Off-Take Revenue (`$300,000`); `DR` Cost of Goods Sold (`$200,000`), `CR` Retained Earnings (`Net Yield Accrual`, `$100,000`).

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `evidences` | `SAR-STD-010`, `SAR-STD-011`, `SAR-STD-030`, `SAR-STD-031` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` |
| `satisfied_by` | `SAR-REQ-011`, `SAR-REQ-012`, `SAR-REQ-016`, `SAR-REQ-017` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Explicit` |
