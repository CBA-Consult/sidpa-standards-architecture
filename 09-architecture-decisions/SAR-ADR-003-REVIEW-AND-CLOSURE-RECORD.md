# SAR-ADR-003 Review Disposition Record (Review & Closure Tracking)

| Attribute | Value |
| :--- | :--- |
| **Record ID** | `SAR-ADR-003-REV-001` |
| **Document Role** | `Review Disposition Record` *(filename retained for continuity; ADR closure is **NOT** achieved)* |
| **Target ADR** | [SAR-ADR-003: Manifest v1.0 Schema Reconciliation](./SAR-ADR-003.md) (`0.3.0-proposed`) |
| **Board Decision Ref** | `D4` (`SRC-004` Sec. 15, p. 17) & `SAR-UD-008` |
| **Version** | `0.2.1` |
| **Review Date** | `2026-12-15` |
| **Governing Policy** | [GOVERNANCE.md](../GOVERNANCE.md), [SAR-ADR-002](./SAR-ADR-002.md) |

---

## 1. Institutional Status Summary

| Dimension | Current State |
| :--- | :--- |
| **Review findings** | `Dispositioned` (across `0.2.0-proposed` & `0.3.0-proposed`) |
| **Technical amendments** | `Incorporated` (by repository author in `SAR-ADR-003` `0.3.0-proposed` and `SAR-TST-002` `0.1.3`) |
| **Working-group review (`WG-2`, `WG-3`)** | `Pending` (author amendments do **not** constitute working-group approval) |
| **Standards Council endorsement** | `Pending` |
| **Board decision `D4`** | `Pending` |
| **ADR closure** | **`Not achieved` (retain `Proposed`)** |

> **Status Preservation:** `SAR-ADR-003` remains strictly **`Proposed`**. Incorporating technical clarifications into `0.3.0-proposed` resolves editorial/design comments from repository review only; it does **not** represent working-group sign-off, Standards Council endorsement, or Board `D4` resolution, and does **not** promote `STD-21` (`IAF-102`).

---

## 2. Disposition of Review Findings (`6e7cf9e` and `52d46a3` Reviews)

| Area | Review Finding | Disposition & Applied Clarification | Target Location | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Manifest Digest & Platform Profile** | `tcb_measurement` (`40–96` hex) needed explicit `measurement_profile_id` binding platform, measurement field (`MRTD` vs. `RTMR` vs. SEV-SNP vs. NVIDIA CC), algorithm, and strict legacy-exception governance. | Demoted `^0x[a-f0-9]{40,96}$` to outer envelope syntax only; added `measurement_profile_id` + `tcb_hash_alg` table (`sev-snp-launch-sha384-v1`, `tdx-mrtd-rtmr-sha384-v1`, `nvidia-cc-attestation-v1`) and restricted `40–63` hex exceptions to accredited `WG-2` legacy-profile registry with sunset date (`[PROVISIONAL — PENDING WG-2]`). | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.2 | `Technical Amendment Incorporated (Pending WG-2)` |
| **2. Consolidated Replay & Key Lifecycle** | Tuple `(provider_id, signer_key_id, run_id, nonce)` allowed `run_id` replay with a new `nonce`; needed consolidated rules across periods, key rotation, late telemetry, and `revoked_effective_at`. | Separated `run_id` uniqueness `(provider_id, accounting_scope)` from `nonce` uniqueness `(signer_key_id, key_epoch)`; designated `seq_no` as primary ordering; defined `timestamp` as temporal evidence with late-arrival quarantine/restatement queue; added persistence across period/key boundaries and `revoked_effective_at` treatment. | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(1–2) | `Technical Amendment Incorporated (Pending WG-2/WG-3)` |
| **3. Explicit `lineage` Extension Point** | `additionalProperties` / optional `lineage` phrasing weakened schema validation; needed explicit versioned property while deferring semantics to `SAR-ADR-005`. | Disallowed arbitrary root properties (`additionalProperties: false`) and reserved an explicit optional `lineage` object requiring `"lineage_schema_version"`; normative `lineage` structure and parent-child/MCP semantics remain deferred to `SAR-ADR-005`. | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(3) | `Deferred to SAR-ADR-005` |
| **4. Illustrative Reconciliation Invariant** | `idu_gross_count`, `idu_net_count`, and `waste_metrics` reconciliation needs explicit invariant framing without preempting `SAR-ADR-004`. | Added illustrative invariant ($\text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - \text{IDU}_{\text{waste}}$) explicitly marked non-normative pending `SAR-ADR-004` (`D3`) unit/conversion resolution. | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.3(5) | `Technical Amendment Incorporated (Pending ADR-004)` |
| **5. `SAR-TST-002-03` Gross Input & Factor-of-1,000 Discrepancy** | (a) `288,000` gross in `SRC-002` branch is derived (`250k + 38k`), not printed; (b) `$200,000 / 250,000 = $0.80` vs. printed `$0.00080` (1,000x discrepancy across `SRC-001`/`SRC-002`). | Relabeled `branch_b_src002_derived_gross_idus` (`250,000 + 38,000 = 288,000`); logged factor-of-1,000 source arithmetic discrepancy as `SAR-UD-021`; marked `SAR-TST-002-03` **`BLOCKED — DO NOT USE AS DETERMINISTIC ACCOUNTING REFERENCE`** pending `SAR-UD-010` & `SAR-UD-021`. | [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) (`0.1.3`), [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) (`SAR-UD-021`) | `Fixed / Logged as SAR-UD-021` |

---

## 3. Open Specification-Completeness Observations (`39bb5d2` Follow-Up Review)

The four observations below do not reopen the overall direction of `SAR-ADR-003`, and must be resolved by `WG-2`/`WG-3` prior to `Candidate Standard` promotion:

| Area | Observation | Required Closure Action | Target |
| :--- | :--- | :--- | :--- |
| **TCB measurement representation** | Intel TDX references both `MRTD` and `RTMR[0–3]`, but Manifest v1.0 does not yet define the multi-measurement JSON object structure, field identity, or ordering. | Specify explicit measurement object structure (field names, register indices, and deterministic ordering) bound to `measurement_profile_id` and its platform interpretation. | `WG-2` Manifest v1.0.x / `SAR-SPEC-005` |
| **NVIDIA profile** | Algorithm options (`SHA-256`/`SHA-384`) are listed, but exact GPU attestation evidence field and supported hardware SKUs remain unspecified. | Keep `nvidia-cc-attestation-v1` explicitly `[PROVISIONAL]` until `WG-2` defines and validates the attestation evidence field and SKU scope (`SAR-UD-020`). | `WG-2` (`SAR-UD-020`) |
| **Replay & key epochs** | `seq_no` is primary ordering authority per signer key and key epoch, but epoch transition continuity/reset policy and new-epoch verifier validation are unspecified. | Specify how `seq_no` state carries or resets cleanly across key rotation and how the verifier validates a new `key_epoch` against the enclave key registry. | `WG-2` (`SAR-SPEC-005`) |
| **Lineage extension envelope** | `lineage_schema_version` is reserved, but its format constraints and minimum envelope fields are not yet specified. | Define the minimal `lineage` JSON envelope and `lineage_schema_version` pattern (e.g., SemVer) while leaving parent-child and MCP semantics in [SAR-ADR-005](./SAR-ADR-005.md). | `WG-2` + `WG-3` (`SAR-ADR-003` / `SAR-ADR-005`) |

---

## 4. Formal Review & Approval Evidence Table

| Review Body | Reviewer / Representative | Review Date | Evidence | Status |
| :--- | :--- | :--- | :--- | :--- |
| `WG-2 (SSI)` | `Pending` | `Pending` | Review comments / approval record | `Open` |
| `WG-3 (IAF)` | `Pending` | `Pending` | Review comments / approval record | `Open` |
| `Standards Council` | `Pending` | `Pending` | Endorsement record | `Open` |
| `Board of Governors` *(once constituted per `SAR-UD-002`)* | `Pending` | `Pending` | `D4` resolution | `Open` |

---

## 5. Preserved Boundaries & Next Sequence

- **What `IAF-102` / Manifest Signatures Do Not Prove:** A valid signature establishes key provenance and payload commitment since signing—not factual truth of execution claims (`SAR-SPEC-005` Sec. 3.3).
- **Charter Governance Rule Attribution:** The `>66%` Board supermajority + multi-cloud interoperability rule in [METAMODEL.md](../01-architecture/METAMODEL.md) and [GOVERNANCE.md](../GOVERNANCE.md) remains explicitly attributed as a `Source-Extracted` Charter design rule (`SRC-001` Sec. 6.1) pending formal institutional constitution (`SAR-UD-002`).
- **Exclusions Retained:** `IOA` (`SAR-STD-080`) remains excluded (`D6`); document-generation automation remains deferred (`SAR-ADR-001`).
- **Queued Next Steps:** Prepare `SAR-ADR-004` (`IPC`, `IDU`, validity, waste units, and `SAR-UD-010`/`021` numerical reconciliation — `D3`) and `SAR-ADR-005` (Agent, Sub-Agent & MCP accounting boundary and `lineage` — `STD-32` / `SAR-UD-013`) in `Proposed` form, keeping dependencies on `D4` explicit.
