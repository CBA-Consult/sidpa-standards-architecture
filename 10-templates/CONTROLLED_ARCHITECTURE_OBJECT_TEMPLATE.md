# Controlled Architecture Object Template

> **Instructions:** Copy this template when creating a new controlled artefact in domains `00`–`08`. Replace bracketed placeholders (`<...>`) and remove instructional notes before committing. Never conflate `Structural Baseline`, `Source-Extracted`, and `Ratified`.

---

```markdown
# <SAR-TYPE-NNN>: <Concise Object Title>

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-<TYPE>-<NNN>` |
| **Object Type** | `<Governance / Architecture / Standard / Specification / Evidence / Assurance / Implementation / Application / Requirement>` |
| **Classification** | `<Structural Baseline | Source-Extracted | Ratified | Proposed | Unresolved | Deprecated | Superseded | Archived>` |
| **Charter Lifecycle Stage** | `<N/A | Draft | Candidate Standard | Ratified Standard | Deprecated Standard | Archived Standard>` |
| **Source Provenance** | `<SRC-NNN, Section X.Y, pp. A–B (or N/A)>` |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `<Repository Custodian | WG-1..4 | Certification Division | TBD>` |
| **Last Updated** | `<YYYY-MM-DD>` |
| **Governing ADR / Policy** | `<SAR-ADR-001 or applicable link>` |

---

## 1. Purpose & Scope

<Describe what this object defines, its domain boundaries, and what is explicitly out of scope.>

---

## 2. Epistemic Basis: Explicit Source vs. Inferred vs. Unresolved

- **Explicitly Stated in Source:** <Cite exact provisions, formulas, schemas, or rules directly stated in `SRC-*` with section/page numbers.>
- **Inferred Structural Mappings:** <Clearly flag any architectural grouping or cross-domain link inferred during SAR curation.>
- **Proposed Extensions:** <List any candidate additions not present in the source baseline.>
- **Unresolved Decisions:** <Reference `SAR-UD-*` IDs in `00-institutional-governance/UNRESOLVED_DECISIONS.md`.>

---

## 3. Normative / Extracted Content

<Provide the extracted or proposed specification, model, criteria, or pattern here with page-level provenance.>

---

## 4. Traceability

| Relationship | Target ID | Target Path | Provenance / Basis |
| :--- | :--- | :--- | :--- |
| `satisfies` / `specifies` | `<SAR-REQ-... / SAR-STD-...>` | `<relative path>` | `<Explicit | Inferred (SAR mapping)>` |
| `specified_in` / `assured_by` | `<SAR-...>` | `<relative path>` | `<Explicit | Inferred>` |

---

## 5. Revision History

| Version | Date | Author / Steward | Summary of Change |
| :--- | :--- | :--- | :--- |
| `0.1.0` | `<YYYY-MM-DD>` | `<Name / Role>` | Initial extraction (`Source-Extracted`). |
```
