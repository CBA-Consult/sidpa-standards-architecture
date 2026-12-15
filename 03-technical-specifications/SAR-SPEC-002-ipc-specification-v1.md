# SAR-SPEC-002: IPC Specification v1.0 (Intelligence Production Capacity & NIU Metering)

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-002` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (`Draft` — Provisional Pending Open `SAR-UD-*`) |
| **Charter Lifecycle Stage** | `Draft` (`SRC-001` Sec. 7.3 Year-1 Deliverable: `IPC Specification v1.0`) |
| **Target Standard** | `SAR-STD-010` (`STD-10`) |
| **Source Provenance** | `SRC-001` Sec. 1.2 (p. 2), Sec. 3.2 (p. 5), Sec. 5.1 (pp. 8–9), Sec. 7.3 (p. 17); `SRC-002` Sec. 3.2 (pp. 8–9); `SRC-004` Sec. 5, 7, 16 (pp. 7, 9, 18) |
| **Version** | `0.1.0-draft` |
| **Owner / Working Group** | `WG-1 (Compute Capacity Standards / SCIP)` |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) *(Reconciliation proposal: [SAR-ADR-004](../09-architecture-decisions/SAR-ADR-004.md))* |

> **Non-Ratified Provisional Draft (`SAR-ADR-002`):** This standalone specification draft consolidates `IPC` definitions from `SRC-001` and `SRC-002`. Disputed terms and missing normalization formulas remain tagged `[PROVISIONAL]` and cannot advance to `Candidate Standard` until resolved via explicit ADR or Board/Standards Council approval.

---

## 1. Purpose & Scope

Defines the hardware-agnostic **Intelligence Production Capacity (`IPC`)**, **Trusted Intelligence Production Capacity (`TIPC`)**, and **Normalized Inference Units per hour (`NIU-hours`)** unit of account for Ledger 1 capacity measurement (`SRC-001` pp. 8–9; `SRC-002` pp. 8–9).

---

## 2. Epistemic Basis & Provisional Dependencies

- **Explicitly Stated in Source:** `NIU-hours` unit (`SRC-002` p. 8), $\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$ (`SRC-001` p. 8; `SRC-002` p. 8), $\text{TIPC} = \text{IPC} \times \text{SSI Adjustment}$ (`SRC-002` p. 9), and `IAF-101` gate setting $\text{SSI Adjustment} = 0$ on uncertified enclaves (`SRC-002` p. 9).
- **Provisional Dependencies Blocking Promotion:**
  - `[PROVISIONAL — PENDING SAR-UD-011]`: Overloaded `IPC` acronym (*Instruction-Per-Cycle* normalization in `SRC-001` p. 5 vs. *Intelligence Production Capacity* in `SRC-001` p. 8).
  - `[PROVISIONAL — PENDING SAR-UD-012]`: `SCIP` benchmark normalization methodology, reference workload sets, and PUE/PPA oracle inputs (`SRC-004` Sec. 7 p. 9).
  - `[PROVISIONAL — PENDING SAR-UD-009]`: Formal standalone WG-1 benchmark corpus and test vectors for `RC`, `AF`, `AV`, and `CF`.

---

## 3. Standalone Draft Specification (`Draft`, Non-Ratified)

### 3.1 Unit of Account
- Per `SRC-002` Sec. 3.2 (p. 8), the Ledger 1 unit of account is **Normalized Inference Units per hour (`NIU-hours`)**, normalizing raw hardware throughput across heterogeneous GPU architectures (e.g., `NVIDIA H100`, `B200`, `AMD MI300X`), cluster topologies, and model parameter scales.
- `[PROVISIONAL — PENDING SAR-UD-011]`: Distinguish **Instruction-Per-Cycle (`IPC_hw`)** hardware throughput normalization (`SRC-001` p. 5) from **Intelligence Production Capacity (`IPC`)** until `WG-1` and `WG-3` publish the terminology clarification paper (`SRC-004` Sec. 16, Days 30–60).

### 3.2 Capacity Formulas (`SRC-001` p. 8; `SRC-002` pp. 8–9)

$$\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$$

| Factor | Source Definition | Provisional Specification Gap |
| :--- | :--- | :--- |
| **Reasoning Capacity (`RC`)** | Raw FLOP/token throughput normalized for model scale (`SRC-002` p. 9) / instruction-per-cycle throughput (`SRC-001` p. 8). | `[PROVISIONAL — PENDING SAR-UD-011 / SAR-UD-009]`: Canonical `RC` reference workload & parameter-scale formula not yet published. |
| **Accuracy Factor (`AF`)** | Benchmark accuracy score certified against canonical SMA validation suites (`SRC-002` p. 9). | `[PROVISIONAL — PENDING SAR-UD-009]`: Canonical SMA validation suite and scaling curve unspecified. |
| **Availability Factor (`AV`)** | Verified cluster uptime and active hardware availability percentage over the measurement window (`SRC-002` p. 9). | `[PROVISIONAL — PENDING SAR-UD-009]`: Measurement window interval & downtime exclusion rules unspecified. |
| **Confidence Factor (`CF`)** | Statistical confidence bound of runtime environment (`SRC-002` p. 9) / cryptographic enclave attestation score (`SRC-001` p. 9). | `[PROVISIONAL — PENDING SAR-UD-009]`: Reconcile statistical confidence bound (`SRC-002`) vs. cryptographic attestation score (`SRC-001`) and overlap with `SSI Adjustment`. |

### 3.3 Trusted Capacity Gate (`TIPC`, `SRC-002` p. 9)

$$\text{TIPC} = \text{IPC} \times \text{SSI Adjustment} \qquad \text{SSI Adjustment} \in [0.0, 1.0]$$

- Governed by [SAR-SPEC-004 (`IAF Standard 101`)](./SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md): an uncertified enclave or failed TCB signature sets $\text{SSI Adjustment} = 0$, resulting in $\text{TIPC} = 0$.

---

## 4. Verification & Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-010` (`STD-10`) | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-001` Sec. 7.3, `SRC-004` Sec. 5) |
| `satisfies` | `SAR-REQ-011` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001, SRC-002)` |
| `evidenced_by` | `SAR-EVM-001` | [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md) | `Explicit` |
| `verified_by` | `SAR-TST-002` | [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) | `Inferred (Phase 3 verification mapping)` |
