---
node_id: "credit-score-estimator"
title: "Credit Score Impact Estimator"
description: "Rough estimate of how changes in payment history, credit use, credit age, credit mix and new credit could move a 300–850 credit score."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - credit-score
  - finance
  - estimator
  - business-utils
related_nodes:
  - debt-consolidation
  - loan-calculator
---

<!-- SECTION: overview -->
# Credit Score Impact Estimator

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Give a **rough estimate** of how a credit score (300 to 850 scale) could change when the main credit factors improve or get worse. The node uses the usual weight of each factor and a simple formula. It runs locally and calls no credit bureau.

> This is a **simplified educational model**, not a real FICO or VantageScore calculation. Use it for simulations and explanations, never for credit decisions.

### Use Cases

- **Financial coaching:** Show a client which actions move the score the most.
- **Simulations:** Compare scenarios (paying on time, reducing card balances…) in a chatbot or a report.
- **Content:** Generate example numbers for articles or training material.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

The five factors are **changes**, not current values: enter a **positive number when the factor gets better** and a **negative number when it gets worse**. A value of `0` (default) means no change. A scale from about `-10` (much worse) to `+10` (much better) keeps the results realistic.

| Parameter | Type | Required | Default | Weight | Description |
|-----------|------|----------|---------|--------|-------------|
| `currentScore` | `number` | Yes | `700` | — | Score today, 300 to 850. |
| `paymentHistory` | `number` | No | `0` | 35% | Change in on-time payments. Missed payments → negative. |
| `creditUtilization` | `number` | No | `0` | 30% | Change in how much available credit is used. **Lower balances → positive**, higher balances → negative. |
| `creditAge` | `number` | No | `0` | 15% | Change in the age of the credit history. Closing old accounts → negative. |
| `creditMix` | `number` | No | `0` | 10% | Change in the variety of credit types. |
| `newCredit` | `number` | No | `0` | 10% | Effect of new credit requests. **Many new requests → negative.** |

### How the estimate is computed

For each factor: `impact = change × weight × 10`. The impacts are added to `currentScore`, and the result is kept between 300 and 850.

| Rating | Projected score |
|--------|-----------------|
| Excellent | 750 and above |
| Good | 700 – 749 |
| Fair | 650 – 699 |
| Poor | below 650 |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.score }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `currentScore`, `projectedScore`, `change`, `impacts` (points per factor, only for factors that changed) and `rating`. |

### Output Examples

#### Better payments and lower balances, two new credit requests

**Configuration:**

```json
{
  "currentScore": 680,
  "paymentHistory": 5,
  "creditUtilization": 4,
  "newCredit": -2
}
```

**Output:**

```json
{
  "success": true,
  "currentScore": 680,
  "projectedScore": 708,
  "change": 28,
  "impacts": {
    "paymentHistory": 17.5,
    "creditUtilization": 12,
    "newCredit": -2
  },
  "rating": "Good"
}
```

#### Missed payments

**Configuration:**

```json
{
  "currentScore": 720,
  "paymentHistory": -8
}
```

**Output:**

```json
{
  "success": true,
  "currentScore": 720,
  "projectedScore": 692,
  "change": -28,
  "impacts": {
    "paymentHistory": -28
  },
  "rating": "Fair"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Estimate a credit score change
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Credit Score Impact Estimator Node:** Computes the projected score.
3. **Log Node:** Displays the result.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The calculation runs inside Fusion; no data is sent outside.
- Credit scores are personal financial data: avoid logging them with names or IDs, and follow your privacy rules (e.g. GDPR).
- Present the result as an estimate, not as a real score or financial advice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node refuses the configuration
- **Cause:** `currentScore` is below 300 or above 850.
- **Solution:** Use a score on the 300–850 scale.

#### The score goes up when credit use goes up
- **Cause:** The utilization was entered as a percentage (e.g. `30`) instead of a change.
- **Solution:** Enter a change: positive when balances go down, negative when they go up.

#### The projected score is always 300 or 850
- **Cause:** The changes are too large (e.g. `100`).
- **Solution:** Use small values, about `-10` to `+10`.

#### `impacts` is empty
- **Cause:** All factors are `0`.
- **Solution:** Set at least one change.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: factors, weights, formula and ratings |

<!-- /SECTION: changelog -->
