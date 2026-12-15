# WP-1 Technical Evidence Package (`WG-1 / SCIP`): Capacity (`IPC`), `RC`/`CF` Measurement & `SCIP` Normalization

| Attribute | Value |
| :--- | :--- |
| **Work Package** | `WP-1` (Subordinate to [SAR-ASR-005](../SAR-ASR-005-phase-3-4-standards-candidate-preparation-and-validation-spec.md)) |
| **Accountable Working Group** | `WG-1 (Compute Capacity Standards / SCIP)` |
| **Classification** | `Proposed` (Technical Evidence Package for `WG-1` Review — Non-Normative) |
| **Version** | `0.1.0` |
| **Target Specifications / ADRs** | `SAR-SPEC-002` (`STD-10`), `STD-11`, `SAR-ADR-004` (`0.2.0-proposed`) |
| **Open Dependencies** | `SAR-UD-009`, `SAR-UD-011`, `SAR-UD-012` |
| **Last Updated** | `2026-12-15` |

> **Freeze & Failure-Escalation Control (`SAR-ASR-005` Sec. 3):** This package provides reviewable technical evidence and explicit WG options for `WP-1`. It does **not** modify frozen `0.7.0-phase3` specs (`SAR-SPEC-002`) or ADRs (`SAR-ADR-004`), and it flags missing empirical benchmark inputs as open evidence gaps rather than inventing default values.

---

## 1. Deliverable 1.1 — `IPC` vs. `IPC_hw` Terminology Disambiguation (`SAR-UD-011`)

| Symbol | Source Occurrence | Proposed Canonical Role | Unit of Account | Disposition Required from `WG-1` |
| :--- | :--- | :--- | :--- | :--- |
| `IPC` | `SRC-001` Sec. 1.2, 5.1 (pp. 2, 8); `SRC-002` Sec. 3.2 (p. 8) | **Intelligence Production Capacity** (`RC * AF * AV * CF`) | `NIU-hours` (Ledger 1 rated cognitive capacity) | Confirm `IPC` reserved solely for Intelligence Production Capacity. |
| `IPC_hw` | `SRC-001` Sec. 3.2 (p. 5: *"Instruction-Per-Cycle (IPC) normalization"*) | **Instruction-Per-Cycle** silicon throughput normalization factor | Instructions / clock cycle (intermediate input to `RC`) | Confirm renaming `SRC-001` p. 5 hardware metric to `IPC_hw` (or prose *Instruction-Per-Cycle*) in `SAR-SPEC-002` and `STD-11`. |

---

## 2. Deliverable 1.2 — Reconciling `RC`, `AF`, `AV`, and `CF` Source Definitions (`SAR-UD-009`)

### 2.1 Comparison of `SRC-001` vs. `SRC-002` Factor Definitions

| Factor | `SRC-001` Definition (pp. 8–9) | `SRC-002` Definition (pp. 8–9) | Divergence / Gap | Recommended `WG-1` Technical Choice |
| :--- | :--- | :--- | :--- | :--- |
| **`RC`** (`Reasoning Capacity`) | *"Normalized instruction-per-cycle compute throughput capability"* | *"Raw floating-point operations and token generation potential per unit of time, normalized for model parameter scale"* | `SRC-001` focuses on instruction/cycle silicon; `SRC-002` focuses on model-scaled token generation rate. | **Option A (Recommended):** Adopt `SRC-002` token-generation potential normalized by model parameter scale & reference workload (`NIU-hours`), incorporating silicon `IPC_hw` only as a hardware calibration input. |
| **`AF`** (`Accuracy Factor`) | *"Verified benchmark precision score for declared model weights"* | *"Benchmark accuracy score certified against canonical SMA validation suites"* | Consistent in intent; neither source specifies the canonical SMA validation suite or mapping curve to `[0, 1]`. | **Open Evidence Gap (`Control 6`):** `WG-1` must specify the named benchmark suite, deterministic scoring function, and update cadence (`STD-10`). |
| **`AV`** (`Availability Factor`) | *"Operational uptime ratio of the underlying hardware cluster"* | *"Verified cluster uptime and active hardware availability percentage over the measurement window"* | Consistent; measurement window duration and planned-maintenance exclusions are unspecified. | Define standard accounting-period window (aligned to `WG-3` period close) and explicit planned-downtime vs. unplanned-outage numerator/denominator rules. |
| **`CF`** (`Confidence Factor`) | *"Cryptographic hardware enclave attestation integrity score"* | *"Statistical confidence bound of the execution runtime environment"* | **Direct overlap with `SSI Adjustment`:** `SRC-001`'s `CF` duplicates `IAF-101` (`TIPC = IPC * SSI Adjustment`). | **Adopt `SRC-002`:** Scope `CF` strictly to runtime statistical confidence (`<= 1.0`), removing cryptographic enclave trust from `CF` (Sec. 3 below). |

---

## 3. Deliverable 1.3 — `CF` vs. `SSI Adjustment` Non-Overlap Proof Matrix

To prevent double-counting hardware trust across `IPC` and `TIPC = IPC * SSI Adjustment` (`SAR-ADR-004` Sec. 2.1):

| Property | `CF` (Capacity Statistical Confidence) | `SSI Adjustment` (`IAF-101` Enclave Gate) | Overlap Check |
| :--- | :--- | :--- | :--- |
| **Evidence Inputs** | Repeated `RC`/`AF` benchmark run variance, thermal throttling variance, runtime latency stability over measurement window. | Hardware TEE root-of-trust registry, HSM-signed TCB measurement (`AMD SEV-SNP`, `Intel TDX`, `NVIDIA CC`), hypervisor/container/model digest verification (`SAR-SPEC-004`). | **Disjoint evidence sets** (`0` shared inputs). |
| **Failure Mode** | High statistical variance reduces `CF` smoothly inside `(0.0, 1.0]`. | Uncertified enclave or `TCB Signature Mismatch > 0.0%` forces `SSI Adjustment = 0.0` (`TIPC = 0.0`, quarantine). | **Disjoint failure semantics**. |
| **Owner** | `WG-1 (SCIP)` | `WG-2 (SSI)` | **Clear ownership split**. |

---

## 4. Deliverable 1.4 — `SCIP` Normalization Scope & Empirical Evidence Gaps (`SAR-UD-012`)

- **Proposed `SCIP` Normalization Scope (`SRC-001` pp. 5–6, 13; `SRC-002` pp. 8, 13):**
  1. Regional electrical grid tariff oracle (`$/kWh`) + Power Usage Effectiveness (`PUE`) attribution;
  2. Power Purchase Agreement (`PPA`) contract-rate indexing where applicable;
  3. Silicon lifecycle depreciation schedule (`3–4` years per `SRC-002` p. 8) separated from `Allocated OpEx` (`SAR-ADR-004` Sec. 2.5).
- **Recorded Incomplete / Missing Empirical Evidence (`Control 6` — Do Not Guess):**
  1. **No canonical `NIU` reference workload or hardware calibration dataset** exists in `SRC-001`–`005` to empirically verify cross-cluster reproducibility (`NVIDIA H100` vs. `B200` vs. `AMD MI300X`).
  2. **No formal `SCIP` oracle specification** (`STD-11`) exists specifying index publication frequency, regional grid zones, or `PUE` estimation vs. direct metering uncertainty.
  - *Action under Control 6:* Logged as blocking `WP-1` empirical evidence items required from `Track A` providers prior to `WP-4`/`WP-5` cross-provider runs.
