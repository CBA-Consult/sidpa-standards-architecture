# WP-2 Technical Evidence Package (`WG-2 / SSI`): Platform Measurement Profiles, Replay/Key Lifecycle & Manifest v1.0 Schema

| Attribute | Value |
| :--- | :--- |
| **Work Package** | `WP-2` (Subordinate to [SAR-ASR-005](../SAR-ASR-005-phase-3-4-standards-candidate-preparation-and-validation-spec.md)) |
| **Accountable Working Group** | `WG-2 (Trust & Attestation Standards / SSI)` |
| **Classification** | `Proposed` (Technical Evidence Package & Candidate Schema Artifact — Non-Normative) |
| **Version** | `0.1.0` |
| **Target Specifications / ADRs** | `SAR-SPEC-004` (`STD-20`), `SAR-SPEC-005` (`STD-21`), `SAR-ADR-003` (`0.3.0-proposed`), `SAR-ADR-003-REV-001` Sec. 3 |
| **Open Dependencies** | `SAR-UD-008`, `SAR-UD-009`, `SAR-UD-020`, `D4` |
| **Candidate Schema Artifact** | [WP-2-idu-attestation-manifest.schema.json](./WP-2-idu-attestation-manifest.schema.json) (`draft/2020-12`) |
| **Last Updated** | `2026-12-15` |

> **Freeze & Failure-Escalation Control (`SAR-ASR-005` Sec. 3):** This package provides concrete technical proposals and a testable JSON Schema `draft/2020-12` candidate for `WG-2` review. It does **not** alter `SAR-ADR-003`, `SAR-SPEC-004`/`005`, or `SAR-TST-001`, and it records platform hardware ambiguities (`SAR-UD-020`, `skew_window`) as open `Control 6` items rather than guessing unverified constants.

---

## 1. Deliverable 2.1 — Platform-Specific `measurement_profile_id` Specifications

Addresses `SAR-ADR-003-REV-001` Sec. 3 observations 1 & 2 (`TDX MRTD/RTMR` structure & `NVIDIA CC` attestation field/SKU gap):

| `measurement_profile_id` | `enclave_platform` | Exact Attestation Evidence & Measurement Structure | Algorithm & Hex Length | Validation & Provisional Status |
| :--- | :--- | :--- | :--- | :--- |
| `sev-snp-launch-sha384-v1` | `AMD_SEV_SNP` | Guest Attestation Report `measurement` field (initial guest launch digest) inside signed SEV-SNP report, accompanied by VCEK/ARK cert chain reference. | `SHA-384` (`96` lowercase hex chars after `0x`) | Deterministic single `tcb_measurement` value (`^0x[a-f0-9]{96}$`). Pending `WG-2` confirmation. |
| `tdx-mrtd-rtmr-sha384-v1` | `INTEL_TDX` | Structured `tcb_measurements` object distinguishing `mrtd` (initial TD build measurement) and ordered `rtmr` array (`rtmr[0..3]` runtime measurement registers) from signed TDX Quote; `tcb_measurement` holds canonical composite digest or `mrtd`. | `SHA-384` (`96` lowercase hex chars per register after `0x`) | Addresses `SAR-ADR-003-REV-001` observation: explicitly binds field identity & `rtmr` index ordering `[0,1,2,3]`. Pending `WG-2` confirmation. |
| `nvidia-cc-attestation-v1` | `NVIDIA_CONFIDENTIAL_COMPUTE` | **Open (`Control 6` / `SAR-UD-020`):** Requires `WG-2` + hardware-vendor binding of exact GPU CC attestation evidence field (e.g., SPDM/RIM measurement vs. driver/GPU evidence report) and eligible GPU SKUs (`H100`, `B200`, etc.). | `SHA-256` (`64` hex) or `SHA-384` (`96` hex) `[PROVISIONAL]` | **Explicitly Incomplete (`Control 6`):** Cannot pass Candidate gate until `WG-2` specifies exact NVIDIA CC attestation field & SKU list (`SAR-UD-020`). |

---

## 2. Deliverable 2.2 — Legacy `40–63` Hex Exception Registry Procedure

- **Default Rule:** `tcb_measurement` digests shorter than `64` hex characters are rejected (`false`) by platform validators even though the outer JSON envelope permits `^0x[a-f0-9]{40,96}$` (`SRC-001` p. 11).
- **Controlled Exception Gate:** A `40–63` hex profile (e.g., legacy `SHA-160` hardware) is admissible **only** if:
  1. Registered under a distinct `measurement_profile_id` in the `WG-2` Legacy Profile Registry;
  2. Approved by Standards Council with a documented threat assessment;
  3. Assigned a non-renewable required `sunset_date` (`ISO-8601` UTC), after which manifests referencing that `measurement_profile_id` are rejected at `IAF-102`.

---

## 3. Deliverable 2.3 — Replay, Key-Epoch Transition & Revocation Evidence Rules

Addresses `SAR-ADR-003-REV-001` Sec. 3 observation 3 (`seq_no` continuity/reset across `key_epoch` transitions):

| Control Aspect | Proposed Technical Rule for `WG-2` Review | Open Empirical Parameter (`Control 6`) |
| :--- | :--- | :--- |
| **`key_epoch` Transition & `seq_no` Reset** | Each key rotation increments integer `key_epoch` (`>= 1`) under `(provider_id, signer_key_id)` or issues a new `signer_key_id` bound via an enclave-signed epoch-transition/key-binding certificate anchored in the accredited registry. Within a `(signer_key_id, key_epoch)` tuple, `seq_no` starts at `0` (or `1`) and increments strictly monotonically; cross-epoch jumps without a registered key-epoch binding record fail `IAF-102`. | `WG-2` must verify whether `seq_no` resets per `key_epoch` (`seq_no >= 1` per epoch) vs. persists monotonically per `hardware_id` across rotations. |
| **Replay Detection Persistence** | Verifier persists `(provider_id, accounting_scope, run_id)` and `(signer_key_id, key_epoch, nonce, max_seq_no)` indices across accounting-period closes and key rotations; duplicate `run_id` (even with a fresh `nonce`), reused `nonce`, or `seq_no <= last_seen_seq_no` (for strict sequential streams) fails `IAF-102` (`REPLAY_OR_DUPLICATE_MANIFEST`). | Concurrent multi-worker enclave streams may require explicit `(enclave_instance_id, seq_no)` sharding (`WG-2` review item). |
| **Clock Skew & Late-Arrival Queue** | `timestamp` is validated against `[verifier_utc - skew_window, verifier_utc + skew_window]`. Manifests older than `skew_window` that pass `run_id`/`nonce`/`seq_no` uniqueness and signature checks route to a **late-arrival quarantine / period-restatement queue** (`FLAG_LATE_TELEMETRY`) for `WG-3` month-end restatement rather than silent drop or silent current-period posting. | Exact `skew_window` duration (e.g., `300s` vs. `900s`) and max restatement lookback window remain `[PROVISIONAL — PENDING WG-2 & WG-3]`. |
| **Key Revocation (`revoked_effective_at`)** | Registry stores `registered_at`, `status` (`ACTIVE | REVOKED | EXPIRED`), `revoked_effective_at`, and `compromise_retroactive` (`boolean`). Manifests with attested `timestamp >= revoked_effective_at` are rejected; prior manifests remain auditable unless `compromise_retroactive = true`. | Revocation propagation SLA & CRL/OCSP-style check interval remain `[PROVISIONAL — PENDING WG-2]`. |

---

## 4. Deliverable 2.4 — Machine-Readable `draft/2020-12` JSON Schema Candidate & Local Validation Evidence

- **Schema File:** [WP-2-idu-attestation-manifest.schema.json](./WP-2-idu-attestation-manifest.schema.json) (`$id`: `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`, `additionalProperties: false` on root).
- **Addresses `SAR-ADR-003-REV-001` observation 4 (`lineage` envelope):** Explicitly defines optional `lineage` object with required `lineage_schema_version` (`^1\.0\.\d+$`) and `accounting_regime`, while leaving `WP-4` / `SAR-ADR-005` full child/MCP schema constraints clearly modularized.
- **Observed Schema Verification (Executed via Python `jsonschema 4.26.0` `Draft202012Validator`):**
  - `check_schema`: **PASS** (`draft/2020-12` valid);
  - Valid `AMD_SEV_SNP` (`sev-snp-launch-sha384-v1`) and `INTEL_TDX` (`tdx-mrtd-rtmr-sha384-v1` with `mrtd` + 4x `rtmr`) manifests: **PASS**;
  - `SRC-002` 39-hex `tcb_measurement` sample, arbitrary unknown root property (`additionalProperties: false`), `lineage` missing `lineage_schema_version`, and `tdx-mrtd-rtmr-sha384-v1` missing `tdx_measurements`: **all rejected (`False`)**.
