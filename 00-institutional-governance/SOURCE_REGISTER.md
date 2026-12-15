# Controlled Source Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-SRC-REG-001` |
| **Classification** | `Repository Structural Baseline` (Register) / `Source-Extracted` & `Proposed` (Ingested Records) |
| **Version** | `0.3.0` |
| **Owner / Working Group** | `Repository Custodian` |
| **Last Updated** | `2026-12-15` |

---

## 1. Purpose

This register records all authoritative external, consortium, and strategic source documents ingested into the **SIDPA Standards Architecture Repository (SAR)**. Ingestion preserves original terminology, section numbering, page references, schemas, formulas, tables, and epistemic status (`Baseline` vs. `Proposed` vs. `Decision`) without altering source meaning or asserting formal ratification.

> **Ingestion Note:** The original `.docx`, `.pdf`, and `.html` source files were supplied as rendered/source document inputs during curation rather than stored as binary files inside Git; each source is captured in a structured, page-indexed Markdown ingestion record under [00-institutional-governance/sources/](./sources/).

---

## 2. Registered Sources

> **Authority Distinction (`SRC-001`–`SRC-003` vs. `SRC-004` & `SRC-005`):** `SRC-001`, `SRC-002`, and `SRC-003` are the three foundational Phase 1 baseline-ingestion inputs (`Source-Extracted`, unratified). `SRC-004` (*Master Architecture & Standards Roadmap v2.0*) and `SRC-005` (*Future Recommendations — Executive Summary*) are explicitly declared **CBa Consult strategic proposals (`Proposed`)** that interpret, critique, and propose extensions to `SRC-001`–`SRC-003`. `SRC-004` and `SRC-005` are **not** interchangeable with `SRC-001`–`SRC-003` and create no new baseline or normative requirements.

| Source ID | Title | Format / Pages | Issuing Entity / Author | Source Epistemic Status | Ingestion Record |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SRC-001` | *Consortium Charter of the SIDPA Standards Foundation: Institutional Governance, Operational Tracks, and Standardization Protocols* | DOCX (17 pages) | SIDPA Standards Foundation / SIDPA Measurement Authority (SMA) | `Source-Extracted` (Consortium Baseline Input — Unratified) | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) |
| `SRC-002` | *Standard Operational Blueprint: SIA Three-Ledger Accounting Model for Enterprise AI Consumption* | DOCX (18 pages) | SIDPA Measurement Authority (SMA) | `Source-Extracted` (Operational Blueprint Input — Unratified) | [SRC-002-sia-three-ledger-blueprint.md](./sources/SRC-002-sia-three-ledger-blueprint.md) |
| `SRC-003` | *SIDPA Intelligence Accounting (SIA): Executive Summary — Governance, Attestation & Yield Accounting for Agent & Sub-Agent Architectures (Without MCP Tools vs. With MCP Tools)* | PDF (2 pages) | CBA Consult / Systems Accounting Brief | `Source-Extracted` (Technical Brief Input — Unratified) | [SRC-003-agent-subagent-mcp-governance.md](./sources/SRC-003-agent-subagent-mcp-governance.md) |
| `SRC-004` | *SIDPA / Intelligence Capital Markets: Master Architecture & Standards Roadmap (Version 2.0)* | PDF (19 pages) | CBa Consult (`2026-12-15`) | `Proposed` (Strategic Proposal — Not a Ratified Standard) | [SRC-004-master-architecture-and-standards-roadmap-v2.md](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) |
| `SRC-005` | *SIDPA Future Recommendations — Executive Summary (Strategic development priorities, institutional readiness & implementation roadmap)* | HTML Print Brief (Cover + 3 pp.) | CBa Consult (`2026-12-15`) | `Proposed` (Executive Review Copy — Companion to `SRC-004`) | [SRC-005-future-recommendations-executive-summary.md](./sources/SRC-005-future-recommendations-executive-summary.md) |

---

## 3. Referenced Companion Documents Not Yet Ingested

| Reference | Mentioned In | Status | Tracking ID |
| :--- | :--- | :--- | :--- |
| *Proposed WEF energy-readiness mapping* | User SAR architecture proposal | `Not yet supplied` | `SAR-UD-016` |

---

## 4. Ingestion Rules

1. **No Silent Harmonization:** Conflicts between `SRC-001`–`SRC-005` (or internal contradictions within a source) are preserved verbatim in the ingestion records and logged in [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md).
2. **Preserve Strategic Proposal Boundary:** `SRC-004` and `SRC-005` explicitly declare themselves non-normative strategic proposals (`BASELINE` / `PROPOSED` / `DECISION`). Extensions proposed in `SRC-004` / `SRC-005` MUST remain tagged `Proposed` until approved by the Board / Standards Council.
3. **Ratification Boundary:** Ingestion into `SOURCE_REGISTER.md` establishes provenance only; formal ratification follows `SRC-001` Sec. 6.1 (p. 15).
