# Institutional Governance — SIDPA Standards Architecture Repository (SAR)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-GOV-001` |
| **Classification** | `Repository Structural Baseline` (SAR Rules) / Open institutional items tracked in `UNRESOLVED_DECISIONS.md` |
| **Version** | `0.2.2` |
| **Effective Date** | `2026-12-15` |
| **Authority** | Repository Maintainers (Structural Rules) / SIDPA Board of Governors per `SRC-001` Sec. 3.1 *(formal Charter ratification pending — see `SAR-UD-002`)* |

---

## 1. Purpose and Scope

This document establishes the institutional governance rules for the **SIDPA Standards Architecture Repository (SAR)**. It defines:

1. The strict three-tier epistemic and ratification separation across all SAR artefacts;
2. The distinction between **explicit source statements**, **inferred structural mappings**, and **unresolved decisions**;
3. Roles, decision authority, and change-control procedures grounded in [SRC-001](./00-institutional-governance/sources/SRC-001-sidpa-charter.md);
4. Sequencing constraints, including the explicit deferral of document-generation automation.

---

## 2. Three-Tier Classification & Provenance Discipline

All documents and controlled objects inside the SAR MUST carry an explicit classification header conforming to [01-architecture/METAMODEL.md](./01-architecture/METAMODEL.md) and [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](./10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md).

### 2.1 Primary Classifications

1. **Repository Structural Baseline (`Structural Baseline`)**
   - Applies **only** to the SAR's own directory layout, metamodel, templates, governance procedures, and repository ADRs.
   - Structural baseline status **does not** ratify any underlying SIDPA domain standard.
2. **Source-Extracted / Candidate Entry (`Source-Extracted`)**
   - Faithful extraction of definitions, rules, formulas, schemas, controls, or requirements from an authoritative source registered in [00-institutional-governance/SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md).
   - MUST include **document (`SRC-*`), section, and page provenance**.
   - MUST distinguish **explicitly stated** content from any **inferred** architectural linkage.
   - Remains non-ratified (`Candidate`) until formally approved under Section 3.
3. **Formally Ratified SIDPA Domain Standard (`Ratified`)**
   - Reserved strictly for domain standards approved after formal institutional governance is constituted. Under the **source-extracted Charter governance rule** (`SRC-001` Sec. 6.1, p. 15), ratification requires multi-party interoperability testing across $\ge 2$ independent cloud environments and $>66\%$ supermajority approval from the Board of Governors; referencing this Charter rule does **not** imply the Foundation's governance bodies are already constituted (`SAR-UD-002`).
   - **Current Status:** Zero domain standards are marked `Ratified`.

### 2.2 Proposals & Unresolved Decisions

- **Proposal (`Proposed`)**: New candidate material authored in the SAR not yet backed by ratified consensus or extending beyond existing source baselines.
- **Unresolved Decision (`Unresolved`)**: Any ambiguity, missing definition, unit mismatch, schema discrepancy, or cross-document conflict. Unresolved items MUST NEVER be silently harmonized or guessed; they MUST be logged in [00-institutional-governance/UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md).

### 2.3 Canonical Lifecycle Status Definitions & Charter Alignment (`SRC-001` Sec. 6.1)

To avoid overlap between ADR statuses, SAR epistemic tags, and the Charter's standards lifecycle (`SAR-UD-006`), the repository distinguishes:

| Status | Meaning & Scope |
| :--- | :--- |
| `Draft` | Under active development (`SAR-SPEC`, `SAR-TST`, working-group drafts). |
| `Proposed` | Submitted for consideration (`SAR-ADR`, strategic proposals, review records). |
| `Accepted` | Approved architectural or work-programme decision (`SAR-ADR` only; does **not** ratify a domain standard). |
| `Candidate Standard` | Stable specification undergoing conformance and multi-cloud interoperability validation (`SRC-001` Sec. 6.1). |
| `Ratified` | Formally approved domain standard (requires constituted governance + Charter criteria under `SRC-001` Sec. 6.1; **0 currently ratified**). |

`SRC-001` (Sec. 6.1, pp. 14–15) additionally defines post-ratification retirement states: **Deprecated Standard** (12-month migration window) and **Archived Standard** (preserved permanently in [99-archive/](./99-archive/)). *(Full harmonization across legacy SAR tags remains tracked under `SAR-UD-006`.)*

---

## 3. Institutional Governance Architecture (`Source-Extracted` Charter Model — `SRC-001` Sec. 3)

Per `SRC-001` (pp. 4–7), the proposed Consortium Charter specifies that the SIDPA Standards Foundation (operating through the **SIDPA Measurement Authority (SMA)**) separates oversight, specification drafting, and compliance verification across a tri-partite structure *(these Charter bodies are recorded as `Source-Extracted` governance design pending formal institutional constitution under `SAR-UD-002`)*:

| Body | Source Basis | Charter Role |
| :--- | :--- | :--- |
| **Board of Governors** | `SRC-001` Sec. 3.1 (p. 5) | Executive authority: charter amendments, final standards ratification (>66% supermajority), budget, high-level disputes. Comprises 8 seats: Cloud Providers (2), Enterprise Consumers (2), Hardware Vendors (1), Independent Auditors (1), Academic Research (1), Regulatory Observer (1, non-voting). |
| **Standards Council** | `SRC-001` Sec. 3.2 (pp. 5–6) | Technical specification engine managing four Working Groups: `WG-1` (Compute Capacity / SCIP), `WG-2` (Trust & Attestation / SSI), `WG-3` (Intelligence Accounting Framework / IAF), `WG-4` (Market Infrastructure / SII). |
| **Certification Division** | `SRC-001` Sec. 3.3 (p. 6) | Independent compliance arm: accredits testing labs, monitors auditor credentials, issues `SIDPA-A` / `SIDPA-B` / `SIDPA-C` badges. |
| **Three-Tier Appeals Panel** | `SRC-001` Sec. 3.3 (pp. 6–7) | Tier 1: Standards Council Review Panel; Tier 2: Board of Governors Review Committee; Tier 3: Independent External Review Panel (binding). |
| **Repository Custodian** | SAR Structural Baseline | Maintains SAR structural integrity, provenance discipline, `CHANGELOG.md`, and metamodel compliance. |

*(Named officeholders, branch protection settings, and quorum mechanics for SAR PR merges remain open under `SAR-UD-002`.)*

---

## 4. Change Control, IP & Versioning

1. **Semantic Versioning for SAR Repository Baseline:**
   - `MAJOR`: Breaking changes to the metamodel, directory taxonomy, or governance rules.
   - `MINOR`: Ingestion of new source baselines, ratified standards, ADRs, or domain specifications.
   - `PATCH`: Editorial clarifications or provenance corrections that do not alter normative intent.
2. **Changelog & Traceability Requirements:**
   - Every committed change MUST update [CHANGELOG.md](./CHANGELOG.md).
   - Every domain artefact MUST trace via [08-traceability/TRACEABILITY_MODEL.md](./08-traceability/TRACEABILITY_MODEL.md) to its source (`SRC-*`) and upstream requirements (`SAR-REQ-*`).
3. **IP & Licensing (`SRC-001` Sec. 6.2, p. 15):**
   - Reference implementations under permissive open-source licenses (Apache 2.0 or MIT equivalent); mandatory CLAs for contributors; Royalty-Free / FRAND commitments for Essential Patent Claims on Ratified Standards.

---

## 5. Sequencing & Deferred Automation Policy

Consistent with [SAR-ADR-001](./09-architecture-decisions/SAR-ADR-001.md):

- **Phase 1 (Current):** Source baseline ingestion, controlled catalogue population, first source-backed traceability matrix, and explicit unresolved-decision logging in plain Markdown.
- **Deferred:** Automated document generation, rendering pipelines (HTML/PDF/DOCX), schema validation CI bots, and external portal publishing.
