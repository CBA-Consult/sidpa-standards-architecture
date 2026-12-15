# SAR-ADR-003 Review and Closure Record

| Attribute | Value |
| :--- | :--- |
| **Record ID** | `SAR-ADR-003-REV-001` |
| **Target ADR** | [SAR-ADR-003: Manifest v1.0 Schema Reconciliation](./SAR-ADR-003.md) (`0.2.0-proposed`) |
| **Board Decision Ref** | `D4` (`SRC-004` Sec. 15, p. 17) & `SAR-UD-008` |
| **Overall Decision Status** | **`OPEN — Proposed (Pending WG-2 & WG-3 Sign-Off and Board D4 Resolution)`** |
| **Review Date** | `2026-12-15` |
| **Governing Policy** | [GOVERNANCE.md](../GOVERNANCE.md), [SAR-ADR-002](./SAR-ADR-002.md) |

---

## 1. Review Purpose

This record tracks technical review findings against [SAR-ADR-003](./SAR-ADR-003.md), documents the clarifications incorporated into `0.2.0-proposed` and `SAR-TST-002` (`0.1.2`), and records formal working-group review and Board `D4` closure gates.

> **Status Preservation:** `SAR-ADR-003` remains strictly **`Proposed`**. Neither this review record nor the incorporation of technical clarifications promotes `SAR-ADR-003` to `Accepted` or promotes `STD-21` (`IAF-102`) to `Candidate` or `Ratified`.

---

## 2. Disposition of Review Findings (`6e7cf9e` Review)

| Area | Review Finding | Disposition & Applied Clarification | Target Location | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Manifest Digest (`tcb_measurement`)** | `40–96` lowercase hex range did not identify digest algorithm or link length to platform measurement. | Added explicit lowercase `0x`-prefixed hex encoding rule and required `tcb_hash_alg` binding (`AMD_SEV_SNP` SHA-384 / 96 hex; `INTEL_TDX` SHA-384 / 96 hex; `NVIDIA_CONFIDENTIAL_COMPUTE` SHA-256/384 profile; shorter 40–63 hex digests rejected unless bound to an explicitly registered legacy profile `[PROVISIONAL — PENDING WG-2]`). | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.2 | `Clarified in 0.2.0-proposed (Pending WG-2 Confirmation)` |
| **2. Replay Protection** | `nonce` or `run_id` + monotonic sequence alternatives lacked defined uniqueness scope and replay-detection rules. | Defined composite uniqueness domain `(provider_id, signer_key_id, run_id, nonce)` scoped per registered key; ordering authority (`seq_no` or signed UTC `timestamp`); out-of-window clock-skew rejection (`skew_window` `[PROVISIONAL — PENDING WG-2]`); and hard `IAF-102` rejection + `REPLAY_OR_DUPLICATE_MANIFEST` audit exception prior to Ledger 1–3 posting. | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(1) | `Clarified in 0.2.0-proposed (Pending WG-2 Skew Window)` |
| **3. Manifest Lineage (`STD-32`)** | Optional `lineage` fields anticipated `STD-32`, but parent-child and sub-manifest semantics were undefined. | Reserved optional `lineage` extension hook in Manifest v1.0 while **explicitly deferring all normative parent-child, sub-manifest, and MCP event semantics to `SAR-ADR-005`**. | [SAR-ADR-003](./SAR-ADR-003.md) Sec. 2.4(3) | `Deferred to SAR-ADR-005` |
| **4. Test Vector Completeness (`SAR-TST-002-03`)** | Provided `branch_b_src002_waste_idus = 38,000` and expected `250,000` net IDUs without explicit `288,000` gross input. | Added `"branch_b_src002_gross_idus": 288000.0` explicitly to `SAR-TST-002-03` input vector and documented both deterministic branches (`308,642 - 58,642` and `288,000 - 38,000`), preserving `SAR-UD-010`. | [SAR-TST-002](../05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md) (`0.1.2`) | `Fixed in 0.1.2` |

---

## 3. Working Group Review & Board `D4` Closure Checklist

| Gate Step | Responsible Body | Required Evidence / Condition | Current Status |
| :--- | :--- | :--- | :--- |
| **1. `WG-2 (SSI)` Technical Review** | `WG-2 (Trust & Attestation)` | Confirm `tcb_hash_alg` platform digest profiles, `skew_window` tolerance, key revocation rules, and `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` vs. `H100`). | `Pending Review` |
| **2. `WG-3 (IAF)` Accounting Review** | `WG-3 (Intelligence Accounting)` | Confirm deprecation of single `idu_count` in favor of `idu_gross_count` + `idu_net_count` + `waste_breakdown` and alignment with `SAR-ADR-004` (`D3`). | `Pending Review` |
| **3. Standards Council Endorsement** | `Standards Council` | Confirm schema stability (`draft/2020-12` validator + `SAR-TST-001` updates) and clean boundary with `SAR-ADR-005` (`STD-32`). | `Pending` |
| **4. Board Decision `D4` Resolution** | `Board of Governors` *(once constituted per `SAR-UD-002`)* | Formal resolution of `D4` authorizing `SAR-ADR-003` transition from `Proposed` to `Accepted` and closing `SAR-UD-008`. | `Open — Awaiting D4` |

---

## 4. Preserved Boundaries & Next Sequence

- **What `IAF-102` / Manifest Signatures Do Not Prove:** A valid signature establishes key provenance and payload commitment since signing—not factual truth of execution claims (`SAR-SPEC-005` Sec. 3.3).
- **Charter Governance Rule Attribution:** The `>66%` Board supermajority + multi-cloud interoperability rule in [METAMODEL.md](../01-architecture/METAMODEL.md) and [GOVERNANCE.md](../GOVERNANCE.md) remains explicitly attributed as a `Source-Extracted` Charter design rule (`SRC-001` Sec. 6.1) pending formal institutional constitution (`SAR-UD-002`).
- **Exclusions Retained:** `IOA` (`SAR-STD-080`) remains excluded (`D6`); document-generation automation remains deferred (`SAR-ADR-001`).
- **Queued Next Steps:** Prepare `SAR-ADR-004` (`IPC`, `IDU`, validity, waste units, and `SAR-UD-010` numerical reconciliation — `D3`) and `SAR-ADR-005` (Agent, Sub-Agent & MCP accounting boundary and lineage — `STD-32` / `SAR-UD-013`), followed by an independent specification and test-design review before any promotion to `Candidate Standard`.
