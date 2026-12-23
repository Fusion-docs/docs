---
node_id: "group-by"
title: "Group By"
description: "Group the items of a list by one field, and compute a count, sum, average, minimum or maximum for each group."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - group
  - aggregate
  - sum
  - average
  - count
related_nodes:
  - sort
  - reduce
  - filter-array
  - to-csv
  - function
---

<!-- SECTION: header -->
# Group By

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Put the items of a list in groups, and compute totals for each group. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and the field to group by, such as `city`. The node returns one line per group, with the totals you ask for.

| Items | Grouped by `city`, sum of `amount` |
|-------|------------------------------------|
| Rabat 40, Fes 10, Rabat 25 | Rabat 65, Fes 10 |

### Key Features

- **Five computations:** Count, sum, average, minimum and maximum
- **Several at once:** Ask for as many totals as you need
- **Fields inside objects:** Use a path such as `customer.country`
- **Finds the list:** Also reads a list inside `data`, `items` or `results`

### Use Cases

- Get the total sales per city
- Count the orders of each customer
- Find the average price per category

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Group By** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Group By** node and type `[{"city": "Rabat", "amount": 40}, {"city": "Rabat", "amount": 25}]` in **Data**.
3. Type `city` in **Key**.
4. In **Aggregations**, click **Add Item**, type `amount` in **Field**, choose `sum` in **Operation** and save.
5. Start the workflow, then click the **Manual Trigger**. The **Log** node shows `[{"city": "Rabat", "amount_sum": 65}]`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to group, written as JSON. Leave it empty to use the result of the previous step |
| Key | `keyExpr` | `string` | ✅ Yes | — | The field to group by, such as `city`, or a path such as `customer.country` |
| Aggregations | `aggregations` | `array` | ✅ Yes | — | The totals to compute for each group |

Each item of **Aggregations** has:

| Field in the form | Name | Type | Required | Description |
|-------------------|------|------|----------|-------------|
| Field | `field` | `string` | ✅ Yes | The field to compute on, such as `amount` |
| Operation | `operation` | `string` | ✅ Yes | `count`, `sum`, `avg`, `min` or `max` |

### Operations

| Operation | Gives | Name in the result, for `amount` |
|-----------|-------|----------------------------------|
| `count` | The number of items in the group | `amount_count` |
| `sum` | The total | `amount_sum` |
| `avg` | The average | `amount_avg` |
| `min` | The lowest value | `amount_min` |
| `max` | The highest value | `amount_max` |

- `count` counts every item of the group, with any field in **Field**.
- The other operations use numbers only. A number written as text, such as `"40"`, is not counted. See [Sum Numbers Written as Text](#example-sum-numbers-written-as-text).
- When a group has no number, `sum` and `avg` give `0`, and `min` and `max` give `null`.

### Which List Is Grouped

| Previous step returns | Data | The node groups |
|-----------------------|------|-----------------|
| A list | Filled in or empty | The list from the previous step |
| Anything else | Filled in | The list in **Data** |
| A JSON text that holds a list | Empty | The list written in that text |
| An object with a list in `data`, `items` or `results` | Empty | That list |

Items that do not have the **Key** field go together in one group without a name.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. When it holds a list, it is also the list to group |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | One object per group |
| `error` | `Error` | There is no data, the data is not a list, or a field is missing |

### Output Structure

The result has one object per group, in the order the groups appear in the list:

```json
[
  { "city": "Rabat", "amount_sum": 65 },
  { "city": "Fes", "amount_sum": 10 }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Sales per City

The previous step returns this list:

```json
[
  { "city": "Rabat", "amount": 40 },
  { "city": "Fes", "amount": 10 },
  { "city": "Rabat", "amount": 25 }
]
```

1. Leave **Data** empty and type `city` in **Key**.
2. Add three items in **Aggregations**:

| Field | Operation |
|-------|-----------|
| `amount` | `sum` |
| `amount` | `avg` |
| `amount` | `count` |

Result:

```json
[
  { "city": "Rabat", "amount_sum": 65, "amount_avg": 32.5, "amount_count": 2 },
  { "city": "Fes", "amount_sum": 10, "amount_avg": 10, "amount_count": 1 }
]
```

---

### Example: Group by a Field Inside Another Object

| Field | Value |
|-------|-------|
| Data | `[{"customer": {"country": "MA"}, "amount": 40}, {"customer": {"country": "FR"}, "amount": 10}]` |
| Key | `customer.country` |
| Aggregations | `amount`, `sum` |

Result: `[{"customer.country": "MA", "amount_sum": 40}, {"customer.country": "FR", "amount_sum": 10}]`

---

### Example: Count Repeated Texts

| Field | Value |
|-------|-------|
| Data | `["red", "green", "red"]` |
| Key | `color` |
| Aggregations | `color`, `count` |

Result: `[{"color": "red", "color_count": 2}, {"color": "green", "color_count": 1}]`

These items have no fields, so the items themselves are grouped. The word in **Key** is only the name used in the result.

---

### Example: Use a List Inside an Object

The previous step returns this object, and the list is in `orders`:

```json
{ "status": 200, "orders": [{ "city": "Rabat", "amount": 40 }, { "city": "Rabat", "amount": 25 }] }
```

1. Add a **Function** node before **Group By** with this code:

```javascript
return input.orders;
```

2. In **Group By**, leave **Data** empty, type `city` in **Key** and add `amount` with `sum` in **Aggregations**.

Result:

```json
[{ "city": "Rabat", "amount_sum": 65 }]
```

---

### Example: Sum Numbers Written as Text

The previous step returns `[{"city": "Rabat", "amount": "40"}, {"city": "Rabat", "amount": "25"}]`.

1. Add a **Function** node before **Group By** to turn the texts into numbers:

```javascript
return input.map((item) => ({ ...item, amount: Number(item.amount) }));
```

2. In **Group By**, leave **Data** empty, type `city` in **Key** and add `amount` with `sum` in **Aggregations**.

Result: `[{"city": "Rabat", "amount_sum": 65}]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Total sales per city
```

Start the workflow, then click the **Manual Trigger**. The totals of each city appear in the **Log** node.

### Common Patterns

- **Best cities first:** Group By → Sort with `desc`
- **Report file:** Group By → To CSV
- **Totals of some items:** Filter Array → Group By

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The sum is `0`

**Cause:** The numbers are written as text, or the name in **Field** is not a field of the items.

**Solution:** Check the spelling of **Field**. For numbers written as text, follow [Sum Numbers Written as Text](#example-sum-numbers-written-as-text).

#### There is only one group, without a name

**Cause:** The name in **Key** is not a field of the items.

**Solution:** Check the spelling and the capital letters. For a field inside another object, type the full path.

#### `Rabat` and `rabat` are two groups

**Cause:** The values must be exactly the same to be in the same group.

**Solution:** Write them in the same way before, with a **Function** node.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data must be an array for group by operation` | The data is not a list, or the text in **Data** is not valid JSON | Write the list between `[` and `]`, with double quotes around the texts. For a list inside an object, see [Use a List Inside an Object](#example-use-a-list-inside-an-object) |
| `Data is required for group by operation` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `keyExpr: String is required` | **Key** is empty | Type the name of the field |
| `aggregations: Expected an array` | **Aggregations** has no item | Click **Add Item** and fill in **Field** and **Operation** |
| `aggregations.0.operation: Invalid enum value` | No **Operation** is chosen in the first item. The first item is number 0 | Choose an operation |
| `data: Invalid string` | An expression in **Data** points to a list | Leave **Data** empty and follow [Use a List Inside an Object](#example-use-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Sort](/docs/sort) - Put the groups in order
- [Reduce](/docs/reduce) - Turn a whole list into one value
- [Filter Array](/docs/filter-array) - Keep only some items before grouping
- [To CSV](/docs/to-csv) - Save the result as a table
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
