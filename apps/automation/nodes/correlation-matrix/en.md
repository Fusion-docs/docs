---
node_id: "correlation-matrix"
title: "Covariance / Correlation Matrix"
description: "Measure how several variables move together, two by two."
category: "Mathematical & Statistical Analysis"
subcategory: "Statistics & Experiments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - correlation
  - covariance
  - matrix
  - variables
  - statistics
related_nodes:
  - correlation
  - regression
  - outlier-detection
  - function
---

<!-- SECTION: header -->
# Covariance / Correlation Matrix

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** Statistics & Experiments | **Type:** Action Node

Compare several lists of numbers two by two, and see which ones go up and down together. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node one list of numbers per variable, such as the hours of study, the scores and the number of errors of the same students. The node returns two tables: the correlation and the covariance of each pair.

| Correlation | Meaning |
|-------------|---------|
| Close to `1` | The two variables go up together |
| Close to `0` | There is no simple link |
| Close to `-1` | One goes up when the other goes down |

### Key Features

- **Many variables at once:** Every pair is compared
- **Two tables:** Correlation and covariance
- **Names:** Give a name to each variable to read the result easily

### Use Cases

- Find what goes with the sales: price, visits, weather
- Choose the variables of a model
- Find sensors that measure the same thing

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Covariance / Correlation Matrix** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the node. In **Series**, click **Add Item** to add a first list, then **Add Item** inside it for each number: `1`, `2`, `3`, `4`.
3. Add a second list with `2`, `4`, `6`, `8`, and save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `correlation` shows `[[1, 1], [1, 1]]`: the two lists go up together.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Series | `series` | `array` of lists | ✅ Yes | — | One list of numbers per variable, at least 2 lists |
| Names | `names` | `array` of texts | ❌ No | `x1`, `x2`… | One name per variable, in the same order |
| Sample | `sample` | `boolean` | ❌ No | Checked | How the covariance is computed |

### Series

- All the lists must have the same length, with at least 2 numbers.
- The numbers at the same place go together. For example, the third number of each list is about the same student.

### Names

Give one name for each list. When the number of names is different from the number of lists, the names `x1`, `x2`… are used instead.

### Sample

| Sample | Divides by | Use it when |
|--------|------------|-------------|
| Checked | n - 1 | The numbers are a part of all the data. This is the usual case |
| Not checked | n | The numbers are all the data |

This changes the covariance only. The correlation stays the same.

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
| `success` | `object` | The two tables and the names |
| `error` | `Error` | A field is empty, or the lists do not have the same length |

### Output Structure

```json
{
  "names": ["hours", "score", "errors"],
  "sample": true,
  "covariance": [
    [1.666667, 3.333333, -3.666667],
    [3.333333, 6.666667, -7.333333],
    [-3.666667, -7.333333, 8.666667]
  ],
  "correlation": [
    [1, 1, -0.964764],
    [1, 1, -0.964764],
    [-0.964764, -0.964764, 1]
  ],
  "n": 4
}
```

| Field | Description |
|-------|-------------|
| `names` | The names, in the order of the rows and the columns |
| `covariance` | The covariance of each pair. On the diagonal, it is the variance of the variable |
| `correlation` | The correlation of each pair, from `-1` to `1` |
| `n` | How many numbers there are in each list |

To read a pair, take the row of the first variable and the column of the second. The correlation of `hours` and `errors` is in row 1, column 3: `-0.964764`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Study, Scores and Errors

| Field | Value |
|-------|-------|
| Series | `[[1, 2, 3, 4], [2, 4, 6, 8], [8, 6, 5, 1]]` |
| Names | `hours`, `score`, `errors` |
| Sample | Checked |

The result is the one in [Output Structure](#output-structure). More hours go with a higher score (`1`) and with fewer errors (`-0.964764`).

---

### Example: Use a List of Objects from the Previous Step

The previous step returns this list:

```json
[
  { "hours": 1, "score": 2 },
  { "hours": 2, "score": 4 },
  { "hours": 3, "score": 6 },
  { "hours": 4, "score": 8 }
]
```

1. Add a **Function** node before this node, to make one list per variable:

```javascript
return { series: [input.map((row) => row.hours), input.map((row) => row.score)] };
```

2. Click **Expression** next to **Series**. Under `outputs`, open **Function**, then `success`, and choose `series`.

Result: `correlation` is `[[1, 1], [1, 1]]`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compare study hours, scores and errors
```

Start the workflow, then click the **Manual Trigger**. The two tables appear in the **Log** node.

### Common Patterns

- **Study a database:** read the rows → Function → Covariance / Correlation Matrix
- **Remove wrong values first:** Outlier Detection → Function → Covariance / Correlation Matrix

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The correlation is `null`

**Cause:** All the numbers of a list are the same, so it does not move with the others.

**Solution:** Remove this variable, or check its values.

#### The names are `x1`, `x2`

**Cause:** The number of names is different from the number of lists.

**Solution:** Give exactly one name per list.

#### The correlation is high, but there is no real link

**Cause:** Two variables can go up together by chance, or because of a third one.

**Solution:** Do not read a correlation as a cause. Check with other data.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `series: Expected an array` | **Series** is empty, or its expression points to something that is not a list | Add the lists with **Add Item**, or choose them with **Expression** |
| `series: Array must have at least 2 items` | There is only one list | Add a second list |
| `All variables must have same length` | A list has more or fewer numbers than the others | Give each list the same number of values |
| `need >=2 values` | The lists have only one number | Give at least 2 numbers in each list |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Correlation Analyzer](/docs/correlation) - Compare only two variables
- [Regression](/docs/regression) - Predict a variable from another one
- [Outlier Detection](/docs/outlier-detection) - Find the unusual values first
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
