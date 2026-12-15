# 09 — Architecture Decisions

| Attribute | Value |
| :--- | :--- |
| **Domain Code** | `09` |
| **Classification** | `Repository Structural Baseline` |
| **Owner** | Architecture Authority |

---

## Purpose

This directory stores **Architecture Decision Records (ADRs)** for the SIDPA Standards Architecture Repository using the identifier format `SAR-ADR-NNN`.

---

## Decision Log

| ID | Title | Status | Date | Summary |
| :--- | :--- | :--- | :--- | :--- |
| [SAR-ADR-001](./SAR-ADR-001.md) | Initial SAR Repository Structure, Baseline Discipline, and Sequencing | `Accepted (Baseline)` | `2026-12-15` | Establishes canonical 13-folder repository structure, explicit baseline vs proposal/unresolved separation, and deferral of document-generation automation. |
| [SAR-ADR-002](./SAR-ADR-002.md) | Phase 3 Normative Specification and Verification Design — Scope and Sequencing | `Accepted (Work-Programme Sequencing)` | `2026-12-15` | Establishes parallel Workstream A (normative specs & ADRs) and Workstream B (`SAR-TST` verification architecture), provisional drafting guardrails, and Candidate Readiness convergence gate. |
| [SAR-ADR-003](./SAR-ADR-003.md) | Manifest v1.0 Schema Reconciliation (`SAR-UD-008`, Board Decision `D4`) | `Proposed (Pending WG-2/WG-3 & Board D4)` | `2026-12-15` | Proposes canonical `idu-attestation-manifest.json` schema URI, `measurement_profile_id` platform digest profiles, consolidated replay/key-lifecycle rules, `additionalProperties: false` + versioned `lineage` hook (`SAR-ADR-005`), and illustrative ledger invariant (`SAR-ADR-004`). |
| [SAR-ADR-004](./SAR-ADR-004.md) | IPC, IDU, Validity, Waste Units, and Accounting Semantics (`SAR-UD-010`, `011`, `012`, `014`, `021`, `D3`) | `Proposed (Pending WG-1/WG-3 & Board D3)` | `2026-12-15` | Proposes `IPC` vs. `IPC_hw` disambiguation, `RC`/`CF` alternatives & `CF` vs. `SSI Adjustment` boundary, binary `V` bound to `acceptance_profile_id` + `quality_score` absence rules, `W_tokens -> W_IDU` calibration rules, `SAR-UD-010`/`021` audit resolution gates, and mutually exclusive Yield denominator categories (`0.2.0-proposed`). |
| [SAR-ADR-005](./SAR-ADR-005.md) | Agent, Sub-Agent & MCP Accounting Boundary (`STD-32`, `SAR-UD-013`) | `Proposed (Pending WG-2/WG-3 & Standards Council)` | `2026-12-15` | Consumes `SAR-ADR-003` `lineage` hook, enforces 5 lineage DAG invariants, defers `Omega` aggregation pending pilot evidence, separates `READ_ONLY` vs. `STATE_CHANGING` MCP postcondition/rollback verification, adds 6-part `External Execution Cost` attribution, and preserves single root Ledger 2 recognition (`0.2.0-proposed`). |

## Supporting Review Disposition Records

- [SAR-ADR-003 Review Disposition Record](./SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md) (`SAR-ADR-003-REV-001`) — Tracks `WG-2`/`WG-3` review findings, technical amendments (`0.3.0-proposed`), `SAR-TST-002-03` block (`SAR-UD-021`), and formal `D4` sign-off table (`Open / Pending`).
- [SAR-ASR-004: Phase 3.3 Interface-Consistency Review](../05-assurance-and-certification/SAR-ASR-004-phase-3-3-interface-consistency-review.md) — Consolidated cross-ADR interface matrix, common working definitions, Manifest v1.0 field classification, mathematical consistency check, and evaluation-only common accounting event model.
