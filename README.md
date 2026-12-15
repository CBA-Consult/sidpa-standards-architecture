# SIDPA Standards Architecture Repository (SAR)

> **Repository Status:** Phase 1 Source Baseline Ingestion (`0.2.0`) — Controlled Structural Baseline + Non-Ratified Source Extractions
> **Document-Generation Automation:** Deferred (per [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md))

This repository (`CBA-Consult/sidpa-standards-architecture`) serves as the canonical **Standards Architecture Repository (SAR)** for SIDPA. It maintains strict separation between SAR structural governance rules, source-extracted domain material, and formally ratified SIDPA domain standards.

---

## Three-Tier Classification Discipline

| Classification | Meaning | Phase 1 Status |
| :--- | :--- | :--- |
| **Repository Structural Baseline** | SAR directory taxonomy, metamodel, templates, and governance procedures. | Active (`0.2.0`) |
| **Source-Extracted / Candidate** | Faithfully extracted from registered sources (`SRC-001`, `SRC-002`, `SRC-003`) with document, section, and page provenance. Non-ratified. | Populated (`SRC-001`–`SRC-003`) |
| **Formally Ratified SIDPA Standard** | Requires $\ge 2$-cloud interoperability testing and $>66\%$ Board of Governors supermajority (`SRC-001` Sec. 6.1, p. 15). | **None ratified in Phase 1** |
| **Unresolved Decision** | Open governance questions, missing standalone specs, or cross-document conflicts preserved explicitly in [UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md). | Active (`SAR-UD-001`–`SAR-UD-015`) |

---

## Repository Map

```text
sidpa-standards-architecture/
├── README.md                                   # Repository entry point & orientation
├── GOVERNANCE.md                               # Institutional governance & three-tier classification rules
├── CHANGELOG.md                                # Controlled repository change history
│
├── 00-institutional-governance/                # Source Register, ingested source records, & unresolved decisions
├── 01-architecture/                            # Architecture metamodel & object identifier rules
├── 02-standards-catalogue/                     # Initial SIDPA standards register (Source-Extracted)
├── 03-technical-specifications/                # Hardware TEE attestation, manifest schema & MCP specs
├── 04-data-and-evidence-model/                 # IPC, IDU, algorithmic waste & three-ledger model
├── 05-assurance-and-certification/             # SIDPA-A/B/C tiers, month-end audit, circuit-breakers & canary probes
├── 06-implementation-architecture/             # TEE telemetry pipeline, accounting daemon & MCP execution boundaries
├── 07-market-and-institutional-applications/   # IPCA–IPCD grading, transfer pricing, project finance & regulation
│
├── 08-traceability/                            # Requirements-to-standards traceability matrix
├── 09-architecture-decisions/                  # Architecture Decision Records (SAR-ADR-*)
├── 10-templates/                               # Controlled architecture object templates
└── 99-archive/                                 # Superseded, retired, or historical artefacts
```

---

## Key Entry Points

- **Governance & Change Control:** [GOVERNANCE.md](./GOVERNANCE.md)
- **Controlled Source Register:** [00-institutional-governance/SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md)
- **Unresolved Decisions Register:** [00-institutional-governance/UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md)
- **Architecture Metamodel:** [01-architecture/METAMODEL.md](./01-architecture/METAMODEL.md)
- **Standards Register:** [02-standards-catalogue/STANDARDS_REGISTER.md](./02-standards-catalogue/STANDARDS_REGISTER.md)
- **Traceability Matrix:** [08-traceability/TRACEABILITY_MODEL.md](./08-traceability/TRACEABILITY_MODEL.md)
- **Foundational ADR:** [09-architecture-decisions/SAR-ADR-001.md](./09-architecture-decisions/SAR-ADR-001.md)
- **Object Template:** [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](./10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md)
- **Change History:** [CHANGELOG.md](./CHANGELOG.md)
