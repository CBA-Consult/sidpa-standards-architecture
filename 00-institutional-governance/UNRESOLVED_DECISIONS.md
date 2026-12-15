# Unresolved Decisions Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-GOV-UD-001` |
| **Classification** | `Unresolved Decision` Register |
| **Last Updated** | `2026-12-15` |

---

## Purpose

Per [GOVERNANCE.md](../GOVERNANCE.md), the SAR explicitly separates verified **Source Baseline** facts from **Proposals** and **Unresolved Decisions**. This register records open institutional, scope, and architectural questions so they are never implicitly assumed or obscured in normative text.

---

## Active Unresolved Decisions

| Decision ID | Topic | Question / Gap | Impacted Areas | Target Resolution Path | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SAR-UD-001` | **Formal SIDPA Scope & Programme Charter** | Confirm the canonical expansion, institutional mandate, and formal boundary of SIDPA for inclusion in the normative baseline. | `README.md`, `GOVERNANCE.md`, `00-institutional-governance/` | Ratify institutional charter document and update `00-institutional-governance/`. | `Unresolved` |
| `SAR-UD-002` | **Named Governance Roles & Sign-off Quorum** | Identify named stewards, approving bodies, branch protection rules, and PR review quorum requirements for `Baseline` promotion. | `GOVERNANCE.md`, GitHub repository settings | Confirm with institutional owners (`CBA-Consult` / governance committee). | `Unresolved` |
| `SAR-UD-003` | **Initial Standards Register Population** | Supply the authoritative list of initial SIDPA standards, external normative references, and version baselines to populate `02-standards-catalogue/STANDARDS_REGISTER.md`. | `02-standards-catalogue/`, `08-traceability/` | Curate baseline register entries via controlled PR. | `Unresolved` |
| `SAR-UD-004` | **Requirement Taxonomy & Upstream Sources** | Define the authoritative requirement identifiers (`SAR-REQ-*`) and upstream legal/institutional mandates feeding the traceability model. | `08-traceability/` | Ratify requirement source list and populate traceability matrix. | `Unresolved` |
| `SAR-UD-005` | **Document-Generation Automation Trigger Criteria** | Define the readiness gate (e.g., number of stabilized standards/specs, schema maturity) that triggers Phase 2 automation tooling. | `09-architecture-decisions/SAR-ADR-001.md` | Author follow-up ADR (`SAR-ADR-002+`) when Phase 1 baseline stabilizes. | `Unresolved (Deferred)` |

---

## Resolution Protocol

When an item above is resolved:
1. Record the ratified outcome in an ADR (`09-architecture-decisions/`) or baseline governance document.
2. Update the item's `Status` to `Resolved` with a link to the ratifying artefact (or move closed historical tables to `99-archive/` when retired).
3. Update `CHANGELOG.md`.
