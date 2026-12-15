# SAR-ADR-001: Initial SAR Repository Structure, Baseline Discipline, and Sequencing

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-ADR-001` |
| **Status** | `Accepted (Baseline)` |
| **Date** | `2026-12-15` |
| **Owner** | Architecture Authority |
| **Impacted Areas** | Repository-wide (`README.md`, `GOVERNANCE.md`, `00`–`99`) |

---

## 1. Context

The **SIDPA Standards Architecture Repository (SAR)** requires a durable, auditable foundation before authoring normative technical specifications, evidence models, assurance frameworks, or publication tooling. Without clear structural boundaries and classification rules early on, candidate proposals and open governance questions risk being conflated with ratified baseline standards, and premature automation tooling can lock in unstable schemas.

---

## 2. Decision

1. **Adopt the Canonical Numbered Domain Structure:**
   - Root control documents: `README.md`, `GOVERNANCE.md`, `CHANGELOG.md`.
   - Ordered domain directories:
     - `00-institutional-governance/`
     - `01-architecture/`
     - `02-standards-catalogue/`
     - `03-technical-specifications/`
     - `04-data-and-evidence-model/`
     - `05-assurance-and-certification/`
     - `06-implementation-architecture/`
     - `07-market-and-institutional-applications/`
     - `08-traceability/`
     - `09-architecture-decisions/`
     - `10-templates/`
     - `99-archive/`
2. **Enforce Explicit Epistemic Separation:**
   - Every controlled artefact MUST explicitly declare whether it represents **Source Baseline (`Baseline`)**, a **Proposal (`Proposed`)**, or an **Unresolved Decision (`Unresolved`)**.
   - Open institutional/scope questions MUST be logged explicitly in `00-institutional-governance/UNRESOLVED_DECISIONS.md` rather than filled in with assumptions.
3. **Defer Document-Generation Automation (Sequencing Rule):**
   - Phase 1 establishes pure version-controlled Markdown, canonical identifiers (`01-architecture/METAMODEL.md`), controlled templates (`10-templates/`), and manual traceability (`08-traceability/`).
   - Automated document generation, rendering pipelines (HTML/PDF/DOCX), static-site portals, and CI publication workflows are **explicitly deferred** to a subsequent phase once the baseline metamodel and initial standards register stabilize.

---

## 3. Alternatives Considered

- **Introduce a static-site / document-generation pipeline in Commit 1:** Rejected because build configuration, templates, and generator dependencies add churn before the metamodel and domain boundaries are validated.
- **Flat repository without numbered domains:** Rejected because numbered domains provide stable ordering, unambiguous ownership boundaries, and clear separation between governance (`00`), architecture (`01`), catalogue (`02`), specifications/assurance (`03`–`07`), cross-cutting controls (`08`–`10`), and archival (`99`).

---

## 4. Consequences

### Positive
- Clean initial baseline with zero premature tooling lock-in.
- Immediate clarity on what is ratified (`Baseline`) versus tentative (`Proposed`) or open (`Unresolved`).
- Clear anchor for subsequent domain population and traceability.

### Trade-offs & Follow-up
- Cross-references and tables must be maintained carefully in Markdown until Phase 2 automation is approved.
- A follow-up ADR (`SAR-ADR-002+`) will be required when Phase 2 document-generation readiness criteria (`SAR-UD-005`) are met.
