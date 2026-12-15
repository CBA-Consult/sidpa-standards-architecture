# SIDPA Standards Architecture Metamodel

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ARC-MM-001` |
| **Classification** | `Source Baseline` |
| **Version** | `0.1.0` |
| **Last Updated** | `2026-12-15` |
| **Template Reference** | [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](../10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md) |

---

## 1. Purpose

This metamodel defines the canonical object types, identifiers, metadata attributes, lifecycle states, and structural relationships used across the **SIDPA Standards Architecture Repository (SAR)**. All controlled artefacts across domains `00`–`09` MUST conform to these conventions.

---

## 2. Controlled Architecture Object Types

| Prefix | Object Type | Primary Directory | Description |
| :--- | :--- | :--- | :--- |
| `SAR-GOV` | Governance Rule / Policy | `00-institutional-governance/` | Institutional mandates, roles, change control, and unresolved decision registers. |
| `SAR-ARC` | Architecture Artefact | `01-architecture/` | Metamodels, structural viewpoints, and cross-domain architectural principles. |
| `SAR-STD` | Standard Entry | `02-standards-catalogue/` | Normative or candidate standard registered in the SIDPA standards catalogue. |
| `SAR-SPEC` | Technical Specification | `03-technical-specifications/` | Detailed protocol, schema, interface, or conformance specifications. |
| `SAR-EVM` | Data & Evidence Object | `04-data-and-evidence-model/` | Canonical data models, evidence schemas, and provenance definitions. |
| `SAR-ASR` | Assurance / Certification Object | `05-assurance-and-certification/` | Audit criteria, test assertions, verification protocols, and certification profiles. |
| `SAR-IMP` | Implementation Pattern | `06-implementation-architecture/` | Reference architectures, integration patterns, and deployment blueprints. |
| `SAR-APP` | Market / Institutional Profile | `07-market-and-institutional-applications/` | Sectoral adoption profiles, institutional mappings, and operational guidance. |
| `SAR-REQ` | Traceable Requirement | `08-traceability/` | Normative or institutional requirement linked to standards and verification. |
| `SAR-ADR` | Architecture Decision Record | `09-architecture-decisions/` | Immutable decision record capturing context, decision, and consequences. |

> **Identifier Pattern:** `SAR-<TYPE>-<NNN>` (e.g., `SAR-ADR-001`, `SAR-STD-001`). Sub-objects may append `-<SUB>` where needed (e.g., `SAR-GOV-UD-001`).

---

## 3. Mandatory Object Metadata

Every controlled architecture object MUST declare a metadata block at the top of the document:

1. **Object ID** (`SAR-<TYPE>-<NNN>`)
2. **Title** (concise, unambiguous name)
3. **Classification / Status**:
   - `Baseline` — Ratified source baseline
   - `Proposed` — Candidate / draft awaiting ratification
   - `Unresolved` — Explicit open decision or gap
   - `Superseded` — Replaced by a newer controlled object (must cite replacement ID)
   - `Retired` — Archived in `99-archive/` and no longer active
4. **Version** (Semantic Version `MAJOR.MINOR.PATCH`)
5. **Owner / Steward** (responsible governance role or working group)
6. **Last Updated** (`YYYY-MM-DD`)
7. **Traceability Links** (upstream drivers/requirements and downstream specifications/ADRs)

---

## 4. Canonical Relationship Model

```text
Institutional Driver / Requirement (SAR-REQ)
        │
        ▼  [satisfied_by]
Registered Standard (SAR-STD) ◄──── [governed_by] ──── Governance / ADR (SAR-GOV / SAR-ADR)
        │
        ├──► [specified_in] ──── Technical Specification (SAR-SPEC)
        ├──► [evidenced_by] ──── Data & Evidence Model (SAR-EVM)
        ├──► [assured_by]   ──── Assurance & Certification (SAR-ASR)
        ├──► [realized_by]  ──── Implementation Architecture (SAR-IMP)
        └──► [applied_in]   ──── Market / Institutional Application (SAR-APP)
```

### Standard Relationship Verbs

| Relationship | Source -> Target | Meaning |
| :--- | :--- | :--- |
| `satisfied_by` | `SAR-REQ -> SAR-STD` | A requirement is addressed by a catalogued standard. |
| `governed_by` | `Any -> SAR-GOV / SAR-ADR` | An artefact operates under a governance rule or architecture decision. |
| `specified_in` | `SAR-STD -> SAR-SPEC` | A standard's normative technical detail is defined in a specification. |
| `evidenced_by` | `SAR-STD / SAR-SPEC -> SAR-EVM` | Compliance relies on defined evidence and data structures. |
| `assured_by` | `SAR-STD / SAR-SPEC -> SAR-ASR` | Conformance is verified through defined assurance/certification criteria. |
| `realized_by` | `SAR-SPEC -> SAR-IMP` | Technical specification is implemented using an implementation pattern. |
| `applied_in` | `SAR-STD / SAR-IMP -> SAR-APP` | Pattern or standard is tailored for a market or institutional context. |
| `supersedes` | `New Object -> Old Object` | Replaces an earlier controlled object moved to `99-archive/`. |

---

## 5. Boundary & Anti-Drift Rules

1. **No Unclassified Normative Claims:** Text without an explicit `Baseline` / `Proposed` / `Unresolved` classification MUST NOT be treated as normative.
2. **No Orphan Specifications:** Any `SAR-SPEC` promoted to `Baseline` MUST trace to at least one `SAR-STD` and `SAR-REQ`.
3. **Human-Readable First:** Per [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md), Markdown tables and structured headers are the canonical representation while automation remains deferred.
