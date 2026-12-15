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

## Supporting Review Disposition Records

- [SAR-ADR-003 Review Disposition Record](./SAR-ADR-003-REVIEW-AND-CLOSURE-RECORD.md) (`SAR-ADR-003-REV-001`) — Tracks `WG-2`/`WG-3` review findings, technical amendments (`0.3.0-proposed`), `SAR-TST-002-03` block (`SAR-UD-021`), and formal `D4` sign-off table (`Open / Pending`).
