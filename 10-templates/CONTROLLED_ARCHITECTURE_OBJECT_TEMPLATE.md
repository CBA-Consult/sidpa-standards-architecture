# Controlled Architecture Object Template

> **Instructions:** Copy this template when creating a new controlled artefact in domains `00`–`08`. Replace bracketed placeholders (`<...>`) and remove instructional notes before committing. Never leave the classification ambiguous.

---

```markdown
# <SAR-TYPE-NNN>: <Concise Object Title>

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-<TYPE>-<NNN>` |
| **Object Type** | `<Governance / Architecture / Standard / Specification / Evidence / Assurance / Implementation / Application / Requirement>` |
| **Classification** | `<Baseline | Proposed | Unresolved | Superseded | Retired>` |
| **Version** | `0.1.0` |
| **Owner / Steward** | `<Role or Working Group>` |
| **Last Updated** | `<YYYY-MM-DD>` |
| **Governing ADR / Policy** | `<SAR-ADR-001 or applicable link>` |

---

## 1. Purpose & Scope

<Describe what this object defines, its domain boundaries, and what is explicitly out of scope.>

---

## 2. Source Baseline vs. Proposals & Unresolved Items

- **Source Baseline Basis:** <Cite ratified requirements, standards, or source documents.>
- **Proposed Elements:** <List any candidate/unratified provisions contained in this artefact.>
- **Unresolved Decisions:** <List open questions or reference `SAR-UD-*` IDs in `00-institutional-governance/UNRESOLVED_DECISIONS.md`.>

---

## 3. Normative / Structural Content

<Provide the core specification, model, criteria, or pattern here. Use unambiguous language (`MUST`, `SHOULD`, `MAY`) only for normative sections.>

---

## 4. Traceability

| Relationship | Target ID | Target Path | Notes |
| :--- | :--- | :--- | :--- |
| `satisfied_by` / `governed_by` | `<SAR-...>` | `<relative path>` | `<rationale>` |
| `evidenced_by` / `assured_by` | `<SAR-...>` | `<relative path>` | `<rationale>` |

---

## 5. Revision History

| Version | Date | Author / Steward | Summary of Change |
| :--- | :--- | :--- | :--- |
| `0.1.0` | `<YYYY-MM-DD>` | `<Name / Role>` | Initial draft (`Proposed`). |
```
