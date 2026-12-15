# Initial SIDPA Standards Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-STD-REG-001` |
| **Classification** | `Source Baseline` (Register Schema & Initial Repository Anchors) / `Proposed` & `Unresolved` items explicitly marked |
| **Version** | `0.1.0` |
| **Last Updated** | `2026-12-15` |
| **Related Decisions** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md), [SAR-UD-003](../00-institutional-governance/UNRESOLVED_DECISIONS.md) |

---

## 1. Purpose

This register provides the canonical inventory of SIDPA standards and foundational normative anchors. Entries MUST clearly distinguish **ratified `Baseline`** standards from **`Proposed`** candidates and **`Unresolved`** placeholders awaiting domain source confirmation.

---

## 2. Foundation Structural Anchors (`Baseline`)

These foundational repository-level standards govern the SAR itself as of `0.1.0`:

| ID | Title | Domain | Classification | Version | Owner | Source / Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-000` | SAR Repository Governance & Classification Standard | `00` Governance | `Baseline` | `0.1.0` | Repository Custodian | [GOVERNANCE.md](../GOVERNANCE.md) |
| `SAR-STD-001` | SAR Controlled Object Metamodel & Identifier Standard | `01` Architecture | `Baseline` | `0.1.0` | Architecture Authority | [METAMODEL.md](../01-architecture/METAMODEL.md) |
| `SAR-STD-002` | SAR Requirements & Standards Traceability Standard | `08` Traceability | `Baseline` | `0.1.0` | Architecture Authority | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) |

---

## 3. Domain Standards Register (`Proposed` / Pending Source Baseline)

> **Important (`SAR-UD-003`):** Domain-specific SIDPA standards across domains `03`–`07` have **not** been pre-populated with unverified external titles or synthetic norms. The slots below establish the controlled register structure ready for verified domain baseline ingestion.

| ID | Title | Domain | Classification | Target Spec (`03`) | Evidence (`04`) | Assurance (`05`) | Notes / Open Dependency |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-STD-010` | *Technical Specification Standard Slot* | `03` Technical Specifications | `Unresolved` | `TBD` | `TBD` | `TBD` | Pending domain baseline population (`SAR-UD-003`). |
| `SAR-STD-020` | *Data & Evidence Standard Slot* | `04` Data & Evidence Model | `Unresolved` | `TBD` | `TBD` | `TBD` | Pending domain baseline population (`SAR-UD-003`). |
| `SAR-STD-030` | *Assurance & Certification Standard Slot* | `05` Assurance & Certification | `Unresolved` | `TBD` | `TBD` | `TBD` | Pending domain baseline population (`SAR-UD-003`). |
| `SAR-STD-040` | *Implementation Architecture Standard Slot* | `06` Implementation Architecture | `Unresolved` | `TBD` | `TBD` | `TBD` | Pending domain baseline population (`SAR-UD-003`). |
| `SAR-STD-050` | *Market & Institutional Application Profile Slot* | `07` Market & Institutional Applications | `Unresolved` | `TBD` | `TBD` | `TBD` | Pending domain baseline population (`SAR-UD-003`). |

---

## 4. Registration Rules

1. New standards enter the register as `Proposed` with a unique `SAR-STD-NNN` identifier.
2. Promotion to `Baseline` requires:
   - Complete metadata and owner assignment;
   - Linked upstream requirement(s) in [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md);
   - Governance approval per [GOVERNANCE.md](../GOVERNANCE.md).
3. Retired or replaced standards remain listed with status `Superseded` or `Retired` and link to their archived record in `99-archive/`.
