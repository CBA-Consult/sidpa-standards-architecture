# SAR-SPEC-003: IDU Specification v1.0 (Intelligence Delivery Units & Additive Waste Isolation)

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-003` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (`Draft` — Provisional Pending Open `SAR-UD-*`) |
| **Charter Lifecycle Stage** | `Draft` (`SRC-001` Sec. 7.3 Year-1 Deliverable: `IDU Specification v1.0`) |
| **Target Standard** | `SAR-STD-030` (`STD-30`) |
| **Source Provenance** | `SRC-001` Sec. 5.1 (p. 9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.3 (pp. 9–10), Sec. 4.3 (pp. 13–14); `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5, 7.2, 8, 15 `D3` (pp. 7, 9, 10, 17) |
| **Version** | `0.1.0-draft` |
| **Owner / Working Group** | `WG-3 (Intelligence Accounting Framework / IAF)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) *(Reconciliation proposals: [SAR-ADR-004](../09-architecture-decisions/SAR-ADR-004.md), [SAR-ADR-005](../09-architecture-decisions/SAR-ADR-005.md))* |

> **Non-Ratified Provisional Draft (`SAR-ADR-002`):** Consolidates `IDU` metering and waste isolation rules across `SRC-001`–`SRC-003`. Disputed semantics (`V`, `quality_score`, `W` dimensional units, and MCP waste attribution) carry `[PROVISIONAL]` markers and block Candidate promotion until resolved under Board Decision `D3` and `SAR-UD-013`/`014`.

---

## 1. Purpose & Scope

Defines the metered cognitive delivery unit (**`IDU`**), gross-to-net reconciliation equations, additive algorithmic/intelligence waste isolation (**`W`**), and circuit-breaker deductions for Ledger 2 accounting.

---

## 2. Epistemic Basis & Provisional Dependencies

- **Explicitly Stated in Source:** $\text{IDU}_{\text{gross}} = V \times \Omega \times U$, $\text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - W$, $W = W_{\text{loop}} + W_{\text{context}} + W_{\text{spec}}$ (`SRC-001` p. 9; `SRC-002` pp. 9–10; `SRC-003` p. 1), and `Agent Loop Overflow` ($W > 15.00\%$, `SRC-002` p. 13).
- **Provisional Dependencies Blocking Promotion:**
  - `[PROVISIONAL — PENDING SAR-UD-014 / D3]`: (1) $V$ binary (`SRC-002` p. 10, `SRC-003` p. 1) vs. binary-or-scalar (`SRC-001` p. 9); (2) `quality_score` (`[0.0, 1.0]`) mathematical linkage to $V$ or $U$; (3) dimensional conversion from token-count waste ($W_{\text{loop}}, W_{\text{context}}, W_{\text{spec}}$ in tokens) to IDU deduction in $\text{IDU}_{\text{net}}$; (4) `"Intermediary Waste"` (`SRC-001`/`002`) vs. `"Intelligence Waste"` (`SRC-003`).
  - `[PROVISIONAL — PENDING SAR-UD-010]`: Reconciliation of `SRC-001` p. 14 (`308,642` gross / `58,642 IDUs` waste) vs. `SRC-002` p. 11 (`38,000 IDUs` waste / `$38,000` `SIA-J03` impairment).
  - `[PROVISIONAL — PENDING SAR-UD-013]`: Integration of `SRC-003` Regime A (attested sub-agent retries) and Regime B (failed MCP tool calls, invalid args, bloated tool turns) into canonical $W$ fields (`STD-32`).

---

## 3. Standalone Draft Specification (`Draft`, Non-Ratified)

### 3.1 Core Valuation Equations (`SRC-001` p. 9; `SRC-002` pp. 9–10; `SRC-003` p. 1)

$$\text{IDU}_{\text{gross}} = V \times \Omega \times U \qquad \text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - W$$

| Parameter | Source Definitions & Provisional Branches |
| :--- | :--- |
| **Verified Outcome (`V`)** | **Option A (`SRC-002` p. 10, `SRC-003` p. 1):** Strict binary gate (`1.0` if output schema, task spec, latency ceiling, and MCP state-mutation invariants pass; `0.0` on failure, yielding `IDU_net = 0`). **Option B (`SRC-001` p. 9):** Binary or scalar completion indicator. `[PROVISIONAL — PENDING SAR-UD-014 / D3]`. |
| **Confidence Weight (`Omega`)** | Enclave cryptographic attestation integrity score (`0.0 <= Omega <= 1.0`, `SRC-001` p. 9). Penalized or zeroed by un-attested external sub-agent calls or un-sandboxed `stdio` MCP servers (`SRC-003` pp. 1–2). |
| **Utility Multiplier (`U`)** | Domain-specific task complexity scalar based on benchmark ratings (`SRC-001` p. 9; `SRC-002` p. 10); reduced or zero-execution-adjusted for prompt cache hits (`SRC-002` p. 9). |
| **Waste (`W`)** | Additive sum of non-productive work (`SRC-001` p. 9; `SRC-002` p. 9; `SRC-003` pp. 1–2). `[PROVISIONAL — PENDING SAR-UD-014]`: Must specify deterministic token-to-IDU conversion and prevent double deduction alongside `V`/`Omega`/`U` (`SRC-004` Sec. 7.2, p. 9). |

### 3.2 Additive Waste Decomposition (`SRC-001` p. 9)

$$W_{\text{tokens}} = W_{\text{loop}} + W_{\text{context}} + W_{\text{spec}}$$

- **Redundant Agent Loops:** $W_{\text{loop}} = \sum_{i=1}^{k} T_{\text{retry}, i} \times (1 - S_{\text{progress}, i})$
- **Context Overflows / Padding:** $W_{\text{context}} = T_{\text{recompute}} \times \left(\frac{\text{Context Padding Tokens}}{\text{Total Prompt Tokens}}\right)$
- **Speculative Execution Failures:** $W_{\text{spec}} = T_{\text{speculative\_generated}} \times (1 - \alpha_{\text{acceptance\_rate}})$
- **Multi-Agent / MCP Extensions (`[PROVISIONAL — PENDING SAR-UD-013]`):** `SRC-003` pp. 1–2 attributes attested sub-agent retry tokens (Regime A) and failed MCP `tools/call` attempts, invalid arguments, and bloated tool-output turns (Regime B) to $W$ on Ledger 2.

### 3.3 Waste Circuit-Breaker Rule (`SRC-002` Sec. 4.3, p. 13)
- **Agent Loop Overflow:** When $W > 15.00\%$ of gross payload, the blueprint specifies an automated termination signal to the supervisor daemon and $100\%$ deduction of unconverged loop tokens from billable IDU count (expensed to operational loss).

---

## 4. Verification & Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-030` (`STD-30`) | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001` Sec. 7.3, `SRC-004` Sec. 5) |
| `satisfies` | `SAR-REQ-016`, `SAR-REQ-019` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001..003)` |
| `evidenced_by` | `SAR-EVM-001` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `Explicit` |
| `verified_by` | `SAR-TST-002` | [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) | `Inferred (Phase 3 verification mapping)` |
