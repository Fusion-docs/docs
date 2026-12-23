---
node_id: "sort"
title: "Sort"
description: "Sort a list by one field, from low to high or from high to low."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - sort
  - order
  - list
  - ascending
  - descending
related_nodes:
  - filter-array
  - limit
  - group-by
  - function
---

<!-- SECTION: header -->
# Sort

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Put the items of a list in order. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and the name of a field, such as `price`. The node returns the same items in the new order. The items themselves do not change.

| Before | After |
|--------|-------|
| Desk 120, Lamp 40, Chair 75 | Lamp 40, Chair 75, Desk 120 |

### Key Features

- **Two directions:** From low to high, or from high to low
- **Fields inside objects:** Sort by a path such as `brand.name`
- **Numbers, texts and dates:** Each one is compared in its own way
- **Missing values last:** Items without the field go to the end, in both directions

### Use Cases

- Show the most expensive products first
- Put orders from the newest to the oldest
- Prepare a top 10, together with **Limit**

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Sort** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Sort** node and type `[{"name": "Desk", "price": 120}, {"name": "Lamp", "price": 40}]` in **Data**.
3. Type `price` in **Key** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows Lamp first, then Desk.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to sort, written as JSON. Leave it empty to use the result of the previous step |
| Key | `keyExpr` | `string` | ✅ Yes | — | The field to sort by, such as `price`, or a path such as `brand.name` |
| Direction | `direction` | `string` | ❌ No | `asc` | `asc` or `desc` |

### Directions

| Direction | Numbers | Texts | Dates |
|-----------|---------|-------|-------|
| `asc` | From low to high | From A to Z | From the oldest to the newest |
| `desc` | From high to low | From Z to A | From the newest to the oldest |

### How Values Are Compared

| Values | Order in `asc` | Good to know |
|--------|----------------|--------------|
| Numbers | `2`, `9`, `10` | — |
| Texts | `Chair`, `Lamp`, `desk` | Capital letters come before small letters. See [Ignore Capital Letters](#example-ignore-capital-letters) |
| Numbers written as text | `"10"`, `"2"`, `"9"` | They are compared letter by letter. See [Sort Numbers Written as Text](#example-sort-numbers-written-as-text) |
| Dates such as `2026-12-23` | `2025-01-01`, `2026-12-23` | Write the year first, so the order is right |
| No value | Always at the end | Also in `desc` |

Items with the same value keep their order.

### Which List Is Sorted

| Previous step returns | Data | The node sorts |
|-----------------------|------|-----------------|
| A list | Filled in or empty | The list from the previous step |
| Anything else | Filled in | The list in **Data** |
| A JSON text that holds a list | Empty | The list written in that text |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. When it is a list, it is also the list to sort |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The same items, in the new order |
| `error` | `Error` | There is no data, or the data is not a list |

### Output Structure

The result is a list with the same items:

```json
[
  { "name": "Lamp", "price": 40 },
  { "name": "Desk", "price": 120 }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Most Expensive First

The previous step returns this list:

```json
[
  { "name": "Lamp", "price": 40 },
  { "name": "Desk", "price": 120 },
  { "name": "Pen" }
]
```

| Field | Value |
|-------|-------|
| Data | Empty |
| Key | `price` |
| Direction | `desc` |

Result:

```json
[
  { "name": "Desk", "price": 120 },
  { "name": "Lamp", "price": 40 },
  { "name": "Pen" }
]
```

The pen has no price, so it is last.

---

### Example: Sort by a Field Inside Another Object

| Field | Value |
|-------|-------|
| Data | `[{"id": 1, "brand": {"name": "Zed"}}, {"id": 2, "brand": {"name": "Aro"}}]` |
| Key | `brand.name` |
| Direction | `asc` |

Result: `[{"id": 2, "brand": {"name": "Aro"}}, {"id": 1, "brand": {"name": "Zed"}}]`

---

### Example: Sort a List of Numbers or Texts

| Field | Value |
|-------|-------|
| Data | `[3, 1, 2]` |
| Key | `value` |
| Direction | `asc` |

Result: `[1, 2, 3]`

These items have no fields, so the items themselves are compared. **Key** must still be filled in, with any word.

---

### Example: Use a List Inside an Object

The previous step returns this object, and the list is in `products`:

```json
{ "status": 200, "products": [{ "price": 120 }, { "price": 40 }] }
```

1. Add a **Function** node before **Sort** with this code:

```javascript
return input.products;
```

2. In **Sort**, leave **Data** empty, type `price` in **Key** and choose `asc` in **Direction**.

Result:

```json
[{ "price": 40 }, { "price": 120 }]
```

---

### Example: Ignore Capital Letters

The previous step returns `[{"name": "Lamp"}, {"name": "desk"}, {"name": "Chair"}]`.

1. Add a **Function** node before **Sort** to write each name in small letters in a new field:

```javascript
return input.map((item) => ({ ...item, sortName: item.name.toLowerCase() }));
```

2. In **Sort**, leave **Data** empty and type `sortName` in **Key**.

The order is now Chair, desk, Lamp.

---

### Example: Sort Numbers Written as Text

The previous step returns `[{"price": "10"}, {"price": "9"}, {"price": "2"}]`.

1. Add a **Function** node before **Sort** to turn the texts into numbers:

```javascript
return input.map((item) => ({ ...item, price: Number(item.price) }));
```

2. In **Sort**, leave **Data** empty and type `price` in **Key**.

Result: `[{"price": 2}, {"price": 9}, {"price": 10}]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Sort products by price
```

Start the workflow, then click the **Manual Trigger**. The products appear in the **Log** node, from the cheapest to the most expensive.

### Common Patterns

- **Top 10:** Sort with `desc` → Limit
- **Totals from high to low:** Group By → Sort
- **Latest orders:** HTTP Request → Function → Sort with `desc`

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The order does not change

**Cause:** The name in **Key** is not a field of the items.

**Solution:** Check the spelling and the capital letters. For a field inside another object, type the full path, such as `brand.name`.

#### `10` comes before `9`

**Cause:** The numbers are written as text.

**Solution:** Follow [Sort Numbers Written as Text](#example-sort-numbers-written-as-text).

#### Names in small letters are at the end

**Cause:** Capital letters come before small letters.

**Solution:** Follow [Ignore Capital Letters](#example-ignore-capital-letters).

#### The list in **Data** is not used

**Cause:** The previous step returns a list, and that list is used first.

**Solution:** Connect the node to a step that does not return a list, or leave **Data** empty.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data must be an array for sorting` | The data is not a list, or the text in **Data** is not valid JSON | Write the list between `[` and `]`, with double quotes around the texts. For a list inside an object, see [Use a List Inside an Object](#example-use-a-list-inside-an-object) |
| `Data is required for sorting` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `keyExpr: String is required` | **Key** is empty | Type the name of the field |
| `data: Invalid string` | An expression in **Data** points to a list | Leave **Data** empty and follow [Use a List Inside an Object](#example-use-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Filter Array](/docs/filter-array) - Keep only some items of a list
- [Limit](/docs/limit) - Keep only the first items of a list
- [Group By](/docs/group-by) - Make one total per group
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
