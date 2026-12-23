---
node_id: "npvirr-calculator"
title: "NPV & IRR Calculator"
description: "Check whether an investment is profitable, with its net present value, internal rate of return and payback period."
category: "Mathematical & Statistical Analysis"
subcategory: "Calculators & Models"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - npv
  - irr
  - investment
  - finance
  - payback
related_nodes:
  - break-even-calculator
  - depreciation-calculator
  - financial-ratio-analyzer
  - line-of-credit
---

<!-- SECTION: header -->
# NPV & IRR Calculator

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** Calculators & Models | **Type:** Action Node

Find out whether an investment brings more than it costs. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Money received in five years is worth less than the same money today. The node takes this into account and answers three questions:

| Result | Question |
|--------|----------|
| NPV, net present value | How much do I gain, in the value of today? |
| IRR, internal rate of return | What yearly return does the investment give? |
| Payback period | After how many periods do I get my money back? |

For 100,000 invested, 30,000 received each year for 5 years and a rate of 10%, the NPV is about 13,724 and the IRR about 15.24%. The investment is profitable.

### Key Features

- **Four results at once:** NPV, IRR, payback period and profitability index
- **Any number of periods:** Years, quarters or months
- **Uneven amounts:** Each period can bring a different amount

### Use Cases

- Compare two projects
- Decide whether to buy a machine
- Check the return promised by an investment

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **NPV & IRR Calculator** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **NPV & IRR Calculator** node. Type `-100000` in **Initial Investment**.
3. In **Cash Flows**, keep the five values `30000`. Use **Add Item** to add a period and the trash icon to remove one.
4. Type `10` in **Discount Rate** and save.
5. Start the workflow, then click the **Manual Trigger**.
6. In the **Log** node, `npv` is about `13723.60` and `irr` about `15.24`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Initial Investment | `initialInvestment` | `number` | ✅ Yes | `-100000` | The money you put in at the start, as a negative number |
| Cash Flows | `cashFlows` | `array` of numbers | ✅ Yes | `30000`, five times | The money received each period, in order. At least one value. Use a negative number for a period that costs money |
| Discount Rate | `discountRate` | `number` | ✅ Yes | `10` | The return you want per period, in percent, from 0 to 100. Type `10` for 10% |

If the cash flows are per year, the discount rate is per year too. If they are per month, use a rate per month.

### Choose the Discount Rate

The discount rate is the return you could get elsewhere with the same risk. Many companies use the cost of their own financing. A higher rate gives a lower NPV.

### Read the Results

| Result | Profitable when |
|--------|-----------------|
| `npv` | Above `0` |
| `irr` | Above your discount rate |
| `profitabilityIndex` | Above `1` |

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
| `success` | `object` | The results of the investment |
| `error` | `Error` | A value is missing or is not a number |

### Output Structure

```json
{
  "success": true,
  "initialInvestment": -100000,
  "npv": 13723.603082253416,
  "irr": 15.238237116630648,
  "paybackPeriod": 4,
  "profitabilityIndex": 1.1372360308225342
}
```

| Field | Description |
|-------|-------------|
| `npv` | The gain in the value of today. Negative for a loss |
| `irr` | The return per period, in percent. `null` when it does not exist, for example when nothing is received |
| `paybackPeriod` | The first period when the money received covers the investment, without the discount rate. `null` when this never happens |
| `profitabilityIndex` | The present value of what you receive, divided by the investment. `null` when the investment is `0` |

The numbers are not rounded.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Compare Two Projects

The two projects cost 10,000 and bring 12,000 in total. The discount rate is 8%.

| Field | Project A | Project B |
|-------|-----------|-----------|
| Initial Investment | `-10000` | `-10000` |
| Cash Flows | `2000`, `4000`, `6000` | `6000`, `4000`, `2000` |
| Discount Rate | `8` | `8` |

| Result, rounded | Project A | Project B |
|-----------------|-----------|-----------|
| `npv` | `44.20` | `572.58` |
| `irr` | `8.21` | `11.79` |
| `paybackPeriod` | `3` | `2` |

Project B is better: the same money arrives earlier.

---

### Example: An Investment That Loses Money

| Field | Value |
|-------|-------|
| Initial Investment | `-100000` |
| Cash Flows | `10000`, `10000` |
| Discount Rate | `10` |

`npv` is about `-82644.63`, `irr` about `-62.98`, and `paybackPeriod` is `null`: the money never comes back.

---

### Example: Use Cash Flows from the Previous Step

The previous step returns this object:

```json
{ "flows": [6000, 4000, 2000] }
```

1. In **NPV & IRR Calculator**, click **Expression** next to **Cash Flows**.
2. Under `outputs`, open the previous step, then `success`, and choose `flows`.
3. Type `-10000` in **Initial Investment** and `8` in **Discount Rate**.

`npv` is about `572.58`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check whether an investment is profitable
```

Start the workflow, then click the **Manual Trigger**. The results appear in the **Log** node.

### Common Patterns

- **Choose a project:** NPV & IRR Calculator → If-Else (`npv` above 0) → send the result
- **Data from a sheet:** read the rows → Function (make a list of numbers) → NPV & IRR Calculator

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The NPV is much lower than expected

**Cause:** The rate is per year, but the cash flows are per month.

**Solution:** Use the same period for both. For 12% per year, use about `1` per month.

#### The IRR is positive but the NPV is negative

**Cause:** The return is lower than the discount rate.

**Solution:** This is a correct result: the investment gives less than you want.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `cashFlows: Array must have at least 1 items` | **Cash Flows** is empty | Add a value with **Add Item** |
| `cashFlows.0: Invalid number` | The first value is a text or is empty. The first value is number 0 | Give numbers, not texts: `6000`, not `"6000"` |
| `discountRate: Number must be less than or equal to 100` | The rate is above 100 | Type a rate from 0 to 100 |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Break-Even Calculator](/docs/break-even-calculator) - Find when the sales cover the costs
- [Depreciation Calculator](/docs/depreciation-calculator) - Calculate how an asset loses value
- [Financial Ratio Analyzer](/docs/financial-ratio-analyzer) - Analyze the accounts of a company
- [Line of Credit Calculator](/docs/line-of-credit) - Calculate the cost of a credit

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
