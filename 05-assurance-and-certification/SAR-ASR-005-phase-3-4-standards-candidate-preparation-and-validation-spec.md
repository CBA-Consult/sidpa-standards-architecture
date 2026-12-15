# SAR-ASR-005: Phase 3.4 Execution Specification — Standards Candidate Preparation and Technical Validation

| Attribute | Value |
| :--- | :--- |
| **Object ID** | `SAR-ASR-005` |
| **Object Type** | `Assurance / Certification Object` (Phase 3.4 Execution Specification) |
| **Classification** | `Proposed` (Validation Work Programme — Subordinate to Frozen `0.7.0-phase3`) |
| **Charter Lifecycle Stage** | `Draft` |
| **Baseline Reference** | Frozen `0.7.0-phase3` milestone (`ba9aa27`) & [SAR-ASR-004](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) |
| **Version** | `0.1.0` |
| **Owner / Working Group** | `Architecture Authority` & `Certification Division` *(Coordinating `WG-1`, `WG-2`, `WG-3`)* |
| **Last Updated** | `2026-12-15` |
| **Governing ADR / Policy** | [SAR-ADR-002](../09-architecture-decisions/SAR-ADR-002.md), [SAR-ADR-001](../09-architecture-decisions/SAR-ADR-001.md) |

> **Baseline Freeze & Non-Promotion Guardrail:** This specification is strictly subordinate to the frozen `0.7.0-phase3` baseline (`ba9aa27`). Creating `SAR-ASR-005` does **not** alter `SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, or `SAR-TST-001`/`002`, introduces **no new standards**, and resolves **no technical decisions by editorial fiat**. Every technical proposal and specification remains non-ratified (`Proposed` / `Draft`).

---

## 1. Purpose, Scope and Governance Status

1. **Purpose:** Translate the interface matrix, field inventory, and mathematical/attribution gaps surfaced in [SAR-ASR-004](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) (`0.7.0-phase3`) into a disciplined, evidence-driven technical-validation programme (**Phase 3.4 — Standards Candidate Preparation and Technical Validation**).
2. **Scope Boundaries:**
   - Covers technical validation across `WG-1 (SCIP)`, `WG-2 (SSI)`, `WG-3 (IAF)`, cross-WG interface convergence (`SAR-ADR-003`–`005`), and conformance verification (`SAR-TST`, `SAR-TER`, `SAR-ASR`).
   - **Out of Scope:** Adding new standards to `STANDARDS_REGISTER.md`, expanding the repository with `SAR-ADR-006`, promoting `IOA` (`SAR-STD-080` / `D6`), revising test vectors prematurely before semantic sign-off, or building document-generation automation (`SAR-ADR-001`).
3. **Subordinate Governance Status:** `SAR-ASR-005` is a **`Proposed`** execution specification. Technical validation outputs produced under `WP-1`–`WP-5` do not become normative until approved through the separate institutional gates in Section 4.

---

## 2. Controlled Work Packages (`WP-1` through `WP-5`)

### `WP-1` (`WG-1 / SCIP`): Capacity (`IPC`), `RC`/`CF` Measurement Method & `SCIP` Benchmark Basis
- **Accountable Owner:** `WG-1 (Compute Capacity Standards / SCIP)`
- **Inputs:** [SAR-ADR-004](../09-architecture-decisions/SAR-ADR-004.md) Sec. 2.1 (`0.2.0-proposed`), [SAR-SPEC-002](../03-technical-specifications/SAR-SPEC-002-ipc-specification-v1.md), [SAR-ASR-004](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) Sec. 4, `SAR-UD-009`, `011`, `012`.
- **Dependencies:** Coordination with `WG-2` (`WP-2`) to enforce non-overlapping evidence inputs between `CF` and `SSI Adjustment`.
- **Required Deliverables / Outputs:**
  1. Canonical `IPC` (`NIU-hours`) vs. `IPC_hw` (*Instruction-Per-Cycle*) terminology resolution paper (`SAR-UD-011`).
  2. Canonical measurement method & reference benchmark corpus reconciling `SRC-001` vs. `SRC-002` definitions of `RC` and `CF`, plus explicit measurement-window rules for `AV` and `AF` (`SAR-SPEC-002`).
  3. Non-overlapping measurement boundary specification separating runtime statistical `CF` from `IAF-101` `SSI Adjustment`.
  4. `SCIP` cost-index normalization specification (`STD-11` scope, `SAR-UD-012`).
- **Measurable Acceptance Criteria:**
  - Two independent compute environments compute identical `IPC` (`NIU-hours`) within documented tolerance on a shared reference workload;
  - Zero overlap of input evidence between `CF` and `SSI Adjustment`;
  - Every `[PROVISIONAL — PENDING WG-1]` tag in `SAR-SPEC-002` has a documented proposed closure backed by benchmark data.

### `WP-2` (`WG-2 / SSI`): Manifest Platform Profiles, Replay/Key Lifecycle & Attestation Evidence
- **Accountable Owner:** `WG-2 (Trust & Attestation Standards / SSI)`
- **Inputs:** [SAR-ADR-003](../09-architecture-decisions/SAR-ADR-003.md) (`0.3.0-proposed`), [SAR-ADR-003 Review Disposition Record](../09-architecture-decisions/SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md) Sec. 3, [SAR-SPEC-004](../03-technical-specifications/SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md), [SAR-SPEC-005](../03-technical-specifications/SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md), `SAR-UD-008`, `009`, `020`.
- **Dependencies:** `WP-4` interface sync for `acceptance_profile_id` placement and `lineage` envelope constraints.
- **Required Deliverables / Outputs:**
  1. Validated platform `measurement_profile_id` specs: `sev-snp-launch-sha384-v1` (field & attestation evidence), structured `tdx-mrtd-rtmr-sha384-v1` multi-measurement JSON object (`MRTD` and ordered `RTMR[0–3]`), and `nvidia-cc-attestation-v1` (exact attestation field & hardware SKUs for `SAR-UD-020`).
  2. Accredited `WG-2` legacy `40–63` hex exception registry procedure and sunset schedule (if retained).
  3. Consolidated replay & key-lifecycle rules: `seq_no` continuity/reset across `key_epoch` transitions, verifier new-epoch validation, `skew_window` bounds, late-arrival quarantine/restatement handling, and `revoked_effective_at` treatment.
  4. Machine-readable JSON Schema (`draft/2020-12`) for `idu-attestation-manifest.json` (`additionalProperties: false` on root) including constrained `lineage_schema_version` pattern (`SAR-ADR-003` Sec. 2.4(3)).
- **Measurable Acceptance Criteria:**
  - JSON Schema validator deterministically accepts valid platform-profile manifests and rejects mismatched digests (`39`-hex `SRC-002` typo, unbound `MRTD`/`RTMR`, unknown `measurement_profile_id`), replayed `(provider_id, run_id)` / `(signer_key_id, nonce)`, and revoked keys (`timestamp >= revoked_effective_at`);
  - All 4 specification-completeness observations in `SAR-ADR-003-REV-001` Sec. 3 have written technical closures.

### `WP-3` (`WG-3 / IAF`): IDU Acceptance, Waste Conversion, Cost Allocation & Period-Close Reconciliation
- **Accountable Owner:** `WG-3 (Intelligence Accounting Framework / IAF)`
- **Inputs:** [SAR-ADR-004](../09-architecture-decisions/SAR-ADR-004.md) (`0.2.0-proposed`), [SAR-SPEC-003](../03-technical-specifications/SAR-SPEC-003-idu-specification-v1.md), [SAR-EVM-001](../04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md), `SAR-UD-010`, `014`, `021`.
- **Dependencies:** `WP-2` (`WP-4`) for `acceptance_profile_id` and `waste_metrics` manifest fields; `WP-4` for `STD-32` external cost & waste hooks.
- **Required Deliverables / Outputs:**
  1. Formal recommendation for binary vs. scalar `V` (`D3`) and versioned `acceptance_profile_id` specification (schema/SLA/state invariants + `REQUIRED`/`OPTIONAL`/`NOT_APPLICABLE` rules for `quality_score`).
  2. Calibrated $\text{convert}_{\text{tok}\to\text{IDU}}$ conversion specification defining calibration method, reporting window, `effective_tokens_delivered` edge guards ($V=0$), overflow loss isolation, and anti-double-deduction proofs.
  3. Formal audit resolution of `SAR-UD-010` (`58,642` vs. `38,000` / `SIA-J03`) and `SAR-UD-021` (`$0.80` vs. `$0.00080` / `$300` vs. `$300,000` factor-of-1,000 discrepancy).
  4. Empirical cost-allocation & GL/OpEx reconciliation validation proving zero duplicate counting across `SCIP Cost`, `Energy`, `Depreciation`, `Allocated OpEx`, and `External Execution Cost` (`SAR-ADR-004` Sec. 2.5, `SAR-ADR-005` Sec. 2.5).
- **Measurable Acceptance Criteria:**
  - Independent mathematical review confirms dimensional consistency of $\text{IPC}$, $\text{TIPC}$, $\text{IDU}_{\text{gross}}$, $\text{IDU}_{\text{net}}$, and `Intelligence Yield`;
  - Sample multi-party ledger reconciliation ties provider metering, enterprise GL/OpEx, and external API invoices to the exact Yield denominator with `0.00` unexplained variance or double-counted cost;
  - `SAR-UD-010` and `SAR-UD-021` have explicit, auditable disposition proposals ready for `D3`.

### `WP-4` (`Cross-WG`: `WG-1` + `WG-2` + `WG-3`): Interface Synchronization & `STD-32` Convergence
- **Accountable Owner:** Joint Chairs of `WG-1`, `WG-2`, and `WG-3` *(Coordinated by Architecture Authority)*
- **Inputs:** Outputs of `WP-1`–`WP-3`, [SAR-ADR-005](../09-architecture-decisions/SAR-ADR-005.md) (`0.2.0-proposed`), [SAR-ASR-004](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) Sec. 1–3.
- **Dependencies:** Preliminary convergence of `WP-1`, `WP-2`, and `WP-3` technical drafts.
- **Required Deliverables / Outputs:**
  1. Reconciled `SAR-ADR-003` / `SAR-ADR-004` / `SAR-ADR-005` interface agreement closing all sync items in `SAR-ASR-004` Sec. 1 (including `acceptance_profile_id` manifest placement and aligned `W_tokens` / `lineage` fields).
  2. Agreed Manifest v1.0 field classification (`Required v1.0`, `Required Pre-Candidate`, `Conditional Regime A/B`, `Optional`), upgrading the `SAR-ASR-004` Sec. 3 inventory into a Cross-WG agreed contract proposal.
  3. Finalized `STD-32` (`SAR-ADR-005`) technical profile: DAG lineage invariants, empirically informed $\Omega$ aggregation & penalty options (`D8`/pilot readiness), `STATE_CHANGING` MCP postcondition & `rollback_evidence_ref` verification criteria, and canary threshold validation notes (`SRC-004` Sec. 8).
  4. Disposition recommendation on whether the `Intelligence Execution Event` model (`SAR-ASR-004` Sec. 5) remains evaluation-only or enters a subsequent ADR phase.
- **Measurable Acceptance Criteria:**
  - Zero unresolved field-name, cardinality, unit, or ownership contradictions across `SAR-ADR-003`, `SAR-ADR-004`, and `SAR-ADR-005`;
  - Single-root Ledger 2 recognition rule verified end-to-end across single-run, `Regime A`, and `Regime B` scenarios.

### `WP-5` (`Verification`: `Certification Division` + Track A/B/C): Test Vectors, Execution Records & Conformance Review
- **Accountable Owner:** `Certification Division` *(independent of `WG-1`–`WG-3` drafting; `SRC-001` Sec. 3.3, `D5`)*
- **Inputs:** Agreed outputs of `WP-1`–`WP-4`, [CONFORMANCE_TEST_CASE_AND_VECTOR_TEMPLATE.md](../10-templates/CONFORMANCE_TEST_CASE_AND_VECTOR_TEMPLATE.md), [TEST_EXECUTION_RECORD_TEMPLATE.md](../10-templates/TEST_EXECUTION_RECORD_TEMPLATE.md), [SAR-TST-001](./tests/SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md), [SAR-TST-002](./tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md).
- **Dependencies:** **Hard Gate:** Test vectors (`SAR-TST-*`) are revised **only after** `WP-1`–`WP-4` semantics and Manifest v1.0 field contracts are agreed by the WGs.
- **Required Deliverables / Outputs:**
  1. Updated standalone specification drafts (`SAR-SPEC-002`–`005`) and revised `SAR-TST-*` test suites (resolving or replacing `SAR-TST-002-03` once `SAR-UD-010`/`021` close, and adding `STD-32` Regime A/B vectors).
  2. Complete requirement-to-evidence traceability (`SAR-REQ -> SAR-STD -> SAR-SPEC -> SAR-ASR -> SAR-TST -> SAR-TER -> Evidence`) with zero unverified normative requirements.
  3. Pilot / reference `SAR-TER-*` Test Execution Records across $\ge 2$ independent implementations/cloud enclave environments (`SRC-001` Sec. 6.1).
  4. Independent Conformance-Design Review & **Standards Candidate Readiness Assessment** report (`SAR-ASR-006+`).
- **Measurable Acceptance Criteria:**
  - Every normative requirement in target specs maps to at least one deterministic `SAR-TST-*` vector, a defined `SAR-TER-*` execution-record schema, and an independent `SAR-ASR-*` evaluation path;
  - Two independent implementations pass identical `SAR-TST-*` vectors with `0` unexplained calculation variance and produce auditable `SAR-TER-*` records;
  - Zero `[PROVISIONAL]` tags remain on any specification recommended for `Candidate Standard` status.

---

## 3. Retained Controls (Mandatory Throughout Phase 3.4)

1. **Proposed Status of Manifest Inventory:** The `Required v1.0` / `Pre-Candidate` field classification in [SAR-ASR-004](./SAR-ASR-004-phase-3-3-interface-consistency-review.md) Sec. 3 remains a **proposed interface inventory**, not an approved schema contract, while `SAR-ADR-003` remains `Proposed`.
2. **Non-Normative Conversion & Trust Factors:** Neither `W_tokens -> W_IDU` conversion nor `CF` / `SSI Adjustment` measurement becomes normative until `WG-1` / `WG-3` validate the methods and evidence under `WP-1` and `WP-3`.
3. **Single-Root Recognition (`STD-32`):** Sub-agents produce delegation/attestation evidence and MCP events produce protocol/state evidence; only the root task (`root_run_id`) passing final Acceptance Interface ($V$) recognizes delivered IDUs on Ledger 2.
4. **Empirical Cost / GL Reconciliation:** Validation under `WP-3` must prove that provider invoices, enterprise GL/OpEx records, and `External Execution Cost` records reconcile across the 5 mutually exclusive denominator categories without duplicated allocation.
5. **Test-Vector Freeze & Scope Exclusions:** Existing test vectors (`SAR-TST-001`, `SAR-TST-002`) remain unmodified and `SAR-TST-002-03` remains **blocked** until `WP-1`–`WP-4` semantics close; `IOA` (`SAR-STD-080`) remains excluded (`D6`); document-generation automation remains deferred (`SAR-ADR-001`).
6. **Failure & Incomplete-Validation Control (No Silent Defaults):** **Any failed, inconclusive, or incomplete validation activity under `WP-1`–`WP-5` produces an explicitly recorded review finding (`SAR-ASR-*`) or an entry in [UNRESOLVED_DECISIONS.md](../00-institutional-governance/UNRESOLVED_DECISIONS.md) (`SAR-UD-*`)—never an assumed default parameter or a silent specification amendment.**

---

## 4. Institutional Decision and Approval Gates

Phase 3.4 preserves strict institutional separation across three distinct approval events; technical agreement by a Working Group never constitutes Standards Council endorsement or Board ratification:

| Gate Event | Authority | Scope Approved | Resulting Status Transition | Independence Safeguard |
| :--- | :--- | :--- | :--- | :--- |
| **Gate 1 — WG Technical Agreement** | `WG-1`, `WG-2`, `WG-3`, & `WP-4` Joint Chairs | Technical reconciliation of `SAR-ADR-003`–`005`, `SAR-SPEC-002`–`005` drafts, and `WP-1`–`WP-4` closures. | Remains `Proposed` / `Draft` (ready for `WP-5` & Council review) | Recorded via formal WG disposition records (`SAR-ADR-003-REV-001` & equivalents), distinct from author edits. |
| **Gate 2 — Standards Council Endorsement** | `Standards Council` (plus independent `Certification Division` input on `WP-5`) | Standards Candidate Readiness Assessment (`SAR-ASR-006+`), converged interface contract, and verified `SAR-TST` / `SAR-TER` design. | Authorizes transition of reviewed specs to **`Candidate Standard`** and closure of technical ADRs (where delegated). | `Certification Division` review of `WP-5` conformance design remains independent of `WG-1`–`WG-3` authors (`D5`). |
| **Gate 3 — Board Ratification (`D3` / `D4` & Standards)** | `Board of Governors` *(once constituted per `SAR-UD-002`)* | `D3` (`SAR-ADR-004`), `D4` (`SAR-ADR-003`), and post-interoperability standards ratification (`SRC-001` Sec. 6.1). | Closes `D3`/`D4` (`Accepted` ADR) and, after $\ge 2$-cloud interoperability, `Ratified` (`>66%` supermajority per source-extracted Charter rule). | Commercial/provider capture controls and Charter conflict-of-interest rules (`SRC-001` Sec. 3.1). |

---

## 5. Standards Candidate Readiness Assessment (Formal Exit Gate)

Phase 3.4 concludes with a formal **Standards Candidate Readiness Assessment** (`SAR-ASR-006+`), **not** automatic promotion to `Candidate Standard` or `Ratified`.

### 5.1 Exit Criteria Checklist

| Criterion | Required Evidence | Pass Condition |
| :--- | :--- | :--- |
| **1. Cross-ADR Closure (`WP-4`)** | Updated `SAR-ADR-003`–`005` review records with WG sign-offs | `0` unresolved interface conflicts across Manifest v1.0, `IDU`/`IPC`/`W`, and `STD-32`. |
| **2. Provisional Tag Elimination (`WP-1`–`WP-3`)** | Updated `SAR-SPEC-002`–`005` diffs + `UNRESOLVED_DECISIONS.md` | `0` open `[PROVISIONAL]` tags on any specification submitted for `Candidate Standard`. |
| **3. Reconciliation & Arithmetic Integrity (`WP-3`)** | Independent mathematical audit + GL/cost sample tie-out | `SAR-UD-010` and `SAR-UD-021` formally closed; `0` duplicate cost allocations. |
| **4. Executable Verification Coverage (`WP-5`)** | Revised `SAR-TST-*` vectors + $\ge 2$ `SAR-TER-*` execution records | Every normative requirement traces `SAR-REQ -> SAR-SPEC -> SAR-ASR -> SAR-TST -> SAR-TER`. |
| **5. Independent Conformance Review (`WP-5`)** | Certification Division review report | Written impartiality & testability confirmation independent of WG specification authors. |

### 5.2 Outstanding-Issue Register Snapshot (Blocking `Candidate Standard` at Phase 3.4 Entry)
- **Manifest & Attestation (`WP-2`):** `SAR-UD-008` (`D4`), `SAR-UD-009` (`IAF-101`/`102`), `SAR-UD-020` (NVIDIA CC scope), plus TDX `MRTD`/`RTMR` representation and `seq_no` epoch continuity (`SAR-ADR-003-REV-001` Sec. 3).
- **Capacity, Accounting & Arithmetic (`WP-1` / `WP-3`):** `SAR-UD-010`, `SAR-UD-011`, `SAR-UD-012`, `SAR-UD-014` (`D3`), `SAR-UD-021`.
- **Agent / MCP Boundary (`WP-4`):** `SAR-UD-013` (`STD-32` $\Omega$ aggregation, canary empirical bounds, MCP postcondition/rollback receipts).
- **Institutional / Governance (`Gate 3` Dependencies):** `SAR-UD-001`, `002`, `006`, `017`, `018` (`D1`–`D9`); **Non-Blocking / Excluded:** `SAR-UD-019` (`IOA` / `D6`), `SAR-UD-005` (automation deferred), `SAR-UD-015` / `016` (`STD-60`/`70` / `D7`).

### 5.3 No-Automatic-Promotion Rule
Passing technical checks in `WP-1`–`WP-5` qualifies an artefact for review in the Standards Candidate Readiness Assessment; **no specification advances automatically** without recorded Gate 1–2 approvals (and Gate 3 for `D3`/`D4` and `Ratified` status).

---

## 6. Execution Sequence, Reporting and Change Control

```text
Frozen 0.7.0-phase3 (ba9aa27)
        │
        ├──► Step 1 (Parallel): WP-1 (WG-1)  |  WP-2 (WG-2)  |  WP-3 (WG-3)
        │                          └─────────────┬─────────────┘
        ▼                                        ▼
    Step 2: WP-4 (Cross-WG Interface Sync & Manifest Field Contract Agreement)
        │   [Gate 1: WG Technical Agreement Recorded]
        ▼
    Step 3: WP-5 (Update SAR-SPEC-002..005 & SAR-TST-* Vectors; Generate >=2 SAR-TER-* Records)
        │
        ▼
    Step 4: Independent Conformance Review & Standards Candidate Readiness Assessment (SAR-ASR-006+)
            [Gate 2: Standards Council Endorsement  ──►  Gate 3: Board D3/D4 & Ratification]
```

### Reporting & Change-Control Rules
- **Milestone Reporting:** Each `WP` logs progress via formal WG review dispositions (updating tables modelled on `SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md`) and `SAR-TER-*` execution records in `05-assurance-and-certification/executions/`.
- **Strict Baseline Protection:** Frozen `0.7.0-phase3` baseline artefacts (`SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, `SAR-TST-001`–`002`) may only be amended through controlled, review-backed commits after the relevant `WP` gate—never via editorial side-effects during planning.
- **Failure Escalation:** Any validation failure or ambiguity uncovered in `WP-1`–`WP-5` triggers Control 6 (logged finding / `SAR-UD-*` entry) and pauses downstream `WP-5` vector finalization for the affected standard.
