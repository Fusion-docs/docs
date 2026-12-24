---
node_id: "debt-consolidation"
title: "Debt Consolidation Calculator"
description: "Compare paying several debts separately with one consolidation loan: new monthly payment, total interest and possible savings."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - debt
  - loan
  - finance
  - calculator
  - business-utils
related_nodes:
  - loan-calculator
  - credit-score-estimator
---

<!-- SECTION: overview -->
# Debt Consolidation Calculator

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Compare two options: keep paying **several debts** (cards, loans) separately, or replace them with **one consolidation loan** at a new rate and length. The node gives the new monthly payment, the interest of each option and the savings. Everything runs locally.

> The result is an **estimate** from standard loan formulas. It does not include fees, insurance or rate changes, and it is not financial advice.

### Use Cases

- **Financial coaching:** Show a client if grouping debts lowers the monthly payment and the total cost.
- **Loan offers:** Compare a consolidation offer with the current situation.
- **Simulations:** Test several rates and lengths in a chatbot or a report.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `debts` | `array` | Yes | — | Current debts (at least one). Each item: `balance`, `rate`, `payment`. |
| `debts[].balance` | `number` | Yes | — | Amount still owed. |
| `debts[].rate` | `number` | Yes | — | Yearly interest rate in percent, 0 to 100 (e.g. `19.9`). |
| `debts[].payment` | `number` | Yes | — | Monthly payment. Must be higher than the monthly interest (`balance × rate / 1200`). |
| `consolidationRate` | `number` | No | `5` | Yearly rate of the new loan in percent. Must be above `0`. |
| `consolidationTerm` | `number` | No | `60` | Length of the new loan in months, 1 to 360. |

### How it is computed

- **Current debts:** for each debt, the number of months left at its payment, then the interest paid until it is cleared.
- **Consolidation loan:** fixed monthly payment for the total balance at `consolidationRate` over `consolidationTerm` months, and the interest of that loan.
- **Savings:** current minus consolidated, for the monthly payment and the total interest. `recommended` is `true` when the consolidation loan costs less interest.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.debts }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `current`, `consolidated`, `savings` and `recommended` (see below). |

| Field | Description |
|-------|-------------|
| `current.totalDebt` | Sum of the balances. |
| `current.monthlyPayment` | Sum of the current monthly payments. |
| `current.estimatedInterest` | Interest left to pay on the current debts. |
| `consolidated.monthlyPayment` | Monthly payment of the new loan. |
| `consolidated.term` | Length of the new loan in months. |
| `consolidated.totalInterest` | Interest of the new loan. |
| `savings.monthlyPayment` | Monthly payment saved (negative = the new payment is higher). |
| `savings.totalInterest` | Interest saved (negative = the new loan costs more). |
| `recommended` | `true` when the new loan costs less interest. |

### Output Example

**Configuration:**

```json
{
  "debts": [
    {
      "balance": 5000,
      "rate": 19.9,
      "payment": 150
    },
    {
      "balance": 3000,
      "rate": 24.9,
      "payment": 100
    },
    {
      "balance": 7000,
      "rate": 11,
      "payment": 200
    }
  ],
  "consolidationRate": 9,
  "consolidationTerm": 60
}
```

**Output** (amounts rounded to 2 decimals here):

```json
{
  "success": true,
  "current": {
    "totalDebt": 15000,
    "monthlyPayment": 450,
    "estimatedInterest": 5562.12
  },
  "consolidated": {
    "totalDebt": 15000,
    "monthlyPayment": 311.38,
    "term": 60,
    "totalInterest": 3682.52
  },
  "savings": {
    "monthlyPayment": 138.62,
    "totalInterest": 1879.6
  },
  "recommended": true
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compare a debt consolidation loan
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Debt Consolidation Node:** Compares the two options.
3. **Log Node:** Displays the result.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The calculation runs inside Fusion; no data is sent outside.
- Debt amounts are personal financial data: avoid logging them with names or IDs, and follow your privacy rules (e.g. GDPR).
- Present the result as an estimate, not as financial advice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node refuses the configuration
- **Cause:** `debts` is empty, a rate is above 100, or `consolidationTerm` is outside 1–360.
- **Solution:** Check the values.

#### `consolidated.monthlyPayment` is `null` / `NaN`
- **Cause:** `consolidationRate` is `0`.
- **Solution:** Use a small rate, e.g. `0.01`, for an interest-free loan.

#### `current.estimatedInterest` looks wrong
- **Cause:** A payment is lower than or equal to the monthly interest of its debt, so the debt is never paid off; or a payment is `0`.
- **Solution:** Use the real monthly payment, higher than `balance × rate / 1200`.

#### `savings.monthlyPayment` is positive but `recommended` is `false`
- **Cause:** A longer loan lowers the monthly payment but adds interest.
- **Solution:** Try a shorter `consolidationTerm`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: parameters, method, output fields and example |

<!-- /SECTION: changelog -->
