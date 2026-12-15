# Conformance Test Case & Test Vector Template (`SAR-TST`)

> **Instructions:** Copy this template when creating a new conformance test suite or test vector pack under `05-assurance-and-certification/tests/`. Replace bracketed placeholders (`<...>`) and preserve `[PROVISIONAL — PENDING SAR-UD-NNN]` tags on any unratified or disputed parameters per [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md).
> **Separation Rule:** `SAR-TST` records **test design, thresholds, and expected results** only. Never record run-specific results here (use `SAR-TER` via [TEST_EXECUTION_RECORD_TEMPLATE.md](./TEST_EXECUTION_RECORD_TEMPLATE.md)) or certification verdicts (use `SAR-ASR`). Presence of a threshold in a `SAR-TST` vector does **not** make it a ratified standard.

---

```markdown
# <SAR-TST-NNN>: <Concise Test Suite / Vector Title>

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-TST-<NNN>` |
| **Object Type** | `Test Case / Conformance Test Vector` |
| **Classification** | `<Proposed | Source-Extracted | Candidate | Ratified>` |
| **Target Standard(s)** | `<SAR-STD-...>` |
| **Target Specification(s)** | `<SAR-SPEC-...>` |
| **Source Provenance** | `<SRC-NNN, Section X.Y, pp. A–B>` |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `<Certification Division / WG-N>` |
| **Last Updated** | `<YYYY-MM-DD>` |
| **Governing ADR / Policy** | `<SAR-ADR-002 (../../09-architecture-decisions/SAR-ADR-002.md)>` |

---

## 1. Verification Scope & Provisional Dependencies

- **Scope:** <Describe what requirement(s), control(s), and edge cases this test suite verifies.>
- **Cross-Provider Interoperability Scope (`SRC-001` Sec. 6.1):** <Specify multi-cloud / multi-runtime portability check requirements ($\ge 2$ independent environments).>
- **Provisional Dependencies:** <List `[PROVISIONAL — PENDING SAR-UD-NNN]` items that block promotion beyond `Draft`.>

---

## 2. Test Cases & Deterministic Test Vectors

### `<SAR-TST-NNN-01>`: <Test Case Name>

- **Verifies:** `<SAR-REQ-...>`, `<SAR-SPEC-...>`, `<SAR-ASR-...>`
- **Preconditions / Execution Environment:** <TEE / MCP / Ledger environment assumptions>
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-NNN-01",
  "provisional_status": "PENDING SAR-UD-NNN (if applicable)",
  "input": {}
}
```
- **Expected Deterministic Output / State Transition:**
  - <Expected computed value, pass/fail gate verdict, or exception circuit-breaker>
- **Required Evidence Artefact & Acceptance Criteria:**
  - <Signed manifest, TCB verification log, ledger posting/rejection record, or audit hash>
- **Pass / Fail Rule:** <Objective, reproducible criterion for pass vs. fail>

---

## 3. Cross-Provider Interoperability Matrix (`SRC-001` Sec. 6.1)

| Test Case ID | Cloud / Enclave Environment A | Cloud / Enclave Environment B | Reproducibility Tolerance | Status |
| :--- | :--- | :--- | :--- | :--- |
| `<SAR-TST-NNN-01>` | `<Pending / Provider A>` | `<Pending / Provider B>` | `<Exact / Tolerance>` | `Not Executed (Draft)` |

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `verifies` | `<SAR-SPEC-...>`, `<SAR-ASR-...>`, `<SAR-REQ-...>` | `<relative path>` | `<Explicit | Inferred>` |
```
