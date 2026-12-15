# SAR-SPEC-004: IAF Standard 101 — Enclave Admissibility & SSI Capacity Gate

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-004` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (`Draft` — Provisional Pending Standalone `IAF-101` Reconstruction) |
| **Charter Lifecycle Stage** | `Draft` |
| **Target Standard** | `SAR-STD-020` (`STD-20`) |
| **Source Provenance** | `SRC-002` Sec. 2.1–2.2 (pp. 4–5), Sec. 3.2 (p. 9 — cites `IAF Standard 101`), Sec. 4.3 (p. 13); `SRC-001` Sec. 3.2 (p. 6), Sec. 5.2 (pp. 10–11); `SRC-004` Sec. 5 (p. 7), Sec. 10 (p. 12) |
| **Version** | `0.1.1-draft` |
| **Owner / Working Group** | `WG-2 (Trust & Attestation Standards / SSI)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Non-Ratified Provisional Draft (`SAR-ADR-002`):** `IAF Standard 101` is explicitly cited by name in `SRC-002` Sec. 3.2 (p. 9), but its standalone text was not included in the supplied source documents (`SAR-UD-009`). This specification captures the source-stated `IAF-101` rules faithfully while marking unrecovered sub-clauses as `[PROVISIONAL]`.

---

## 1. Purpose & Scope

Defines the hardware Trusted Execution Environment (TEE) root-of-trust admissibility gate (**`IAF Standard 101`**) governing Ledger 1 Trusted Intelligence Production Capacity (`TIPC`) and balance-sheet capitalization eligibility under the Sovereign Security Index (`SSI`) layer.

---

## 2. Epistemic Basis & Provisional Dependencies

- **Explicitly Stated in Source:**
  - `SRC-002` Sec. 3.2 (p. 9): *"Under IAF Standard 101, an uncertified compute enclave (or one with a failed TCB signature) sets the SSI Adjustment = 0, resulting in TIPC = 0. In uncertified execution states, the provisioned capacity is rendered non-admissible for general ledger asset capitalization, requiring immediate operational expense treatment."*
  - `SRC-002` Sec. 2.1–2.2 (pp. 4–5): Enclave platforms (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA Confidential Computing`), TCB measurement of hardware, hypervisor build, container digest, and `model_hash`, signed by hardware HSM enclave key.
  - `SRC-002` Sec. 4.3 (p. 13): `TCB Signature Mismatch` (`> 0.0%` zero-tolerance) triggers immediate node quarantine, manifest rejection, and `100%` capacity credit forfeiture.
- **Provisional Dependencies Blocking Promotion:**
  - `[PROVISIONAL — PENDING SAR-UD-009]`: Original standalone `IAF Standard 101` clause set (e.g., partial-trust `SSI Adjustment` values strictly between `0.0` and `1.0`, enclave key revocation SLAs, and registry governance).
  - `[PROVISIONAL — PENDING SAR-UD-020]`: Hardware eligibility scope (`NVIDIA_CONFIDENTIAL_COMPUTE` schema enum vs. `NVIDIA H100` tier diagrams).
  - `[PROVISIONAL — PENDING SRC-004 Sec. 7.1]`: Capitalization vs. immediate OPEX accounting treatment remains a source design objective, not an established US GAAP/IFRS rule.

---

## 3. Standalone Draft Specification (`Draft`, Non-Ratified)

### 3.1 Admissible Enclave Platforms (`SRC-001` p. 11; `SRC-002` p. 4)
- `AMD_SEV_SNP`
- `INTEL_TDX`
- `NVIDIA_CONFIDENTIAL_COMPUTE` `[PROVISIONAL — PENDING SAR-UD-020]`

### 3.2 TCB Measurement & Gate Logic (`SRC-002` pp. 5, 9, 13)
1. **Measurement Inputs:** Hardware state, hypervisor build, container digest, and model weight checksum (`model_hash`) measured at enclave initialization (`SRC-002` p. 5).
2. **Pass Condition:** Valid HSM enclave signature matching an accredited enclave root-of-trust and valid TCB digest yields `SSI Adjustment > 0.0` (up to `1.0`), enabling `TIPC = IPC * SSI Adjustment`.
   - `[PROVISIONAL — PENDING SAR-UD-009]`: Criteria distinguishing `SSI Adjustment = 1.0` from intermediate values in `(0.0, 1.0)` are not specified in `SRC-001`–`004`.
3. **Fail Condition (Zero-Tolerance Gate):** Any uncertified enclave, missing TCB measurement, or `TCB Signature Mismatch > 0.0%` sets:
   - `SSI Adjustment = 0.0`
   - `TIPC = 0.0`
   - Node quarantined and telemetry rejected (`SRC-002` p. 13).

### 3.3 Relationship to `IAF-102` & Wider `SSI` Architecture — What `IAF-101` Proves vs. Does Not Prove

| Aspect | Scope & Boundary |
| :--- | :--- |
| **Role in Wider `SSI` Architecture** | `IAF-101` (`SAR-SPEC-004`) operates at the **compute capacity / node admission layer** (Ledger 1 `TIPC` and enclave root-of-trust), upstream of transaction-level manifest verification (`IAF-102` / `SAR-SPEC-005`). |
| **What `IAF-101` Proves** | That a compute node booted an attested hardware enclave (`AMD SEV-SNP`, `Intel TDX`, or `NVIDIA Confidential Computing`) whose TCB measurement (`hardware`, `hypervisor`, `container_digest`, `model_hash`) matches a registered enclave root-of-trust at measurement time. |
| **What `IAF-101` Does NOT Prove** | It does **not** prove per-transaction manifest integrity (`IAF-102`), output truth or semantic quality (`IOA`), absence of agentic waste (`IDU`), legal/regulatory compliance (`GDPR`/`EU AI Act`), or US GAAP/IFRS capitalization recognition (`SRC-004` Sec. 6, 7.1, 17). |

---

## 4. Verification & Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-020` (`STD-20`) | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-002` p. 9, `SRC-004` Sec. 5) |
| `satisfies` | `SAR-REQ-013`, `SAR-REQ-019` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-002)` |
| `verified_by` | `SAR-TST-001` | [SAR-TST-001](../05-assurance-and-certification/tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md) | `Inferred (Phase 3 verification mapping)` |
