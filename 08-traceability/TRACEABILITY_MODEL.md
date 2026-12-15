# Requirements & Standards Traceability Model

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-TRC-001` |
| **Classification** | `Source Baseline` (Model & Structural Links) / `Unresolved` where domain requirements are pending |
| **Version** | `0.1.0` |
| **Last Updated** | `2026-12-15` |
| **Metamodel Reference** | [01-architecture/METAMODEL.md](../01-architecture/METAMODEL.md) |

---

## 1. Purpose

This document defines how institutional, regulatory, and operational **requirements (`SAR-REQ-*`)** trace cleanly through **standards (`SAR-STD-*`)**, **technical specifications (`SAR-SPEC-*`)**, **evidence models (`SAR-EVM-*`)**, **assurance criteria (`SAR-ASR-*`)**, **implementation patterns (`SAR-IMP-*`)**, **applications (`SAR-APP-*`)**, and **architecture decisions (`SAR-ADR-*`)**.

---

## 2. Traceability Chain & Rules

```text
[SAR-REQ-*] ──satisfied_by──► [SAR-STD-*] ──specified_in──► [SAR-SPEC-*]
                                   │                              │
                                   ├──evidenced_by──► [SAR-EVM-*] │
                                   ├──assured_by────► [SAR-ASR-*] │
                                   ├──realized_by─────────────────┴──► [SAR-IMP-*]
                                   └──applied_in─────────────────────► [SAR-APP-*]
```

### Mandatory Integrity Rules

1. **Bidirectional Accountability:** Every `Baseline` standard MUST trace upward to at least one requirement or governance mandate, and every `Baseline` specification/assurance artefact MUST trace to at least one standard.
2. **Explicit Gap Visibility:** Missing links MUST be marked `TBD` or linked to an open entry in [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) rather than omitted.
3. **Decision Linkage:** Structural changes to traceability links or domains MUST cite the governing `SAR-ADR-*`.

---

## 3. Initial Foundation Traceability Matrix

| Requirement ID | Driver / Requirement Summary | Status | Standard (`02`) | Governance / ADR (`00` / `09`) | Downstream Domain Artefacts (`03`–`07`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-REQ-001` | Maintain strict distinction between ratified baseline, proposals, and unresolved decisions. | `Baseline` | `SAR-STD-000` | [GOVERNANCE.md](../GOVERNANCE.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) | Applies repository-wide (`00`–`99`). |
| `SAR-REQ-002` | Standardize controlled architecture objects, identifiers, and lifecycle states. | `Baseline` | `SAR-STD-001` | [METAMODEL.md](../01-architecture/METAMODEL.md) | [Object Template](../10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md). |
| `SAR-REQ-003` | Provide auditable end-to-end linkage between requirements, standards, evidence, and assurance. | `Baseline` | `SAR-STD-002` | [TRACEABILITY_MODEL.md](./TRACEABILITY_MODEL.md) | Domains `03`–`07` *(pending population per `SAR-UD-004`)*. |
| `SAR-REQ-004` | Defer document-generation automation until baseline governance and catalogue stabilize. | `Baseline` | `SAR-STD-000` | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) | Tracked under `SAR-UD-005`. |
| `SAR-REQ-010+` | *Domain-specific normative requirements (technical, evidence, assurance, implementation, market).* | `Unresolved` | `SAR-STD-010`–`050` | `SAR-UD-003`, `SAR-UD-004` | Pending source baseline ingestion (`03`–`07`). |

---

## 4. Maintenance Protocol

- Update this matrix whenever a `SAR-REQ-*`, `SAR-STD-*`, or `SAR-ADR-*` object is added, promoted to `Baseline`, or retired.
- When the register grows beyond manageable single-table size, split domain matrices into separate files within `08-traceability/` under a follow-up ADR.
