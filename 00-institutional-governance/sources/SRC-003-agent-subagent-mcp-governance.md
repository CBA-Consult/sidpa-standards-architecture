# SRC-003: SIDPA Intelligence Accounting — Agent & Sub-Agent Governance (Without vs. With MCP Tools)

| Attribute | Value |
| :--- | :--- |
| **Source ID** | `SRC-003` |
| **Original Filename** | `SIDPA Intelligence Accounting — Agent & Sub-Agent Governance (Without vs. With MCP Tools).pdf` |
| **Page Count** | 2 pages |
| **Classification** | `Source-Extracted` (Faithful Source Record — Unratified) |
| **Ingestion Date** | `2026-12-15` |

---

## Section-by-Section Faithful Extraction

### 01 / Executive Overview — Two Multi-Agent Accounting Regimes Under SIA (p. 1)
- **Header:** `CBA Consult / Systems Accounting Brief` — *Governance, Attestation & Yield Accounting for Agent & Sub-Agent Architectures (Without MCP Tools vs. With MCP Tools)*.
- **Core Rule:** Across pure multi-agent reasoning systems and tool-enabled agentic workflows, SIA prevents operators from hiding retry storms, delegation overhead, or silent model downgrades outside the monitored envelope.
- **Canonical Formula Bar (p. 1):**
  $$\text{IDU}_{\text{net}} = V \times \Omega \times U - W \quad \mid \quad \text{Intelligence Yield} = \text{IDUs Delivered} \div (\text{SCIP Cost} + \text{Energy} + \text{Depreciation} + \text{OpEx})$$
- **Core Architectural Distinction (p. 1):** Without MCP tools, accounting governs token generation, inter-agent prompt delegation, and model logprobs. With MCP tools, SIA additionally verifies external state-mutation invariants ($V$), attests local (`stdio`) and remote MCP servers ($\Omega$), captures protocol-level tool telemetry (`tools/call`, `resources/read`), and attributes verbose tool-output turns to Intelligence Waste ($W$).

### 02 / Regime A — Agents & Sub-Agents Without MCP Tools (pp. 1–2)
Pure multi-agent reasoning & delegation chains (prompt exchanges, reasoning loops, synthesized text/structured outputs):
1. **Acceptance Interface ($V$):** Evaluated strictly on final synthesized output payload (schema conformance, task specification, latency ceiling). If 10 internal sub-agent hops or 5 external vendor model calls fail the final $V$ gate, $V = 0$ and zero billable $\text{IDU}_{\text{net}}$ are minted.
2. **Recursive Enclave Attestation ($\Omega$, $W$):** Every outbound prompt from the primary TEE to an external sub-agent model must return a cryptographically signed sub-manifest verifying model parameters and token counts. Un-attested external model calls penalize or zero out Confidence Weight ($\Omega$), while attested retry tokens are logged as Intelligence Waste ($W$) on Ledger 2.
3. **Telemetry & SMA Canary Probes:** Canary probes verify token logprobs, reasoning depth, and latency against canonical baselines (**drift $< 0.01\%$**) to catch silent routing to smaller quantized sub-agent models or masked reasoning retries.
4. **Intelligence Yield Impact:** Extra sub-agent model calls increase API fees, energy draw, and compute cost in the denominator while $\text{IDUs Delivered}$ stays fixed, depressing yield.

### 03 / Regime B — Agents & Sub-Agents With MCP Tools (p. 2)
Tool-enabled orchestration & state-mutating execution graphs (`tools/call`, `resources/read`):
1. **Acceptance Interface ($V$) with State Invariants:** Beyond output schema checks, $V$ must validate external state mutations (tickets, records, files, APIs) to ensure failed MCP retries did not leave partial writes or corrupted downstream state.
2. **Delegation & MCP Server Attestation ($\Omega$, $W$):** Correlation chains must bind `parent agent -> sub-agent -> MCP server` calls. Remote HTTP MCP servers sit behind policy gateways; local subprocess (`stdio`) MCP servers executing outside a verified sandbox trigger $\Omega$ penalties. Failed tool calls, invalid arguments, and bloated tool payloads forcing extra reasoning turns accumulate in $W$.
3. **Protocol-Level MCP Telemetry & Canary Probes:** Gateways log MCP-level events (`tools/call`, `resources/read`, tool name, resource URI, policy verdict) rather than raw HTTP codes alone. Canary probes detect tool-description drift (`listChanged` / tool poisoning) and runaway tool-retry storms.
4. **Intelligence Yield Impact:** External MCP API fees, sandbox compute, and multi-turn context expansion from verbose tool outputs compound denominator costs, requiring per-tool and per-sub-agent waste attribution.

### 04 / Comparative Control Synthesis (p. 2)
Side-by-side comparison across Acceptance Interface ($V$), Attestation & Trust ($\Omega$), Telemetry & Canary Probes, and Waste ($W$) & Yield between Regime A and Regime B.
