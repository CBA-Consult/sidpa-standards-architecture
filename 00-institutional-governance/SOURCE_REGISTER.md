# Controlled Source Register

| Attribute | Value |
| :--- | :--- |
| **Document ID** | `SAR-SRC-REG-001` |
| **Classification** | `Repository Structural Baseline` (Register) / `Source-Extracted` (Ingested Records) |
| **Version** | `0.1.0` |
| **Last Updated** | `2026-12-15` |

---

## 1. Purpose

This register records all authoritative external/consortium source documents ingested into the **SIDPA Standards Architecture Repository (SAR)**. Ingestion preserves original terminology, section numbering, page references, schemas, formulas, and tables without altering source meaning or asserting formal ratification.

> **Ingestion Note:** The original `.docx` and `.pdf` source files were supplied as rendered document inputs during Phase 1 curation rather than stored as binary files inside Git; each source is captured in a structured, page-indexed Markdown ingestion record under [00-institutional-governance/sources/](./sources/).

---

## 2. Registered Authoritative Sources

| Source ID | Title | Format / Pages | Issuing Entity / Context | Ingestion Status | Ingestion Record |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SRC-001` | *Consortium Charter of the SIDPA Standards Foundation: Institutional Governance, Operational Tracks, and Standardization Protocols* (`CONSORTIUM CHARTER OF THE SIDPA STANDARDS FOUNDATION_ INSTITUTIONAL GOVERNANCE, OPERATIONAL TRACKS, AND STANDARDIZATION PROTOCOLS.docx`) | DOCX (17 pages) | SIDPA Standards Foundation / SIDPA Measurement Authority (SMA) | `Ingested (Unratified Source Baseline)` | [SRC-001-sidpa-charter.md](./sources/SRC-001-sidpa-charter.md) |
| `SRC-002` | *Standard Operational Blueprint: SIA Three-Ledger Accounting Model for Enterprise AI Consumption* (`Standard Operational Blueprint_ SIA Three-Ledger Accounting Model for Enterprise AI Consumption.docx`) | DOCX (18 pages) | SIDPA Measurement Authority (SMA) | `Ingested (Unratified Source Baseline)` | [SRC-002-sia-three-ledger-blueprint.md](./sources/SRC-002-sia-three-ledger-blueprint.md) |
| `SRC-003` | *SIDPA Intelligence Accounting (SIA): Executive Summary — Governance, Attestation & Yield Accounting for Agent & Sub-Agent Architectures (Without MCP Tools vs. With MCP Tools)* (`SIDPA Intelligence Accounting — Agent & Sub-Agent Governance (Without vs. With MCP Tools).pdf`) | PDF (2 pages) | CBA Consult / Systems Accounting Brief | `Ingested (Unratified Source Baseline)` | [SRC-003-agent-subagent-mcp-governance.md](./sources/SRC-003-agent-subagent-mcp-governance.md) |

---

## 3. Ingestion Rules

1. **No Silent Harmonization:** Conflicts between `SRC-001`, `SRC-002`, and `SRC-003` (or internal contradictions within a source) are preserved verbatim in the ingestion records and logged in [UNRESOLVED_DECISIONS.md](./UNRESOLVED_DECISIONS.md).
2. **Provenance Mandatory:** Every downstream entry in [02-standards-catalogue/STANDARDS_REGISTER.md](../02-standards-catalogue/STANDARDS_REGISTER.md), domains `03`–`07`, and [08-traceability/TRACEABILITY_MODEL.md](../08-traceability/TRACEABILITY_MODEL.md) MUST cite `SRC-*`, section, and page numbers.
3. **Ratification Boundary:** Ingestion into `SOURCE_REGISTER.md` establishes provenance only; formal ratification follows `SRC-001` Sec. 6.1 (p. 15).
