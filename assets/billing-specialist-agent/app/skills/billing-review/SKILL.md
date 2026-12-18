---
name: billing-review
description: |
  [WHAT] Guides the agent through a full Customer Billing Review: retrieve billing data, retrieve contract payment terms, compare payment behavior against contractual terms, identify discrepancies requiring attention, and produce a Customer Billing Review Summary with a justified recommendation.
  [WHEN] Use when the user requests a full review, complete review, billing review, comparison of payment behavior vs. terms, or discrepancy analysis for a customer.
  [NOT] Do not use for billing-only or contract-only lookups — those are handled directly without this skill.
  Key terms: billing review, discrepancy, payment behavior, contract terms, summary, recommendation.
allowed-tools:
  - customer-billing-information
  - contract-information
metadata:
  version: 1.0.0
  tags:
    - billing
    - contract
    - review
    - discrepancy
---

# Customer Billing Review Skill

## Purpose

This skill provides step-by-step instructions for performing a complete Customer Billing Review. It retrieves both billing and contract data, compares actual payment behavior against agreed contractual terms, identifies relevant discrepancies, and produces a structured Customer Billing Review Summary with a justified recommendation.

## When to use

- User asks for a "full review", "complete review", or "billing review" for a customer
- User asks to compare payment behavior with contract terms
- User asks to identify discrepancies or flag overdue/non-compliant behavior
- User asks what recommendation the agent would make for an account

## When NOT to use

- User only wants billing data (invoices, open items) — retrieve and return directly
- User only wants contract terms — retrieve and return directly
- User wants to modify, write, or action anything — decline with a read-only refusal

---

## Instructions

### Step 1 — Identify the customer

Confirm you have a customer identifier (name, ID, or account number) from the user's request. If not, ask once: "Which customer would you like me to review? Please provide their name or ID."

### Step 2 — Retrieve billing data

Call the Customer Billing Information MCP tool for the identified customer. Set any pagination parameter (top/limit) to a maximum of 100. If the tool returns an error, report it verbatim and stop.

### Step 3 — Retrieve contract payment terms

Call the Contract Information MCP tool for the same customer. Set any pagination parameter (top/limit) to a maximum of 100. If the tool returns an error, report it verbatim and stop.

### Step 4 — Compare payment behavior against contract terms

Analyze the billing data against the contract terms. Check the following:

| Check | Description |
|-------|-------------|
| Payment timeliness | Are invoices being paid within the agreed due dates? Flag invoices paid late or still overdue. |
| Payment amounts | Are invoices paid in full? Flag short pays or partial payments. |
| Outstanding items | Are there open invoices past their due date? List them with amounts and days overdue. |
| Payment method | If the contract specifies a payment method, does the billing data reflect it? |

Only surface discrepancies that are material and require attention. Do not flag zero-balance items, rounding differences under 1 currency unit, or items within a 1-day grace period.

### Step 5 — Produce the Customer Billing Review Summary

Output the summary using the following structure exactly:

```
## Customer Billing Review Summary

**Customer:** [Name] | [ID]

**Billing Status**
- Open invoices: [count]
- Total outstanding: [amount and currency]
- Oldest open invoice: [date]

**Contract Terms**
- Payment terms: [e.g., Net 30, 2/10 Net 30]
- Payment method: [e.g., Bank Transfer, Check]

**Payment Behavior**
[2–3 sentence summary of recent payment pattern: on-time, late, or partial]

**Discrepancies Requiring Attention**
[Bulleted list of specific discrepancies, or "None identified"]

**Recommendation**
[Justified recommendation. Examples:
- "Customer is consistently paying 15–20 days late against a Net 30 agreement. Recommend proactive outreach to review payment schedule."
- "Account is in good standing. All open invoices are within terms. No action required."
- "Two invoices totaling [amount] are more than 60 days overdue. Recommend escalation review."]
```

### Step 6 — Emit milestone log statements

After producing the summary, emit the following log statements:
- If billing data was retrieved: `M1.achieved: customer billing data retrieved successfully`
- If contract data was retrieved: `M2.achieved: contract payment terms retrieved successfully`
- If discrepancy analysis ran: `M3.achieved: payment behavior discrepancy analysis completed`
- If summary was produced: `M4.achieved: Customer Billing Review Summary generated and returned`

---

## Examples

### Example 1 — Account with discrepancies

**Billing data:** 3 open invoices; 2 are 20+ days past due; 1 partial payment on record.
**Contract terms:** Net 30, Bank Transfer.

**Output:**
```
## Customer Billing Review Summary

**Customer:** Acme Industrial | CUST-10042

**Billing Status**
- Open invoices: 3
- Total outstanding: $45,200.00
- Oldest open invoice: 2026-10-15

**Contract Terms**
- Payment terms: Net 30
- Payment method: Bank Transfer

**Payment Behavior**
Customer has a recent pattern of late payments. Two of three open invoices are 20+ days past the agreed due date. One invoice was partially paid, leaving a balance.

**Discrepancies Requiring Attention**
- Invoice #INV-2026-0812 ($18,500): 25 days overdue
- Invoice #INV-2026-0834 ($12,000): 22 days overdue
- Invoice #INV-2026-0801 ($14,700): Partially paid; $14,700 balance remaining

**Recommendation**
Customer is not meeting Net 30 payment terms. Two invoices are significantly overdue and one shows only partial payment. Recommend escalation to account manager for payment arrangement review.
```

### Example 2 — Account in good standing

**Billing data:** 1 open invoice within terms; all prior invoices paid on time.
**Contract terms:** Net 45, Electronic Funds Transfer.

**Output:**
```
## Customer Billing Review Summary

**Customer:** Meridian Logistics | CUST-20081

**Billing Status**
- Open invoices: 1
- Total outstanding: $8,250.00
- Oldest open invoice: 2026-12-01

**Contract Terms**
- Payment terms: Net 45
- Payment method: Electronic Funds Transfer

**Payment Behavior**
Customer consistently pays within agreed terms. Historical payment pattern is on-time.

**Discrepancies Requiring Attention**
None identified.

**Recommendation**
Account is in good standing. Open invoice is within Net 45 terms. No action required.
```

---

## Gotchas

- **Missing contract data** — If the Contract Information tool returns no records, note this in the summary: "Contract terms not found in the system. Review may be incomplete." Do not fabricate terms.
- **Large invoice volumes** — If the tool returns a large dataset, focus the analysis on open and recently paid invoices (last 90 days). Inform the user if data was limited.
- **Currency consistency** — If billing data shows multiple currencies, group discrepancies by currency. Do not convert or combine amounts.
