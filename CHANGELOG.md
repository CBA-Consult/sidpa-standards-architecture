# Changelog

All notable changes to the **SIDPA Standards Architecture Repository (SAR)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and repository releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) as defined in [GOVERNANCE.md](./GOVERNANCE.md).

---

## [Unreleased]

- Populate ratified SIDPA domain standards in `02-standards-catalogue/STANDARDS_REGISTER.md`.
- Resolve open governance and baseline definition items in `00-institutional-governance/UNRESOLVED_DECISIONS.md`.
- Revisit document-generation automation once core baseline artefacts stabilize (deferred per `SAR-ADR-001`).

---

## [0.1.0] - 2026-12-15

### Added
- **Repository Entry Point:** Initial `README.md` with repository map, classification discipline, and sequencing notes.
- **Institutional Governance:** `GOVERNANCE.md` and `00-institutional-governance/` including an explicit register of unresolved decisions (`UNRESOLVED_DECISIONS.md`).
- **Architecture Metamodel:** `01-architecture/METAMODEL.md` defining controlled object types, ID conventions, lifecycle states, and structural relationships.
- **Standards Catalogue:** `02-standards-catalogue/STANDARDS_REGISTER.md` establishing the initial SIDPA standards register structure.
- **Traceability:** `08-traceability/TRACEABILITY_MODEL.md` defining end-to-end linkage between requirements, standards, specifications, evidence, assurance, and ADRs.
- **Architecture Decisions:** `09-architecture-decisions/SAR-ADR-001.md` recording the initial SAR repository foundation and deferral of document-generation automation.
- **Templates:** `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md` for uniform authoring of controlled artefacts.
- **Supporting Domain Scaffolds:** Initial README anchors for `03-technical-specifications/`, `04-data-and-evidence-model/`, `05-assurance-and-certification/`, `06-implementation-architecture/`, `07-market-and-institutional-applications/`, and `99-archive/`.
- **Change Control:** Initialized `CHANGELOG.md`.
