# SIDPA Standards Architecture Metamodel

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ARC-MM-001` |
| **Classification** | `Repository Structural Baseline` |
| **Version** | `0.3.3` |
| **Owner / Working Group** | `Architecture Authority` |
| **Last Updated** | `2026-12-15` |
| **Template Reference** | [10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md](../10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md) |

---

## 1. Purpose

This metamodel defines the canonical object types, identifiers, metadata attributes, provenance rules, classification tiers, and structural relationships used across the **SIDPA Standards Architecture Repository (SAR)**.

---

## 2. Controlled Architecture Object Types

| Prefix | Object Type | Primary Directory | Description |
| :--- | :--- | :--- | :--- |
| `SAR-SRC` | Source Document Record | `00-institutional-governance/` | Registered authoritative external/consortium input (`SRC-001`, `SRC-002`, etc.) with bibliographic and ingestion metadata. |
| `SAR-GOV` | Governance Rule / Policy | `00-institutional-governance/` | Institutional mandates, roles, change control, and unresolved decision registers (`SAR-UD-*`). |
| `SAR-ARC` | Architecture Artefact | `01-architecture/` | Metamodels, structural viewpoints, and cross-domain architectural principles. |
| `SAR-STD` | Standard Entry | `02-standards-catalogue/` | Normative or candidate standard registered in the SIDPA standards catalogue. |
| `SAR-SPEC` | Technical Specification | `03-technical-specifications/` | Detailed protocol, schema, interface, or conformance specifications. |
| `SAR-EVM` | Data & Evidence Object | `04-data-and-evidence-model/` | Canonical data models, ledger structures, evidence schemas, and provenance definitions. |
| `SAR-ASR` | Assurance / Certification Object | `05-assurance-and-certification/` | Independent conformance assessments, audit criteria, conformance tiers, reconciliation workflows, canary probes, and appeals. |
| `SAR-TST` | Test Case / Conformance Test Vector | `05-assurance-and-certification/tests/` | Test design: executable test cases, deterministic test vectors, expected results, and provisional acceptance criteria (distinct from execution records). |
| `SAR-TER` | Test Execution Record | `05-assurance-and-certification/executions/` | Observed test run: implementation under test, cloud/enclave environment, timestamp, actual outputs, and attached evidence hashes (distinct from `SAR-TST` and `SAR-ASR`). |
| `SAR-IMP` | Implementation Pattern | `06-implementation-architecture/` | Reference architectures, telemetry pipelines, MCP boundaries, and integration blueprints. |
| `SAR-APP` | Market / Institutional Profile | `07-market-and-institutional-applications/` | Pricing tiers, transfer pricing, project finance underwriting, and regulatory alignment profiles. |
| `SAR-REQ` | Traceable Requirement | `08-traceability/` | Normative or institutional requirement linked to sources, standards, and verification. |
| `SAR-ADR` | Architecture Decision Record | `09-architecture-decisions/` | Decision record capturing context, decision, and consequences. |

> **Identifier Pattern:** `SAR-<TYPE>-<NNN>` (e.g., `SAR-ADR-001`, `SAR-STD-010`, `SAR-SPEC-001`). Source documents use `SRC-<NNN>`.

---

## 3. Mandatory Object Metadata & Classification Tiers

Every controlled architecture object MUST declare a metadata block containing:

1. **Object ID** (`SAR-<TYPE>-<NNN>`)
2. **Title**
3. **Classification**:
   - `Structural Baseline` — Repository structure, metamodel, templates, and SAR governance mechanics only.
   - `Source-Extracted` — Faithfully extracted from registered sources (`SRC-*`); candidate/non-ratified.
   - `Draft` — Under active development (working-group specifications or test designs).
   - `Proposed` — Submitted for consideration (ADRs, strategic proposals, review records, or candidate extensions).
   - `Accepted` — Approved architectural or work-programme decision (`SAR-ADR` only; does not ratify a domain standard).
   - `Candidate Standard` — Stable specification undergoing conformance and multi-cloud interoperability validation (`SRC-001` Sec. 6.1).
   - `Ratified` — Reserved for formally approved SIDPA domain standards. Per the source-extracted Charter governance rule (`SRC-001` Sec. 6.1, p. 15), ratification requires multi-cloud ($\ge 2$ environments) interoperability and $>66\%$ Board of Governors supermajority approval; this rule remains source-extracted until the Foundation formally constitutes and adopts its governance arrangements (`SAR-UD-002`).
   - `Unresolved` — Explicitly flagged gap, ambiguity, or conflict requiring governance resolution.
   - `Deprecated` / `Superseded` / `Archived` — Lifecycle retirement states preserved in `99-archive/`.
4. **Source Provenance** (required for all `Source-Extracted` objects: `SRC-*`, section number, and page range)
5. **Version** (Semantic Version `MAJOR.MINOR.PATCH`)
6. **Owner / Working Group** (e.g., `WG-1 (SCIP)`, `WG-2 (SSI)`, `WG-3 (IAF)`, `WG-4 (SII)`, `Certification Division`)
7. **Last Updated** (`YYYY-MM-DD`)
8. **Traceability Links** (explicitly marking any `inferred` links separately from `explicit` source citations)

---

## 4. Canonical Relationship Model

```text
Authoritative Source (SRC-*)
        │
        ▼  [evidences]
Requirement (SAR-REQ) ──satisfied_by──► Standard (SAR-STD) ◄──governed_by── Governance / ADR (SAR-GOV / SAR-ADR)
                                             │
                                             ├──► [specified_in] ──► Technical Specification (SAR-SPEC)
                                             ├──► [evidenced_by] ──► Data & Evidence Model (SAR-EVM)
                                             ├──► [assured_by]   ──► Conformance Assessment (SAR-ASR)
                                             │                             ▲  [assessed_by]
                                             │                             │
                                             │       Test Design (SAR-TST) ──[executed_in]──► Test Execution Record (SAR-TER)
                                             ├──► [realized_by]  ──► Implementation Architecture (SAR-IMP)
                                             └──► [applied_in]   ──► Market / Institutional Application (SAR-APP)
```

> **Directionality & Verification Separation Rules:**
> - Downstream objects (`02`–`07`) pointing *upward* to a requirement (`SAR-REQ-*`) use `satisfies` (the inverse of `satisfied_by`).
> - `SAR-TST` defines **test design and expected results** (`verifies` -> `SAR-SPEC`/`SAR-REQ`); `SAR-TER` records **actual execution evidence** (`executed_in` from `SAR-TST`); `SAR-ASR` captures **independent conformance evaluation** (`assessed_by` from `SAR-TER`). Never conflate test design with execution evidence or formal certification.

---

## 5. Boundary & Anti-Drift Rules

1. **Provenance Before Ratification:** Extracting content from `SRC-*` produces a `Source-Extracted` artefact, never a `Ratified` standard.
2. **Explicit vs. Inferred Separation:** Every artefact MUST separate verbatim/explicit source rules from inferred architectural mappings.
3. **Preserve Conflicts:** Contradictions across sources MUST be surfaced in [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md), never silently reconciled.
4. **Human-Readable First:** Per [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md), Markdown tables and structured headers remain canonical while automation is deferred.
