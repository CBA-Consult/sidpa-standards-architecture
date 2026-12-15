# Test Execution Record Template (`SAR-TER`)

> **Instructions:** Use this template when recording an actual implementation test run under `05-assurance-and-certification/executions/`. Never alter a `SAR-TST-*` test definition with run-specific results; keep **test design (`SAR-TST`)**, **execution evidence (`SAR-TER`)**, and **conformance assessment (`SAR-ASR`)** strictly separate per [METAMODEL.md](../01-architecture/METAMODEL.md).

---

```markdown
# <SAR-TER-NNN>: Test Execution Record — <Implementation / Provider>

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-TER-<NNN>` |
| **Object Type** | `Test Execution Record` |
| **Classification** | `<Proposed | Evidence Record>` |
| **Test Design Executed** | `<SAR-TST-NNN>` |
| **Target Specification(s)** | `<SAR-SPEC-...>` |
| **Implementation Under Test** | `<Implementation name, version, commit/digest>` |
| **Environment / Cloud / TEE** | `<Provider, region, enclave_platform, TCB version>` |
| **Execution Timestamp (UTC)** | `<YYYY-MM-DDTHH:MM:SSZ>` |
| **Executed By** | `<Track A/B/C participant or Accredited Lab>` |
| **Linked Conformance Assessment** | `<SAR-ASR-... or Pending>` |

---

## 1. Execution Summary

- **Overall Run Outcome:** `<PASS | FAIL | BLOCKED_BY_PROVISIONAL_BRANCH>`
- **Provisional Branch Evaluated (if applicable):** `<e.g., SAR-UD-008 Variant A vs. Variant B>`

---

## 2. Observed Test Case Results

| Test Case ID | Actual Output Summary | Evidence Artefact Hash / URI | Expected Match? | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `<SAR-TST-NNN-01>` | `<Observed JSON/numeric output>` | `<sha256:... / URI>` | `<Yes | No>` | `<Deviations or environment notes>` |

---

## 3. Evidence Integrity & Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `execution_of` | `<SAR-TST-NNN>` | `<relative path>` | `Explicit` |
| `assessed_by` | `<SAR-ASR-...>` | `<relative path or Pending>` | `Explicit / Pending` |
```
