# SRC-007: SIDPA-A / SIDPA-B Pilot & Consortium Charter

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-007` |
| **Document Title** | *SIDPA-A / SIDPA-B Pilot & Consortium Charter — Operational Governance, Working Groups (WG-1 to WG-4), Registry Metadata Boundaries, Attestation Oracle Checkpoints, and Conformance & Dispute Workflows* |
| **Series / Release** | `SIDPA Implementation Architecture • Governance & Operational Blueprint` • Scope: Attested Infrastructure (`SIDPA-A`) & Verified Accounting (`SIDPA-B`) Consortium Pilot • Release v1.0 |
| **Page Count** | 4 pages |
| **Classification** | `Source-Extracted` (Faithful Source Record — Unratified) |
| **Ingestion Date** | `2026-12-16` |

---

## Section-by-Section Faithful Extraction

### Charter Mandate — Measurement Before Monetization, Accounting Before Finance (p. 1)
- Establishes governance and operational architecture for a controlled **SIDPA-A / SIDPA-B Consortium Pilot** validating hardware-attested execution (**SIDPA-A**) and three-ledger intelligence accounting (**SIDPA-B**) prior to any external capital-market issuance or live derivatives trading.
- Consistent with the *SIDPA Constitution* (Volume III), the pilot verifies technical measurement, cryptographic attestation, and ledger reconciliation in enterprise and sovereign testbeds without acting as a statutory regulator or trading venue.

### 1. Pilot Purpose, Scope & Constitutional Guardrails (p. 1)
Three foundational guardrails bind all consortium participants:
- **No Premature Financialization:** Pilot receipts, attested manifests, and accounting summaries support internal FinOps chargebacks, SLA verification, and controlled escrow reconciliation testing—not live public securities issuance or unverified derivative trading.
- **Functional Non-Competition & Neutrality:** Specification stewardship, conformance verification, and registry custody remain structurally separated from commercial cloud operations, proprietary model hosting, and principal trading.
- **Complementary Regulatory Posture:** Pilot schemas and audit trails map directly onto existing statutory and accounting regimes (ISO/IEC, NIST AI RMF, EU AI Act, and IFRS/US GAAP sub-ledger conventions) without displacing regulatory authority.

### 2. Consortium Governance & Working Groups (WG-1 to WG-4) (pp. 1–2)
Balances infrastructure operators, enterprise buyers, independent auditors/verifiers, and technical specialists under a **Pilot Steering & Governance Body** enforcing conflict-of-interest disclosures, recusal rules, and cross-chamber concurrence across four technical working groups:

| Consortium Body / WG | Core Technical & Operational Mandate | Pilot Deliverables & Conformance Role |
| :--- | :--- | :--- |
| **Pilot Steering & Governance Body** | Oversees pilot scope, vendor neutrality, conflict-of-interest disclosures, and conformance gating across supply, demand, and assurance seats. | Ratifies pilot specifications, manages constitutional compliance, and convenes appellate review panels. |
| **WG-1: Compute & Input Cost (`SCIP` / `IPC`)** | Defines rated capacity normalization (`IPC`), power/cooling telemetry conventions, and hardware depreciation schedules. | Publishes baseline `SCIP` cost-accounting templates and cluster normalization rules. |
| **WG-2: Trust & Attestation (`SSI`)** | Specifies Trusted Execution Environment (`TEE`) measurement profiles, model hash provenance, and sovereign residency proofs. | Establishes `SIDPA-A` hardware root-of-trust baselines and enclave manifest validation schemas. |
| **WG-3: Intelligence Accounting (`SIA` / `IAF`)** | Governs net $\text{IDU}_{\text{net}}$ rules, Three-Ledger reconciliation (Capacity $\rightarrow$ Delivery $\rightarrow$ Value), and agentic waste ($W$) isolation. | Delivers `sia-ledger.v1` reconciliation specifications and `SIDPA-B` audit criteria. |
| **WG-4: Market & Settlement (`SII`)** | Tests benchmark index methodologies, transfer-pricing schedules, and oracle-to-escrow settlement handoffs in simulated runs. | Validates deterministic oracle pricing and SLA liquidated-damage triggers prior to live clearing. |

### 3. Registry Metadata Boundaries (Zero Payload Custody) (p. 2)
Under the **Zero Payload Custody** constitutional lock, the pilot registry operates strictly as an append-only metadata, identifier, and cryptographic digest ledger:

| In-Scope Registry Metadata & Digests (On-Registry) | Out-of-Scope / Strictly Excluded Content (Off-Registry) |
| :--- | :--- |
| Canonical `model_id`, semantic version, immutable `model_hash`, and container image digest. | Raw customer prompts, enterprise payloads, and unhashed inference completions. |
| Certified facility/node IDs, rated `IPC` / `TIPC` capacity tiers, sovereign jurisdiction codes, and `SIDPA-A/B` badge status. | Proprietary model weights, LoRA adapters, and private fine-tuning datasets. |
| Execution `run_id`, timestamps, `tcb_measurement` values, input/output hashes, SLA tags, and signer key IDs. | Confidential bilateral commercial pricing terms, customer identities, and internal GL cost-center details not needed for cryptographic proof. |
| `IDU` digest roots, `SIA` reconciliation hashes, and append-only ledger anchor references. | *(Excluded)* |

### 4. Attestation Oracle Checkpoints (End-to-End Pilot Flow) (p. 3)
Four deterministic oracle and accounting checkpoints connect hardware-level enclave proofs to **SIA** accounting ledgers:
1. **Checkpoint 1 — Enclave Execution & Manifest Signing (`SIDPA-A`):** Workloads execute inside hardware-isolated `TEE` enclaves (e.g., AMD SEV-SNP, Intel TDX), emitting a signed manifest (`idu-manifest.v1`) containing `run_id`, `model_id`, `model_hash`, `model_version`, `container_digest`, `hardware_id`, `tcb_measurement`, `timestamp`, `input_hash`, `output_hash`, `sla_id`, `signer_key_id`, and enclave/HSM signature.
2. **Checkpoint 2 — Registry & Provenance Validation:** The oracle verifies the enclave/HSM signature and cross-checks `model_hash`, `tcb_measurement`, facility conformance status, and sovereign residency tags against registered metadata.
3. **Checkpoint 3 — Quality, Waste & Three-Ledger Reconciliation (`SIDPA-B`):** The `SIA` reconciliation engine evaluates SLA/canary quality thresholds (`<0.01%` drift), isolates and deducts non-productive waste ($W$, such as recursive agent loops or retries), accounts for KV-cache reuse, and computes net attested $\text{IDU}_{\text{net}}$ alongside `SCIP` and Intelligence Yield.
4. **Checkpoint 4 — Ledger Anchoring & Reconciliation Trigger:** Verified manifest digests, `IDU` ledger records (`idu_id`, `run_id`, `consumer_id`, `idu_count`, `idu_type`, `quality_score`, `attestation_ref`, `price_index_ref`), and yield summaries are anchored to the append-only ledger to drive SLA verification, FinOps chargebacks, or controlled escrow settlement.

### 5. Conformance Evaluation & Three-Tier Dispute Workflows (pp. 3–4)
- **Conformance Evaluation & Quarantine Workflow:**
  1. *Baseline Assessment* evaluates deployments against `SIDPA-A` (`TEE` root-of-trust, `tcb_measurement`, `SSI` baseline provenance) and `SIDPA-B` (three-ledger `SIA` reconciliation, waste isolation, audit traceability);
  2. *Exception & Drift Quarantine* automatically flags missing/mismatched `tcb_measurement` values, provenance mismatches, or reconciliation anomalies for quarantine rather than silent acceptance;
  3. *Remediation & Re-Verification* requires operators to resolve gaps and submit updated evidence to independent assurance reviewers prior to badge issuance.
- **Three-Tier Appellate Escalation:**
  1. *Technical Appeals* regarding `SCIP`, `SSI`, `SIA`, or `SII` calculations, manifest schemas, or waste rules escalate to the **Standards Council Review Panel**;
  2. *Governance Appeals* concerning charter interpretation, working-group procedure, or conflict-of-interest rules escalate to the **Steering & Governance Review Committee**;
  3. *Certification Appeals* contesting audit determinations or conformance suspensions escalate to an independent **Certification Review Panel** of external auditors and legal specialists backed by immutable ledger audit trails.
