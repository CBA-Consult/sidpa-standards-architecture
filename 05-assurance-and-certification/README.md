# 05 — Assurance and Certification

| Attribute | Value |
| :--- | :--- |
| **Domain Code** | `05` |
| **Classification** | `Repository Structural Baseline` (Directory) / `Source-Extracted` & `Proposed` (Contents) |
| **Object Prefixes** | `SAR-ASR`, `SAR-TST`, `SAR-TER` |
| **Owner** | `Certification Division` |

---

## Contents

### Assurance & Assessment Records (`SAR-ASR-*`)
- [SAR-ASR-001: SMA Conformance Tiers, Audit Workflows, Circuit-Breakers & Canary Probes](./SAR-ASR-001-conformance-tiers-and-audit-controls.md) (`Source-Extracted`)
- [SAR-ASR-002: Phase 1.1 Source Baseline Quality Review & Proposed Corrections](./SAR-ASR-002-phase-1-1-source-baseline-quality-review.md) (`Proposed` Immutable Review Record)
- [SAR-ASR-003: Phase 2 Architecture Baseline Consolidation and Readiness Assessment](./SAR-ASR-003-phase-2-architecture-baseline-consolidation-and-readiness-assessment.md) (`Proposed` Immutable Consolidation Assessment)
- [SAR-ASR-004: Phase 3.3 Interface-Consistency Review (`SAR-ADR-003`, `SAR-ADR-004`, `SAR-ADR-005`)](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) (`Proposed` Cross-ADR Interface Matrix & Mathematical Consistency Review)
- [SAR-ASR-005: Phase 3.4 Execution Specification — Standards Candidate Preparation and Technical Validation](./SAR-ASR-005-phase-3-4-standards-candidate-preparation-and-validation-spec.md) (`Proposed` Validation Work Programme; Subordinate to Frozen `0.7.0-phase3`)

### Phase 3.4 Working-Group Technical Evidence & Convergence Packages (`WP-1`–`WP-4`, `Proposed`)
- [WP-1 (`WG-1 / SCIP`): Capacity (`IPC`), `RC`/`CF` Measurement & `SCIP` Normalization](./work-packages/WP-1-wg1-ipc-rc-cf-scip-evidence.md)
- [WP-2 (`WG-2 / SSI`): Platform Measurement Profiles, Replay/Key Lifecycle & Manifest v1.0 Schema](./work-packages/WP-2-wg2-manifest-profiles-replay-evidence.md) · [Candidate JSON Schema (`draft/2020-12`)](./work-packages/WP-2-idu-attestation-manifest.schema.json)
- [WP-3 (`WG-3 / IAF`): IDU Acceptance, Waste Conversion, Forensic Reconciliation & Cost Allocation](./work-packages/WP-3-wg3-idu-waste-cost-reconciliation-evidence.md)
- [WP-4 (`Cross-WG Convergence`): Discrepancy & Interface Disposition Register (`WP4-F-01`–`F-08`, `v0.2.0`, Gate 1 Open)](./work-packages/WP-4-cross-wg-discrepancy-and-interface-disposition-register.md)

### Conformance Test Cases & Test Vectors (`SAR-TST-*`)
- [SAR-TST-001: Conformance Test Cases & Vectors for IAF Standard 101 & 102 Gates](./tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md) (`Proposed` `Draft`)
- [SAR-TST-002: Conformance Test Vectors for IPC, IDU, Waste Isolation & Circuit-Breakers](./tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) (`Proposed` `Draft`)
