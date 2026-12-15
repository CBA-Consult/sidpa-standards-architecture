# SAR-SPEC-005: IAF Standard 102 — Execution Manifest & Ledger Signature Gate

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-SPEC-005` |
| **Object Type** | `Technical Specification` |
| **Classification** | `Source-Extracted` (`Draft` — Provisional Pending Manifest Reconciliation `D4`) |
| **Charter Lifecycle Stage** | `Draft` (`SRC-001` Sec. 7.3 Year-1 Deliverable: `TEE Attestation Manifest v1.0`) |
| **Target Standard** | `SAR-STD-021` (`STD-21`) |
| **Source Provenance** | `SRC-002` Sec. 2.3 (pp. 6–7 — cites `IAF Standard 102`); `SRC-001` Sec. 5.2 (pp. 10–12), Sec. 7.3 (p. 17); `SRC-003` Sec. 01–04 (pp. 1–2); `SRC-004` Sec. 5, 15 `D4`, 16 (pp. 7, 17, 18) |
| **Version** | `0.1.1-draft` |
| **Owner / Working Group** | `WG-2 (SSI)` + `WG-3 (IAF)` *(co-ownership per `SRC-004` p. 7)* |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) *(Reconciliation proposal: [SAR-ADR-003](../09-architecture-decisions/SAR-ADR-003.md))* |

> **Non-Ratified Provisional Draft (`SAR-ADR-002`):** `IAF Standard 102` is cited by name in `SRC-002` Sec. 2.3 (p. 6). This draft preserves the signature-gate rule and both conflicting JSON schema representations (`SRC-001` vs. `SRC-002`) under `[PROVISIONAL]` tags pending `SAR-UD-008`, `SAR-UD-009`, `SAR-UD-013`, and Board Decision `D4`.

---

## 1. Purpose & Scope

Defines the cryptographic JSON Execution Manifest validation and ledger admission gate (**`IAF Standard 102`**) required before any capacity, delivery, or value record may post to SIA Ledgers 1, 2, or 3 (`SRC-002` p. 6).

---

## 2. Epistemic Basis & Provisional Dependencies

- **Explicitly Stated in Source:**
  - `SRC-002` Sec. 2.3 (p. 6): *"Under IAF Standard 102, no transaction may be posted to Ledger 1, 2, or 3 without a validated signature matching a registered enclave public key."*
  - `SRC-001` Sec. 5.2 (pp. 10–12): JSON Schema (`draft/2020-12`, `$id`: `https://sidpa.org/schemas/v1/idu-attestation-manifest.json`).
  - `SRC-002` Sec. 2.3 (pp. 6–7): Example JSON manifest payload referencing `https://sidpa.org/schemas/v1/idu-manifest.json`.
- **Provisional Dependencies Blocking Promotion:**
  - `[PROVISIONAL — PENDING SAR-UD-008 / D4]`: Schema URI, `tcb_measurement` hex length (`40–96` chars vs. `39`-char sample), and `payload_metrics` / `waste_metrics` required fields.
  - `[PROVISIONAL — PENDING SAR-UD-009]`: Standalone original `IAF Standard 102` clause set (key lifecycle, replay protection / nonce rules, `anchor_tx_id` optionality).
  - `[PROVISIONAL — PENDING SAR-UD-013]`: Extension fields for `SRC-003` nested sub-agent TEE sub-manifests and MCP `tools/call` / `resources/read` correlation chains (`STD-32`).

---

## 3. Standalone Draft Specification (`Draft`, Non-Ratified)

### 3.1 Ledger Admission Signature Gate (`SRC-002` p. 6)
1. **Registered Enclave Public Key Check:** The SIA Accounting Daemon verifies `security_signature.signer_key_id` and `security_signature.signature` against the registered enclave public-key registry.
2. **Hash Commitment Integrity:** `model_hash`, `container_digest`, `input_hash`, and `output_hash` conform to `^sha256:[a-f0-9]{64}$` (`SRC-001` p. 11).
3. **Rejection Rule:** Any missing, expired, unregistered, or invalid signature blocks posting to Ledgers 1, 2, and 3 (`IAF Standard 102`).

### 3.2 Canonical Manifest Structure & Provisional Field Variants (`[PROVISIONAL — PENDING SAR-UD-008 / D4]`)

Common required top-level objects (`SRC-001` p. 10; `SRC-002` pp. 6–7):
`meta`, `run_context`, `model_provenance`, `hardware_attestation`, `payload_metrics`, `sla_and_pricing`, `security_signature`.

| Schema Element | Variant A (`SRC-001` Sec. 5.2, pp. 10–12) | Variant B (`SRC-002` Sec. 2.3, pp. 6–7) | Status |
| :--- | :--- | :--- | :--- |
| **Schema URI** | `https://sidpa.org/schemas/v1/idu-attestation-manifest.json` | `https://sidpa.org/schemas/v1/idu-manifest.json` | `[PROVISIONAL — PENDING SAR-UD-008]` |
| **`tcb_measurement`** | Regex `^0x[a-f0-9]{40,96}$` (40–96 hex chars) | Example `0x1abc2345de6789f0123456789abcdef012345678` (39 hex chars) | `[PROVISIONAL — PENDING SAR-UD-008]` |
| **`payload_metrics` counts** | Required: `idu_gross_count`, `idu_net_count`; Optional: `quality_score` (`[0.0, 1.0]`) | Illustrates: `idu_count`, `idu_type`, `quality_score` | `[PROVISIONAL — PENDING SAR-UD-008]` |
| **`waste_metrics`** | Required: `raw_tokens_generated`, `effective_tokens_delivered`, `waste_breakdown` (`w_loop_tokens`, `w_context_tokens`, `w_spec_tokens`) | Illustrates: `raw_tokens_generated`, `effective_tokens_delivered`, `agent_loop_overhead_pct`, `cache_hit_flag` | `[PROVISIONAL — PENDING SAR-UD-008]` |
| **Multi-Agent / MCP Fields** | Absent in `SRC-001` schema | Absent in `SRC-002` payload | `[PROVISIONAL — PENDING SAR-UD-013]` |

### 3.3 Relationship to `IAF-101` & Wider `SSI` Architecture — What `IAF-102` Proves vs. Does Not Prove

| Aspect | Scope & Boundary |
| :--- | :--- |
| **Role in Wider `SSI` Architecture** | `IAF-102` (`SAR-SPEC-005`) operates at the **transaction / ledger-posting gate** (Ledgers 1–3), consuming hardware-attested manifests produced on enclaves admitted under `IAF-101` (`SAR-SPEC-004`). |
| **What `IAF-102` Proves** | That the JSON Execution Manifest bears a cryptographically valid signature from a registered enclave public key and binds `input_hash`, `output_hash`, `model_hash`, `container_digest`, and `tcb_measurement` to the submitted payload at signing time. |
| **What `IAF-102` Does NOT Prove** | A valid signature does **not** by itself establish the factual truth or usefulness of the model output (`IOA`), the accuracy of un-attested upstream inputs or external MCP side effects (`SAR-UD-013`), lawful data processing under GDPR/EU AI Act (`SRC-004` Sec. 6 p. 8), or accounting recognition under US GAAP/IFRS (`SRC-004` Sec. 7.1 p. 9). |

---

## 4. Verification & Traceability

| Relationship | Target ID | Target Path | Basis |
| :--- | :--- | :--- | :--- |
| `specifies` | `SAR-STD-021` (`STD-21`) | [STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md) | `Explicit` (`SRC-002` p. 6, `SRC-004` Sec. 5) |
| `satisfies` | `SAR-REQ-014` | [TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) | `Inferred (SAR requirement mapping grounded in SRC-001, SRC-002)` |
| `verified_by` | `SAR-TST-001` | [SAR-TST-001](../05-assurance-and-certification/tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md) | `Inferred (Phase 3 verification mapping)` |
