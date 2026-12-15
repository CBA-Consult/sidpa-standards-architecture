# SIDPA Standards Architecture Repository (SAR)

> **Repository Status:** Initial Foundation (`0.1.0`) — Controlled Baseline & Governance Scaffold
> **Document-Generation Automation:** Deferred (per agreed SAR sequencing; see [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md))

This repository (`CBA-Consult/sidpa-standards-architecture`) serves as the canonical **Standards Architecture Repository (SAR)** for SIDPA. It establishes the controlled structural, governance, metamodel, traceability, and decision-record baseline required before authoring normative domain specifications or introducing automated publication pipelines.

---

## Classification Discipline

Every artefact in this repository MUST explicitly declare its epistemic and governance status so readers never confuse approved baseline material with exploratory drafts or open questions:

| Classification | Meaning | Change Authority |
| :--- | :--- | :--- |
| **Source Baseline** | Verified structural, governance, or normative baseline accepted into the controlled repository. | Formal change control (see [GOVERNANCE.md](./GOVERNANCE.md)). |
| **Proposal** | Candidate architecture, standard, or specification awaiting review and ratification. | Author / working draft; non-normative until promoted. |
| **Unresolved Decision** | Open governance, scope, or technical question explicitly recorded for resolution. | Tracked in [UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md) or ADRs. |

---

## Repository Map

```text
sidpa-standards-architecture/
├── README.md                                   # Repository entry point & orientation
├── GOVERNANCE.md                               # Institutional governance & change control rules
├── CHANGELOG.md                                # Controlled repository change history
│
├── 00-institutional-governance/                # Governance charter, roles, & unresolved decisions register
├── 01-architecture/                            # Architecture metamodel & cross-cutting structural rules
├── 02-standards-catalogue/                     # Initial SIDPA standards register & classification
├── 03-technical-specifications/                # Normative technical specifications (scaffold)
├── 04-data-and-evidence-model/                 # Evidence, data structures, & provenance models (scaffold)
├── 05-assurance-and-certification/             # Conformance, audit, & certification frameworks (scaffold)
├── 06-implementation-architecture/             # Reference implementation & deployment patterns (scaffold)
├── 07-market-and-institutional-applications/   # Institutional & market adoption profiles (scaffold)
│
├── 08-traceability/                            # Requirements-to-standards traceability model
├── 09-architecture-decisions/                  # Architecture Decision Records (SAR-ADR-*)
├── 10-templates/                               # Controlled architecture object templates
└── 99-archive/                                 # Superseded, retired, or historical artefacts
```

---

## Key Entry Points

- **Governance & Change Control:** [GOVERNANCE.md](./GOVERNANCE.md)
- **Open & Unresolved Decisions:** [00-institutional-governance/UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md)
- **Architecture Metamodel:** [01-architecture/METAMODEL.md](./01-architecture/METAMODEL.md)
- **Standards Register:** [02-standards-catalogue/STANDARDS_REGISTER.md](./02-standards-catalogue/STANDARDS_REGISTER.md)
- **Traceability Model:** [08-traceability/TRACEABILITY_MODEL.md](./08-traceability/TRACEABILITY_MODEL.md)
- **Foundational ADR:** [09-architecture-decisions/SAR-ADR-001.md](./09-architecture-decisions/SAR-ADR-001.md)
- **Object Template:** [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](./10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md)
- **Release & Change History:** [CHANGELOG.md](./CHANGELOG.md)

---

## Sequencing Note

In accordance with [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md), this initial foundation deliberately prioritizes **clear institutional governance, a canonical metamodel, and explicit traceability** in plain version-controlled Markdown. Document-generation automation (e.g., static site builders, PDF/DOCX renderers, or CI publication workflows) is **deferred** until the baseline structure and core standards catalogue are stabilized.
