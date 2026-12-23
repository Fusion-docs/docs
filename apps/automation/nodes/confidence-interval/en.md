---
node_id: "confidence-interval"
title: "Confidence Intervals"
description: "Estimate the range where the real mean or the real percentage is, from a sample."
category: "Mathematical & Statistical Analysis"
subcategory: "Statistics & Experiments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - confidence
  - interval
  - mean
  - proportion
  - statistics
related_nodes:
  - t-test
  - ab-test
  - quantiles
  - function
---

<!-- SECTION: header -->
# Confidence Intervals

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** Statistics & Experiments | **Type:** Action Node

Get the range where the real value probably is, when you only have a sample. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

When you ask 100 people, the result is close to the opinion of everybody, but not exact. A confidence interval says how close. For 60 yes out of 100, the node returns the range `0.504` to `0.696`: the real percentage is probably between 50% and 70%.

The node works for the **mean** of a list of numbers and for a **proportion**, such as 60 out of 100.

### Key Features

- **Mean or proportion:** Two kinds of estimation
- **Any level:** 95% by default, or another one such as 99%
- **Details included:** The mean, the standard deviation and the size of the sample

### Use Cases

- Give the precision of a survey
- Estimate the average time of a task
- Show the uncertainty of a conversion rate

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Confidence Intervals** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Confidence Intervals** node and choose `proportion` in **Kind**.
3. Type `60` in **Successes** and `100` in **N**, then save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `ci` shows `[0.503982, 0.696018]`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Kind | `kind` | `string` | ✅ Yes | `mean` | `mean` or `proportion` |
| Series | `series` | `array` of numbers | For `mean` | — | The numbers of the sample, at least 2 |
| Successes | `successes` | `number` | For `proportion` | — | How many times the event happened |
| N | `n` | `number` | For `proportion` | — | The size of the sample |
| Alpha | `alpha` | `number` | ❌ No | `0.05` | The risk of being wrong. It gives the confidence level |

### Kinds

| Kind | Question | You give |
|------|----------|----------|
| `mean` | What is the average? | The list of numbers |
| `proportion` | What is the percentage? | How many successes, out of how many |

### Alpha

| Alpha | Confidence level | Range |
|-------|------------------|-------|
| `0.1` | 90% | Smaller |
| `0.05` | 95% | The most used |
| `0.01` | 99% | Larger |

### Size of the Sample

The node uses the normal distribution. The result is good when the sample is large enough:

- for `mean`, about 30 numbers or more. With fewer numbers, the real range is a little larger
- for `proportion`, at least 10 successes and 10 failures

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The numbers are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The estimation and its range |
| `error` | `Error` | A field is empty, or the numbers are not possible |

### Output Structure

```json
{
  "kind": "proportion_ci_wald",
  "p": 0.6,
  "n": 100,
  "alpha": 0.05,
  "ci": [0.503982, 0.696018]
}
```

| Field | Description |
|-------|-------------|
| `kind` | The method: `mean_ci_normal` or `proportion_ci_wald` |
| `ci` | The low and the high limit of the range |
| `p` | For `proportion`: the percentage in the sample. `0.6` is 60% |
| `mean`, `stddev` | For `mean`: the average and the standard deviation of the sample |
| `n` | The size of the sample |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Precision of a Survey

60 people out of 100 say yes.

| Field | Value |
|-------|-------|
| Kind | `proportion` |
| Successes | `60` |
| N | `100` |
| Alpha | `0.05` |

Result: `p` is `0.6` and `ci` is `[0.503982, 0.696018]`. The real percentage is probably between 50% and 70%.

---

### Example: Average of a List

| Field | Value |
|-------|-------|
| Kind | `mean` |
| Series | `72`, `75`, `71`, `78`, `74` |
| Alpha | `0.05` |

Result:

```json
{
  "kind": "mean_ci_normal",
  "mean": 74,
  "stddev": 2.738613,
  "n": 5,
  "alpha": 0.05,
  "ci": [71.599544, 76.400456]
}
```

With `0.01` in **Alpha**, the range is larger: `[70.845266, 77.154734]`.

---

### Example: Use Numbers from the Previous Step

The previous step returns this object:

```json
{ "times": [72, 75, 71, 78, 74] }
```

1. In **Confidence Intervals**, click **Expression** next to **Series**.
2. Under `outputs`, open the previous step, then `success`, and choose `times`. Keep `mean` in **Kind**.

Result: `mean` is `74` and `ci` is `[71.599544, 76.400456]`.

To make this list from a list of objects, add a **Function** node before, with a code such as `return { times: input.map((row) => row.price) };`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Precision of a survey
```

Start the workflow, then click the **Manual Trigger**. The range appears in the **Log** node, in `ci`.

### Common Patterns

- **Report of a survey:** count the answers → Confidence Intervals → send the result
- **Clean numbers first:** Outlier Detection → Function → Confidence Intervals

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The range is very large

**Cause:** The sample is small, or its numbers are very different from each other.

**Solution:** Use a larger sample.

#### The range is `[0, 0]`

**Cause:** There is no success in the sample, so the node cannot estimate a range.

**Solution:** Use a larger sample, with at least 10 successes.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `series: Expected an array` | **Series** is empty, or its expression points to something that is not a list | Add the numbers with **Add Item**, or choose a list with **Expression** |
| `series.0: Invalid number` | The first value is a text or is empty. The first value is number 0 | Give numbers, not texts: `40`, not `"40"` |
| `series: Array must have at least 2 items` | The list has only one number | Add more numbers |
| `n: This field is required` | **N** is empty | Type the size of the sample |
| `successes must be <= n` | There are more successes than the size of the sample | Check the two numbers |
| `p must be between 0 and 1 (exclusive)` | **Alpha** is `0` | Type a number above `0`, such as `0.05` |
| `alpha: Number must be less than or equal to 1` | **Alpha** is above `1`, often a percentage such as `5` | Type `0.05` for 5% |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [t-test](/docs/t-test) - Compare the means of two groups
- [A/B Test Calculator](/docs/ab-test) - Compare two versions
- [Quantiles / Percentiles / IQR](/docs/quantiles) - Get the quartiles of a series
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
