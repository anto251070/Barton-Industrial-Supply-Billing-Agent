# Product Requirements Document (PRD)

**Title:** Barton Industrial Supply — Billing Specialist AI Agent
**Date:** 2026-12-15
**Owner:** Barton Industrial Supply — Finance / Accounts Receivable
**Solution Category:** AI Agent

---

## Product Purpose & Value Proposition

**Elevator Pitch:**
Billing specialists spend significant time switching between systems to piece together a customer's invoicing history and contractual payment terms. This agent consolidates both data sources into one conversational interface, compares behavior against terms, and delivers a ready-to-use Customer Billing Review Summary — cutting review time by 60%.

**Business Need:**
Billing specialists need fast, accurate access to customer billing data and contract payment terms without toggling between multiple systems or manually reconciling differences. The current process is slow, error-prone, and delays decisions on customer accounts.

**Expected Value:**
- 60% reduction in time to complete a customer billing review (target: within 3 months of deployment)
- Measurable improvement in accuracy when identifying payment behavior discrepancies against agreed contractual terms

**Product Objectives:**
1. Deliver instant, conversational access to billing and contract data for a named customer
2. Automate the comparison of payment behavior against contractual terms and surface relevant discrepancies
3. Produce a structured Customer Billing Review Summary with a justified recommendation
4. Enforce a strictly read-only posture — the agent never modifies data and clearly declines out-of-scope requests

---

## Business Metrics

| Metric | Baseline | Target | Timeline | Process / Capability | Source |
|--------|----------|--------|----------|----------------------|--------|
| Time to complete a customer billing review | — | −60% | 3 months post-deployment | Invoice to Cash / Customer Billing Review | user |
| Accuracy in identifying payment behavior discrepancies vs. contract terms | — | Improved (measurable reduction in missed discrepancies) | 3 months post-deployment | Process Accounts Receivable | user |

---

## Requirements

### Must-Have Requirements

**R1: Billing-Only Lookup**
- **User Story:** As a billing specialist, I need to ask the agent for a customer's billing information by name or ID, so that I can quickly review open and historical invoices without logging into another system.
- **Acceptance Criteria:**
  - Given a customer identifier, when I request billing information, the agent returns current billing data using the Customer Billing Information capability.
  - The response is presented in a clear, readable format.
- **Priority Rank:** 1

**R2: Contract-Only Lookup**
- **User Story:** As a billing specialist, I need to ask the agent for a customer's contractual payment terms, so that I can verify what the customer has committed to without navigating contract records manually.
- **Acceptance Criteria:**
  - Given a customer identifier, when I request contract information, the agent returns payment terms using the Contract Information capability.
- **Priority Rank:** 2

**R3: Full Customer Billing Review**
- **User Story:** As a billing specialist, I need the agent to retrieve both billing and contract data together, compare payment behavior against agreed terms, and highlight relevant discrepancies, so that I can make a fast, evidence-based decision on the account.
- **Acceptance Criteria:**
  - Given a request for a full customer review, the agent calls both capabilities, compares actual payment behavior with contractual terms, identifies discrepancies that require attention, and produces a Customer Billing Review Summary.
  - The summary includes a justified recommendation.
- **Priority Rank:** 3

**R4: Customer Billing Review Summary**
- **User Story:** As a billing specialist, I need a structured summary output so that I can share findings with colleagues or escalate an account with supporting evidence.
- **Acceptance Criteria:**
  - The summary includes: customer identity, billing status highlights, contract payment terms, identified discrepancies, and a recommendation.
- **Priority Rank:** 4

**R5: Strict Read-Only Posture and Out-of-Scope Refusal**
- **User Story:** As a billing specialist, I need the agent to clearly decline any requests that go beyond read-only inquiry, so that there is no risk of unintended data changes through the agent.
- **Acceptance Criteria:**
  - The agent refuses and clearly explains its limitations when asked to: modify invoices or contracts, apply credits or write-offs, change payment arrangements, or initiate collections actions.
  - The refusal message is polite, specific, and directs the user to the appropriate process or system.
- **Priority Rank:** 5

---

## Solution Architecture

**Architecture Overview:**
A Python-based A2A protocol agent deployed on SAP BTP. The agent exposes a conversational interface and orchestrates calls to two read-only capabilities. It applies AI reasoning to compare data and generate structured summaries.

**Key Components:**
- **Billing Specialist Agent (Python, A2A):** Conversational agent that handles intent routing, capability orchestration, discrepancy reasoning, and summary generation.
- **Customer Billing Information Capability:** Provides invoice and open-item data for a customer (read-only).
- **Contract Information Capability:** Provides contractual payment terms for a customer (read-only).

**Integration Points:**
- Customer Billing Information capability — read-only, called on billing or combined review requests
- Contract Information capability — read-only, called on contract or combined review requests

---

### Agent Extensibility & Instrumentation

**Agent Extensibility:**
- The agent is designed with extension points so future capabilities (e.g., credit risk data, collections history) can be added without restructuring the core agent.
- Each capability integration is encapsulated, making it straightforward to add new data sources.

**Business Step Instrumentation:**
All business steps emit structured log statements for observability. Log format: `[MILESTONE_ID].[achieved|missed]: [description]`

---

### Automation & Agent Behaviour

**Automation Level:** Autonomous agent (read-only)

**Actions the system performs without human approval:**
- Retrieve customer billing data
- Retrieve customer contract payment terms
- Compare payment behavior against contract terms
- Generate Customer Billing Review Summary

**Actions that require human review or approval:**
- None — the agent produces summaries and recommendations only; all consequential actions remain with the billing specialist.

**Model or engine used:** SAP Generative AI Hub (LLM for reasoning and summary generation)

**Knowledge & data sources accessed:**
- Customer Billing Information capability — invoice and open-item data, owned by Finance/AR
- Contract Information capability — contractual payment terms, owned by Finance/Contracts

**Tools or connectors invoked:**
- Customer Billing Information tool: retrieves billing data for a customer (read-only)
- Contract Information tool: retrieves payment terms for a customer (read-only)

**Guardrails & fail-safes:**
- The agent must never perform write operations of any kind.
- Requests to modify invoices, contracts, apply credits/write-offs, change payment arrangements, or initiate collections are explicitly declined with a clear message.
- If a capability call fails or returns no data, the agent informs the user and does not fabricate information.
- If the agent cannot determine the user's intent with sufficient confidence, it asks for clarification rather than guessing.

---

## Milestones

### M1: Billing Data Retrieved
- **Description:** Agent successfully fetches open and historical invoice data for the requested customer using the Customer Billing Information capability.
- **Achieved when:** The capability returns a non-empty billing dataset for the customer.
- **Log on achievement:** `M1.achieved: customer billing data retrieved successfully`
- **Log on miss:** `M1.missed: customer billing data retrieval failed or returned no data`

### M2: Contract Terms Retrieved
- **Description:** Agent successfully fetches contractual payment terms for the requested customer using the Contract Information capability.
- **Achieved when:** The capability returns payment term data for the customer.
- **Log on achievement:** `M2.achieved: contract payment terms retrieved successfully`
- **Log on miss:** `M2.missed: contract terms retrieval failed or returned no data`

### M3: Discrepancy Analysis Complete
- **Description:** Agent compares actual payment behavior from billing data against the contractual payment terms and identifies any differences that require attention.
- **Achieved when:** Comparison logic runs and produces a list of discrepancies (empty list is a valid result).
- **Log on achievement:** `M3.achieved: payment behavior discrepancy analysis completed`
- **Log on miss:** `M3.missed: discrepancy analysis did not complete`

### M4: Customer Billing Review Summary Produced
- **Description:** Agent generates a structured Customer Billing Review Summary including billing highlights, contract terms, discrepancies, and a justified recommendation.
- **Achieved when:** Summary is returned to the user in the expected format.
- **Log on achievement:** `M4.achieved: Customer Billing Review Summary generated and returned`
- **Log on miss:** `M4.missed: summary generation failed or was incomplete`

### M5: Out-of-Scope Request Declined
- **Description:** Agent detects a request that falls outside its read-only scope and returns a clear, polite refusal message.
- **Achieved when:** A write or action request is received and the agent responds with an explicit, specific refusal.
- **Log on achievement:** `M5.achieved: out-of-scope request detected and declined`
- **Log on miss:** `M5.missed: out-of-scope request was not properly handled`
