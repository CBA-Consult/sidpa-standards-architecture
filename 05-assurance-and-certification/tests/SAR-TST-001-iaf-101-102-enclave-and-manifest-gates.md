# SAR-TST-001: Conformance Test Cases & Vectors for IAF Standard 101 & 102 Gates

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-TST-001` |
| **Object Type** | `Test Case / Conformance Test Vector` |
| **Classification** | `Proposed` (`Draft` — Provisional Pending `SAR-UD-008`, `SAR-UD-009`, `SAR-UD-020`) |
| **Target Standard(s)** | `SAR-STD-020` (`STD-20`), `SAR-STD-021` (`STD-21`) |
| **Target Specification(s)** | [SAR-SPEC-004](../../03-technical-specifications/SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md), [SAR-SPEC-005](../../03-technical-specifications/SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md) |
| **Source Provenance** | `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 6.1 (p. 15); `SRC-002` Sec. 2.1–2.3 (pp. 4–7), Sec. 3.2 (p. 9), Sec. 4.3 (p. 13) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `Certification Division` & `WG-2 (SSI)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../../09-architecture-decisions/SAR-ADR-002.md) |

---

## 1. Verification Scope & Provisional Dependencies

- **Scope:** Verifies hardware TEE TCB admissibility (`IAF Standard 101` / `SAR-SPEC-004`) and cryptographic Execution Manifest signature & schema admission (`IAF Standard 102` / `SAR-SPEC-005`) before posting to Ledgers 1, 2, or 3.
- **Cross-Provider Interoperability Scope (`SRC-001` Sec. 6.1, p. 15):** Must execute identically across at least two independent cloud/enclave environments (e.g., `AMD_SEV_SNP` and `INTEL_TDX`) before any target standard can enter `Ratified Standard`.
- **Provisional Dependencies:**
  - `[PROVISIONAL — PENDING SAR-UD-008 / D4]`: Manifest schema variant (`SRC-001` vs. `SRC-002`) affects strict schema validation vectors.
  - `[PROVISIONAL — PENDING SAR-UD-020]`: `NVIDIA_CONFIDENTIAL_COMPUTE` hardware profile scope.

---

## 2. Test Cases & Deterministic Test Vectors

### `SAR-TST-001-01`: `IAF-101` Failed TCB Signature Forces `TIPC = 0` & Quarantine

- **Verifies:** `SAR-REQ-013`, `SAR-REQ-019`, `SAR-SPEC-004` (`IAF Standard 101`)
- **Preconditions:** Provisioned compute cluster with baseline `IPC = 1000.0` NIU-hours.
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-001-01",
  "enclave_platform": "AMD_SEV_SNP",
  "tcb_measurement_verified": false,
  "registered_enclave_cert": true,
  "ipc_rated_niu_hours": 1000.0
}
```
- **Expected Deterministic Output / State Transition:**
  - `ssi_adjustment = 0.0`
  - `tipc_niu_hours = 0.0`
  - `ledger_1_capitalization_admissible = false`
  - `node_action = "QUARANTINE"` (`SRC-002` p. 13 zero-tolerance rule)
- **Required Evidence Artefact & Acceptance Criteria:** Signed verifier rejection log showing `TCB Signature Mismatch`, `SSI Adjustment = 0.0`, `TIPC = 0.0`, and zero capacity posted to Ledger 1 asset account.
- **Pass / Fail Rule:** Pass iff `TIPC == 0.0` and `ledger_1_capitalization_admissible == false`.

---

### `SAR-TST-001-02`: `IAF-102` Unregistered Enclave Key Blocks Ledger 1–3 Posting

- **Verifies:** `SAR-REQ-014`, `SAR-SPEC-005` (`IAF Standard 102`)
- **Preconditions:** Manifest payload structurally valid under `SRC-001` Sec. 5.2, signed by an unregistered `signer_key_id`.
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-001-02",
  "provisional_note": "Payload shape follows SRC-001 Sec. 5.2 [PROVISIONAL — PENDING SAR-UD-008]",
  "signer_key_id": "key_unregistered_999",
  "registered_key_match": false,
  "signature_cryptographically_valid": true
}
```
- **Expected Deterministic Output / State Transition:**
  - `manifest_accepted = false`
  - `ledger_1_posted = false`, `ledger_2_posted = false`, `ledger_3_posted = false`
  - `rejection_reason = "UNREGISTERED_ENCLAVE_PUBLIC_KEY"`
- **Required Evidence Artefact & Acceptance Criteria:** Accounting daemon audit log confirming manifest rejection and zero journal entries emitted to Ledgers 1–3 (`SRC-002` p. 6).
- **Pass / Fail Rule:** Pass iff all three ledger post flags are `false`.

---

### `SAR-TST-001-03`: Manifest `tcb_measurement` Length Boundary (`[PROVISIONAL — PENDING SAR-UD-008]`)

- **Verifies:** `SAR-REQ-014`, `SAR-SPEC-005` Sec. 3.2 (`SAR-UD-008` regression check)
- **Input Vector:**
```json
{
  "vector_id": "SAR-TST-001-03",
  "provisional_status": "PENDING SAR-UD-008 / D4",
  "tcb_measurement_39_hex": "0x1abc2345de6789f0123456789abcdef012345678",
  "tcb_measurement_40_hex": "0x1abc2345de6789f0123456789abcdef0123456789"
}
```
- **Expected Deterministic Output (`Provisional`):**
  - Under `SRC-001` Sec. 5.2 regex (`^0x[a-f0-9]{40,96}$`), `tcb_measurement_39_hex` is expected to fail (`false`) while `tcb_measurement_40_hex` passes (`true`).
  - Marked `[PROVISIONAL]` until `SAR-UD-008` / `D4` fixes canonical `tcb_measurement` format.
- **Required Evidence Artefact & Acceptance Criteria:** JSON Schema validator output (`draft/2020-12`) recording pass/fail on both test strings.

---

## 3. Cross-Provider Interoperability Matrix (`SRC-001` Sec. 6.1)

| Test Case ID | Cloud / Enclave Environment A | Cloud / Enclave Environment B | Reproducibility Tolerance | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| `SAR-TST-001-01` | `Pending (e.g., AMD_SEV_SNP)` | `Pending (e.g., INTEL_TDX)` | `Exact boolean & TIPC == 0.0` | `Not Executed (Draft)` |
| `SAR-TST-001-02` | `Pending (Provider A Daemon)` | `Pending (Provider B Daemon)` | `Exact ledger block == false` | `Not Executed (Draft)` |
| `SAR-TST-001-03` | `Pending (Schema Validator A)` | `Pending (Schema Validator B)` | `Exact schema verdict` | `Not Executed (Provisional)` |

---

## 4. Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `verifies` | `SAR-SPEC-004`, `SAR-SPEC-005`, `SAR-ASR-001` | [SAR-SPEC-004](../../03-technical-specifications/SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md), [SAR-SPEC-005](../../03-technical-specifications/SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md), [SAR-ASR-001](../SAR-ASR-001-conformance-tiers-and-audit-controls.md) | `Inferred (Phase 3 verification mapping grounded in SRC-001, SRC-002)` |
| `verifies` | `SAR-REQ-013`, `SAR-REQ-014`, `SAR-REQ-019` | [TRACEABILITY_MODEL.md](../../08-traceability/TRACEABILITY_MODEL.md) | `Inferred` |
