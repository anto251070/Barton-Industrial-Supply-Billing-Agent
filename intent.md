# Barton Industrial Supply — Billing Specialist Agent

Conversational, read-only AI agent for billing specialists that retrieves customer billing and contract payment-term data, compares payment behavior against contractual terms, and produces structured Customer Billing Review Summaries.

## Business challenge

Billing specialists at Barton Industrial Supply need a fast, reliable way to review a customer's billing status and contractual payment terms in one place. Today they must consult multiple sources, manually compare payment behavior against agreed terms, and decide whether to escalate. The process is slow and error-prone. They need a conversational agent that handles billing-only lookups, contract-only lookups, and full combined reviews — while remaining strictly read-only and declining any requests to modify data.

## Business Goals & Success Criteria

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to complete a customer billing review | — | −60% | 3 months post-deployment | Invoice to Cash / Customer Billing Review | user |
| Accuracy in identifying payment behavior discrepancies vs. contract terms | — | Improved (measurable reduction in missed discrepancies) | 3 months post-deployment | Process Accounts Receivable | user |

## Key Milestones

| Milestone | Condition |
|-----------|-----------|
| Billing data retrieved | Agent successfully fetches open/closed invoice data for a given customer |
| Contract terms retrieved | Agent successfully fetches contractual payment terms for a given customer |
| Discrepancy analysis complete | Agent compares payment behavior against contract terms and flags differences |
| Billing Review Summary produced | Agent outputs a structured Customer Billing Review Summary with justified recommendation |
| Out-of-scope request declined | Agent clearly refuses write or action requests (modify, credit, collect) |

## Business Architecture (RBA)

### End-to-End Process

Lead to Cash

### Process Hierarchy

```
Lead to Cash
└── Invoice to Cash (generic)
    └── Process accounts receivables and collect payment (BPS-366)
        └── Process accounts receivable (AR)
        └── Manage Customer Invoices (BA-2841)
        └── Process Accounts Receivable (BA-2676)
```

### Summary

The billing specialist's challenge maps to the Invoice to Cash phase of Lead to Cash, specifically the sub-process for processing accounts receivable, where customer invoices and payment behavior are monitored against contractual terms.

## Fit Gap Analysis

| Requirement | Standard asset(s) found | API ORD ID | MCP Server ORD ID | MCP Server Version | Gap? | Notes |
|-------------|------------------------|------------|-------------------|--------------------|------|-------|
| Retrieve customer billing information | SAP S/4HANA — Open Item Management (FI-AR), Collections Management | `sap.s4:apiResource:CE_BILLINGDOCUMENT_0001:v1` | — | — | No | Covered via Customer Billing Information capability |
| Retrieve contractual payment terms | SAP S/4HANA — Contract Account | `sap.s4:apiResource:CONTRACTACCOUNT_0001:v1` | — | — | No | Covered via Contract Information capability |
| Compare payment behavior vs. contract terms | No standard comparison tool | — | — | — | Yes | Agent reasoning layer handles this analysis |
| Produce Customer Billing Review Summary | No standard report | — | — | — | Yes | Agent generates structured summary with recommendation |
| Decline write/action requests | N/A — policy enforcement | — | — | — | No | Enforced in agent system prompt and tool constraints |

### Key findings

- SAP S/4HANA covers AR and contract account management via standard APIs; no pre-built MCP servers exist for these APIs in the current landscape.
- The Customer Billing Information and Contract Information capabilities are the two integration points; both are read-only by design.
- The comparison and summary generation logic is an AI reasoning gap — fulfilled by the agent itself, not by any standard product.
- No webhook or n8n integration is needed; the agent operates as a pure conversational layer over the two data capabilities.
- Strictly read-only posture eliminates write-related risk and simplifies compliance requirements.
- APIs for Customer Invoice, Receivables, Payment Terms, and Customer Payment are unavailable in the current landscape and are excluded from the solution.

## Recommendations

### Read-Only Billing Specialist AI Agent

#### Executive Summary

Python A2A agent combining billing & contract data for fast, accurate reviews.

#### Recommended Solution

A pro-code Python agent (A2A protocol) deployed on SAP BTP. It exposes a conversational interface to billing specialists, calls the Customer Billing Information capability for invoice data and the Contract Information capability for payment terms, applies AI reasoning to compare behavior against terms, and returns a structured Customer Billing Review Summary. All write, modification, and action requests are explicitly declined.

#### Recommended solution category

AI Agent

#### Intent fit
95%
