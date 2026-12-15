# SAR-ASR-002: Phase 1.1 Source Baseline Quality Review & Proposed Corrections

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-ASR-002` |
| **Object Type** | `Assurance / Certification Object` (Controlled Quality Review Report) |
| **Classification** | `Proposed` (Review Report — Pending Custodian / Architecture Review) |
| **Charter Lifecycle Stage** | `Draft` |
| **Scope Reviewed** | Repository commit `077d600` (`SRC-001`–`SRC-004`, `00`–`10`, `99`) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `Repository Custodian` / `Certification Division` *(Review Role)* |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md), [GOVERNANCE.md](../GOVERNANCE.md) |

---

## 1. Review Purpose & Baseline Integrity Rule

This report documents the **SAR Phase 1.1 — Source Baseline Quality Review** conducted against repository state `077d600` (covering `SRC-001`, `SRC-002`, `SRC-003`, and `SRC-004`).

Per Phase 1.1 review discipline, **no existing baseline or extracted files were rewritten during this review**. All findings below are issued as **proposed corrections** for controlled approval before applying a remediation commit.

---

## 2. Executive Summary Across the Six Test Criteria

| Criterion | Assessment | Finding IDs |
| :--- | :--- | :--- |
| **1. Source-to-extraction fidelity** | **Strong overall**; formulas, schemas, and Regime A/B boundaries match `SRC-001`–`SRC-004`. Minor omission on `quality_score` optionality in `SRC-001` and yield numerator naming variance. | `F-01`, `F-02`, `F-03` |
| **2. Completeness & precision of section/page provenance** | **Mostly complete**; `SAR-APP-001` lacks `SRC-004` provenance added in `0.3.0`, and two `SRC-003` citations omit `Sec. 01–04`. | `F-04`, `F-05`, `F-06` |
| **3. Consistency of identifiers & cross-references** | **1 critical defect + 2 structural mismatches**: `SAR-APP-001` still cites retired `SAR-STD-051`; `satisfied_by` arrow direction is inverted in `03`–`07` back-links; `SAR-STD-022` vs. `STD-32` dual numbering persists. | `F-07`, `F-08`, `F-09` |
| **4. Separation of explicit source statements vs. inferred architecture** | **Good structural separation**, but `03`–`07` back-links to SAR-curated `SAR-REQ-*` IDs are labelled `Explicit` instead of `Inferred` / `Curated`. | `F-10` |
| **5. Completeness of unresolved decisions** | **Comprehensive (`SAR-UD-001`–`SAR-UD-019`)**; two minor additions recommended (`quality_score` linkage to `V`/`U`, and `NVIDIA_CONFIDENTIAL_COMPUTE` vs. `H100` hardware scope). | `F-11`, `F-12` |
| **6. Absence of accidental ratification or unsupported normative language** | **Zero entries marked `Ratified`**, **but unqualified RFC 2119 `MUST` / `mandatory` / `"Year-1 Mandatory"` phrasing appears in `02`, `03`, `05`, `06`, `07`** and financial/regulatory caveats from `SRC-004` are not yet repeated inside `04`/`07`. | `F-13`, `F-14` |

---

## 3. Detailed Findings & Proposed Corrections

### 3.1 Source-to-Extraction Fidelity

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-01` | [SRC-001-sidpa-charter.md](../00-institutional-governance/sources/SRC-001-sidpa-charter.md) (`L89`), [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md) (`L45–46`) | Contrasts `SRC-001` (`idu_gross_count`/`idu_net_count`) against `SRC-002` (`idu_count`/`quality_score`), omitting that `SRC-001` p. 11 also defines `quality_score` (`[0.0, 1.0]`) as an optional property under `payload_metrics`. | Note in `SRC-001` extraction and `SAR-SPEC-001` Sec. 3.2 that `quality_score` exists as an optional property in `SRC-001` p. 11. |
| `F-02` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) (`L56`) | Uses `IDU_net Delivered` (`SRC-001` p. 13) without noting `SRC-002` p. 11 (`IDU Delivered`) and `SRC-003` p. 1 (`IDUs Delivered`) notation variants. | Add a brief provenance note citing all three numerator notations (`SRC-001` p. 13, `SRC-002` p. 11, `SRC-003` p. 1). |
| `F-03` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) (`L19, L58`) | Refers to `"GAAP-aligned journal posting model"` without repeating `SRC-004` Sec. 7.1 (p. 9)'s warning not to present Intelligence Yield or IAF posts as recognized US GAAP or IFRS measures. | Add an explicit qualification banner in `SAR-EVM-001` citing `SRC-004` Sec. 7.1 (p. 9) and Sec. 17 (p. 19). |

### 3.2 Completeness & Precision of Section/Page Provenance

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-04` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) (`L42`), [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) (`L9`) | Cites `SRC-003 (pp. 1–2)` without section numbers. | Update to `SRC-003 Sec. 01–04 (pp. 1–2)` for consistency with `SAR-SPEC-001` and `SAR-ASR-001`. |
| `F-05` | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) (`L9`) | Header provenance only cites `SRC-001` and `SRC-002`; lacks `SRC-004` (`Sec. 5, 6, 9.2, 17`) added in commit `077d600`. | Add `SRC-004` provenance to `SAR-APP-001` header and integrate its pilot-specific / non-bankability / legal-compliance caveats into Sec. 2 & 3. |
| `F-06` | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) (`L58–61`) | Regulatory Alignment section lists EU AI Act, NIST AI RMF, ISO/IEC, HIPAA, GDPR, Basel III, SOX without `SRC-004` Sec. 6 (p. 8) & Sec. 17 (p. 19) disclaimer that cryptographic hashes do not establish legal compliance. | Add `SRC-004` disclaimer directly under Sec. 3.4 of `SAR-APP-001`. |

### 3.3 Consistency of Identifiers & Cross-References

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-07` | [SAR-APP-001](../07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md) (`L69–70`) | **Orphan ID:** `SAR-APP-001` still links to `SAR-STD-051` (removed in `077d600` when aligned to `SAR-STD-041` / `SAR-STD-070`), cites `SAR-REQ-021` (which maps to `SAR-ASR-001`), and omits `SAR-REQ-026`. | Replace `SAR-STD-051` with `SAR-STD-041` and `SAR-STD-070`; update requirement links to `SAR-REQ-022`, `SAR-REQ-024`, `SAR-REQ-026`. |
| `F-08` | [SAR-SPEC-001](../03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md), [SAR-ASR-001](../05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md), [SAR-IMP-001](../06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md) | Reference `SAR-STD-022` without noting the `SRC-004` portfolio alias `STD-32` (`SAR-UD-017`). | Annotate `SAR-STD-022 (STD-32)` in traceability tables pending resolution of `SAR-UD-017`. |
| `F-09` | `SAR-SPEC-001` (`L65`), `SAR-EVM-001` (`L71`), `SAR-ASR-001` (`L73`), `SAR-IMP-001` (`L55`), `SAR-APP-001` (`L70`) | Traceability tables use `satisfied_by` pointing from downstream domain objects (`SAR-SPEC/EVM/ASR/IMP/APP`) upward to `SAR-REQ-*`, inverting the direction defined in [METAMODEL.md](../01-architecture/METAMODEL.md) (`SAR-REQ -> SAR-STD -> downstream`). | Change the upward relationship verb in `03`–`07` traceability tables from `satisfied_by` to `satisfies` (or `traces_to_requirement`). |

### 3.4 Separation of Explicit Source Statements from Inferred Architecture

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-10` | `SAR-SPEC-001` (`L65`), `SAR-EVM-001` (`L71`), `SAR-ASR-001` (`L73`), `SAR-IMP-001` (`L11, L55`), `SAR-APP-001` (`L70`) | Upward links to SAR-curated `SAR-REQ-*` IDs are marked `Explicit`, even though `SAR-REQ-010`..`024` are SAR-synthesized identifiers rather than verbatim requirement IDs in `SRC-001`–`004`. Also, `SAR-IMP-001` (`L11`) marks `WG-2 / WG-3` co-ownership as inferred, whereas `SRC-004` p. 7 explicitly assigns `WG-2 + WG-3` for `STD-32`. | Mark `SAR-REQ-*` links in `03`–`07` as `Inferred (SAR requirement mapping grounded in SRC-*)`; refine `SAR-IMP-001` owner note to cite `SRC-004` p. 7 for `STD-32`. |

### 3.5 Completeness of Unresolved Decisions

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-11` | [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) (`SAR-UD-014`) | `SAR-UD-014` covers `V` binary vs. scalar and `W` units, but omits how `quality_score` (`SRC-001` p. 11, `SRC-002` p. 6) relates mathematically to `V` and `U`. | Expand `SAR-UD-014` (or add `SAR-UD-020`) to record the undefined relationship between `quality_score`, `V`, and `U`. |
| `F-12` | [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) | `SRC-001` p. 11 enum specifies `NVIDIA_CONFIDENTIAL_COMPUTE`, whereas `SRC-001` p. 16 & `SRC-002` p. 17 diagrams state `NVIDIA H100`. | Log minor hardware-scope clarification (whether Confidential Computing eligibility is `H100`-only or architecture-generic, e.g., `B200`) in `UNRESOLVED_DECISIONS.md`. |

### 3.6 Absence of Accidental Ratification or Unsupported Normative Language

| ID | Target File(s) | Observed Issue | Proposed Correction |
| :--- | :--- | :--- | :--- |
| `F-13` | `SAR-SPEC-001` (`L39–40, 51, 54–55`), `SAR-ASR-001` (`L35`), `SAR-IMP-001` (`L37, 44–45`), `SAR-APP-001` (`L53–54, 58–61`) | Body text contains unqualified RFC 2119 `MUST` / `must` / `Mandatory Operational Requirements` / `mandatory $150M` / `Coverage Covenants` inside `Draft` / `Source-Extracted` objects, risking misinterpretation as ratified obligations or established bankability/compliance. | Add a uniform **Non-Ratified Source-Derived Qualification Banner** to each `03`–`07` artefact; replace bare `MUST` in extracted prose with attributed phrasing (*"Per `<SRC-NNN>` (`Draft`, non-ratified), ... is specified to..."*); qualify `SIDPA-A/B/C` and `50 MW` finance ratios as source-claimed / illustrative per `SRC-004` Sec. 9.2, 10, 17. |
| `F-14` | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) (`L37, 40, 42, 43`) | Classification cells state `Source-Extracted (Draft / Year-1 Mandatory)`. The word `Mandatory` (from `SRC-001` Sec. 7.3's *Year-1 Mandatory Deliverables Checklist*) could be misread as a ratified normative obligation. | Reword to `Source-Extracted (Draft; SRC-001 Sec. 7.3 Year-1 Deliverable)`. |

---

## 4. Recommended Remediation Sequence

1. Approve proposed corrections `F-01`–`F-14` (prioritizing `F-07`, `F-09`, `F-13`, and `F-14`).
2. Apply the approved corrections in a single **Phase 1.1 Remediation Commit** (`0.3.1`), without changing source meanings or expanding scope.
3. Only after Phase 1.1 passes verification, ingest any newly supplied companion sources (`SAR-UD-016`) or decide repository taxonomy alignment (`SAR-UD-017`).
