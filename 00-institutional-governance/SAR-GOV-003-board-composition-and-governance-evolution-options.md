# SAR-GOV-003: Board Composition and Governance Evolution Options (`Model A` vs. `Model B`)

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-GOV-003` *(Distinct from [GOVERNANCE.md](../GOVERNANCE.md) Structural Baseline `SAR-GOV-001`)* |
| **Object Type** | `Governance Rule / Policy` (`SAR-GOV`) — *Not registered as a domain standard (`SAR-STD-*`)* |
| **Classification** | `Proposed` (`Draft` — Comparative Governance Analysis) |
| **Charter Lifecycle Stage** | `N/A — Institutional Governance Option Paper` |
| **Source Provenance** | [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1–3.3, 6.1 (pp. 4–7, 15); [SRC-004](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) Sec. 11, 15 `D5`/`D9` (pp. 13, 17); [SRC-005](./sources/SRC-005-future-recommendations-executive-summary.md) Sec. 03 Decision 2 (p. 3) |
| **Version** | `0.1.0-proposed` |
| **Owner / Working Group** | `Founding Governance Authority / Interim Repository Custodian` *(Subject to `SAR-UD-002` & `D9`)* |
| **Last Updated** | `2026-12-15` |
| **Related Governance Objects** | [SAR-GOV-002](./SAR-GOV-002-board-recruitment-and-selection-framework.md), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md), [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) |

> **Charter Non-Substitution Guardrail:** Comparing **Model A** (`SRC-001` eight-seat Charter baseline) against **Model B** (`Proposed` nine-to-eleven voting Governors evolution) does **not** amend [SRC-001](./sources/SRC-001-sidpa-charter.md), does **not** assert legal constitution of the Foundation or `SMA`, does **not** resolve `SAR-UD-002`, `D5`, `D9`, or `SAR-UD-022`, and leaves the frozen technical baseline at `d40d9f1` (`0.7.4-phase3.4`) unmodified. **Model A remains the documented institutional baseline.**

---

## 1. Purpose & Structural Framing

During institutional mobilization, SIDPA faces a structural tension between launching cleanly within the **eight-seat Consortium Charter model (`Model A`)** documented in [SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1 (p. 5) and adopting an expanded **nine-to-eleven voting Governor model (`Model B`)** incorporating an Independent Chair, dedicated Energy/Capital Markets specialization, separated Assurance oversight, and a voting Public Interest / Regulatory Governor.

This paper evaluates both options side-by-side — plus a non-disruptive staged transition pathway — without pre-empting the founding authority's constitutional decision.

---

## 2. Side-by-Side Comparison: Model A vs. Model B vs. Expansion State

| Structural Dimension | **Model A — Existing Charter Baseline** ([SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1, p. 5) | **Model B — Proposed Governance Evolution** *(Requires Charter Amendment)* | **Model B (Stage 2) — Mature Expansion** *(Contingent Future Option)* |
| :--- | :--- | :--- | :--- |
| **Epistemic Status** | `Source-Extracted` (`Unratified Charter Design Baseline`) | `Proposed` (`Governance Evolution Option`) | `Proposed` (`Future Scaling Option`) |
| **Total Board Seats** | **8 seats** (`7 voting` + `1 non-voting` observer) | **9 seats** (`9 voting`) | **11 seats** (`11 voting`) |
| **Presiding Leadership** | Elected among voting Governors *(no separate Independent Chair seat)* | Dedicated **Independent Chair (`E-01`)** barred from vendor/certification ties | Dedicated **Independent Chair** *(retained)* |
| **Industry / Compute Supply Seats** | `Cloud Providers (2)` + `Hardware Vendors (1)` = `3/7` voting (`42.9%`) | `AI Infrastructure (E-04)` + `AI Systems & Architecture (E-05)` = `2/9` voting (`22.2%`) | `2` to `3` *(supply sector capped below 1/3 voting)* |
| **Enterprise / Buyer Seats** | `Enterprise Consumers (2)` = `2/7` voting (`28.6%`) | Covered across `AI Systems (E-05)`, `Finance & Audit (E-02)`, & `Capital Markets (E-08)` | Dedicated non-US enterprise consumer seat added |
| **Finance, Energy & Capital Seats** | Covered indirectly via `Enterprise Consumers (Financial Institutions)` & `Auditors` | Dedicated seats: `Finance & Audit (E-02)`, `Energy Economics (E-06)`, `Capital Markets (E-08)` (`3/9` voting) | All `3` specialized functional seats retained |
| **Standards & Assurance Oversight** | `Independent Auditors (1)` + `Academic Research (1)` = `2/7` voting (`28.6%`) | `Standards & Institutional Governance (E-03)` + `Assurance & Certification (E-07)` = `2/9` voting (`22.2%`) | Same `2` + regional assurance diversification |
| **Public Interest / Regulator Role** | `Regulatory Observer (1)` — **Non-Voting** (`0/7` voting) | `Public Interest & Regulatory Governance (E-09)` — **Full Voting Governor (`1/9`)** | Expanded public/sovereign representation (`2/11`) |
| **`>66%` Supermajority Math** (`SRC-001` Sec. 6.1) | Requires `>= 5` of `7` voting seats (`71.4%`); 3 dissenting voting seats block ratification | Requires `>= 6` of `9` voting seats (`66.7%`); 4 dissenting voting seats block ratification | Requires `>= 8` of `11` voting seats (`72.7%`) |
| **Permitted Without Charter Amendment?** | **Yes** *(for founding preparation subject to `SAR-UD-002` founding acts)* | **No** *(requires Charter amendment + seat re-allocation vote)* | **No** *(contingent on Phase 3 demonstrator + supermajority)* |

---

## 3. Seat-by-Seat Functional Mapping (`Model A` → `Model B`)

| `Model A` Seat ([SRC-001](./sources/SRC-001-sidpa-charter.md) Sec. 3.1) | Functional Continuity Into `Model B` | Governance Trade-Off / Structural Shift |
| :--- | :--- | :--- |
| **`C-01`, `C-02` Cloud Providers (`2` Voting)** | Consolidated into `E-04` (`AI Infrastructure`) and shared technical scope with `E-05` | Reduces raw cloud-provider vote weight from `28.6%` (`2/7`) to `~11–22%`, strengthening external anti-capture optics while keeping operational compute depth. |
| **`C-03`, `C-04` Enterprise Consumers (`2` Voting)** | Distributed functionally across `E-05` (`AI Systems`), `E-08` (`Capital Markets / Institutional`), and `E-02` | Adds specialized capital-markets and architectural depth, but risks diluting direct Fortune-500 non-financial buyer parity unless `E-05`/`E-08` are filled strictly from non-vendor buyers (or restored at `11` seats). |
| **`C-05` Hardware Vendors (`1` Voting)** | Folded across `E-04` (`AI Infrastructure`) and `E-05` (`AI Systems`) | Replaces dedicated silicon vendor entitlement with proposed required Board-wide TEE/attestation competence (`Competency #10`), reducing single-chip-vendor leverage. |
| **`C-06` Independent Auditors (`1` Voting)** | Split into `E-02` (`Finance, Accounting & Audit`) + `E-07` (`Assurance & Certification`) | Separates IFRS/US GAAP Foundation financial oversight cleanly from technical conformity-assessment governance (`D5`). |
| **`C-07` Academic Research (`1` Voting)** | Evolves into `E-03` (`Standards & Institutional Governance`) + academic overlap in `E-09` | Prioritizes international SDO/accreditation governance (`ANSI`, `ISO/IEC`, `IEEE`) over generic research representation. |
| **`C-08` Regulatory Observer (`1` Non-Voting)** | Converts into voting `E-09` (`Public Interest & Regulatory Governance`) | Gives public-interest oversight formal voting weight — **Trade-off:** sitting government officials frequently face statutory bans against taking fiduciary voting board seats, favouring former regulators or public-interest foundation directors for `E-09`. |
| *(New in Model B)* | `E-01` **Independent Chair** | Eliminates governance optics of rotating Board leadership among commercial supply-side executives. |
| *(New in Model B)* | `E-06` **Energy & Infrastructure Economics** | Connects `SCIP` tariff indexing and `STD-60` energy attribution directly to Board strategy (`SRC-004` Sec. 9.1). |

---

## 4. Direct Implications for `SAR-UD-002`, `D5`, `D9` (`SAR-UD-018`) & `SAR-UD-022`

| Unresolved Item | Existing Scope ([UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md)) | Structural Impact of `Model A` vs. `Model B` | Required Governance Action *(Not Yet Resolved)* |
| :--- | :--- | :--- | :--- |
| **`SAR-UD-002`** (*Signatories, Quorum, Charter Mechanics & Lab Accreditation*) | `SRC-001` specifies 8 seats and `>66%` ratification without naming founding signatories, Charter amendment votes, or recusal quorum math. | Adopting `Model B` amends Article 3.1 directly (`8 -> 9 -> 11` seats), shifts `>66%` ratification counts (`5/7` -> `6/9` -> `8/11`), and converts Seat 8 from non-voting observer to voting Governor. | Founding authority must specify **Charter amendment rules** and recusal quorum rules before creating or filling any `Model B` seat. |
| **`D5` (`SAR-UD-018` / `SRC-005` Decision 2)** (*Certification Independence*) | Requires separating standards setting from testing, accreditation, and commercial delivery (`SRC-001` Sec. 3.3, `SRC-004` Sec. 10). | Under `Model A`, combined supplier seats (`Cloud 2 + Hardware 1`) equal `42.9%` (`3/7`) of voting Governors, increasing scrutiny of any Board role in `Certification Division` budgets or Tier 2 Appeals. `Model B` lowers supplier share (`<= 22–33%`) and separates `E-07` (`Assurance`) from `E-01` (`Chair`), **subject to strict non-interference rules**. | Board (`D5`) must ratify an immutable institutional firewall barring Board interference in individual `SIDPA-A`/`B`/`C` badges or lab accreditations under either model. |
| **`D9` (`SAR-UD-018` / `SRC-004` Sec. 11)** (*Institutional Model & Secretariat Resourcing*) | Weighs consortium vs. incorporated Foundation + `Secretariat (proposed)`. | `Model B`'s nine specialized roles presuppose a legally incorporated non-profit Foundation, diversified funding caps, and a staffed Secretariat. Deploying Model B onto an unfunded unincorporated consortium adds overhead without operational capacity. | Founding authority (`D9`) must settle legal vehicle, domicile, funding caps, and Secretariat staffing ahead of `Model B` transition. |
| **`SAR-UD-022`** (*Charter `8-Seat` vs. `9–11 Voting` Board Evolution*) | Logged in [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) to prevent silent Charter replacement. | Preserves transparent traceability between `SRC-001` `Model A` and `Proposed` `Model B` (`SAR-GOV-002`/`003`). | Remains `Unresolved` until Founding Authority either affirms `Model A` permanently or enacts a formal `Model B` Charter Amendment Resolution. |

---

## 5. Recommended Staged Bridge Strategy *(Proposed — Pending Founding Decision)*

1. **Stage 1 — Immediate Execution Within `Model A` (`C-01`–`C-08`):** Initiate Wave 1–3 onboarding strictly inside the 8-seat Charter model, using targeted sub-profiles (`C-03` Institutional Finance CFO, `C-04` Enterprise AI CTO, `C-07` SDO-experienced academic leader, `C-06` Global Audit Partner) to achieve near-complete competency matrix coverage without amending `SRC-001`.
2. **Stage 2 — Founding Institutional Decisions (`SAR-UD-002` / `D5` / `D9`):** Once seated Founding Governors and member signatories establish legal bylaws, Secretariat funding, and `Certification Division` firewalls (`D5`), table **Model B** formally as a Charter Amendment Resolution (`SAR-UD-022`).
3. **Stage 3 — Contingent `Model B` (`9` -> `11` Seat Transition):** Only after formal Charter amendment and Phase 3 multi-party demonstrator (`D8`) milestones confirm institutional scale, onboard standalone `E-01` Independent Chair, `E-06` Energy, `E-08` Capital Markets, and voting `E-09` Public Interest seats cleanly on staggered tranches.

---

## 6. Traceability & Revision History

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `governed_by` | `SAR-GOV-001` | [GOVERNANCE.md](../GOVERNANCE.md) | `Structural Baseline` |
| `references` | `SRC-001` | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) | `Explicit` *(Sec. 3.1, 3.3, 6.1)* |
| `analyzes_open` | `SAR-GOV-UD-001` | [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md) | `Explicit` *(`SAR-UD-002`, `SAR-UD-018` `D5`/`D9`, `SAR-UD-022`)* |
| `supports` | `SAR-GOV-002`, `SAR-GOV-004` | [SAR-GOV-002](./SAR-GOV-002-board-recruitment-and-selection-framework.md), [SAR-GOV-004](./SAR-GOV-004-governor-independence-and-conflict-policy.md) | `Proposed` |

| Version | Date | Author / Steward | Summary of Change |
| :--- | :--- | :--- | :--- |
| `0.1.0-proposed` | `2026-12-15` | Institutional Governance Track | Initial comparative governance paper (`Model A` vs. `Model B`) linked to `SAR-UD-002`, `D5`, `D9`, and `SAR-UD-022`. |
