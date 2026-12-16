# SRC-006: SIDPA Worked Quantitative Model (50 MW AI Factory & Capital Walkthrough)

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-006` |
| **Document Title** | *SIDPA Worked Quantitative Model — Numerical Walkthrough of Net Attested Delivery ($\text{IDU}_{\text{net}}$), Waste Deduction, Intelligence Yield, AI Spark Spread, Escrowed Settlement, and Project-Finance / I-ABS Underwriting* |
| **Series / Release** | `SIDPA Implementation Architecture • Numerical Modeling & Underwriting Walkthrough` • Release v1.0 (`50 MW Sovereign / Enterprise AI Factory, 30-Day / 720-Hour Operating Period`) |
| **Page Count** | 4 pages |
| **Classification** | `Source-Extracted` (Faithful Source Record — Unratified) |
| **Ingestion Date** | `2026-12-16` |

---

## Section-by-Section Faithful Extraction

### Modeling Objective — Connecting Operational Telemetry to Institutional Credit & Capital (p. 1)
- Traces a **50 MW sovereign/enterprise AI factory** across a 30-day (**720-hour**) operating period to demonstrate how SIDPA transforms raw compute throughput into audited net delivery ($\text{IDU}_{\text{net}}$), operational and economic **Intelligence Yield**, **Net AI Spark Spread**, escrowed settlement finality, and bankable project-finance and **I-ABS** securitization metrics.
- Note: All currency figures represent illustrative benchmark assumptions.

### 1. Baseline Facility & Input Cost Parameters (720-Hour Monthly Period) (pp. 1–2)
Reference facility operates under **SIDPA-A / SIDPA-B** conformance with hardware Trusted Execution Environment (TEE) root-of-trust and sovereign residency controls:

| Parameter | Model Value | Derivation & SIDPA Specification Note |
| :--- | :--- | :--- |
| **Installed Capacity ($\text{IPC}$)** | `50.0 MW` (`36,000 MWh/mo`) | Rated nameplate cluster power capacity over a 720-hour monthly operating period. |
| **Trusted Capacity ($\text{TIPC}$)** | `40.0 MW_eff` ($\text{SSI}_{\text{adj}} = 0.80$) | $\text{TIPC} = \text{IPC} \times \text{SSI}_{\text{adj}}$; 80% of cluster capacity attested for sovereign/regulated enclaves. |
| **Reference Delivery Unit ($\text{IDU}$)** | `1,000 verified tasks` | $1\text{ IDU} = 1,000$ benchmarked, quality-verified reasoning/task units passing TEE & canary ($<0.01\%$) gates. |
| **Monthly Power Cost** | `$3,240,000` (`$4,500 / hr`) | `36,000 MWh` wholesale electricity consumption priced at `$90.00 / MWh`. |
| **Amortized Hardware & O&M ($\text{SCIP}_{\text{HW+Ops}}$)** | `$4,680,000` (`$6,500 / hr`) | Monthly silicon depreciation, liquid-cooling operations, and facility maintenance allocation. |
| **Total Monthly Production Cost ($\text{SCIP}_{\text{total}}$)** | **`$7,920,000`** (`$11,000 / hr`) | Fully burdened monthly infrastructure production cost (`$3,240,000 + $4,680,000`). |

### 2. Step-by-Step SIA Ledger Reconciliation: Gross Volume to $\text{IDU}_{\text{net}}$ (p. 2)
Facility executes **1,200,000 gross IDU-equivalents** of raw model runs during the 720-hour period. Under **SIA Three-Ledger accounting (`sia-ledger.v1`)**:

| SIA Ledger 2 Reconciliation Line | Volume (IDUs) | Share | Accounting & Settlement Treatment |
| :--- | ---: | ---: | :--- |
| **Gross Executed Units** | `1,200,000` | `100.0%` | Raw TEE-logged execution volume prior to accounting reconciliation. |
| **Less: Agentic & Retry Waste ($W$)** | `(200,000)` | `(16.7%)` | Recursive agent loop churn and failed cycles; expensed immediately (unbillable). |
| **Less: Quality & Utility Haircut ($\Omega \times U$)** | `(100,000)` | `(8.3%)` | 10% haircut ($\Omega = 0.96, U = 0.9375 \rightarrow \Omega \times U = 0.90$) on `1,000,000` non-waste units. |
| **Plus: Verified Semantic / KV-Cache Reuse** | `+180,000` | `+15.0%` | Attested cache-hit completions credited without redundant full-context recomputation. |
| **Net Attested Delivery ($\text{IDU}_{\text{net}}$)** | **`1,080,000`** | **`90.0%`** | **Billable, auditable, and settlement-eligible cognitive output.** |

### 3. Unit Cost, Intelligence Yield & Net AI Spark Spread (pp. 2–3)
Core operational and margin formulas applied:
- **Fully Burdened Cost per $\text{IDU}_{\text{net}}$:** $\$7,920,000 \div 1,080,000\text{ IDU}_{\text{net}} = \mathbf{\$7.33 / \text{IDU}_{\text{net}}}$. *(A naive denominator of `1,200,000` gross units would report `$6.60/unit`, masking an `11.1%` unit-cost distortion caused by waste and quality haircuts.)*
- **Operational Intelligence Yield:** $1,080,000\text{ IDU}_{\text{net}} \div \$7,920,000 = \mathbf{0.1364\text{ IDU}_{\text{net}}\text{ per }\$1.00\text{ of cost}}$.
- **Economic Intelligence Yield:** At `$14.00` of verified enterprise workflow value per attested unit, gross value equals `$15,120,000/mo` (net value created = `$7,200,000/mo`), yielding $\$15,120,000 \div \$7,920,000 = \mathbf{1.91\text{x}}$ (or **`$0.91` net value per `$1.00` cost**).
- **Net AI Spark Spread:** Given a contracted $\text{SII}_{\text{IDU}}$ reference clearing price of **`$9.50 / IDU_net`** and an $\text{SSI}_{\text{Risk Weight}}$ of **`1.02`** on adjusted unit cost (`$7.33`), $\text{Net Spark Spread} = \$9.50 - (\$7.33 \times 1.02) = \$9.50 - \$7.48 = \mathbf{+\$2.02 / \text{IDU}_{\text{net}}}$, generating **`$10,260,000`** in monthly revenue and **`$2,181,600`** in monthly Spark Spread margin.

### 4. Project Finance, Escrowed Settlement & I-ABS Sizing (p. 3)
- **Project-Finance Debt Service Coverage ($\text{DSCR}_{\text{IDU}}$):** Contracted monthly revenue of `$10,260,000` minus cash operating expenses (power + O&M + SIA/oracle overhead, excluding non-cash depreciation) of `$5,460,000` equals monthly Cash Flow Available for Debt Service (**CFADS**) of **`$4,800,000`**. Against monthly senior debt service of `$3,200,000`, $\text{DSCR}_{\text{IDU}} = \$4,800,000 \div \$3,200,000 = \mathbf{1.50\text{x}}$ (above a `1.20x` covenant floor; if an unmitigated agentic waste surge cut billable $\text{IDU}_{\text{net}}$ by `25%`, revenue would fall to `$7,695,000` and $\text{DSCR}_{\text{IDU}}$ would compress to **`0.70x`**, triggering an automatic covenant cash-sweep).
- **Escrowed Settlement & SLA Slashing (`100,000-IDU` Batch = `$950,000` Escrow + `$95,000` Producer Margin):** Under full finality (valid TEE signature, Registry conformance, canary drift `0.004% < 0.01%`), `$950,000` releases irrevocably. If `5,000` IDUs breach canary/latency SLAs (`$47,500` disallowed) and incur a `$15,000` liquidated-damage penalty, `$902,500` settles to the producer, `$47,500` returns to buyer escrow, and `$15,000` is slashed from producer margin.
- **Securitized Pool Advance Rate (I-ABS Borrowing Base):** A bankruptcy-remote SPV pooling `$40,000,000` of Registry-verified, unencumbered $\text{IDU}_{\text{net}}$ receivables with an **18% composite haircut** (`8%` SSI/silicon cascade cushion + `10%` off-taker concentration) supports a maximum senior advance of $\$40,000,000 \times (1 - 0.18) = \mathbf{\$32,800,000}$, with `$7,200,000` providing senior tranche over-collateralization.

### 5. Summary Comparison: Naive vs. SIDPA-Accounted Economics (pp. 3–4)

| Financial / Operational Metric | Unmeasured / Naive View | SIDPA-Accounted View | Institutional Impact |
| :--- | :--- | :--- | :--- |
| **Billable Output Base** | `1,200,000` gross units | **`1,080,000` $\text{IDU}_{\text{net}}$** | Eliminates paying for or securitizing agentic loop waste ($W$). |
| **Fully Burdened Unit Cost** | `$6.60` / gross unit | **`$7.33` / $\text{IDU}_{\text{net}}$** | Exposes true cost of compliant, SLA-verified production. |
| **Margin & Return Signal** | Raw GPU/token margin | **`+$2.02` Spark Spread** (`1.91x` Yield) | Governs dispatch, grid arbitrage, and silicon cascading. |
| **Credit & ABS Capacity** | Unverified merchant revenue | **`1.50x` $\text{DSCR}_{\text{IDU}}$; `$32.8M` I-ABS** | Unlocks senior infrastructure debt and rated SPV issuance. |
