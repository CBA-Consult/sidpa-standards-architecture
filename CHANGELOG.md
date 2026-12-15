# Changelog

All notable changes to the **SIDPA Standards Architecture Repository (SAR)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and repository releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) as defined in [GOVERNANCE.md](./GOVERNANCE.md).

---

## [Unreleased]

- Apply approved Phase 1.1 quality review corrections (`F-01`–`F-14` in `05-assurance-and-certification/SAR-ASR-002-phase-1-1-source-baseline-quality-review.md`).
- Confirm repository taxonomy/hierarchy alignment (`SAR-UD-017`) and ingest remaining referenced companion sources (`SIDPA Future Recommendations — Executive Summary`, `WEF energy-readiness mapping`) under `SAR-UD-016`.
- Resolve open governance, formula, schema, and Board decisions (`SAR-UD-001`–`SAR-UD-019`).
- Revisit document-generation automation once core architecture objects and approval gates stabilize (deferred per `SAR-ADR-001`).

---

## [0.3.1-review] - 2026-12-15 — Phase 1.1 Source Baseline Quality Review

### Added
- **Controlled Quality Review Report (`05-assurance-and-certification/`):**
  - Added `SAR-ASR-002-phase-1-1-source-baseline-quality-review.md` (`Proposed`) auditing commit `077d600` across fidelity, provenance, ID/cross-reference consistency, explicit-vs-inferred separation, unresolved-decision completeness, and normative language, logging proposed corrections `F-01`–`F-14` without rewriting existing baseline files.

---

## [0.3.0] - 2026-12-15 — SRC-004 Master Architecture & Standards Roadmap v2.0 Ingestion

### Added
- **Source Registration & Extraction (`00-institutional-governance/`):**
  - Registered `SRC-004` (*SIDPA / Intelligence Capital Markets: Master Architecture & Standards Roadmap v2.0*, 19 pp., `Strategic proposal — not a ratified standard`) in `SOURCE_REGISTER.md` and added page-indexed extraction in `00-institutional-governance/sources/SRC-004-master-architecture-and-standards-roadmap-v2.md`.
- **Proposed Extensions (`02-standards-catalogue/`, `08-traceability/`):**
  - Added `SAR-STD-041` (`STD-41` SLA Settlement & Transfer Pricing), `Proposed` entries `SAR-STD-060` (`STD-60` Energy Accounting Profile) and `SAR-STD-070` (`STD-70` Infrastructure Finance Reporting Profile), and `SAR-STD-080` (`IOA` unresolved boundary slot) in `STANDARDS_REGISTER.md` alongside `SRC-004` portfolio cross-references (`STD-00`–`STD-70`).
  - Added `SAR-REQ-025`–`SAR-REQ-027` in `08-traceability/TRACEABILITY_MODEL.md` and cross-referenced `SRC-004` caveats (including GAAP/IFRS disclaimer, hash-vs-legal compliance note, and candidate canary parameter caveat).
- **Unresolved Decisions (`00-institutional-governance/UNRESOLVED_DECISIONS.md`):**
  - Logged `SAR-UD-016` through `SAR-UD-019` (unattached companion sources, taxonomy/ID alignment, Board Decisions `D1`–`D9`, `IOA` boundary) and recorded `SRC-004` Sec. 12.1's clarification on `SAR-UD-007` (22-week PoC duration).

---

## [0.2.0] - 2026-12-15 — Phase 1 Source Baseline Ingestion (`SRC-001`–`SRC-003`)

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
- Updated `GOVERNANCE.md`, `01-architecture/METAMODEL.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, `README.md`, `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, and `00-institutional-governance/UNRESOLVED_DECISIONS.md` (`SAR-UD-001`–`SAR-UD-015`).

---

## [0.1.0] - 2026-12-15

### Added
- Initial SAR foundation: `README.md`, `GOVERNANCE.md`, `CHANGELOG.md`, `00-institutional-governance/`, `01-architecture/METAMODEL.md`, `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, `09-architecture-decisions/SAR-ADR-001.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and directory scaffolds (`03`–`07`, `99`).
