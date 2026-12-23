---
node_id: "line-of-credit"
title: "Line of Credit Calculator"
description: "See how much of a line of credit is used, how much is left and what the interest costs."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - credit
  - loan
  - interest
  - finance
  - calculator
related_nodes:
  - loan-calculator
  - mortgage-calculator
  - npvirr-calculator
  - if-else
---

<!-- SECTION: header -->
# Line of Credit Calculator

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Calculate the state and the cost of a line of credit. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A line of credit is money that a bank lets you use when you need it, up to a limit. You pay interest only on the part you use.

With a limit of 20,000, 8,000 used and a rate of 12% per year:

- 12,000 is still available
- 40% of the credit is used
- the interest is 80 per month

### Key Features

- **Available credit:** What you can still use
- **Utilization:** The part already used, in percent
- **Cost:** The interest per month and per year

### Use Cases

- Follow the credit of a company every month
- Send an alert when more than 30% is used
- Compare the cost of two rates

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Line of Credit Calculator** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Line of Credit Calculator** node. Type `20000` in **Credit Limit**, `8000` in **Drawn Amount** and `12` in **Interest Rate**, then save.
3. Start the workflow, then click the **Manual Trigger**.
4. In the **Log** node, `monthlyInterest` is `80`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Credit Limit | `creditLimit` | `number` | ✅ Yes | `50000` | The maximum you can use. 0 or more |
| Drawn Amount | `drawnAmount` | `number` | ✅ Yes | `10000` | The amount already used. 0 or more |
| Interest Rate | `interestRate` | `number` | ✅ Yes | `8` | The rate per year, in percent, from 0 to 100. Type `8` for 8% |

Use the same currency for the two amounts. The results are in this currency.

### How It Is Calculated

| Result | Formula |
|--------|---------|
| Available credit | Credit limit − drawn amount |
| Utilization | Drawn amount ÷ credit limit × 100 |
| Monthly interest | Drawn amount × rate ÷ 12 |
| Annual interest | Monthly interest × 12 |

The interest is simple: the drawn amount stays the same all year. Fees of the bank are not included.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The state and the cost of the credit |
| `error` | `Error` | A value is missing or is not a number |

### Output Structure

```json
{
  "success": true,
  "creditLimit": 20000,
  "drawnAmount": 8000,
  "availableCredit": 12000,
  "utilizationPercent": 40,
  "monthlyInterest": 80,
  "annualInterest": 960,
  "recommendation": "High utilization - may impact credit score"
}
```

| Field | Description |
|-------|-------------|
| `availableCredit` | What you can still use. Negative when the limit is exceeded |
| `utilizationPercent` | The part used, in percent. `null` when the limit is `0` |
| `monthlyInterest`, `annualInterest` | The interest per month and per year. The numbers are not rounded |
| `recommendation` | `Healthy utilization` up to 30%, `High utilization - may impact credit score` above |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Healthy Credit

```json
{
  "creditLimit": 50000,
  "drawnAmount": 10000,
  "interestRate": 8
}
```

Result:

```json
{
  "success": true,
  "creditLimit": 50000,
  "drawnAmount": 10000,
  "availableCredit": 40000,
  "utilizationPercent": 20,
  "monthlyInterest": 66.66666666666667,
  "annualInterest": 800,
  "recommendation": "Healthy utilization"
}
```

---

### Example: Use Amounts from the Previous Step

The previous step returns this object:

```json
{ "limit": 20000, "used": 8000 }
```

1. In **Line of Credit Calculator**, click **Expression** next to **Credit Limit**.
2. Under `outputs`, open the previous step, then `success`, and choose `limit`.
3. Do the same for **Drawn Amount** with `used`, and type `12` in **Interest Rate**.

`utilizationPercent` is `40`.

---

### Example: Round the Interest

Add a **Function** node after the calculator:

```javascript
return { interest: Number(input.monthlyInterest.toFixed(2)) };
```

For the first example, the result is `{ "interest": 66.67 }`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Cost of a line of credit
```

Start the workflow, then click the **Manual Trigger**. The results appear in the **Log** node.

### Common Patterns

- **Credit alert:** get the amounts → Line of Credit Calculator → If-Else (`utilizationPercent` above 30) → send a message
- **Monthly report:** Line of Credit Calculator → Function (round) → send the result

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The interest is much too small

**Cause:** The rate is typed as `0.08`.

**Solution:** Type the percentage: `8` for 8%.

#### `availableCredit` is negative

**Cause:** The drawn amount is above the limit.

**Solution:** Check the two amounts. If they are right, the limit is exceeded.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `creditLimit: Invalid number` | The value chosen with **Expression** is a text, such as `"20000"`. The message gives the name of the field | Convert it before, in a **Function** node, with `Number(...)` |
| `creditLimit: Number must be greater than or equal to 0` | An amount is negative | Type a positive amount |
| `interestRate: Number must be less than or equal to 100` | The rate is above 100 | Type a rate from 0 to 100 |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Loan Calculator](/docs/loan-calculator) - Calculate the payments of a loan
- [Mortgage Calculator](/docs/mortgage-calculator) - Calculate the payments of a mortgage
- [NPV & IRR Calculator](/docs/npvirr-calculator) - Check whether an investment is profitable
- [If-Else](/docs/if-else) - Send an alert when the credit is too used

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
