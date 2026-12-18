# Specification: billing-specialist-agent

> **Guidelines**: Read all applicable guidelines before executing ANY tasks below:
> - [guidelines.md](../guidelines.md) — Universal execution rules
> - [guidelines-agent.md](../guidelines-agent.md) — Universal agent patterns
> - [guidelines-agent-python.md](../guidelines-agent-python.md) — Python implementation details
> - [guidelines-agent-skills.md](../guidelines-agent-skills.md) — Runtime skills patterns
> - [guidelines-agent-mcp.md](../guidelines-agent-mcp.md) — MCP integration patterns

---

## Basic Setup

- [ ] Read `product-requirements-document.md` and `intent.md` for full context before starting implementation
- [ ] Bootstrap agent code in `assets/billing-specialist-agent/` using the sap-agent-bootstrap instructions (invoke from inside `assets/billing-specialist-agent/`, use copy commands — do NOT create files manually)
- [ ] Install dependencies, validate the agent starts and responds at `/.well-known/agent.json`

---

## Runtime Skills

- [ ] Create a runtime skill `assets/billing-specialist-agent/app/skills/billing-review/SKILL.md` that provides the agent with structured instructions for the full Customer Billing Review workflow:
  - Step-by-step instructions: (1) retrieve billing data, (2) retrieve contract terms, (3) compare payment behavior vs. contractual terms, (4) identify discrepancies requiring attention, (5) produce the Customer Billing Review Summary with justified recommendation
  - Include the expected output structure for the summary (customer identity, billing highlights, contract terms, discrepancies, recommendation)
  - Set `allowed-tools` to only the billing and contract MCP tools

---

## Project-Specific Tasks

### Agent Identity & System Prompt

- [ ] Set the agent name to `Barton Industrial Supply Billing Agent` and description to `Read-only conversational assistant for billing specialists. Retrieves customer billing information and contract payment terms, compares payment behavior against contractual terms, and produces Customer Billing Review Summaries.`
- [ ] In `app/agent.py`, write a system prompt that:
  - Establishes the agent as a read-only assistant for billing specialists at Barton Industrial Supply
  - Instructs the agent to handle three request modes:
    1. **Billing-only**: retrieve and present billing information using the Customer Billing Information MCP tool
    2. **Contract-only**: retrieve and present contract payment terms using the Contract Information MCP tool
    3. **Full customer review**: retrieve both, compare payment behavior vs. contractual terms, highlight discrepancies requiring attention, and produce a Customer Billing Review Summary with justified recommendation
  - Explicitly forbids the agent from: modifying invoices or contracts, applying credits or write-offs, changing payment arrangements, initiating collections actions, or performing any write operations whatsoever
  - Instructs the agent to respond with a clear, polite refusal message for any out-of-scope request, naming the specific action it cannot perform and directing the user to the appropriate process
  - Instructs the agent never to fabricate or invent data — always use tools for live data
  - Instructs the agent to set page size parameters (top, limit) to a maximum of 100 on tool calls that support pagination
  - Instructs the agent to relay tool errors verbatim without embellishment
  - Instructs the agent to load the `billing-review` skill when performing a full customer review

### Billing Information Capability

- [ ] Wire the Customer Billing Information MCP tool (from the generated MCP server for `CE_BILLINGDOCUMENT_0001`) so the agent can retrieve customer billing documents (invoices, billing status, open amounts)
- [ ] The tool must only be used in read-only mode — no create, update, or delete operations

### Contract Information Capability

- [ ] Wire the Contract Information MCP tool (from the generated MCP server for `CONTRACTACCOUNT_0001`) so the agent can retrieve customer contract account details and contractual payment terms
- [ ] The tool must only be used in read-only mode — no create, update, or delete operations

### Request Routing Logic

- [ ] The agent must correctly detect user intent and route to the appropriate mode:
  - Billing-only keywords/patterns: invoice questions, billing status, open items, payment history
  - Contract-only keywords/patterns: payment terms, contract conditions, agreed terms
  - Full review keywords/patterns: "full review", "complete review", "compare", "discrepancies", "billing review"
- [ ] For ambiguous requests, the agent asks one clarifying question before proceeding

### Discrepancy Analysis

- [ ] When performing a full review, the agent compares:
  - Actual payment dates vs. contractual due dates (early/late payment)
  - Actual amounts paid vs. invoiced amounts (partial payments, short pays)
  - Payment method used vs. agreed payment method (if available)
  - Any outstanding overdue items
- [ ] The agent surfaces only discrepancies that are relevant and require attention — it does not flag minor rounding differences or zero-balance items

### Customer Billing Review Summary Output

- [ ] The Customer Billing Review Summary must follow a consistent structure:
  1. **Customer** — name and ID
  2. **Billing Status** — open invoices count, total outstanding amount, oldest open invoice date
  3. **Contract Terms** — agreed payment terms (e.g. Net 30, 2/10 Net 30), payment method
  4. **Payment Behavior** — summary of recent payment pattern (on-time, late, partial)
  5. **Discrepancies** — bulleted list of items requiring attention (or "None identified")
  6. **Recommendation** — a justified recommendation (e.g. "Review overdue balance with customer", "Account in good standing — no action required")
- [ ] If only billing or only contract data is requested, the summary is scoped accordingly (no recommendation section for single-capability responses)

### Out-of-Scope Request Handling

- [ ] The agent must detect and decline requests in the following categories:
  - Modifying or creating invoices or billing documents
  - Modifying contracts or payment terms
  - Applying credits, adjustments, or write-offs
  - Changing payment arrangements
  - Initiating or managing collections actions
  - Any other data-modification or action-triggering request
- [ ] Refusal messages must be specific (name the action declined), polite, and brief
- [ ] Example refusal: "I'm not able to apply credits or write-offs. This agent is read-only. Please use [appropriate system/process] to perform that action."

---

## API Integration

### MCP API Scopes

```
MCP API: sap.s4:apiResource:CE_BILLINGDOCUMENT_0001:v1
MCP tool scope: read-only
Resources in scope: BillingDocument, BillingDocumentItem, BillingDocumentItemPartner, BillingDocumentPartner
```

```
MCP API: sap.s4:apiResource:CONTRACTACCOUNT_0001:v1
MCP tool scope: read-only
Resources in scope: ContractAccount, ContractAccountPaymentCondition
```

---

## Business Instrumentation

- [ ] Instrument the following milestones with structured logs and OpenTelemetry spans:
  - **M1** — Billing data retrieved: `M1.achieved: customer billing data retrieved successfully` / `M1.missed: customer billing data retrieval failed or returned no data`
  - **M2** — Contract terms retrieved: `M2.achieved: contract payment terms retrieved successfully` / `M2.missed: contract terms retrieval failed or returned no data`
  - **M3** — Discrepancy analysis complete: `M3.achieved: payment behavior discrepancy analysis completed` / `M3.missed: discrepancy analysis did not complete`
  - **M4** — Customer Billing Review Summary produced: `M4.achieved: Customer Billing Review Summary generated and returned` / `M4.missed: summary generation failed or was incomplete`
  - **M5** — Out-of-scope request declined: `M5.achieved: out-of-scope request detected and declined` / `M5.missed: out-of-scope request was not properly handled`
- [ ] Verify `bootstrap(app)` is called after `app = server.build()` in `main.py`

---

## MCP Tool Integration

- [ ] API spec files are in `specification/billing-specialist-agent/api-specs/`:
  - `CE_BILLINGDOCUMENT_0001.edmx` — Billing Document OData API
  - `CONTRACTACCOUNT_0001.edmx` — Contract Account OData API
- [ ] Invoke `mcp-translation-file` skill for `CE_BILLINGDOCUMENT_0001.edmx` (OData, read-only scope: BillingDocument, BillingDocumentItem, BillingDocumentItemPartner, BillingDocumentPartner)
- [ ] Invoke `mcp-translation-file` skill for `CONTRACTACCOUNT_0001.edmx` (OData, read-only scope: ContractAccount, ContractAccountPaymentCondition)
- [ ] Invoke `setup-solution` skill to create/register both MCP server assets
- [ ] Wire MCP tool loading in `agent.py` using `get_mcp_tools()` from the `mcp_tools` module — never import directly from `sap_cloud_sdk.agentgateway`
- [ ] Add both MCP server entries to `asset.yaml` under `requires` using exact ORD IDs from the generated assets
- [ ] Generate `mcp-mock.json` using the `mcp-mock-config` skill after MCP translation and setup-solution complete

---

## Testing

- [ ] `conftest.py` only sets `IBD_TESTING=true`
- [ ] Write unit tests in `assets/billing-specialist-agent/tests/`:
  - Test for billing-only request routing → calls Customer Billing Information tool, returns billing data
  - Test for contract-only request routing → calls Contract Information tool, returns contract terms
  - Test for full review request → calls both tools, runs discrepancy analysis, returns Customer Billing Review Summary
  - Test for out-of-scope request (modify invoice) → agent returns a refusal message without calling any tool
  - Test for out-of-scope request (apply credit) → agent returns a refusal message without calling any tool
  - Test for out-of-scope request (initiate collections) → agent returns a refusal message without calling any tool
  - Test that M1–M5 milestone log statements are emitted correctly
- [ ] Write one integration test: end-to-end full review flow with mocked LLM and mocked MCP tool responses
- [ ] Run `pytest` from `assets/billing-specialist-agent/` (no args) — if coverage < 70%, add tests until threshold met
- [ ] Run `pytest` again to generate final `test_report.json`
- [ ] Verify `test_report.json` exists in `assets/billing-specialist-agent/`
