# SRC-004: SIDPA Master Architecture & Standards Roadmap (Version 2.0)

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-004` |
| **Document Title** | *SIDPA / Intelligence Capital Markets: Master Architecture & Standards Roadmap — Version 2.0 (Supporting Strategy Document)* |
| **Author / Date** | CBa Consult · `15 December 2026` |
| **Page Count** | 19 pages |
| **Source Declared Status** | `Strategic proposal — not a ratified standard` (`Proposed for Board and Standards Council review`; creates no new normative requirement) |
| **SAR Classification** | `Source-Extracted` (Proposal Record — Non-Ratified) |
| **Ingestion Date** | `2026-12-15` |

---

## Section-by-Section Faithful Extraction

### Cover & Document Control (pp. 1–2)
- **Prepared for:** SIDPA leadership and institutional stakeholders; **Prepared by:** CBa Consult (`15 December 2026`).
- **Baseline sources listed (p. 2):** `SIA Operational Blueprint` (`SRC-002`), `SIDPA Consortium Charter` (`SRC-001`), `Agent & Sub-Agent Governance brief` (`SRC-003`).
- **Companion referenced (p. 2):** `SIDPA Future Recommendations — Executive Summary` *(not yet ingested — see `SAR-UD-016`)*.
- **Three Epistemic Status Labels (pp. 2–3):**
  - `BASELINE`: Explicitly present in supplied SIDPA source documents (`SRC-001`, `SRC-002`, `SRC-003`).
  - `PROPOSED`: Recommended extension or clarification; not yet an existing SIDPA requirement.
  - `DECISION`: Matter requiring formal approval by the Board, Standards Council, or appropriate legal/accounting authority.

### Section 1–2 — Purpose & Executive Direction (pp. 3–4)
- **Purpose (p. 3):** Supporting architecture and implementation roadmap for `SIDPA Future Recommendations Executive Summary`; not a ratified standard, legal opinion, accounting policy, certification rulebook, or claim of external recognition.
- **Six Objectives (p. 4):** Institutional legitimacy, Measurement reproducibility, Trusted evidence, Accounting consistency, Interoperable adoption, Finance readiness.
- **Recommendation / Control Note (p. 4):** Make **measurement reproducibility** the first institutional objective and **IAF/SIA** the first operational proof point. Defer claims of GAAP/IFRS acceptance, market liquidity, bankability, and certification recognition until independently demonstrated.

### Section 3 — Source Baseline & Principles (p. 5)
- Summarizes `SRC-001`–`SRC-003` baseline elements (Five Constitutional Principles, Four WGs, Three Ledgers, Execution Manifest, Waste Taxonomy $W_{\text{loop}}/W_{\text{context}}/W_{\text{spec}}$, Agent Accounting with/without MCP, Governance, Lifecycle & `SIDPA-A/B/C`).

### Section 4 — Target Architecture (p. 6)
- **Six Logical Layers (p. 6):** (1) Stakeholders & governance, (2) Standards portfolio, (3) Implementation & evidence, (4) Validation & normalisation, (5) Three-ledger accounting, (6) Assurance & use.
- **Five Domains & Standards Owners (p. 6):** Capacity & compute economics (`WG-1 / SCIP`), Trust & provenance (`WG-2 / SSI`), Accounting & reconciliation (`WG-3 / IAF`), Benchmarks & market interfaces (`WG-4 / SII`), Certification (`Certification Division`).
- **Control Note (p. 6):** SIDPA certifies conformance to published measurement, evidence, and accounting requirements — not universal truth/usefulness of model outputs. Semantic quality assessment (`IOA`) is not established as a core baseline layer.

### Section 5 — Standards Portfolio & Deliverables (p. 7)
Organizes 13 version-controlled work products with priorities and owners:
- `STD-00` Charter & Governance (`Board / Secretariat · P0`)
- `STD-10` IPC Specification (`WG-1 · P0`)
- `STD-11` SCIP Methodology (`WG-1 · P1`)
- `STD-20` SSI & Attestation (`WG-2 · P0`)
- `STD-21` Execution Manifest (`WG-2 + WG-3 · P0`)
- `STD-30` IDU Specification (`WG-3 · P0`)
- `STD-31` IAF Three-Ledger (`WG-3 · P0`)
- `STD-32` Agent/MCP Profile (`WG-2 + WG-3 · P1`) *(note ID divergence vs Phase 1 `SAR-STD-022` — see `SAR-UD-017`)*
- `STD-40` SII Benchmark Methodology (`WG-4 · P2`)
- `STD-41` Settlement & Transfer Pricing (`WG-4 · P2`)
- `STD-50` Conformance Scheme (`Certification Division · P1`)
- `STD-60` Energy Accounting Profile (`WG-1 + WG-3 · proposed`)
- `STD-70` Infrastructure Finance Profile (`WG-4 + finance specialists · proposed`)
- **Section 5.1 Normative Hierarchy (p. 7):** (1) Constitutional & governance instruments, (2) Core standards, (3) Technical specifications, (4) Implementation profiles, (5) Conformance & assurance documents, (6) Informative guidance.

### Section 6 — Canonical Data & Evidence Model (`Proposed`, p. 8)
- Proposes 11 canonical entities (`Provider / Consumer`, `Infrastructure / Node`, `Model / Runtime`, `Workload / Task`, `Transaction / Run`, `Agent / Sub-agent / Tool`, `Delivery record`, `Waste record`, `Capacity record`, `Cost / energy record`, `Accounting close`) and 6 core rules (Confidentiality, Integrity, Completeness, Time & ordering, Append-only Corrections, Portability).
- **Control Note (p. 8):** Hashes prove commitment only; GDPR/EU AI Act compliance requires broader technical, organisational, and legal controls.

### Section 7 — SIA / IAF Accounting Specification Notes (p. 9)
- Flags mandatory reconciliation of $\text{IDU}_{\text{gross}} = V \times \Omega \times U$ and $\text{IDU}_{\text{net}} = V \times \Omega \times U - W$, dimensional consistency, and operational definitions of $V$, $\Omega$, $U$, $W_{\text{loop}}$, $W_{\text{context}}$, $W_{\text{spec}}$.
- **Control Note (p. 9):** Do not present Intelligence Yield as a recognised GAAP or IFRS accounting measure; formal recognition requires separate accounting-framework analysis and auditor judgement.
- **Section 7.3 Period Close (p. 9):** 8-step close workflow (freeze reporting period -> validate manifests -> reconcile Ledger 1 -> reconcile Ledger 2 -> allocate Ledger 3 costs -> calculate yield/unit cost/transfer pricing -> generate exceptions/restatements -> lock period close).

### Section 8 — Agent, Sub-Agent & MCP Profile (`STD-32`, p. 10)
- Recommends making `STD-32` a **profile of the core IAF** rather than a separate accounting system.
- **Control Note (p. 10):** Numerical canary thresholds (`< 0.01%`) and examples in `SRC-003` are candidate parameters requiring empirical validation, not universal normative thresholds.

### Section 9 — Energy & Infrastructure Finance Extensions (`Proposed`, p. 11)
- **9.1 Energy Accounting Profile (`proposed`, `STD-60`):** Facility/IT load/node/workload metering boundaries, PUE methodology, kWh per gross/net IDU, metered vs estimated energy uncertainty, optional workload shifting.
- **9.2 Infrastructure Finance Reporting Profile (`proposed`, `STD-70`):** 5 reporting layers (Contracted capacity, Utilisation/delivery, Energy/cost, Revenue/cash flow, Debt metrics `DSCR`/`LLCR`/`PLCR`). Notes `50 MW` case remains pilot-specific.

### Section 10 — Assurance, Certification Independence & IOA Boundary (p. 12)
- Operationalizes `SIDPA-A`, `SIDPA-B`, `SIDPA-C` with recommended evidence packages, assessor impartiality, risk-based surveillance, and separation from financial statement audits.
- **10.1 IOA Boundary (`unresolved proposal`, p. 12):** Intelligence Output Assurance (`IOA`) is *not* part of the accepted baseline in `SRC-001` or `SRC-002`; Board must decide (`D6`) whether IOA remains outside SIDPA, becomes an optional profile, or lives under a separate framework.

### Section 11–14 — Institutional Model, Roadmap, KPIs & Risks (pp. 13–16)
- **Sec. 11 (p. 13):** Retains Charter tri-partite governance + adds **Secretariat (`proposed`)** for programme operations, document control, and publication.
- **Sec. 12 (p. 14):** 6-phase planning roadmap (`0–3m Mobilise` through `36–60m Market readiness`). Clarifies Charter PoC (`Sec. 12.1`): preserve Weeks 1–6 / 7–14 / 15–22 PoC sequence, **do not describe it as a 90-day programme (stated duration is 22 weeks)**.
- **Sec. 13 (p. 15):** 8 KPI dimensions (Standards delivery, Interoperability, Evidence quality, Accounting integrity, Adoption, Assurance, Energy profile, Institutional independence).
- **Sec. 14 (p. 16):** 11 principal risks and mitigations (measurement ambiguity, formula inconsistency, attestation overclaim, vendor capture, certification conflict, premature financialisation, accounting recognition risk, privacy/sovereignty, standards fragmentation, energy attribution uncertainty, funding dependence).

### Section 15–17 — Board Decisions (`D1`–`D9`), First 90-Day Plan & Limitations (pp. 17–19)
- **Sec. 15 (`D1`–`D9`, p. 17):** Nine explicit decisions required from the Board (`D1` Architecture baseline, `D2` IAF v1.0 status, `D3` Formula semantics, `D4` Manifest v1.0, `D5` Certification independence, `D6` IOA position, `D7` Energy/finance profiles, `D8` Demonstrator, `D9` Institutional model). Emphasizes immediate Board action is approving work programme/decision gates, **not** declaring v2.0 ratified.
- **Sec. 16 (p. 18):** First 90-day action plan (`Days 1–15` through `Day 90 gate`) + narrow first pilot scope (1 provider, 1 enterprise owner, 1 assurance partner across single-model, non-MCP multi-agent, and MCP state-changing tasks).
- **Sec. 17 (p. 19):** Source register & explicit legal/regulatory/GAAP/bankability disclaimers.
