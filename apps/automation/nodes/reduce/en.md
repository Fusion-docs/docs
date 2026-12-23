---
node_id: "reduce"
title: "Reduce"
description: "Turn a whole list into one value, such as a total, a maximum or one text."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - reduce
  - total
  - sum
  - list
  - aggregate
related_nodes:
  - group-by
  - filter-array
  - join-text
  - function
---

<!-- SECTION: header -->
# Reduce

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Go through a list and build one value from it, such as a total. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a start value and an expression. The node runs the expression for each item, and keeps the result for the next one. The last result is the output.

For the list `[40, 120, 2]`, the start value `0` and the expression `acc + item`:

| Step | `acc` | `item` | Result |
|------|-------|--------|--------|
| 1 | `0` | `40` | `40` |
| 2 | `40` | `120` | `160` |
| 3 | `160` | `2` | `162` |

### Key Features

- **One value from many:** Totals, counts, maximums, texts, lists or objects
- **Short expressions:** `acc + item.price` is enough for a total
- **Position available:** `index` gives the place of the item, from `0`
- **Safe:** The expression can only read the data. It cannot run other code

### Use Cases

- Compute the total of an order
- Count the paid invoices
- Build a list with only the names

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Reduce** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Reduce** node and type `[40, 120, 2]` in **Data**.
3. Type `0` in **Initial Value** and `acc + item` in **Reducer Expression**, then save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `162`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to read, written as JSON. Leave it empty to use the result of the previous step |
| Initial Value | `initialValue` | `string` | ✅ Yes | — | The value of `acc` for the first item |
| Reducer Expression | `reducerExpr` | `string` | ✅ Yes | — | The expression to run for each item |

### Initial Value

| To build | Type | Read as |
|----------|------|---------|
| A number | `0` | The number 0 |
| A text | `""` | An empty text |
| A list | `[]` | An empty list |
| An object | `{"total": 0}` | An object with `total` |

Anything that is not JSON is read as a text: `Total: ` stays `Total: `.

### Write the Expression

| Word | What it is |
|------|------------|
| `acc` | The result so far |
| `item` | The current item. For objects, write `item.price` |
| `index` | The place of the item: `0` for the first one |

The results below are for this list:

| name | price | qty | paid |
|------|-------|-----|------|
| Lamp | 40 | 2 | true |
| Desk | 120 | 1 | false |
| Pen | 2 | 10 | true |

| You want | Initial Value | Reducer Expression | Result |
|----------|---------------|--------------------|--------|
| A total | `0` | `acc + item.price` | `162` |
| A total with quantities | `0` | `acc + item.price * item.qty` | `220` |
| A count with a rule | `0` | `acc + (item.paid ? 1 : 0)` | `2` |
| The highest value | `0` | `Math.max(acc, item.price)` | `120` |
| A list of names | `[]` | `acc.concat(item.name)` | `["Lamp", "Desk", "Pen"]` |
| Some names only | `[]` | `item.paid ? acc.concat(item.name) : acc` | `["Lamp", "Pen"]` |
| One text | `""` | `acc + (index > 0 ? ', ' : '') + item.name` | `Lamp, Desk, Pen` |

### What You Can Use in an Expression

| Kind | Available |
|------|-----------|
| Calculate | `+`, `-`, `*`, `/`, `%` |
| Compare | `===`, `!==`, `>`, `>=`, `<`, `<=`, `&&`, `\|\|`, `!` |
| Choose | `condition ? value : otherValue` |
| On texts | `includes`, `startsWith`, `endsWith`, `toLowerCase`, `toUpperCase`, `trim`, `slice`, `substring`, `indexOf`, `split`, `replace`, `replaceAll`, `length` |
| On lists | `includes`, `indexOf`, `slice`, `concat`, `join`, `length` |
| Other | `Number()`, `String()`, `Boolean()`, `Math.max()`, `Math.min()`, `Math.round()`, `Math.abs()` |

An expression can have up to 1000 characters. For longer code, use a **Function** node.

### Which List Is Used

| Previous step returns | Data | The node uses |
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
| `input` | `any` | Starts the node. When it is a list, it is also the list to read |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The last value of `acc`: a number, a text, a list or an object. For an empty list, it is the **Initial Value** |
| `error` | `Error` | There is no data, the data is not a list, or the expression is not written correctly |

### Output Structure

The result is the value itself. For a total, it is a number:

```json
162
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Total of an Order

The previous step returns this list:

```json
[
  { "name": "Lamp", "price": 40, "qty": 2 },
  { "name": "Desk", "price": 120, "qty": 1 }
]
```

| Field | Value |
|-------|-------|
| Data | Empty |
| Initial Value | `0` |
| Reducer Expression | `acc + item.price * item.qty` |

Result: `200`

---

### Example: Several Totals at Once

| Field | Value |
|-------|-------|
| Data | `[{"price": 40}, {"price": 120}, {"price": 2}]` |
| Initial Value | `{"count": 0, "total": 0}` |
| Reducer Expression | `{count: acc.count + 1, total: acc.total + item.price}` |

Result: `{"count": 3, "total": 162}`

---

### Example: Use a List Inside an Object

The previous step returns this object, and the list is in `lines`:

```json
{ "orderId": 7, "lines": [{ "price": 40 }, { "price": 120 }] }
```

1. Add a **Function** node before **Reduce** with this code:

```javascript
return input.lines;
```

2. In **Reduce**, leave **Data** empty, type `0` in **Initial Value** and `acc + item.price` in **Reducer Expression**.

Result:

```json
160
```

---

### Example: Add Numbers Written as Text

| Field | Value |
|-------|-------|
| Data | `[{"price": "40"}, {"price": "2"}]` |
| Initial Value | `0` |
| Reducer Expression | `acc + Number(item.price)` |

Result: `42`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Total of an order
```

Start the workflow, then click the **Manual Trigger**. The total appears in the **Log** node.

### Common Patterns

- **Total of some items:** Filter Array → Reduce
- **Total in a message:** Reduce → Function → send the message
- **One total per group:** use **Group By** instead

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The numbers are put side by side, such as `0402`

**Cause:** The numbers of the list are written as text.

**Solution:** Write `Number(item.price)` in the expression, as in [Add Numbers Written as Text](#example-add-numbers-written-as-text).

#### The result is `null`

**Cause:** An item does not have the field, so the total is not a number.

**Solution:** Write `acc + (item.price || 0)` to count a missing price as `0`.

#### The list in **Data** is not used

**Cause:** The previous step returns a list, and that list is used first.

**Solution:** Connect the node to a step that does not return a list, or leave **Data** empty.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Reduce operation failed: Reducer expression evaluation failed: …` | The expression is not correct, or reads a field inside an object that is missing. The end of the message says what is wrong | Check the expression with [Write the Expression](#write-the-expression) |
| `Data must be an array for reduce operation` | The data is not a list, or the text in **Data** is not valid JSON | Write the list between `[` and `]`, with double quotes around the texts. For a list inside an object, see [Use a List Inside an Object](#example-use-a-list-inside-an-object) |
| `Data is required for reduce operation` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `initialValue: String is required` | **Initial Value** is empty | Type `0`, `""`, `[]` or `{}` |
| `reducerExpr: String is required` | **Reducer Expression** is empty | Type an expression |
| `data: Invalid string` | An expression in **Data** points to a list | Leave **Data** empty and follow [Use a List Inside an Object](#example-use-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Group By](/docs/group-by) - Make one total per group
- [Filter Array](/docs/filter-array) - Keep only some items before the total
- [Join Text](/docs/join-text) - Turn a list of texts into one text
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
