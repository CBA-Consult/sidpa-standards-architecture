# Institutional Governance — SIDPA Standards Architecture Repository (SAR)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-GOV-001` |
| **Classification** | `Source Baseline` (Repository Structure & Rules) / `Unresolved Decisions` flagged where pending |
| **Version** | `0.1.0` |
| **Effective Date** | `2026-12-15` |
| **Authority** | Repository Maintainers / SIDPA Governance Body *(formal charter pending — see `SAR-UD-001`)* |

---

## 1. Purpose and Scope

This document establishes the institutional governance rules for the **SIDPA Standards Architecture Repository (SAR)**. It defines:

1. How repository artefacts are classified and controlled;
2. The strict separation between **Source Baseline**, **Proposals**, and **Unresolved Decisions**;
3. Roles, decision authority, and change-control procedures;
4. Sequencing constraints, including the explicit deferral of document-generation automation.

---

## 2. Epistemic & Lifecycle Classification

All documents and controlled objects inside the SAR MUST carry an explicit status header conforming to [01-architecture/METAMODEL.md](./01-architecture/METAMODEL.md) and [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](./10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md).

### 2.1 Primary Classifications

1. **Source Baseline (`Baseline`)**
   - Represents verified, agreed repository structure, ratified standards entries, or approved architecture decisions.
   - May not be altered without a tracked commit, PR/review record (once branch protection is active), and an updated [CHANGELOG.md](./CHANGELOG.md) entry.
2. **Proposal (`Proposed`)**
   - Represents candidate additions, draft technical specifications, or proposed standards entries not yet ratified.
   - MUST be labelled `Proposed` in its metadata header and MUST NOT be cited as normative baseline.
3. **Unresolved Decision (`Unresolved`)**
   - Represents an explicit gap, ambiguity, or governance/architectural choice that has not yet been decided.
   - MUST NOT be silently resolved by assumption or unreviewed prose. Every unresolved decision MUST be logged in [00-institutional-governance/UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md) or captured as a `Proposed` ADR in [09-architecture-decisions/](./09-architecture-decisions/).

### 2.2 Retirement & Archival

- Controlled objects are **never silently deleted**.
- Superseded or retired artefacts transition to `Superseded` or `Retired` status and are relocated to [99-archive/](./99-archive/) with backward-reference metadata preserved.

---

## 3. Repository Authority & Roles

> **Governance Note (`Unresolved`):** Formal named individuals, institutional signatories, and quorum rules remain open under `SAR-UD-002` in [UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md). Until ratified, the roles below define structural responsibilities.

| Role | Responsibility |
| :--- | :--- |
| **Repository Custodian** | Maintains repository integrity, branch/access controls, `CHANGELOG.md`, and adherence to the metamodel. |
| **Architecture Authority** | Reviews and approves changes to `01-architecture/`, `08-traceability/`, and `09-architecture-decisions/`. |
| **Domain Stewards** | Curate proposals and normative specifications within domains `02` through `07`. |
| **Contributors** | Author `Proposed` objects and submit traceability updates via controlled changes. |

---

## 4. Change Control & Versioning

1. **Semantic Versioning for Repository Baseline:**
   - `MAJOR`: Breaking changes to the metamodel, directory taxonomy, or governance rules.
   - `MINOR`: Addition of new ratified standards, ADRs, domains, or specifications.
   - `PATCH`: Editorial clarifications, typo fixes, or metadata corrections that do not alter normative intent.
2. **Changelog Requirement:**
   - Every committed baseline change MUST be summarized in [CHANGELOG.md](./CHANGELOG.md).
3. **Traceability Requirement:**
   - Every normative specification (`03`–`07`) promoted from `Proposed` to `Baseline` MUST map to at least one requirement/standard in [02-standards-catalogue/STANDARDS_REGISTER.md](./02-standards-catalogue/STANDARDS_REGISTER.md) via [08-traceability/TRACEABILITY_MODEL.md](./08-traceability/TRACEABILITY_MODEL.md).

---

## 5. Sequencing & Deferred Automation Policy

Consistent with [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md):

- **Phase 1 (Current):** Repository structure, governance discipline, metamodel, initial register, traceability model, and templates in plain Markdown.
- **Deferred:** Automated document generation, rendering pipelines (HTML/PDF/DOCX), schema validation CI bots, and external portal publishing. No build scripts or generator toolchains are introduced in this baseline.
