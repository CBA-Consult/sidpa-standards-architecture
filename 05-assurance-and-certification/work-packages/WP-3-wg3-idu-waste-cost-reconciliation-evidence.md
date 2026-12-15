# WP-3 Technical Evidence Package (`WG-3 / IAF`): IDU Acceptance, Waste Conversion, Forensic Reconciliation & Cost Allocation

| Attribute | Value |
| :--- | :--- |
| **Work Package** | `WP-3` (Subordinate to [SAR-ASR-005](../SAR-ASR-005-phase-3-4-standards-candidate-preparation-and-validation-spec.md)) |
| **Accountable Working Group** | `WG-3 (Intelligence Accounting Framework / IAF)` |
| **Classification** | `Proposed` (Technical & Mathematical Evidence Package for `WG-3` Review — Non-Normative) |
| **Version** | `0.1.0` |
| **Target Specifications / ADRs** | `SAR-SPEC-003` (`STD-30`), `SAR-EVM-001` (`STD-31`), `SAR-ADR-004` (`0.2.0-proposed`) |
| **Open Dependencies** | `SAR-UD-010`, `SAR-UD-014`, `SAR-UD-021`, `D2`, `D3` |
| **Last Updated** | `2026-12-15` |

> **Freeze & Failure-Escalation Control (`SAR-ASR-005` Sec. 3):** This package presents dimensional analyses, forensic discrepancy tables, and sample GL tie-out mappings for `WG-3` resolution. It does **not** unblock `SAR-TST-002-03`, does **not** guess answers to `SAR-UD-010`/`021`, and does **not** alter `SAR-SPEC-003`, `SAR-EVM-001`, or `SAR-TST-002`.

---

## 1. Deliverable 3.1 — Acceptance Interface (`V`) & `acceptance_profile_id` Decision Matrix

Per `SAR-ADR-004` Sec. 2.2 (`0.2.0-proposed`), deterministic evaluation of $V$ requires binding every workload to a version-controlled `acceptance_profile_id`:

| `acceptance_profile_id` Policy Mode | `quality_score` Availability | Schema + SLA + State Invariants | Resulting `V` | Disposition Code |
| :--- | :--- | :--- | :--- | :--- |
| `quality_score = REQUIRED` (`threshold = T`) | Present & `>= T` | All pass | `1.0` | `ACCEPTED` |
| `quality_score = REQUIRED` (`threshold = T`) | Present & `< T` | All pass | `0.0` | `REJECTED_QUALITY_BELOW_THRESHOLD` |
| `quality_score = REQUIRED` (`threshold = T`) | **Absent / Unavailable** | All pass | `0.0` | `REJECTED_ACCEPTANCE_SCORE_MISSING` |
| `quality_score = OPTIONAL / NOT_APPLICABLE` | Absent or any value | All pass | `1.0` | `ACCEPTED_STRUCTURAL_AND_STATE` |
| Any mode | Any value | **Any structural/SLA/state check fails** | `0.0` | `REJECTED_GATE_FAILURE` |

- **Placement Sync Item for `WP-4`:** Confirm whether `acceptance_profile_id` resides in `payload_metrics` (as in `WP-2` candidate JSON schema) or `sla_and_pricing`.

---

## 2. Deliverable 3.2 — Dimensional Analysis of $\text{convert}_{\text{tok}\to\text{IDU}}$ & Anti-Double-Deduction

Manifest v1.0 logs token-denominated waste ($W_{\text{tokens}} = w_{\text{loop}} + w_{\text{context}} + w_{\text{spec}}$), whereas Ledger 2 subtracts $W_{\text{IDU}}$ from $\text{IDU}_{\text{gross}}$. Candidate conversion methods for `WG-3` mathematical selection:

1. **Candidate Formula M1 — Proportional Effective-Token Ratio:**
   $$W_{\text{IDU}} = \begin{cases} \text{IDU}_{\text{gross}} \times \dfrac{W_{\text{tokens}}}{\text{effective\_tokens\_delivered}}, & \text{if } V = 1.0 \text{ and } \text{effective\_tokens\_delivered} > 0 \\ 0.0, & \text{if } V = 0.0 \text{ (already zeroed: } \text{IDU}_{\text{gross}} = 0\text{)} \end{cases}$$
   - **Edge Guard (`effective_tokens_delivered == 0` when $V = 1.0$):** Invalid manifest (`ZERO_DELIVERED_TOKENS_ON_ACCEPTED_RUN`), rejected at reconciliation rather than dividing by zero.
   - **Floor & Overflow:** $\text{IDU}_{\text{net}} = \max(0.0,\, \text{IDU}_{\text{gross}} - W_{\text{IDU}})$; when $W_{\text{IDU}} > \text{IDU}_{\text{gross}}$, excess $\max(0.0,\, W_{\text{IDU}} - \text{IDU}_{\text{gross}})$ posts to `Operational Waste / Loss`.
2. **Candidate Formula M2 — Domain Benchmark Rate (`tokens_per_idu_ref`):**
   $$W_{\text{IDU}} = \begin{cases} \dfrac{W_{\text{tokens}}}{\text{tokens\_per\_idu\_ref}(\text{idu\_type})}, & \text{if } V = 1.0 \\ 0.0, & \text{if } V = 0.0 \end{cases}$$
   - Decouples waste valuation from single-run `effective_tokens_delivered` variance, at the cost of requiring a published `tokens_per_idu_ref` table per `idu_type`.
3. **Anti-Double-Deduction Proof Checks (Both M1 & M2):**
   - If $V = 0.0$, $\text{IDU}_{\text{gross}} = 0.0 \implies \text{IDU}_{\text{net}} = 0.0$; $W_{\text{tokens}}$ is logged for diagnostic/circuit-breaker tracking **without** subtracting a second time from other accepted runs' net IDUs.
   - Cache-hit discount applies in $U$ (`SRC-002` p. 9) only when $W_{\text{tokens}}$ does not also penalize zero-compute cache hits.
   - `Agent Loop Overflow` (`W > 15.00%`) zeroes billable loop IDUs without double-charging the same tokens under `SIA-J03`.

---

## 3. Deliverable 3.3 — Forensic Discrepancy Analysis (`SAR-UD-010` & `SAR-UD-021`)

Under `Control 6`, the table below isolates the exact arithmetic facts observed in `SRC-001` Sec. 5.4 (p. 14) and `SRC-002` Sec. 3.4 & 5.2 (pp. 11, 14–15) alongside the non-guessing resolution hypotheses requiring a formal `WG-3` vote:

### 3.1 Observed Source Figures vs. Exact Arithmetic

| Metric | `SRC-001` Sec. 5.4 (p. 14) | `SRC-002` Sec. 3.4 & 5.2 (pp. 11, 14–15) | Exact Mathematical Check | Discrepancy ID |
| :--- | :--- | :--- | :--- | :--- |
| **Reserved Capacity** | `1,000 NIU-hours` | `1,000 NIU-hours` | Matches | — |
| **Total Operating Cost** | `$200,000` (`$110k + $40k + $30k + $20k`) | `$200,000` | Matches | — |
| **Gross Production** | `308,642` raw delivery units | Not printed (`288,000` derived from `250k + 38k`) | `308,642 * (1 - 0.19) = 250,000.02` (`19%` waste = `58,642`) vs. `288,000 - 38,000 = 250,000` (`13.19%` of `288k`, yet `SIA-J03` uses `$38,000` = `19%` of `$200k`) | `SAR-UD-010` |
| **Net Delivered IDUs** | `250,000 net IDUs` | `250,000 net IDUs` | Matches | — |
| **Intelligence Yield** | `1.25 net IDUs / $1.00` | `1.25 IDUs / $1.00` | `250,000 / $200,000 = 1.250000` (exact) | — |
| **Unit Cost per IDU** | **`$0.00080 / IDU`** | **`$0.00080 / IDU`** | `$200,000 / 250,000 = $0.80 / IDU` (`1.00 / 1.25 = $0.80`) — **printed value is 1,000x smaller** | `SAR-UD-021` |
| **Off-Take Price (`IPCA`) & Revenue** | Not printed | `$0.00120 / IDU`; Gross Revenue = **`$300,000`** | `250,000 * $0.00120 = $300.00` — **printed revenue is 1,000x larger** (`$300k` requires `250,000,000` IDUs or `$1.20/IDU`) | `SAR-UD-021` |
| **`SIA-J03` Impairment** | Not printed | `DR Impairment Loss $38,000` for `$W = 38,000 IDUs$` | Treats `$38,000` (`19%` of `$200,000`) numerically equal to `38,000 IDUs` (`$1.00/IDU` implicit impairment vs. `$0.80` or `$0.00080`) | `SAR-UD-010` & `SAR-UD-021` |

### 3.2 Mutually Exclusive Resolution Hypotheses for `WG-3` Vote (No Guessing Permitted)
- **Hypothesis `H1` (Scale / Decimal Error on IDU Count):** Intended net production is **`250,000,000` IDUs** (`250,000 kIDUs`, i.e., `1,000` IDUs per unit in the table), making `$200,000 / 250,000,000 = $0.00080/IDU` and `250,000,000 * $0.00120 = $300,000` (`Yield = 1,250 IDUs/$` or `1.25 kIDUs/$`).
- **Hypothesis `H2` (Scale Error on Pricing / Unit Cost):** Intended production is `250,000` IDUs at `$200,000` cost, making Unit Cost = **`$0.80 / IDU`** and `IPCA` price = **`$1.20 / IDU`** (`250,000 * $1.20 = $300,000`, `Yield = 1.25 IDUs/$`, Margin = `$100,000`).
- **Hypothesis `H3` (Scale Error on Dollar Totals):** `$200.00` batch cost for `250,000` IDUs yields `$0.00080 / IDU` and `$300.00` revenue at `$0.00120 / IDU`, inconsistent with `Yield = 1.25 IDUs/$`.
- **On `SAR-UD-010` (`58,642` vs. `38,000`):** `58,642 / 308,642 = 19.00%` (`SRC-001` waste rate) matches `$38,000 / $200,000 = 19.00%` (`SRC-002` `SIA-J03` dollar impairment); `38,000 IDUs` in `SRC-002` appears to conflate `$38,000` (USD) with `IDUs`, whereas `$200,000 * 0.19 = $38,000` impairment corresponds to `58,642 / 308,642` waste share.
- **Disposition (`Control 6`):** `WG-3` must formally ratify one scale convention (`H1` vs. `H2`) and one `SIA-J03` monetary impairment formula (`W_IDU * unit_capacity_cost`) before `SAR-TST-002-03` can be revised or unblocked.

---

## 4. Deliverable 3.4 — Mutually Exclusive Yield Cost & GL Reconciliation Template

| Cost Bucket (`SAR-ADR-004` Sec. 2.5) | Enterprise GL Source Account(s) | Mandatory Exclusion Guardrail (No Double Counting) |
| :--- | :--- | :--- |
| **`SCIP Cost`** | Wholesale compute lease / internal capacity reservation chargeback | Excludes direct metered `Energy` if billed separately and excludes owned-hardware `Depreciation`. |
| **`Energy`** | Data center metered kWh tariff + PUE cooling allocation | Excludes energy already bundled inside an all-in `SCIP Cost` lease or facilities `Allocated OpEx`. |
| **`Depreciation`** | PP&E GPU silicon (`3–4 yr`) & facility amortization | Zero when compute is consumed strictly under an external `SCIP` lease; matches `SIA-J01` asset base. |
| **`Allocated OpEx`** | Facilities maintenance, network transit, internal ops staffing | Explicitly excludes pass-through third-party LLM/MCP API invoices (`External Execution Cost`). |
| **`External Execution Cost`** | Vendor LLM API invoices, MCP API fees, external sandbox bills (`SAR-ADR-005` Sec. 2.5) | Reconciled by `(root_run_id, provider_id, invoice_ref, period)` and deducted from `Allocated OpEx` pool. |

- **Control Tie-Out Invariant:** $\sum \text{Denominator Buckets} = \text{Total Audited Period AI Cost (GL Control Total)}$ with `0.00` overlap.
- **Recorded Empirical Gap (`Control 6`):** Requires live multi-party pilot ledger/GL test data (`D8`) to prove non-duplication across real enterprise ERP exports (`SAP`/`Oracle`/`Workday`).
