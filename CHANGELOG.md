# Changelog

All notable changes to the **SIDPA Standards Architecture Repository (SAR)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and repository releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) as defined in [GOVERNANCE.md](./GOVERNANCE.md).

---

## [Unreleased]

- Resolve cross-document conflicts and missing standalone specifications logged in `00-institutional-governance/UNRESOLVED_DECISIONS.md` (`SAR-UD-001`–`SAR-UD-015`).
- Revisit document-generation automation once Phase 1 baseline artefacts stabilize (deferred per `SAR-ADR-001`).

---

## [0.2.0] - 2026-12-15 — Phase 1 Source Baseline Ingestion

### Added
- **Controlled Source Register & Ingested Source Records (`00-institutional-governance/`):**
  - `SOURCE_REGISTER.md` registering `SRC-001` (SIDPA Charter, 17 pp.), `SRC-002` (SIA Three-Ledger Operational Blueprint, 18 pp.), and `SRC-003` (Agent & Sub-Agent Governance Without vs. With MCP Tools, 2 pp.).
  - Page-indexed faithful ingestion records under `00-institutional-governance/sources/`.
- **Source-Extracted Domain Artefacts (`03`–`07`, non-ratified):**
  - `03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md`
  - `04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md`
  - `05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md`
  - `06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md`
  - `07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md`

### Changed
- **Three-Tier Epistemic Separation:** Updated `GOVERNANCE.md`, `01-architecture/METAMODEL.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and `README.md` to separate `Repository Structural Baseline`, `Source-Extracted` (non-ratified), and `Ratified` domain standards, aligned with `SRC-001` Sec. 6.1 lifecycle rules.
- **Standards Catalogue (`02-standards-catalogue/STANDARDS_REGISTER.md`):** Populated `SAR-STD-010` through `SAR-STD-051` as `Source-Extracted` entries with Charter Working Group ownership and exact provenance; zero domain standards marked `Ratified`.
- **Traceability Matrix (`08-traceability/TRACEABILITY_MODEL.md`):** Populated `SAR-REQ-010` through `SAR-REQ-024` linking `SRC-001`–`SRC-003` to `SAR-STD-*`, downstream domain objects, and open `SAR-UD-*` items.
- **Unresolved Decisions (`00-institutional-governance/UNRESOLVED_DECISIONS.md`):** Logged `SAR-UD-006` through `SAR-UD-015` capturing PoC duration contradiction, JSON schema/TCB divergences, missing `IAF-101`/`IAF-102` standalone specs, valuation unit mismatch, acronym collisions, and MCP integration gaps.

---

## [0.1.0] - 2026-12-15

### Added
- Initial SAR foundation: `README.md`, `GOVERNANCE.md`, `CHANGELOG.md`, `00-institutional-governance/`, `01-architecture/METAMODEL.md`, `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, `09-architecture-decisions/SAR-ADR-001.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and directory scaffolds (`03`–`07`, `99`).
