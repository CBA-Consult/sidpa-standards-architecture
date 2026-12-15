# SAR-ADR-002: Phase 3 Normative Specification and Verification Design — Scope and Sequencing

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-002` |
| **Status** | `Accepted (Repository Work-Programme Sequencing)` |
| **Date** | `2026-12-15` |
| **Owner** | Architecture Authority & Standards Council *(work-programme framing)* |
| **Impacted Areas** | `01-architecture/`, `02-standards-catalogue/`, `03-technical-specifications/`, `05-assurance-and-certification/`, `08-traceability/`, `10-templates/` |
| **Supersedes / Extends** | Extends [SAR-ADR-001](./SAR-ADR-001.md) into Phase 3; preserves deferral of document-generation automation |

---

## 1. Context

Phase 2 Consolidation & Readiness Assessment ([SAR-ASR-003](../05-assurance-and-certification/SAR-ASR-003-phase-2-architecture-baseline-consolidation-and-readiness-assessment.md)) verified that the SAR's structural governance is established (`c2961a7`), but identified three substantive gaps preventing the SIDPA standards portfolio from advancing to Candidate or Ratified status:

1. Outstanding institutional, terminology, formula, and schema decisions (`SAR-UD-001`–`020` and Board decisions `D1`–`D9`);
2. Lack of granular, standalone normative specifications (`IPC Specification v1.0`, `IDU Specification v1.0`, `IAF Standard 101`, `IAF Standard 102`);
3. Absence of an executable conformance verification layer (`SAR-TST-*` test cases, test vectors, and cross-provider interoperability criteria).

Blocking all technical specification drafting until every institutional Board decision closes would stall Working Group progress unnecessarily. Conversely, authoring specifications that silently assume answers to unresolved questions would compromise epistemic integrity.

---

## 2. Decision

### 2.1 Establish Phase 3 With Two Parallel Workstreams

1. **Workstream A — Architecture Decisions & Normative Standards Definition:**
   - Prepare decision options and explicit resolution ADRs for terminology, identifiers, taxonomy (`SAR-UD-001`, `006`, `011`, `012`, `017`), manifest schema reconciliation (`SAR-UD-008`, `D4`), `IPC`/`IDU`/waste/yield dimensional semantics (`SAR-UD-010`, `014`, `D3`), and Agent/Sub-Agent/MCP accounting boundaries (`SAR-UD-013`, `STD-32`).
   - Split consolidated Phase 1 drafts into standalone versioned specification artefacts:
     - `IPC Specification v1.0` (`SAR-SPEC-002` / `STD-10`)
     - `IDU Specification v1.0` (`SAR-SPEC-003` / `STD-30`)
     - `IAF Standard 101` (`SAR-SPEC-004` / `STD-20`)
     - `IAF Standard 102` (`SAR-SPEC-005` / `STD-21`)
2. **Workstream B — Conformance & Verification Architecture:**
   - Extend [METAMODEL.md](../01-architecture/METAMODEL.md) with the `SAR-TST` object type (`Test Case / Conformance Test Vector`) and `verified_by` / `verifies` relationships.
   - Establish a controlled test-case and test-vector template under `10-templates/`.
   - Define verifiable evidence acceptance criteria, cross-provider ($\ge 2$-cloud) interoperability test profiles (`SRC-001` Sec. 6.1), and initial `SAR-TST-*` artefacts linked end-to-end across `requirements -> standards -> specifications -> controls -> tests -> evidence`.

### 2.2 Provisional Technical Drafting Rule (Parallel Execution Guardrail)

Technical Working Groups MAY draft standalone specifications and test vectors in parallel with unresolved governance/Board decisions **strictly under these rules**:

1. **Explicit Provisional Tagging:** Every disputed parameter, formula branch, schema variant, or unexpanded acronym MUST be tagged `[PROVISIONAL — PENDING <SAR-UD-NNN>]` inside the specification and test vector.
2. **No Silent Consensus:** Draft specifications MUST present source-preserved options rather than picking a winner without an accepted ADR or Board/Standards Council resolution.
3. **Promotion Lock:** No specification or test pack containing an open `[PROVISIONAL]` dependency may advance beyond `Draft` to `Candidate Standard` or `Ratified Standard`.
4. **Preserved Exclusions:** Document-generation automation remains deferred (`SAR-ADR-001`), and `IOA` (`SAR-STD-080`) remains outside core SIDPA scope pending Board Decision `D6`.

### 2.3 Phase 3 Convergence Gate

Workstreams A and B converge at a formal **Standards Candidate Readiness Review**, which verifies:
- All `[PROVISIONAL]` tags on a target standard are closed by explicit ADRs (`SAR-ADR-003+`) or Board/Standards Council approvals;
- Standalone specification satisfies [METAMODEL.md](../01-architecture/METAMODEL.md) and passes peer review;
- Every requirement in the standard traces through controls to executable `SAR-TST-*` test vectors and evidence criteria.

---

## 3. Consequences

### Positive
- Unblocks parallel technical drafting (`WG-1`, `WG-2`, `WG-3`) and verification engineering (`Certification Division`) immediately without waiting for every Board decision.
- Preserves strict institutional separation between **architecture management**, **standards development**, and **certification**.

### Trade-offs & Follow-up
- `[PROVISIONAL]` markers introduce explicit conditional branches in Phase 3 drafts (`SAR-SPEC-002`–`005` and `SAR-TST-001`–`002`) that must be pruned via `SAR-ADR-003+` prior to the Standards Candidate Readiness Review.
