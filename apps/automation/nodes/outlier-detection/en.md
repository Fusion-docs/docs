---
node_id: "outlier-detection"
title: "Outlier Detection"
description: "Find the values of a series that are far from the others, with the IQR or the Z-score method."
category: "Mathematical & Statistical Analysis"
subcategory: "Statistics & Experiments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - outlier
  - anomaly
  - iqr
  - z-score
  - statistics
related_nodes:
  - quantiles
  - confidence-interval
  - function
---

<!-- SECTION: header -->
# Outlier Detection

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** Statistics & Experiments | **Type:** Action Node

Find the values that are unusually high or low in a list of numbers. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list of numbers. It looks at how the numbers are spread, and returns the ones that are too far from the others, with their place in the list.

| Series | Outlier |
|--------|---------|
| `10, 12, 11, 13, 12, 11, 95` | `95` |

### Key Features

- **Two methods:** IQR and Z-score
- **Adjustable:** Choose how far a value must be
- **Position included:** Each outlier comes with its place in the list
- **Limits included:** The result shows the numbers used for the decision

### Use Cases

- Find a wrong measure of a sensor
- Detect an unusual amount in payments
- Clean a series before computing an average

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **Outlier Detection** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Outlier Detection** node and keep `iqr` in **Type**.
3. In **Series**, click **Add Item** for each number and type `10`, `12`, `11`, `13`, `12`, `11` and `95`. Then save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `outliers` shows the value `95` at the index `6`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Type | `type` | `string` | ✅ Yes | `iqr` | The method: `iqr` or `z` |
| Series | `series` | `array` of numbers | ✅ Yes | — | The numbers to check |
| K | `k` | `number` | ❌ No | `1.5` | For `iqr`: how far a value must be. A higher number finds fewer outliers |
| ZThreshold | `zThreshold` | `number` | ❌ No | `3` | For `z`: how far a value must be. A higher number finds fewer outliers |

### Methods

| Method | How it works | Use it for |
|--------|--------------|------------|
| `iqr` | Takes the middle half of the numbers, from Q1 to Q3. A value is an outlier when it is more than **K** times this distance below Q1 or above Q3 | Most cases, and short lists |
| `z` | Counts how many standard deviations separate the value from the mean. A value is an outlier when it reaches **ZThreshold** | Long lists of values spread evenly around the mean |

In a short list, one very high value also moves the mean, so the `z` method may not see it. With `3` in **ZThreshold**, the list must have at least 11 numbers. For shorter lists, use `iqr`.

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
| `success` | `object` | The outliers and the numbers used to find them |
| `error` | `Error` | A field is empty or is not a number |

### Output Structure

For `iqr`:

```json
{
  "type": "iqr",
  "q1": 11,
  "q3": 12.5,
  "iqr": 1.5,
  "lowerBound": 8.75,
  "upperBound": 14.75,
  "k": 1.5,
  "outliers": [{ "index": 6, "value": 95 }]
}
```

| Field | Description |
|-------|-------------|
| `q1`, `q3` | The values at 25% and 75% of the sorted series |
| `iqr` | The distance between `q1` and `q3` |
| `lowerBound`, `upperBound` | The limits. Values outside are outliers |
| `outliers` | The outliers. `index` is the place in the series, from `0` |

For `z`, the result has `mean`, `stddev` and `zThreshold` instead, and each outlier has `z`, its distance in standard deviations. When there is no outlier, `outliers` is `[]`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Find a Wrong Measure

| Field | Value |
|-------|-------|
| Type | `iqr` |
| Series | `10`, `12`, `11`, `13`, `12`, `11`, `95` |
| K | `1.5` |

Result: the limits are `8.75` and `14.75`, and `outliers` is `[{"index": 6, "value": 95}]`.

---

### Example: Use the Z-Score

| Field | Value |
|-------|-------|
| Type | `z` |
| Series | `10`, `12`, `11`, `13`, `12`, `11`, `95` |
| ZThreshold | `2` |

Result:

```json
{
  "type": "z",
  "mean": 23.428571,
  "stddev": 31.574553,
  "zThreshold": 2,
  "outliers": [{ "index": 6, "value": 95, "z": 2.266744 }]
}
```

---

### Example: Use Numbers from the Previous Step

The previous step returns this object:

```json
{ "prices": [10, 12, 11, 13, 12, 11, 95] }
```

1. In **Outlier Detection**, click **Expression** next to **Series**.
2. Under `outputs`, open the previous step, then `success`, and choose `prices`.

Result: `outliers` is `[{"index": 6, "value": 95}]`.

To make this list from a list of objects, add a **Function** node before, with a code such as `return { prices: input.map((row) => row.price) };`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a wrong measure
```

Start the workflow, then click the **Manual Trigger**. The result appears in the **Log** node, with the outlier `95`.

### Common Patterns

- **Alert on a strange value:** read the values → Outlier Detection → If-Else → send a message
- **Clean a series:** Outlier Detection → Function to remove the outliers → Confidence Intervals

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A clear outlier is not found with `z`

**Cause:** The list is short, and the high value moves the mean.

**Solution:** Use `iqr`, or a lower number in **ZThreshold**, such as `2`.

#### There are too many outliers

**Cause:** The limit is too strict for these numbers.

**Solution:** Use a higher number: `3` in **K**, or `3.5` in **ZThreshold**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `series: Expected an array` | **Series** is empty, or its expression points to something that is not a list | Add the numbers with **Add Item**, or choose a list with **Expression** |
| `series.0: Invalid number` | The first value is a text or is empty. The first value is number 0 | Give numbers, not texts: `40`, not `"40"` |
| `Sample variance requires length >= 2` | The `z` method has only one number | Give at least 2 numbers |
| `k: Number must be greater than or equal to 0` | **K** is negative | Type `0` or more |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Quantiles / Percentiles / IQR](/docs/quantiles) - Get the quartiles of a series
- [Confidence Intervals](/docs/confidence-interval) - Estimate a mean or a proportion
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
