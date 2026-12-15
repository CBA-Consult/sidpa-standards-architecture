# Changelog

All notable changes to the **SIDPA Standards Architecture Repository (SAR)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and repository releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) as defined in [GOVERNANCE.md](./GOVERNANCE.md).

---

## [Unreleased]

- Execute Workstream A resolution ADRs (`SAR-ADR-003+`) closing `[PROVISIONAL]` tags on `SAR-UD-008`–`014`, `017`, `018` (`D1`–`D9`), and `020` ahead of the Phase 3 Standards Candidate Readiness Review.
- Ingest remaining referenced companion sources (`SIDPA Future Recommendations — Executive Summary`, `WEF energy-readiness mapping`) under `SAR-UD-016` once supplied.
- Revisit document-generation automation once architecture objects, ownership, and approval gates are stabilized (deferred per `SAR-ADR-001`).

---

## [0.5.0-phase3] - 2026-12-15 — Phase 3 Architecture Decisions, SAR-TST Extension & Standalone Spec Package

### Added
- **Architecture Decision (`09-architecture-decisions/SAR-ADR-002.md`):**
  - Defined Phase 3 Scope and Sequencing with parallel **Workstream A** (decisions & standalone normative specs) and **Workstream B** (`SAR-TST` verification architecture), provisional drafting guardrails, and the Standards Candidate Readiness convergence gate.
- **`SAR-TST` Metamodel & Template Extension (`01-architecture/`, `10-templates/`):**
  - Extended `METAMODEL.md` (`0.3.0`) with `SAR-TST` (`Test Case / Conformance Test Vector`), `verified_by` / `verifies` relationships, and end-to-end `requirements -> standards -> specifications -> controls -> tests -> evidence` linkage.
  - Added `10-templates/CONFORMANCE_TEST_CASE_AND_VECTOR_TEMPLATE.md`.
- **Standalone Provisional Normative Spec Drafts (`03-technical-specifications/`, `Draft` — non-ratified):**
  - `SAR-SPEC-002-ipc-specification-v1.md` (`IPC Specification v1.0`, `STD-10`)
  - `SAR-SPEC-003-idu-specification-v1.md` (`IDU Specification v1.0`, `STD-30`)
  - `SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md` (`IAF Standard 101`, `STD-20`)
  - `SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md` (`IAF Standard 102`, `STD-21`)
- **Initial Executable Conformance Test Vectors (`05-assurance-and-certification/tests/`, `Proposed` `Draft`):**
  - `SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md`
  - `SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md`

### Changed
- Updated `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, `03-technical-specifications/README.md`, `05-assurance-and-certification/README.md`, `09-architecture-decisions/README.md`, and `10-templates/README.md` to link Phase 3 deliverables while keeping zero domain standards marked `Ratified`.

---

## [0.4.0-assessment] - 2026-12-15 — Phase 2 Architecture Baseline Consolidation & Readiness Assessment

### Added
- **Phase 2 Consolidation & Readiness Deliverable (`05-assurance-and-certification/`):**
  - Added `SAR-ASR-003-phase-2-architecture-baseline-consolidation-and-readiness-assessment.md` (`Proposed`) documenting remote verification of `c2961a7`, full 31-file object inventory and metamodel check, bidirectional traceability gap analysis (noting missing standalone specs and `SAR-TST-*` test-vector layer), architecture consistency summary (`SAR-UD-001`–`020`), ownership/authority mapping, explicit exclusions (`IOA`, deferred automation, external GAAP/bankability/legal claims), and readiness tiers/exit gates.

---

## [0.3.1] - 2026-12-15 — Phase 1.1 Source Baseline Remediation

### Changed
- **Controlled Remediation of Findings `F-01`–`F-14` (preserving `SAR-ASR-002` unmodified):**
  - **Source Authority (`SOURCE_REGISTER.md`):** Added explicit authority distinction separating `SRC-001`–`SRC-003` (Phase 1 baseline inputs) from `SRC-004` (`Proposed` strategic roadmap).
  - **Broken Identifiers & Relationship Direction (`F-07`, `F-08`, `F-09`, `F-10`):** Replaced retired `SAR-STD-051` and `SAR-REQ-021` in `SAR-APP-001` with `SAR-STD-041`, `SAR-STD-070`, `SAR-REQ-022`, `SAR-REQ-024`, and `SAR-REQ-026`; added `STD-32` alias annotations on `SAR-STD-022`; updated upward relationship direction in `METAMODEL.md`, `CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and `03`–`07` domain objects from `satisfied_by` to `satisfies` with `Inferred (SAR requirement mapping grounded in SRC-*)` provenance.
  - **Fidelity, Provenance & Accounting/Legal/Bankability Caveats (`F-01`–`F-06`):** Noted optional `quality_score` (`SRC-001` p. 11) in `SRC-001-sidpa-charter.md` and `SAR-SPEC-001`; noted yield numerator variants and added `SRC-004` Sec. 7.1 GAAP/IFRS non-recognition warning in `SAR-EVM-001`; updated `SRC-003 Sec. 01–04` provenance in `STANDARDS_REGISTER.md` and `SAR-EVM-001`; added `SRC-004` provenance plus non-bankability and legal-compliance disclaimers in `SAR-APP-001`.
  - **Normative Language Qualification (`F-13`, `F-14`):** Added non-ratified qualification banners across `03`–`07` domain objects, qualified extracted `MUST`/`mandatory` statements as attributed source-derived text, and changed `"Year-1 Mandatory"` in `STANDARDS_REGISTER.md` to `SRC-001 Sec. 7.3 Year-1 Deliverable`.
  - **Unresolved Decisions (`F-11`, `F-12`):** Expanded `SAR-UD-014` (`quality_score` vs. `V`/`U` linkage) and added `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` vs. `NVIDIA H100` hardware scope) in `UNRESOLVED_DECISIONS.md` and `TRACEABILITY_MODEL.md`.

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
