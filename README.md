# SIDPA Standards Architecture Repository (SAR)

> **Repository Status:** Technical Convergence Baseline Frozen at `0.7.4-phase3.4` (`WP-4` Gate 1 Open) · Isolated Governance & Source Extensions at `0.7.4-phase3.4+src.1` (`+docs.1`)
> **Formally Ratified Domain Standards:** **`0`** *(Governance constitution and domain standardization remain unratified)*
> **Document-Generation Automation:** Deferred (per [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md))

This repository (`CBA-Consult/sidpa-standards-architecture`) serves as the canonical **Standards Architecture Repository (SAR)** for SIDPA. It maintains a strict institutional separation between repository structural rules, faithful unratified source extractions (`SRC-001`–`SRC-020`), proposed governance and technical work in review, and formally ratified domain standards.

---

## Governance & Epistemic Classification Status

| Classification | Scope & Epistemic Meaning | Current Status |
| :--- | :--- | :--- |
| **Repository Structural Baseline** | Directory taxonomy, metamodel ([`SAR-ARC-MM-001`](./01-architecture/METAMODEL.md) `v0.3.3`), controlled templates, and repository governance rules ([`SAR-GOV-001`](./GOVERNANCE.md) `v0.2.2`). | Active (`Accepted` repo baseline: `SAR-ADR-001`, `SAR-ADR-002`) |
| **Source-Extracted Corpus** | Faithfully indexed, non-ratified extractions of the Charter, Operational Blueprint, Agent/MCP brief, Roadmap/Executive Summary, Pilot Charter, Worked Quantitative Model, and Economic Series Volumes I–V (`SRC-001`–`SRC-020`). | Populated in [SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md) (`SRC-004` & `SRC-005` explicitly tagged `Proposed`) |
| **Proposed Governance & Technical Work** | Unratified institutional governance package (`SAR-GOV-002`–`004`), technical interface ADRs (`SAR-ADR-003`–`005`), provisional specification drafts (`SAR-SPEC-001`–`005`), conformance vectors (`SAR-TST-001`–`002`), and Phase 3.4 WG evidence/convergence (`WP-1`–`WP-4`). | `Proposed` / `Draft` (`WP-4` Gate 1 open; `Model A` retained in `SAR-GOV-002`–`004`) |
| **Formally Ratified SIDPA Standard** | Requires multi-cloud interoperability testing ($\ge 2$ independent environments) and $>66\%$ Board of Governors supermajority once Foundation governance is constituted (`SRC-001` Sec. 6.1, p. 15; `SAR-UD-002`). | **`0` Ratified** *(No Foundation body or `SMA` is claimed operationally constituted)* |
| **Unresolved Decisions** | Open governance conflicts, Charter seat evolution (`Model A` vs. `Model B`), unit/formula discrepancies, schema gaps, and blocked test vectors logged explicitly in [UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md). | Active (`SAR-UD-001`–`SAR-UD-022`; `SAR-TST-002-03` **BLOCKED**) |

---

## Where the Programme Currently Stands

1. **Institutional Governance & Board Recruitment (`00-institutional-governance/` — Isolated Track):**
   - Preserves the eight-seat `SRC-001` Charter composition (**Model A**, including a non-voting `Regulatory Observer`) as the active institutional baseline while documenting a nine-to-eleven voting Governor evolution (**Model B**) separately under `SAR-UD-022`.
   - Landing points for prospective Board / co-founder reviewers:
     - [GOVERNANCE.md](./GOVERNANCE.md) — Three-tier SAR epistemic and change-control constitution (`SAR-GOV-001`)
     - [SAR-GOV-002](./00-institutional-governance/SAR-GOV-002-board-recruitment-and-selection-framework.md) — *SIDPA Standards Foundation: Board Recruitment and Governor Selection Framework v1.0* (`Proposed` / `Draft`)
     - [SAR-GOV-003](./00-institutional-governance/SAR-GOV-003-board-composition-and-governance-evolution-options.md) — *Board Composition & Governance Evolution Options (`Model A` vs. `Model B`)* (`Proposed` / `Draft`)
     - [SAR-GOV-004](./00-institutional-governance/SAR-GOV-004-governor-independence-and-conflict-policy.md) — *Governor Independence, Conflict-of-Interest & Institutional Safeguards Policy* (`Proposed` / `Draft`)
     - [SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md) (`SRC-001`–`SRC-020`) & [UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md) (`SAR-UD-001`–`SAR-UD-022`)

2. **Technical Standards & Gate 1 Convergence (`03`–`05`, `09` — Held Frozen at `0.7.4-phase3.4`):**
   - Three core `Proposed` interface ADRs remain pending WG review and Board `D3`/`D4` action: [SAR-ADR-003](./09-architecture-decisions/SAR-ADR-003.md) (Manifest v1.0 Schema), [SAR-ADR-004](./09-architecture-decisions/SAR-ADR-004.md) (IPC/IDU/Waste/Yield Semantics), and [SAR-ADR-005](./09-architecture-decisions/SAR-ADR-005.md) (Agent, Sub-Agent & MCP Boundary / `STD-32`).
   - Phase 3.4 Working-Group technical evidence ([WP-1](./05-assurance-and-certification/work-packages/WP-1-wg1-ipc-rc-cf-scip-evidence.md), [WP-2](./05-assurance-and-certification/work-packages/WP-2-wg2-manifest-profiles-replay-evidence.md) + [Candidate JSON Schema](./05-assurance-and-certification/work-packages/WP-2-idu-attestation-manifest.schema.json), [WP-3](./05-assurance-and-certification/work-packages/WP-3-wg3-idu-waste-cost-reconciliation-evidence.md)) is consolidated in [WP-4 (`v0.2.0`, Gate 1 Open)](./05-assurance-and-certification/work-packages/WP-4-cross-wg-discrepancy-and-interface-disposition-register.md) awaiting signed `WG-1`, `WG-2`, and `WG-3` dispositions prior to `WP-5` verification.

3. **Active Scope & Assurance Guardrails:**
   - **Blocked Test Integrity:** [SAR-TST-002-03](./05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) stays **BLOCKED** pending signed source-owner and `WG-3` disposition of `SAR-UD-010` and `SAR-UD-021`.
   - **Verification Separation:** Test design (`SAR-TST`), execution evidence (`SAR-TER`), and independent conformance assessment (`SAR-ASR`) remain strictly separated ([METAMODEL.md](./01-architecture/METAMODEL.md)).
   - **External Boundaries:** Intelligence Output Assurance (`IOA`) remains outside the core baseline pending Board Decision `D6` (`SAR-UD-019`); accounting/underwriting walkthroughs remain source models, not US GAAP/IFRS recognition or established bankability (`SRC-004` Sec. 7.1, 9.2, 17).

---

## Repository Map

```text
sidpa-standards-architecture/
├── README.md                                   # Repository entry point, current status & reviewer orientation
├── GOVERNANCE.md                               # Institutional governance & three-tier classification rules (SAR-GOV-001)
├── CHANGELOG.md                                # Controlled repository release & change history
│
├── 00-institutional-governance/                # Source Register (SRC-001–020), SAR-UD-001–022, & SAR-GOV-002–004
├── 01-architecture/                            # Architecture metamodel (SAR-ARC-MM-001) & object identifier rules
├── 02-standards-catalogue/                     # Initial SIDPA standards register (SAR-STD-000–080; 0 ratified)
├── 03-technical-specifications/                # Draft TEE/Manifest, IPC, IDU, IAF-101 & IAF-102 specs (SAR-SPEC-001–005)
├── 04-data-and-evidence-model/                 # IPC, IDU, algorithmic waste & three-ledger model (SAR-EVM-001)
├── 05-assurance-and-certification/             # Assessments (SAR-ASR-001–005), tests (SAR-TST-001–002) & WP-1–WP-4
├── 06-implementation-architecture/             # TEE telemetry pipeline, accounting daemon & MCP boundaries (SAR-IMP-001)
├── 07-market-and-institutional-applications/   # IPCA–IPCD grading, transfer pricing & finance notes (SAR-APP-001)
│
├── 08-traceability/                            # Bidirectional requirements-to-standards traceability (SAR-TRC-001)
├── 09-architecture-decisions/                  # Architecture Decision Records (SAR-ADR-001–005) & Review Record
├── 10-templates/                               # Controlled architecture object template
└── 99-archive/                                 # Superseded, retired, or historical artefacts
```

---

## Key Entry Points

- **Governance & Three-Tier Rules:** [GOVERNANCE.md](./GOVERNANCE.md)
- **Board Recruitment & Governance Evolution Package (`Proposed`):** [00-institutional-governance/README.md](./00-institutional-governance/README.md) · [SAR-GOV-002](./00-institutional-governance/SAR-GOV-002-board-recruitment-and-selection-framework.md) · [SAR-GOV-003](./00-institutional-governance/SAR-GOV-003-board-composition-and-governance-evolution-options.md) · [SAR-GOV-004](./00-institutional-governance/SAR-GOV-004-governor-independence-and-conflict-policy.md)
- **Controlled Source Register (`SRC-001`–`SRC-020`):** [00-institutional-governance/SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md)
- **Unresolved Decisions Register (`SAR-UD-001`–`SAR-UD-022`):** [00-institutional-governance/UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md)
- **Architecture Metamodel & Standards Catalogue:** [01-architecture/METAMODEL.md](./01-architecture/METAMODEL.md) · [02-standards-catalogue/STANDARDS_REGISTER.md](./02-standards-catalogue/STANDARDS_REGISTER.md)
- **Technical Specifications & Assurance / Gate 1 Register:** [03-technical-specifications/README.md](./03-technical-specifications/README.md) · [05-assurance-and-certification/README.md](./05-assurance-and-certification/README.md) · [WP-4 Convergence Register](./05-assurance-and-certification/work-packages/WP-4-cross-wg-discrepancy-and-interface-disposition-register.md)
- **Traceability & ADRs:** [08-traceability/TRACEABILITY_MODEL.md](./08-traceability/TRACEABILITY_MODEL.md) · [09-architecture-decisions/README.md](./09-architecture-decisions/README.md) · [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md)
- **Object Template & Change History:** [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](./10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md) · [CHANGELOG.md](./CHANGELOG.md)
