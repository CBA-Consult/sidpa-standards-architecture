# SAR-ADR-003: Manifest v1.0 Schema Reconciliation (`SAR-UD-008`, Board Decision `D4`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-003` |
| **Status** | `Proposed (Pending WG-2/WG-3 Technical Review & Board Decision D4 Approval)` |
| **Version** | `0.3.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-2 (SSI)` & `WG-3 (IAF)` *(Approval Authority: Standards Council → Board `D4`)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-001`, `SAR-SPEC-005`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/tests/SAR-TST-001` |
| **Addresses** | `SAR-UD-008`, `SRC-004` Sec. 15 `D4` (p. 17) & Sec. 16 Days 30–60 (p. 18) |
| **Review Record** | [SAR-ADR-003 Review and Closure Record](./SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md) *(Disposition Record — ADR Not Closed)* |

> **Governance Guardrail:** This ADR records a **proposed technical reconciliation** for `SAR-UD-008` and Board Decision `D4`. It remains strictly in **`Proposed`** status until `WG-2`/`WG-3` review closes all open dependencies, Standards Council endorses it, and the Board approves `D4`. It does **not** ratify `STD-21` (`IAF-102`), does **not** resolve `D3` formula semantics (`SAR-ADR-004`) or `STD-32` normative lineage (`SAR-ADR-005`), and keeps `IOA` excluded (`D6`). A valid manifest signature proves cryptographic key provenance and payload commitment since signing—it does **not** establish that underlying execution claims are true (`SAR-SPEC-005` Sec. 3.3).

---

## 1. Context

The Execution Manifest is the durable **evidence interface** connecting hardware execution (`IAF-101` / `SSI`), verification (`SAR-TST-001`), three-ledger accounting (`IAF-102` / Ledgers 1–3), and downstream reporting. Currently, `SRC-001` Sec. 5.2 (pp. 10–12) and `SRC-002` Sec. 2.3 (pp. 6–7) conflict across schema URI, `tcb_measurement` format, and `payload_metrics` / `waste_metrics` structure (`SAR-UD-008`). Revision `0.3.0-proposed` incorporates follow-up review clarifications on platform measurement profiles, deterministic replay/key-lifecycle policy, explicit `lineage` versioning, and illustrative reconciliation boundaries.

---

## 2. Proposed Decision (For `WG-2` / `WG-3` & Board `D4` Approval)

### 2.1 Canonical Schema URI & JSON Schema Version
- **Adopt `SRC-001` Sec. 5.2 (p. 10):** JSON Schema Draft `2020-12` with canonical `$id`:
  `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`
- **Retire Variant URI:** Treat `https://sidpa.org/schemas/v1/idu-manifest.json` (`SRC-002` p. 6) as an early draft alias, non-conformant for Manifest v1.0 validation.

### 2.2 Platform Measurement Profile & `tcb_measurement` Validation
A TCB measurement is a specific platform attestation artefact, not a generic hexadecimal string. `0.3.0-proposed` separates the **outer JSON envelope constraint** from **platform-specific measurement validation**:

- **Outer Envelope Constraint (`hardware_attestation.tcb_measurement`):** Lowercase `0x`-prefixed hexadecimal string (`^0x[a-f0-9]{40,96}$` per `SRC-001` p. 11). This regex is an **envelope syntax bound only**, not the normative platform validation rule.
- **Classify `SRC-002` p. 6 Example:** Treat `"0x1abc2345de6789f0123456789abcdef012345678"` (39 hex chars) as an illustrative blueprint typo; do not relax the 40-hex-character envelope minimum.
- **Required Platform Binding (`measurement_profile_id` + `tcb_hash_alg`):** `hardware_attestation` includes `measurement_profile_id` and `tcb_hash_alg` binding the platform, exact attestation evidence field, algorithm, lowercase hex encoding, and exact digest length:

| Platform | Proposed `measurement_profile_id` | Attestation Evidence & Measurement Field | Algorithm & Exact Digest Length | Status |
| :--- | :--- | :--- | :--- | :--- |
| `AMD_SEV_SNP` | `sev-snp-launch-sha384-v1` | AMD SEV-SNP Guest Attestation Report `measurement` (launch digest) | `SHA-384` · exactly `96` hex chars (48 bytes) | `[PROVISIONAL — PENDING WG-2]` |
| `INTEL_TDX` | `tdx-mrtd-rtmr-sha384-v1` | Intel TDX Quote distinguishing `MRTD` (initial TD measurement) from `RTMR[0..3]` (runtime measurement registers) | `SHA-384` · `96` hex chars (48 bytes) per bound register/profile | `[PROVISIONAL — PENDING WG-2]` |
| `NVIDIA_CONFIDENTIAL_COMPUTE` | `nvidia-cc-attestation-v1` | GPU CC attestation evidence report / RIM measurement field *(exact GPU attestation field & hardware SKUs to be specified by `WG-2`)* | `SHA-256` (`64` hex) or `SHA-384` (`96` hex) per GPU profile | `[PROVISIONAL — PENDING WG-2 & SAR-UD-020]` |

- **Legacy Digest Exception Governance (`40–63` hex chars):** Digests shorter than `64` hex chars are rejected by default. Any legacy `40–63` hex profile requires formal registration in an accredited `WG-2` legacy-profile registry with Standards Council approval and a mandatory sunset/deprecation date `[PROVISIONAL — PENDING WG-2]`.

### 2.3 Unified `payload_metrics` & `waste_metrics` Structure
Preserve additive auditability required by Ledger 2 (`SRC-004` Sec. 7.2, p. 9) while accommodating descriptive metadata from `SRC-002`:

1. **`payload_metrics` Required Properties (`SRC-001` p. 11):**
   `input_hash`, `output_hash`, `idu_gross_count`, `idu_net_count`, `waste_metrics`.
2. **`payload_metrics` Optional / Metadata Properties:**
   - `quality_score` (`number`, `[0.0, 1.0]`, optional in `SRC-001` p. 11 and illustrated in `SRC-002` p. 6; semantic linkage to $V$/$U$ deferred to `SAR-ADR-004`).
   - `idu_type` (`string`, e.g., `"verified_structured_reasoning"`, optional descriptive metadata from `SRC-002` p. 6).
   - Deprecate standalone `idu_count` (`SRC-002` p. 6) in favor of explicit `idu_gross_count` and `idu_net_count` so waste deductions are never hidden.
3. **`waste_metrics` Required Properties (`SRC-001` p. 12):**
   `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`).
4. **`waste_metrics` Optional Derived Properties (`SRC-002` p. 7):**
   - `cache_hit_flag` (`boolean`) and `agent_loop_overhead_pct` (`number`, `[0.0, 100.0]`) may be included as optional fields, provided `waste_breakdown` remains mandatory whenever `waste_metrics` is validated.
5. **Reconciliation Invariant Note (Illustrative Pending `SAR-ADR-004`):**
   - Downstream Ledger 2 reconciliation expects `idu_gross_count`, `idu_net_count`, and `waste_metrics` to reconcile via an explicit accounting invariant (illustratively $\text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - \text{IDU}_{\text{waste}}$); this expression remains **illustrative and non-normative** until `SAR-ADR-004` (`D3`) resolves unit and token-to-IDU conversion rules.

### 2.4 Consolidated Replay Protection, Key Lifecycle & Explicit `lineage` Reservation (`D4` Completeness)
Before Manifest v1.0 (`SAR-SPEC-005` / `STD-21`) advances from `Draft` to `Candidate Standard`, `WG-2` and `WG-3` must ratify these deterministic rules:

1. **Consolidated Replay Protection & Ordering Policy (`run_context`):**
   - **`run_id` Uniqueness:** `run_id` (UUIDv4/v7) is unique within a defined `(provider_id, accounting_scope)`; resubmitting an existing `run_id` with a new `nonce` is rejected as a replay.
   - **`nonce` Uniqueness:** Enclave-generated `nonce` ($\ge 128$ bits) is unique within a defined `(signer_key_id, key_epoch)` and never reused across accounting-period boundaries or key rotations.
   - **Primary Ordering Authority:** Enclave-monotonically-increasing `seq_no` per `(signer_key_id, key_epoch)` serves as the primary ordering mechanism where supported by the enclave runtime.
   - **Temporal Evidence & Late Telemetry:** Signed UTC `timestamp` provides temporal evidence and does **not** replace sequence-based replay protection. Ingestion compares `timestamp` against `skew_window` (`[PROVISIONAL — PENDING WG-2]`); legitimate late-arriving telemetry outside `skew_window` (when `run_id` and `nonce` are fresh and `seq_no` is valid) is routed to a **late-arrival quarantine / period-restatement queue** rather than silently accepted or silently discarded (`[PROVISIONAL — PENDING WG-2 & WG-3]`).
   - **Persistence & Hard Rejection:** Replay-detection state (`run_id` and `nonce` indices) persists across accounting-period closes and key rotations; duplicate `(provider_id, run_id)` or reused `(signer_key_id, nonce)` triggers hard rejection at `IAF-102` prior to Ledger 1–3 posting and emits an audit-logged `REPLAY_OR_DUPLICATE_MANIFEST` exception.
2. **Key Lifecycle & Revocation Rules:**
   - Enclave registry tracks `registered_at`, `active`, and explicit `revoked_effective_at` UTC timestamps per `signer_key_id`.
   - Manifests with attested `timestamp >= revoked_effective_at` are rejected at `IAF-102`; manifests signed prior to `revoked_effective_at` remain auditable under historical validity rules unless key compromise retroactivity is declared (`[PROVISIONAL — PENDING WG-2]`).
   - Hardware eligibility scope remains subject to `SAR-UD-020`.
3. **Explicit Reserved `lineage` Property (No `additionalProperties` Wildcard):**
   - Root Manifest v1.0 disallows arbitrary unvalidated top-level extensions (`additionalProperties: false`) and reserves an explicit optional **`lineage`** property carrying a required `"lineage_schema_version"` field (string) when present.
   - **Normative Lineage Semantics Deferred:** The internal structure of `lineage`, parent-child execution correlation, nested `sub_manifests`, and MCP event lineage (`tools/call`, `resources/read`) are **not** defined in `SAR-ADR-003` and are explicitly deferred to **`SAR-ADR-005`**.

---

## 3. Alternatives Considered

- **Adopt `SRC-002` (`idu-manifest.json` / `idu_count`) as canonical:** Rejected because omitting `idu_gross_count`, `idu_net_count`, and `waste_breakdown` breaks Ledger 2 additive auditability (`SRC-001` p. 9, `SRC-004` Sec. 7.2) and relaxing `tcb_measurement` to 39 hex chars weakens digest validation.
- **Rely solely on regex `^0x[a-f0-9]{40,96}$` without `measurement_profile_id`:** Rejected because a generic hex length does not bind the platform attestation field (`MRTD` vs. `RTMR` vs. SEV-SNP report measurement) or prevent legacy-length bypasses.
- **Reserve `lineage` via `additionalProperties: true`:** Rejected because unrestricted `additionalProperties` weakens schema validation rather than reserving a versioned, controlled extension point.

---

## 4. Consequences & Next Dependencies

- **Current Status:** Remains **`Proposed`** until `WG-2` and `WG-3` complete technical review (closing `[PROVISIONAL]` profile, skew, late-arrival, and key-revocation parameters), Standards Council endorses it, and the Board resolves `D4`.
- **Downstream Dependency:** Once reviewed/approved, updates `SAR-SPEC-001`, `SAR-SPEC-005` (`IAF-102`), and `SAR-TST-001` to prune `[PROVISIONAL — PENDING SAR-UD-008]` branches and establishes the durable evidence interface for `SAR-ADR-004` (`D3`) and `SAR-ADR-005` (`STD-32`).
