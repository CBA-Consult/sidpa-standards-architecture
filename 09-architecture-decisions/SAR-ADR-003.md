# SAR-ADR-003: Manifest v1.0 Schema Reconciliation (`SAR-UD-008`, Board Decision `D4`)

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-003` |
| **Status** | `Proposed (Pending WG-2/WG-3 Technical Review & Board Decision D4 Approval)` |
| **Version** | `0.2.0-proposed` |
| **Date** | `2026-12-15` |
| **Owner** | `WG-2 (SSI)` & `WG-3 (IAF)` *(Approval Authority: Standards Council → Board `D4`)* |
| **Impacted Areas** | `03-technical-specifications/SAR-SPEC-001`, `SAR-SPEC-005`, `04-data-and-evidence-model/SAR-EVM-001`, `05-assurance-and-certification/tests/SAR-TST-001` |
| **Addresses** | `SAR-UD-008`, `SRC-004` Sec. 15 `D4` (p. 17) & Sec. 16 Days 30–60 (p. 18) |
| **Review Record** | [SAR-ADR-003 Review and Closure Record](./SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md) |

> **Governance Guardrail:** This ADR records a **proposed technical reconciliation** for `SAR-UD-008` and Board Decision `D4`. It remains in `Proposed` status until `WG-2`/`WG-3` review closes all open dependencies and the Board approves `D4`. It does **not** ratify `STD-21` (`IAF-102`), does **not** resolve `D3` formula semantics (`SAR-ADR-004`) or `STD-32` normative lineage (`SAR-ADR-005`), and keeps `IOA` excluded (`D6`). A valid manifest signature proves cryptographic key provenance and payload commitment since signing—it does **not** establish that underlying execution claims are true (`SAR-SPEC-005` Sec. 3.3).

---

## 1. Context

The Execution Manifest is the evidence interface connecting hardware execution (`IAF-101` / `SSI`), verification (`SAR-TST-001`), and three-ledger accounting (`IAF-102` / Ledgers 1–3). Currently, `SRC-001` Sec. 5.2 (pp. 10–12) and `SRC-002` Sec. 2.3 (pp. 6–7) conflict across schema URI, `tcb_measurement` hex length, and `payload_metrics` / `waste_metrics` structure (`SAR-UD-008`). Following initial review of `0.1.0`, four technical gaps were identified and addressed in `0.2.0-proposed`: explicit digest algorithm & platform-measurement binding, replay-protection uniqueness/ordering/rejection rules, deferral of normative lineage semantics to `SAR-ADR-005`, and reconciliation vector completeness (`SAR-TST-002-03`).

---

## 2. Proposed Decision (For `WG-2` / `WG-3` & Board `D4` Approval)

### 2.1 Canonical Schema URI & JSON Schema Version
- **Adopt `SRC-001` Sec. 5.2 (p. 10):** JSON Schema Draft `2020-12` with canonical `$id`:
  `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`
- **Retire Variant URI:** Treat `https://sidpa.org/schemas/v1/idu-manifest.json` (`SRC-002` p. 6) as an early draft alias, non-conformant for Manifest v1.0 validation.

### 2.2 `tcb_measurement` Format, Algorithm & Platform Profile Binding
- **Encoding & Regex:** Lowercase hexadecimal string with `0x` prefix (`^0x[a-f0-9]{40,96}$` for backward-compatible outer envelope validation per `SRC-001` p. 11).
- **Classify `SRC-002` p. 6 Example:** Treat `"0x1abc2345de6789f0123456789abcdef012345678"` (39 hex chars) as an illustrative typo; do not relax minimum length below 40 hex chars.
- **Required Algorithm & Platform Measurement Profile (`hardware_attestation`):**
  - Require explicit `tcb_hash_alg` alongside `enclave_platform` so digest length is unambiguously bound to algorithm and platform:
    - `AMD_SEV_SNP`: `SHA-384` (`96` hex chars / 48 bytes; SEV-SNP launch measurement digest) `[PROVISIONAL — PENDING WG-2 PROFILE CONFIRMATION]`.
    - `INTEL_TDX`: `SHA-384` (`96` hex chars / 48 bytes; TDX MRTD/RTMR measurement digest) `[PROVISIONAL — PENDING WG-2 PROFILE CONFIRMATION]`.
    - `NVIDIA_CONFIDENTIAL_COMPUTE`: Platform-specific digest profile (`SHA-256` `64` hex chars or `SHA-384` `96` hex chars per GPU attestation specification) `[PROVISIONAL — PENDING WG-2 & SAR-UD-020]`.
  - Shorter `40–63` hex digests (e.g., legacy `SHA-160`) are rejected unless bound to an explicitly registered legacy platform profile `[PROVISIONAL — PENDING WG-2]`.

### 2.3 Unified `payload_metrics` & `waste_metrics` Structure
Preserve additive auditability required by Ledger 2 (`SRC-004` Sec. 7.2, p. 9) while accommodating descriptive metadata from `SRC-002`:

1. **`payload_metrics` Required Properties (`SRC-001` p. 11):**
   `input_hash`, `output_hash`, `idu_gross_count`, `idu_net_count`, `waste_metrics`.
2. **`payload_metrics` Optional / Metadata Properties:**
   - `quality_score` (`number`, `[0.0, 1.0]`, already defined as optional in `SRC-001` p. 11 and illustrated in `SRC-002` p. 6; mathematical linkage to $V$/$U$ deferred to `SAR-ADR-004`).
   - `idu_type` (`string`, e.g., `"verified_structured_reasoning"`, adopted as optional descriptive metadata from `SRC-002` p. 6).
   - Deprecate standalone `idu_count` (`SRC-002` p. 6) in favor of explicit `idu_gross_count` and `idu_net_count` so waste deductions are never hidden.
3. **`waste_metrics` Required Properties (`SRC-001` p. 12):**
   `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`).
4. **`waste_metrics` Optional Derived Properties (`SRC-002` p. 7):**
   - `cache_hit_flag` (`boolean`) and `agent_loop_overhead_pct` (`number`, `[0.0, 100.0]`) may be included as optional fields, provided `waste_breakdown` remains mandatory whenever `waste_metrics` is validated.

### 2.4 Replay Protection, Key Lifecycle & Reserved Lineage Hook (`D4` Completeness)
Before Manifest v1.0 (`SAR-SPEC-005` / `STD-21`) advances from `Draft` to `Candidate Standard`, `WG-2` and `WG-3` must close these normative parameters:

1. **Replay Protection & Ordering (`run_context`):**
   - **Uniqueness Domain:** Composite tuple `(provider_id, signer_key_id, run_id, nonce)` MUST be unique within the accounting period and registered-key retention window (`run_id` UUIDv4/v7 + enclave-generated `nonce` >= 128 bits).
   - **Ordering Authority:** Enclave-monotonically-increasing `seq_no` per `(signer_key_id)` or enclave-attested UTC `timestamp` bound inside the signed payload (`security_signature` covers `run_context`).
   - **Clock-Skew Handling:** Ingestion daemon rejects manifests whose `timestamp` falls outside `[verifier_utc - skew_window, verifier_utc + skew_window]` (`skew_window` parameter `[PROVISIONAL — PENDING WG-2]`).
   - **Duplicate / Replay Rejection:** Duplicate `(signer_key_id, run_id)` or reused `nonce` / out-of-window replay triggers hard rejection at the `IAF-102` gate prior to Ledger 1–3 posting and emits an audit-logged `REPLAY_OR_DUPLICATE_MANIFEST` exception.
2. **Key Lifecycle Verification:**
   - Verifier checks `signer_key_id` status (`registered`, `active`, not `revoked` or `expired`) at manifest `timestamp` against the accredited enclave public-key registry, and resolves `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` hardware scope).
3. **Reserved Extension Hook for `STD-32` (`Lineage` Semantics Deferred):**
   - Manifest v1.0 schema reserves an optional `lineage` extension slot (`additionalProperties` / optional `lineage` object) so `STD-32` fields can attach without breaking single-run v1.0 schemas.
   - **Normative Lineage Semantics Deferred:** Parent-child execution correlation, nested `sub_manifests`, and MCP event lineage (`tools/call`, `resources/read`) are **not** defined in `SAR-ADR-003` and are explicitly deferred to **`SAR-ADR-005`**.

---

## 3. Alternatives Considered

- **Adopt `SRC-002` (`idu-manifest.json` / `idu_count`) as canonical:** Rejected because omitting `idu_gross_count`, `idu_net_count`, and `waste_breakdown` breaks Ledger 2 additive auditability (`SRC-001` p. 9, `SRC-004` Sec. 7.2) and relaxing `tcb_measurement` to 39 hex chars weakens digest validation.
- **Accept bare `40–96` hex without algorithm/platform binding:** Rejected because ambiguous digest lengths prevent deterministic verifier validation across `AMD_SEV_SNP`, `INTEL_TDX`, and `NVIDIA_CONFIDENTIAL_COMPUTE`.
- **Define normative parent-child lineage inside `SAR-ADR-003`:** Rejected to preserve clean separation between single-run Manifest v1.0 attestation (`D4`) and multi-agent/MCP boundary accounting (`SAR-ADR-005` / `STD-32`).

---

## 4. Consequences & Next Dependencies

- **Current Status:** Remains **`Proposed`** until `WG-2` and `WG-3` complete technical review (closing `[PROVISIONAL]` profile/skew parameters) and the Board resolves `D4`.
- **Downstream Dependency:** Once reviewed/approved, updates `SAR-SPEC-001`, `SAR-SPEC-005` (`IAF-102`), and `SAR-TST-001` to prune `[PROVISIONAL — PENDING SAR-UD-008]` branches and establishes the stable interface for `SAR-ADR-004` (`D3`) and `SAR-ADR-005` (`STD-32`).
