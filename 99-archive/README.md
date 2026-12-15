# 99 — Archive

| Attribute | Value |
| :--- | :--- |
| **Domain Code** | `99` |
| **Classification** | `Source Baseline` (Retention Policy) |
| **Owner** | Repository Custodian |

---

## Purpose

This directory preserves **superseded**, **retired**, or historical artefacts relocated out of active domains (`00`–`10`) in accordance with [GOVERNANCE.md](../GOVERNANCE.md).

---

## Archival Rules

1. **No Silent Deletion:** Controlled objects MUST NOT be deleted outright; once retired or superseded, move them under `99-archive/` preserving a clear audit trail.
2. **Supersession Banner:** Every archived document MUST record its status (`Superseded` or `Retired`), archival date, and replacement object ID (if superseded).
3. **Read-Only History:** Archived artefacts are frozen for historical traceability and MUST NOT be cited as active baseline.
