# Changelog

All notable changes to the **SIDPA Standards Architecture Repository (SAR)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and repository releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) as defined in [GOVERNANCE.md](./GOVERNANCE.md).

---

## [Unreleased]

- Close **Gate 1 technical dispositions (`WP-4` v0.2.0 Sec. 6)** across `WG-1`, `WG-2`, and `WG-3` with participating reviewer authority, inspected evidence artefacts, and recorded dissent (including `SAR-UD-010`/`021` source-owner resolution) before applying post-Gate-1 updates to `SAR-ADR-003`–`005`, the Manifest v1.0 schema, `SAR-SPEC-001`–`005`, and `WP-5` test vectors (`SAR-TST-*`).
- Obtain Founding Governance Authority resolutions on institutional governance prerequisites (`SAR-UD-002`, `SAR-UD-018` `D5`/`D9`, and `SAR-UD-022` `Model A` vs. `Model B` Charter comparison) separately from technical Gate 1 convergence.
- Preserve separate Gate 1 (WG Technical Agreement), Gate 2 (Standards Council Endorsement), and Gate 3 (Board Ratification `D3`/`D4`) approval events ahead of any `Candidate Standard` promotion.
- Ingest remaining referenced companion source (`WEF energy-readiness mapping`) under `SAR-UD-016` if supplied.
- Revisit document-generation automation once manifest/accounting semantics and conformance evidence stabilize (deferred per `SAR-ADR-001`).

---

## [0.7.4-phase3.4+docs.1] - 2026-12-16 — Root README Synchronization to Current Repository Status

### Updated
- **[README.md](./README.md):** Replaced stale Phase 1 (`0.2.0`, `SRC-001`–`003`, `SAR-UD-001`–`015`) orientation text with current repository status reflecting the frozen `0.7.4-phase3.4` technical convergence baseline (`SAR-ADR-001`–`005`, `SAR-SPEC-001`–`005`, `WP-1`–`WP-4` Gate 1 open, `SAR-TST-002-03` **BLOCKED**), ingested source register (`SRC-001`–`SRC-020`), `SAR-UD-001`–`SAR-UD-022`, `0` ratified domain standards, and direct entry links to the isolated institutional governance & Board recruitment package (`SAR-GOV-002`–`004`).
- Preserved technical baseline (`0.7.4-phase3.4`), `SRC-001`–`SRC-020`, `STANDARDS_REGISTER.md`, and `WP-4` unmodified.

---

## [0.7.4-phase3.4+src.1] - 2026-12-16 — SIDPA Economic Series, Pilot Charter & Quantitative Model Source Ingestion (`SRC-006`–`SRC-020`)

### Added / Updated
- **[00-institutional-governance/sources/](./00-institutional-governance/sources/) & [SOURCE_REGISTER.md](./00-institutional-governance/SOURCE_REGISTER.md) (`0.4.0`):** Ingested 15 supplied PDF source documents (`SRC-006`–`SRC-020`) as structured, page-indexed `Source-Extracted` (unratified) Markdown records covering:
  - Implementation & Quantitative Walkthroughs: `SRC-006` (*SIDPA Worked Quantitative Model*, v1.0) and `SRC-007` (*SIDPA-A / SIDPA-B Pilot & Consortium Charter*, v1.0).
  - SIDPA Economic Series Volumes I–V & Master Index: `SRC-008` (*Master Index & Cross-Volume Synthesis*, v1.0), `SRC-009` (Vol. IV *Registry, Clearing & Settlement*, v1.0), `SRC-011` (Vol. V *Intelligence Capital Markets Handbook*, v1.0), `SRC-012`/`013`/`020` (Vol. III *The SIDPA Constitution* v1.0, v1.1, v1.2), `SRC-014`/`016`/`018` (Vol. I *The Economics of Intelligence Infrastructure* v1.1, v1.0, and 2-page brief), and `SRC-015`/`017` (Vol. II *Intelligence Capital Economics* v1.0, v1.1).
  - Executive Briefs: `SRC-010` (*Underwriting Intelligence Infrastructure with SIDPA*, v1.0) and `SRC-019` (*Supply, Demand, Pricing & Market Structure for Digital Labor*).
- **[00-institutional-governance/README.md](./00-institutional-governance/README.md):** Updated `SOURCE_REGISTER.md` index range to `SRC-001`–`SRC-020`.
- Frozen technical baseline (`0.7.4-phase3.4`), `STANDARDS_REGISTER.md` (`0` ratified domain standards), and `WP-4` remain unchanged.

---

## [0.7.4-phase3.4+gov.2] - 2026-12-15 — Geographic Ceiling Arithmetic Patch (`SAR-GOV-004`)

### Fixed
- **[SAR-GOV-004](./00-institutional-governance/SAR-GOV-004-governor-independence-and-conflict-policy.md) (`0.1.1-proposed`):** Corrected Section 6 geographic/sovereign concentration seat fractions (`<= 2/7` = `28.6%` in `Model A`, `<= 3/9` = `33.3%` in `9`-seat `Model B`, `<= 4/11` = `36.4%` in `11`-seat `Model B`) to strictly enforce the stated `<= 40%` ceiling instead of `3/7` (`42.9%`) or `4/9` (`44.4%`).
- Technical baseline (`0.7.4-phase3.4` / `d40d9f1`), `SRC-001`–`SRC-005`, `STANDARDS_REGISTER.md`, and `WP-4` remain unchanged.

---

## [0.7.4-phase3.4+gov.1] - 2026-12-15 — Proposed Board Recruitment & Governance Evolution Framework *(Isolated Governance Track)*

### Summary
- Added a separate `Proposed` (`Draft`) institutional governance package under `00-institutional-governance/` (`SAR-GOV-002`–`004`), explicitly isolating **Model A** (`SRC-001` eight-seat Charter baseline) from **Model B** (`Proposed` nine-to-eleven voting Governors evolution) without altering the frozen `0.7.4-phase3.4` (`d40d9f1`) technical baseline or starting a new technical phase.

### Added / Updated
- **[SAR-GOV-002](./00-institutional-governance/SAR-GOV-002-board-recruitment-and-selection-framework.md):** *SIDPA Standards Foundation — Board Recruitment and Governor Selection Framework v1.0* (`Proposed` / `Draft`, distinct from [GOVERNANCE.md](./GOVERNANCE.md) `SAR-GOV-001`) covering institutional objectives, 11-domain competency targets, Model A (`C-01`–`C-08`) and separately identified Model B (`E-01`–`E-09`) profiles, eligibility/independence gates, nomination/appointment procedures, 100-point weighted scoring & evaluation matrix, structured interview prompts/anchors, three-wave staggered appointments, induction/annual review, and founding authority decisions.
- **[SAR-GOV-003](./00-institutional-governance/SAR-GOV-003-board-composition-and-governance-evolution-options.md):** *Board Composition and Governance Evolution Options* comparing `Model A` vs. `Model B` vs. `11-seat` expansion, seat-by-seat transitions, `>66%` supermajority thresholds, and unresolved impacts on `SAR-UD-002`, `D5`, `D9` (`SAR-UD-018`), and `SAR-UD-022`.
- **[SAR-GOV-004](./00-institutional-governance/SAR-GOV-004-governor-independence-and-conflict-policy.md):** *Governor Independence, Conflict-of-Interest and Institutional Safeguards Policy* establishing Independent Chair disqualifiers, interest disclosures, recusal triggers & denominator gap flagging, `Certification Division` / `Appeals Panel` firewall (`D5`), single-group/bloc/geographic/funding caps, staggered terms, and for-cause removal.
- **[UNRESOLVED_DECISIONS.md](./00-institutional-governance/UNRESOLVED_DECISIONS.md) & [00-institutional-governance/README.md](./00-institutional-governance/README.md):** Logged `SAR-UD-022` (`Model A` 8-seat Charter vs. `Model B` 9–11 voting Governors) and indexed `SAR-GOV-002`–`004`.

### Governance Safeguards Preserved
- **Zero** modifications to `SRC-001`–`SRC-005`, `STANDARDS_REGISTER.md` (not registered as domain standards; `0` domain standards `Ratified`), or frozen technical baseline artefacts at `d40d9f1` (`WP-4`, `SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, JSON Schemas, `SAR-TST-001`–`002` with `SAR-TST-002-03` **BLOCKED**).
- No claim that the Foundation or `SMA` is legally constituted (`SAR-UD-002`, `D9`); `IOA` excluded (`D6`); document-generation automation deferred (`SAR-ADR-001`).

---

## [0.7.4-phase3.4] - 2026-12-15 — WP-4 Pre-Gate-1 Technical & Governance Refinements

### Summary
- Refined [WP-4 Cross-WG Discrepancy & Interface Disposition Register](./05-assurance-and-certification/work-packages/WP-4-cross-wg-discrepancy-and-interface-disposition-register.md) from `v0.1.0` to `v0.2.0` (`Proposed`, `Draft`, Gate 1 `Open`) in response to the technical review of commit `61575d9`, without altering any frozen ADRs, specifications, schemas, or test vectors.

### Updated
- **`IPC` Four-Factor Reconciliation (`AV` Restored):** Corrected `WP-4` Sec. 3 (`WP4-F-01`, `WP4-WG1-D1`/`D2`) to restore `AV` (`Availability Factor`) inside $\text{IPC} = \text{RC} \times \text{AF} \times \text{AV} \times \text{CF}$, aligned with `SAR-SPEC-002`, `SAR-EVM-001`, `SAR-ASR-004`, `WP-1`, and `SAR-ADR-004`, while retaining `AV` window/downtime rules open for `WG-1`.
- **Operational Independence (`CF` vs. `SSI Adjustment`):** Strengthened `WP4-F-02` and Sec. 3 to require dependency tracing across derived inputs, intermediate telemetry transformations, and collector pipelines rather than raw JSON key separation alone.
- **Proposed Protocol Interfaces vs. Operational `SMA` (`SAR-UD-002`, `D9`):** Clarified that Section 3's conceptual enclave registry lookup is a proposed protocol interface (not a live or constituted `SMA` directory) and that `meta.authority` (`"SIDPA Measurement Authority"`) is a proposed protocol identity constant.
- **`acceptance_profile_id` Governance & Conformance Harness Execution:** Expanded `WP4-F-07` / `WP4-WG3-D3` to cover profile owner/authority, versioning, effective period bounds, and immutable reference semantics; expanded `WP4-F-06` / `WP4-WG2-D4` to require canonical validator specification, pinned dependencies, and executed run logs proving active format checking.
- **WG Disposition Authority & Evidence Provenance:** Added explicit participating-reviewer authority, inspected-evidence provenance, and dissent-recording controls and table columns across Section 6 (`WG-1`, `WG-2`, `WG-3`, and Joint Gate 1).
- **Navigation & Changelog:** Updated [05-assurance-and-certification/README.md](./05-assurance-and-certification/README.md) and [CHANGELOG.md](./CHANGELOG.md).

### Governance Safeguards Preserved
- **Zero** modifications to frozen `SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, `SAR-TST-001`–`002` (`SAR-TST-002-03` remains **BLOCKED**), `WP-1`, `WP-2` files/schema, `WP-3`, `STANDARDS_REGISTER.md`, `TRACEABILITY_MODEL.md`, or `UNRESOLVED_DECISIONS.md`.
- **Zero** domain standards promoted to `Ratified`; `IOA` remains excluded pending `D6`; document-generation automation remains deferred (`SAR-ADR-001`).

---

## [0.7.3-phase3.4] - 2026-12-15 — WP-4 Cross-WG Discrepancy & Interface Disposition Register

### Summary
- Created the Phase 3.4 **`WP-4` Cross-WG Discrepancy & Interface Disposition Register** (`Proposed`, v0.1.0) recording technical review findings across commit `13dae8a` (`WP-1`–`WP-3` and `WP-2-idu-attestation-manifest.schema.json`) while keeping frozen baseline ADRs, technical specifications, and test vectors (`SAR-TST-002-03` **BLOCKED**) untouched.

### Added / Updated
- **Discrepancy & Interface Register (`WP-4`):**
  - Documented findings `WP4-F-01`–`WP4-F-08` covering `WP-1` proposal vs. agreed decision & missing corpus/oracle (`WP4-F-01`), disjoint `CF` vs. `SSI Adjustment` input mapping (`WP4-F-02`), omitted `"additionalProperties": false` and untyped `sub_manifests`/`mcp_events` in `lineage` (`WP4-F-03`), `seq_no` omission from `run_context.required` (`WP4-F-04`), unguarded admission of incomplete `nvidia-cc-attestation-v1` in schema (`WP4-F-05`), `FormatChecker` omission + missing default `'date-time'` checker in Python `jsonschema 4.26.0` (`WP4-F-06`), `M1`/`M2` waste-model overflow destination & GL tie-out (`WP4-F-07`), and unestablished `H1`–`H3` arithmetic hypotheses keeping `SAR-TST-002-03` blocked (`WP4-F-08`).
  - Added field-level `CF` vs. `SSI Adjustment` evidence partition matrix, full Manifest v1.0 contract classification (`Required`, `Conditional`, `Optional`, `Prohibited`, `Unresolved`), schema-to-policy reconciliation matrix, formal `WG-1`/`WG-2`/`WG-3`/Joint Gate 1 disposition & dissent tables (`Open`), and the frozen post-Gate-1 change queue.
- **Navigation & Release Record:** Updated [05-assurance-and-certification/README.md](./05-assurance-and-certification/README.md) and [CHANGELOG.md](./CHANGELOG.md).

### Governance Safeguards Preserved
- **Zero** modifications to frozen `SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, `SAR-TST-001`–`002` (`SAR-TST-002-03` remains **BLOCKED**), `WP-1`, `WP-2` files/schema, `WP-3`, `STANDARDS_REGISTER.md`, `TRACEABILITY_MODEL.md`, or `UNRESOLVED_DECISIONS.md`.
- **Zero** domain standards promoted to `Ratified`; `IOA` remains excluded pending `D6`; document-generation automation remains deferred (`SAR-ADR-001`).

---

## [0.7.2-phase3.4] - 2026-12-15 — Phase 3.4 Parallel WG Evidence Packages (WP-1, WP-2, WP-3)

### Added
- **Parallel Working-Group Technical Evidence (`05-assurance-and-certification/work-packages/`, `Proposed` — non-normative):**
  - `WP-1-wg1-ipc-rc-cf-scip-evidence.md` (`WG-1`): `IPC` vs. `IPC_hw` disambiguation, `RC`/`AF`/`AV`/`CF` reconciliation options, `CF` vs. `SSI Adjustment` disjointness proof matrix, and `SCIP` empirical evidence gaps (`Control 6`).
  - `WP-2-wg2-manifest-profiles-replay-evidence.md` & `WP-2-idu-attestation-manifest.schema.json` (`WG-2`): Platform `measurement_profile_id` specifications (`sev-snp-launch-sha384-v1`, structured TDX `MRTD`/`RTMR[0..3]`, provisional NVIDIA CC `SAR-UD-020`), legacy `40–63` hex registry procedure, `seq_no` `key_epoch` transition & late-arrival quarantine rules, and `draft/2020-12` JSON Schema validated via `jsonschema 4.26.0`.
  - `WP-3-wg3-idu-waste-cost-reconciliation-evidence.md` (`WG-3`): `acceptance_profile_id` decision table, dimensional analysis of `W_tokens -> W_IDU` (`M1`/`M2` + anti-double-deduction proofs), forensic analysis of `SAR-UD-010` & `SAR-UD-021` (`H1`–`H3` hypotheses without guessing), and GL/OpEx non-duplication tie-out matrix.

### Changed
- Indexed `WP-1`–`WP-3` packages in `05-assurance-and-certification/README.md` while keeping `SAR-SPEC-001`–`005`, `SAR-TST-001`–`002` (`SAR-TST-002-03` blocked), `SAR-ADR-003`–`005`, `STANDARDS_REGISTER.md`, and `0.7.0-phase3` baseline artefacts unmodified.

---

## [0.7.1-phase3.4] - 2026-12-15 — Phase 3.4 Execution Specification (SAR-ASR-005)

### Added
- **Phase 3.4 Validation Work Programme (`05-assurance-and-certification/SAR-ASR-005-phase-3-4-standards-candidate-preparation-and-validation-spec.md`, `Proposed`):**
  - Defined controlled validation specification subordinate to frozen `0.7.0-phase3` (`ba9aa27`) covering 5 work packages (`WP-1` `WG-1`, `WP-2` `WG-2`, `WP-3` `WG-3`, `WP-4` Cross-WG, `WP-5` Verification), 6 retained controls (including failure-escalation control requiring recorded findings/`SAR-UD-*` rather than silent defaults), separated Gate 1/2/3 approval events, Standards Candidate Readiness exit criteria, and execution sequence.
  - Preserved `SAR-ADR-003`–`005`, `SAR-SPEC-001`–`005`, and `SAR-TST-001`–`002` unmodified (`SAR-TST-002-03` remains blocked; zero domain standards ratified).

---

## [0.7.0-phase3] - 2026-12-15 — Phase 3.3 Interface-Consistency Review & ADR-004/005 Hardening

### Added
- **Phase 3.3 Interface-Consistency Review (`05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md`):**
  - Consolidated cross-ADR interface matrix (`SAR-ADR-003` ↔ `SAR-ADR-004` ↔ `SAR-ADR-005`), common working definitions (execution, lineage, waste, cost attribution), Manifest v1.0 required/conditional/optional field classification, mathematical consistency audit, and an evaluation-only `Intelligence Execution Event` taxonomy (`Not Added to Baseline`).

### Changed
- **`SAR-ADR-004` (`09-architecture-decisions/SAR-ADR-004.md`, `0.2.0-proposed`):**
  - Added version-controlled `acceptance_profile_id` with explicit fallback/failure rules when `quality_score` is absent/unavailable/N/A; added `W_tokens -> W_IDU` calibration method, reporting window, effective-token basis, and anti-double-deduction rules; separated `CF` vs. `SSI Adjustment` measurement inputs; preserved `RC`/`CF` source alternatives for `WG-1`; and defined mutually exclusive Yield denominator cost categories.
- **`SAR-ADR-005` (`09-architecture-decisions/SAR-ADR-005.md`, `0.2.0-proposed`):**
  - Added 5 parent-child lineage DAG invariants (single-root, acyclicity, cryptographic binding, deduplication, completeness); explicitly opened `Omega` aggregation rules pending pilot data; separated `READ_ONLY` vs. `STATE_CHANGING` MCP operations requiring verifiable postcondition and rollback state-restoration evidence; and added 6-part `External Execution Cost` attribution & GL reconciliation rules.
- Updated `05-assurance-and-certification/README.md` and `09-architecture-decisions/README.md` (preserving `SAR-TST-001`/`002` unmodified and `SAR-TST-002-03` blocked).

---

## [0.6.0-phase3] - 2026-12-15 — Workstream A/B Proposals: SAR-ADR-004 & SAR-ADR-005

### Added
- **`SAR-ADR-004` (`09-architecture-decisions/SAR-ADR-004.md`, `0.1.0-proposed`):**
  - Proposed Workstream A semantic and mathematical reconciliation for `IPC` vs. `IPC_hw` (`SAR-UD-011`), `SCIP`/`SII` naming (`SAR-UD-012`), binary `V` vs. `quality_score` vs. `U` (`SAR-UD-014`), `W_tokens -> W_IDU` dimensional conversion, `SAR-UD-010`/`SAR-UD-021` audit resolution gates, and Intelligence Yield denominator (`External Execution Cost` hook).
- **`SAR-ADR-005` (`09-architecture-decisions/SAR-ADR-005.md`, `0.1.0-proposed`):**
  - Proposed Workstream B accounting boundary for `STD-32` consuming the `lineage` extension hook reserved in `SAR-ADR-003` (`lineage_schema_version`), defining parent-child execution graphs, signed TEE sub-manifests, MCP `tools/call`/`resources/read` & state-mutation invariants, waste/cost attribution aligned with `SAR-ADR-004`, and single root Ledger 2 recognition.

### Changed
- **ADR-003 Review Disposition Record (`09-architecture-decisions/SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md`, `0.2.1`):**
  - Logged the four open specification-completeness observations (Intel TDX `MRTD`/`RTMR[0–3]` structure, NVIDIA CC attestation field/SKUs, `seq_no` epoch transition policy, and minimal `lineage` envelope) while keeping `SAR-ADR-003` strictly `Proposed`.
- Updated `09-architecture-decisions/README.md`, `00-institutional-governance/UNRESOLVED_DECISIONS.md`, `08-traceability/TRACEABILITY_MODEL.md`, and `03-technical-specifications/SAR-SPEC-001`–`003`.

---

## [0.5.4-phase3] - 2026-12-15 — ADR-003 Evidence Interface Refinement & SAR-UD-021 Logging

### Changed
- **Manifest Evidence Interface (`09-architecture-decisions/SAR-ADR-003.md`, `0.3.0-proposed`):**
  - Replaced bare `tcb_hash_alg` with platform-bound `measurement_profile_id` (`sev-snp-launch-sha384-v1`, `tdx-mrtd-rtmr-sha384-v1` distinguishing `MRTD` vs. `RTMR`, `nvidia-cc-attestation-v1`), demoted `^0x[a-f0-9]{40,96}$` to outer envelope syntax, and required accredited `WG-2` legacy-profile registration + sunset date for `40–63` hex digests.
  - Consolidated replay protection (`run_id` unique per `(provider_id, accounting_scope)`, `nonce` unique per `(signer_key_id, key_epoch)`, `seq_no` primary ordering, `timestamp` temporal evidence with late-arrival quarantine/restatement queue, persistence across period/key boundaries, and `revoked_effective_at` key revocation).
  - Replaced `additionalProperties` wildcard phrasing with `additionalProperties: false` on root manifest and explicit optional `lineage` (`lineage_schema_version`), keeping normative `lineage` semantics deferred to `SAR-ADR-005`.
  - Added illustrative reconciliation invariant ($\text{IDU}_{\text{net}} = \text{IDU}_{\text{gross}} - \text{IDU}_{\text{waste}}$), marked non-normative pending `SAR-ADR-004`.
- **Review Disposition Record (`09-architecture-decisions/SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md`, `0.2.0`):**
  - Reframed explicitly as a Review Disposition Record (ADR closure not achieved; status `Proposed`) with formal `WG-2`, `WG-3`, Standards Council, and Board `D4` sign-off table (`Open`).
- **Arithmetic Discrepancy & Test Vector Block (`SAR-UD-021`, `SAR-TST-002`, `0.1.3`):**
  - Logged `SAR-UD-021` in `UNRESOLVED_DECISIONS.md` for the factor-of-1,000 unit-cost/revenue arithmetic discrepancy (`$200,000 / 250,000 = $0.80/IDU` vs. printed `$0.00080/IDU`; `250,000 * $0.00120 = $300` vs. printed `$300,000`) across `SRC-001` Sec. 5.4 and `SRC-002` Sec. 3.4/5.2.
  - Marked `SAR-TST-002-03` **`BLOCKED — DO NOT USE AS DETERMINISTIC ACCOUNTING REFERENCE`** and relabeled `branch_b_src002_derived_gross_idus` (`250,000 + 38,000 = 288,000`) as derived.
- **Lifecycle Status Clarity (`GOVERNANCE.md` `0.2.2`, `01-architecture/METAMODEL.md` `0.3.3`):**
  - Standardized distinction among `Draft`, `Proposed`, `Accepted`, `Candidate Standard`, and `Ratified`.

---

## [0.5.3-phase3] - 2026-12-15 — SAR-ADR-003 Review & Closure Record and Technical Clarifications

### Added
- **ADR-003 Review & Closure Record (`09-architecture-decisions/SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md`):**
  - Documented disposition of the four technical review findings (digest algorithm/platform profile binding, replay uniqueness/ordering/skew/rejection rules, explicit deferral of `lineage` semantics to `SAR-ADR-005`, and `SAR-TST-002-03` gross IDU completeness), `WG-2`/`WG-3` review checklist, and explicit `Proposed / Open — Awaiting D4` status.

### Changed
- **Manifest Reconciliation Proposal (`09-architecture-decisions/SAR-ADR-003.md`, `0.2.0-proposed`):**
  - Added `tcb_hash_alg` platform digest profile mapping, replay uniqueness/ordering/skew/rejection rules, and explicit deferral of normative `lineage` semantics to `SAR-ADR-005` while keeping status strictly `Proposed`.
- **Conformance Test Vector (`05-assurance-and-certification/tests/SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md`, `0.1.2`):**
  - Added `"branch_b_src002_gross_idus": 288000.0` explicitly to `SAR-TST-002-03` so both reconciliation branches are deterministically reproducible.
- **Charter Governance Attribution (`01-architecture/METAMODEL.md`, `GOVERNANCE.md`):**
  - Clarified that the `>66%` Board supermajority + multi-cloud interoperability rule (`SRC-001` Sec. 6.1) is a `Source-Extracted` Charter governance rule pending formal institutional constitution (`SAR-UD-002`).

---

## [0.5.2-phase3] - 2026-12-15 — SRC-005 Future Recommendations Executive Summary Ingestion

### Added
- **Source Registration & Extraction (`00-institutional-governance/`):**
  - Registered `SRC-005` (*SIDPA Future Recommendations — Executive Summary*, CBa Consult, Cover + 3 pp., `Proposed` strategic companion to `SRC-004`) in `SOURCE_REGISTER.md` (`0.3.0`) and added `00-institutional-governance/sources/SRC-005-future-recommendations-executive-summary.md`.

### Changed
- Updated `00-institutional-governance/UNRESOLVED_DECISIONS.md` (`SAR-UD-016`, `SAR-UD-018`, `SAR-UD-019`) and `08-traceability/TRACEABILITY_MODEL.md` (`SAR-REQ-021`, `025`–`027`) with `SRC-005` provenance while preserving its non-normative strategic-proposal status.

---

## [0.5.1-phase3] - 2026-12-15 — Verification Hardening & SAR-ADR-003 Manifest v1.0 Proposal

### Added
- **Manifest Reconciliation Proposal (`09-architecture-decisions/SAR-ADR-003.md`):**
  - Proposed controlled reconciliation of `SAR-UD-008` / Board Decision `D4` (`idu-attestation-manifest.json`, `^0x[a-f0-9]{40,96}$` TCB regex, unified `payload_metrics`/`waste_metrics`, replay/key-lifecycle completeness items, and `STD-32` extension hooks), pending `WG-2`/`WG-3` review and Board approval.
- **Test Execution Record Separation (`SAR-TER`):**
  - Extended `01-architecture/METAMODEL.md` (`0.3.1`) and `10-templates/` (`TEST_EXECUTION_RECORD_TEMPLATE.md`) to separate **test design (`SAR-TST`)**, **execution records (`SAR-TER`)**, and **conformance assessment (`SAR-ASR`)**.

### Changed
- **Milestone Status Clarification:** Recorded Phase 3 (`520210f`, remotely verified on `origin/main`) as *Phase 3 initiated and initial deliverables published*.
- **Provisional Threshold Governance:** Added source, rationale, decision dependency, and approval authority tables to `SAR-TST-001` and `SAR-TST-002` confirming test vectors are non-normative and provisional.
- **SSI Gate Scope Clarity:** Added explicit *What This Gate Proves vs. Does Not Prove* sections to `SAR-SPEC-004` (`IAF-101`) and `SAR-SPEC-005` (`IAF-102`).
- Updated `00-institutional-governance/UNRESOLVED_DECISIONS.md` (`SAR-UD-008`), `08-traceability/TRACEABILITY_MODEL.md`, `09-architecture-decisions/README.md`, and `10-templates/README.md`.

---

## [0.5.0-phase3] - 2026-12-15 — Phase 3 Initiated & Initial Deliverables Published

### Added
- **Architecture Decision (`09-architecture-decisions/SAR-ADR-002.md`):**
  - Defined Phase 3 Scope and Sequencing with parallel **Workstream A** (decisions & standalone normative specs) and **Workstream B** (`SAR-TST` verification architecture), provisional drafting guardrails, and the Standards Candidate Readiness convergence gate.
- **`SAR-TST` Metamodel & Template Extension (`01-architecture/`, `10-templates/`):**
  - Extended `METAMODEL.md` (`0.3.0`) with `SAR-TST` (`Test Case / Conformance Test Vector`), `verified_by` / `verifies` relationships, and end-to-end `requirements -> standards -> specifications -> controls -> tests -> evidence` linkage.
  - Added `10-templates/CONFORMANCE_TEST_CASE_AND_VECTOR_TEMPLATE.md`.
- **Standalone Provisional Normative Spec Drafts (`03-technical-specifications/`, `Draft` — non-ratified):**
  - `SAR-SPEC-002-ipc-specification-v1.md` (`IPC Specification v1.0`, `STD-10`)
  - `SAR-SPEC-003-idu-specification-v1.md` (`IDU Specification v1.0`, `STD-30`)
  - `SAR-SPEC-004-iaf-standard-101-enclave-admissibility.md` (`IAF Standard 101`, `STD-20`)
  - `SAR-SPEC-005-iaf-standard-102-manifest-signature-gate.md` (`IAF Standard 102`, `STD-21`)
- **Initial Executable Conformance Test Vectors (`05-assurance-and-certification/tests/`, `Proposed` `Draft`):**
  - `SAR-TST-001-iaf-101-102-enclave-and-manifest-gates.md`
  - `SAR-TST-002-ipc-idu-waste-reconciliation-vectors.md`

### Changed
- Updated `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, `03-technical-specifications/README.md`, `05-assurance-and-certification/README.md`, `09-architecture-decisions/README.md`, and `10-templates/README.md` to link Phase 3 deliverables while keeping zero domain standards marked `Ratified`.

---

## [0.4.0-assessment] - 2026-12-15 — Phase 2 Architecture Baseline Consolidation & Readiness Assessment

### Added
- **Phase 2 Consolidation & Readiness Deliverable (`05-assurance-and-certification/`):**
  - Added `SAR-ASR-003-phase-2-architecture-baseline-consolidation-and-readiness-assessment.md` (`Proposed`) documenting remote verification of `c2961a7`, full 31-file object inventory and metamodel check, bidirectional traceability gap analysis (noting missing standalone specs and `SAR-TST-*` test-vector layer), architecture consistency summary (`SAR-UD-001`–`020`), ownership/authority mapping, explicit exclusions (`IOA`, deferred automation, external GAAP/bankability/legal claims), and readiness tiers/exit gates.

---

## [0.3.1] - 2026-12-15 — Phase 1.1 Source Baseline Remediation

### Changed
- **Controlled Remediation of Findings `F-01`–`F-14` (preserving `SAR-ASR-002` unmodified):**
  - **Source Authority (`SOURCE_REGISTER.md`):** Added explicit authority distinction separating `SRC-001`–`SRC-003` (Phase 1 baseline inputs) from `SRC-004` (`Proposed` strategic roadmap).
  - **Broken Identifiers & Relationship Direction (`F-07`, `F-08`, `F-09`, `F-10`):** Replaced retired `SAR-STD-051` and `SAR-REQ-021` in `SAR-APP-001` with `SAR-STD-041`, `SAR-STD-070`, `SAR-REQ-022`, `SAR-REQ-024`, and `SAR-REQ-026`; added `STD-32` alias annotations on `SAR-STD-022`; updated upward relationship direction in `METAMODEL.md`, `CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and `03`–`07` domain objects from `satisfied_by` to `satisfies` with `Inferred (SAR requirement mapping grounded in SRC-*)` provenance.
  - **Fidelity, Provenance & Accounting/Legal/Bankability Caveats (`F-01`–`F-06`):** Noted optional `quality_score` (`SRC-001` p. 11) in `SRC-001-sidpa-charter.md` and `SAR-SPEC-001`; noted yield numerator variants and added `SRC-004` Sec. 7.1 GAAP/IFRS non-recognition warning in `SAR-EVM-001`; updated `SRC-003 Sec. 01–04` provenance in `STANDARDS_REGISTER.md` and `SAR-EVM-001`; added `SRC-004` provenance plus non-bankability and legal-compliance disclaimers in `SAR-APP-001`.
  - **Normative Language Qualification (`F-13`, `F-14`):** Added non-ratified qualification banners across `03`–`07` domain objects, qualified extracted `MUST`/`mandatory` statements as attributed source-derived text, and changed `"Year-1 Mandatory"` in `STANDARDS_REGISTER.md` to `SRC-001 Sec. 7.3 Year-1 Deliverable`.
  - **Unresolved Decisions (`F-11`, `F-12`):** Expanded `SAR-UD-014` (`quality_score` vs. `V`/`U` linkage) and added `SAR-UD-020` (`NVIDIA_CONFIDENTIAL_COMPUTE` vs. `NVIDIA H100` hardware scope) in `UNRESOLVED_DECISIONS.md` and `TRACEABILITY_MODEL.md`.

---

## [0.3.1-review] - 2026-12-15 — Phase 1.1 Source Baseline Quality Review

### Added
- **Controlled Quality Review Report (`05-assurance-and-certification/`):**
  - Added `SAR-ASR-002-phase-1-1-source-baseline-quality-review.md` (`Proposed`) auditing commit `077d600` across fidelity, provenance, ID/cross-reference consistency, explicit-vs-inferred separation, unresolved-decision completeness, and normative language, logging proposed corrections `F-01`–`F-14` without rewriting existing baseline files.

---

## [0.3.0] - 2026-12-15 — SRC-004 Master Architecture & Standards Roadmap v2.0 Ingestion

### Added
- **Source Registration & Extraction (`00-institutional-governance/`):**
  - Registered `SRC-004` (*SIDPA / Intelligence Capital Markets: Master Architecture & Standards Roadmap v2.0*, 19 pp., `Strategic proposal — not a ratified standard`) in `SOURCE_REGISTER.md` and added page-indexed extraction in `00-institutional-governance/sources/SRC-004-master-architecture-and-standards-roadmap-v2.md`.
- **Proposed Extensions (`02-standards-catalogue/`, `08-traceability/`):**
  - Added `SAR-STD-041` (`STD-41` SLA Settlement & Transfer Pricing), `Proposed` entries `SAR-STD-060` (`STD-60` Energy Accounting Profile) and `SAR-STD-070` (`STD-70` Infrastructure Finance Reporting Profile), and `SAR-STD-080` (`IOA` unresolved boundary slot) in `STANDARDS_REGISTER.md` alongside `SRC-004` portfolio cross-references (`STD-00`–`STD-70`).
  - Added `SAR-REQ-025`–`SAR-REQ-027` in `08-traceability/TRACEABILITY_MODEL.md` and cross-referenced `SRC-004` caveats (including GAAP/IFRS disclaimer, hash-vs-legal compliance note, and candidate canary parameter caveat).
- **Unresolved Decisions (`00-institutional-governance/UNRESOLVED_DECISIONS.md`):**
  - Logged `SAR-UD-016` through `SAR-UD-019` (unattached companion sources, taxonomy/ID alignment, Board Decisions `D1`–`D9`, `IOA` boundary) and recorded `SRC-004` Sec. 12.1's clarification on `SAR-UD-007` (22-week PoC duration).

---

## [0.2.0] - 2026-12-15 — Phase 1 Source Baseline Ingestion (`SRC-001`–`SRC-003`)

### Added
- **Controlled Source Register & Ingested Source Records (`00-institutional-governance/`):**
  - `SOURCE_REGISTER.md` registering `SRC-001` (SIDPA Charter, 17 pp.), `SRC-002` (SIA Three-Ledger Operational Blueprint, 18 pp.), and `SRC-003` (Agent & Sub-Agent Governance Without vs. With MCP Tools, 2 pp.).
  - Page-indexed faithful ingestion records under `00-institutional-governance/sources/`.
- **Source-Extracted Domain Artefacts (`03`–`07`, non-ratified):**
  - `03-technical-specifications/SAR-SPEC-001-tee-attestation-and-manifest-schema.md`
  - `04-data-and-evidence-model/SAR-EVM-001-ipc-idu-waste-and-ledger-model.md`
  - `05-assurance-and-certification/SAR-ASR-001-conformance-tiers-and-audit-controls.md`
  - `06-implementation-architecture/SAR-IMP-001-tee-telemetry-and-mcp-governance-architecture.md`
  - `07-market-and-institutional-applications/SAR-APP-001-enterprise-transfer-pricing-and-project-finance.md`

### Changed
- Updated `GOVERNANCE.md`, `01-architecture/METAMODEL.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, `README.md`, `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, and `00-institutional-governance/UNRESOLVED_DECISIONS.md` (`SAR-UD-001`–`SAR-UD-015`).

---

## [0.1.0] - 2026-12-15

### Added
- Initial SAR foundation: `README.md`, `GOVERNANCE.md`, `CHANGELOG.md`, `00-institutional-governance/`, `01-architecture/METAMODEL.md`, `02-standards-catalogue/STANDARDS_REGISTER.md`, `08-traceability/TRACEABILITY_MODEL.md`, `09-architecture-decisions/SAR-ADR-001.md`, `10-templates/CONTROLLED_ARCHITECTURE_OBJECT_TEMPLATE.md`, and directory scaffolds (`03`–`07`, `99`).
