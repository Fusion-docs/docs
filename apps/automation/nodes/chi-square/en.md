---
node_id: "chi-square"
title: "Chi-square"
description: "Test if two categories are related, or if counts match what you expected."
category: "Mathematical & Statistical Analysis"
subcategory: "Statistics & Experiments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - chi-square
  - test
  - independence
  - goodness-of-fit
  - statistics
related_nodes:
  - t-test
  - ks-test
  - ab-test
  - function
---

<!-- SECTION: header -->
# Chi-square

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** Statistics & Experiments | **Type:** Action Node

Test if the differences between counts are real or only due to chance. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The chi-square test works on counts: how many people, how many orders. It answers one of two questions:

| Question | Example | Kind |
|----------|---------|------|
| Are two categories related? | Do men and women choose different products? | `independence` |
| Do the counts match what I expected? | Is a die fair? | `gof` (goodness of fit) |

The most important number in the result is the p-value. A small one, below `0.05`, means that the difference is probably real.

### Key Features

- **Two tests:** Independence, and goodness of fit
- **Expected counts or percentages:** Give the one you have
- **Strength of the link:** Cramér's V for the independence test

### Use Cases

- Check if the answers of a survey depend on the city
- Check if the sales are spread as planned
- Compare the results of several versions of a page

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Chi-square** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Chi-square** node and choose `gof` in **Kind**.
3. In **Observed**, click **Add Item** for each number and type `50`, `30` and `20`. Do the same in **Expected** with `40`, `40` and `20`. Then save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `chi2` with `5`, and `pValueApprox` with `0.080016676`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Kind | `kind` | `string` | ✅ Yes | `independence` | The test: `independence` or `gof` |
| Table | `table` | `array` of rows | For `independence` | — | The counts: one row per group, one number per column |
| Observed | `observed` | `array` of numbers | For `gof` | — | The counts you have |
| Expected | `expected` | `array` of numbers | For `gof`, or the next one | — | The counts you expected |
| ExpectedProportions | `expectedProportions` | `array` of numbers | For `gof`, or the previous one | — | The percentages you expected, from `0` to `1`: `0.4` is 40% |

### Fill in the Table

For `independence`, write one row per group. This table has 2 rows and 2 columns:

| | Buys | Does not buy |
|---|------|--------------|
| Version A | 30 | 10 |
| Version B | 20 | 40 |

In **Table**, it is `[[30, 10], [20, 40]]`: click **Add Item** for each row, then **Add Item** inside the row for each number. Do not add the totals. The table needs at least 2 rows and 2 columns, and all the rows must have the same length.

### Expected Values

For `gof`, fill in **Expected** or **ExpectedProportions**. When both are filled in, **Expected** is used. The list must have the same length as **Observed**, and the total must be the same: the same number of items for **Expected**, and `1` for **ExpectedProportions**.

### Read the Result

| `pValueApprox` | Meaning |
|----------------|---------|
| Below `0.05` | The difference is probably real |
| `0.05` or more | The difference can be due to chance |

The p-value is an approximation, close to the exact value when it is small. The test works well when each expected count is at least 5.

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
| `success` | `object` | The result of the test |
| `error` | `Error` | A field is empty, or the lists do not have the right length |

### Output Structure

```json
{
  "test": "chi_square_independence",
  "chi2": 16.666667,
  "df": 1,
  "pValueApprox": 0.000082073,
  "total": 100,
  "cramerV": 0.408248
}
```

| Field | Description |
|-------|-------------|
| `test` | `chi_square_independence` or `chi_square_gof` |
| `chi2` | The distance between the counts and what was expected. `0` means no difference |
| `df` | The degrees of freedom, from the size of the table or the list |
| `pValueApprox` | The p-value |
| `total` | For `independence`: the total of the table |
| `cramerV` | For `independence`: the strength of the link, from `0` (none) to `1` (very strong) |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Compare Two Versions of a Page

30 of the 40 visitors of version A buy, and 20 of the 60 visitors of version B.

| Field | Value |
|-------|-------|
| Kind | `independence` |
| Table | `[[30, 10], [20, 40]]` |

Result: `chi2` is `16.666667`, `pValueApprox` is `0.000082073` and `cramerV` is `0.408248`. The p-value is far below `0.05`: the two versions really give different results.

---

### Example: Compare Sales with the Plan

The plan was 40%, 40% and 20% for three products. The sales are 50, 30 and 20.

| Field | Value |
|-------|-------|
| Kind | `gof` |
| Observed | `50`, `30`, `20` |
| ExpectedProportions | `0.4`, `0.4`, `0.2` |

Result:

```json
{
  "test": "chi_square_gof",
  "chi2": 5,
  "df": 2,
  "pValueApprox": 0.080016676
}
```

The p-value is above `0.05`: the difference can be due to chance.

---

### Example: Use a Table from the Previous Step

The previous step returns this object:

```json
{ "table": [[30, 10], [20, 40]] }
```

1. In **Chi-square**, keep `independence` in **Kind**.
2. Click **Expression** next to **Table**.
3. Under `outputs`, open the previous step, then `success`, and choose `table`.

Result: `chi2` is `16.666667`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compare two versions of a page
```

Start the workflow, then click the **Manual Trigger**. The result of the test appears in the **Log** node.

### Common Patterns

- **Check a survey:** read the answers → Function to count them → Chi-square
- **Alert on a real difference:** Chi-square → If-Else when `pValueApprox` is below `0.05` → send a message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The p-value is high, but the numbers look different

**Cause:** The sample is small, so chance can explain the difference.

**Solution:** Collect more data.

#### The result is strange with percentages in **Observed**

**Cause:** The test needs counts, not percentages.

**Solution:** Type how many, such as `50`, not `0.5`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `table: Expected an array` | **Table** is empty | Add the rows. See [Fill in the Table](#fill-in-the-table) |
| `table: Array must have at least 2 items` | The table has only one row | Add a second row |
| `table must have >=2 columns` | The rows have only one number | Add a second number in each row |
| `all rows of the table must have the same length` | A row has more or fewer numbers than the others | Give each row the same number of values. Type `0` when there is none |
| `Table total must be > 0` | All the counts are `0` | Check the counts |
| `Provide 'expected' or 'expectedProportions'` | The two fields are empty | Fill in one of them |
| `expected length must match observed` | The two lists do not have the same length | Give one expected value for each observed value |
| `expectedProportions length must match observed` | The two lists do not have the same length | Give one percentage for each observed value |
| `expectedProportions.0: Number must be less than or equal to 1` | The percentage is written as `40` instead of `0.4` | Divide the percentages by 100 |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [t-test](/docs/t-test) - Compare the means of two groups
- [KS Test](/docs/ks-test) - Compare two distributions
- [A/B Test Calculator](/docs/ab-test) - Compare two versions
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
