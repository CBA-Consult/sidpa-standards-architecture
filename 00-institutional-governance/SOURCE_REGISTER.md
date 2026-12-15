# Controlled Source Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-SRC-REG-001` |
| **Classification** | `Repository Structural Baseline` (Register) / `Source-Extracted` & `Proposed` (Ingested Records) |
| **Version** | `0.2.0` |
| **Last Updated** | `2026-12-15` |

---

## 1. Purpose

This register records all authoritative external, consortium, and strategic source documents ingested into the **SIDPA Standards Architecture Repository (SAR)**. Ingestion preserves original terminology, section numbering, page references, schemas, formulas, tables, and epistemic status (`Baseline` vs. `Proposed` vs. `Decision`) without altering source meaning or asserting formal ratification.

> **Ingestion Note:** The original `.docx` and `.pdf` source files were supplied as rendered document inputs during Phase 1 curation rather than stored as binary files inside Git; each source is captured in a structured, page-indexed Markdown ingestion record under [00-institutional-governance/sources/](./sources/).

---

## 2. Registered Sources

> **Authority Distinction (`SRC-001`–`SRC-003` vs. `SRC-004`):** `SRC-001`, `SRC-002`, and `SRC-003` are the three foundational Phase 1 baseline-ingestion inputs (`Source-Extracted`, unratified). `SRC-004` (*Master Architecture & Standards Roadmap v2.0*, CBa Consult) is an explicitly declared **strategic proposal (`Proposed`)** that interprets, critiques, and proposes extensions to `SRC-001`–`SRC-003`. `SRC-004` is **not** interchangeable with `SRC-001`–`SRC-003` and creates no new baseline or normative requirements.

| Source ID | Title | Format / Pages | Issuing Entity / Author | Source Epistemic Status | Ingestion Record |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SRC-001` | *Consortium Charter of the SIDPA Standards Foundation: Institutional Governance, Operational Tracks, and Standardization Protocols* | DOCX (17 pages) | SIDPA Standards Foundation / SIDPA Measurement Authority (SMA) | `Source-Extracted` (Consortium Baseline Input — Unratified) | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) |
| `SRC-002` | *Standard Operational Blueprint: SIA Three-Ledger Accounting Model for Enterprise AI Consumption* | DOCX (18 pages) | SIDPA Measurement Authority (SMA) | `Source-Extracted` (Operational Blueprint Input — Unratified) | [SRC-002-sia-three-ledger-blueprint.md](./sources/SRC-002-sia-three-ledger-blueprint.md) |
| `SRC-003` | *SIDPA Intelligence Accounting (SIA): Executive Summary — Governance, Attestation & Yield Accounting for Agent & Sub-Agent Architectures (Without MCP Tools vs. With MCP Tools)* | PDF (2 pages) | CBA Consult / Systems Accounting Brief | `Source-Extracted` (Technical Brief Input — Unratified) | [SRC-003-agent-subagent-mcp-governance.md](./sources/SRC-003-agent-subagent-mcp-governance.md) |
| `SRC-004` | *SIDPA / Intelligence Capital Markets: Master Architecture & Standards Roadmap (Version 2.0)* | PDF (19 pages) | CBa Consult (`2026-12-15`) | `Proposed` (Strategic Proposal — Not a Ratified Standard) | [SRC-004-master-architecture-and-standards-roadmap-v2.md](./sources/SRC-004-master-architecture-and-standards-roadmap-v2.md) |

---

## 3. Referenced Companion Documents Not Yet Ingested

| Reference | Mentioned In | Status | Tracking ID |
| :--- | :--- | :--- | :--- |
| *SIDPA Future Recommendations — Executive Summary* | `SRC-004` Sec. 0/1/17 (pp. 2, 3, 19) | `Not yet supplied` | `SAR-UD-016` |
| *Proposed WEF energy-readiness mapping* | User SAR architecture proposal | `Not yet supplied` | `SAR-UD-016` |

---

## 4. Ingestion Rules

1. **No Silent Harmonization:** Conflicts between `SRC-001`–`SRC-004` (or internal contradictions within a source) are preserved verbatim in the ingestion records and logged in [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md).
2. **Preserve Strategic Proposal Boundary:** `SRC-004` explicitly declares itself a non-normative strategic proposal (`BASELINE` / `PROPOSED` / `DECISION`). Extensions proposed in `SRC-004` MUST remain tagged `Proposed` until approved by the Board / Standards Council.
3. **Ratification Boundary:** Ingestion into `SOURCE_REGISTER.md` establishes provenance only; formal ratification follows `SRC-001` Sec. 6.1 (p. 15).
