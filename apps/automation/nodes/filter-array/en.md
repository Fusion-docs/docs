---
node_id: "filter-array"
title: "Filter Array"
description: "Keep only the items of a list that match a condition, such as age >= 18."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - filter
  - condition
  - list
  - search
  - select
related_nodes:
  - sort
  - limit
  - deduplicate
  - reduce
  - function
---

<!-- SECTION: header -->
# Filter Array

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Keep the items of a list that match a condition, and leave out the others. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and a condition. The node checks the condition for each item and keeps the items where it is true. The order does not change.

| List | Condition | Result |
|------|-----------|--------|
| `[1, 5, 10]` | `item > 4` | `[5, 10]` |

### Key Features

- **Short conditions:** Write `age >= 18` or `status === 'active'`
- **Several rules together:** Join them with `&&` (and) or `||` (or)
- **Text checks:** Contains, starts with, small or capital letters
- **Safe:** The condition can only read the item. It cannot run other code

### Use Cases

- Keep only the active customers
- Find the orders above an amount
- Leave out the contacts that have no email

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Filter Array** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Filter Array** node and type `[1, 5, 10]` in **Data**.
3. Type `item > 4` in **Condition** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `[5, 10]`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to filter, written as JSON. Leave it empty to use the result of the previous step |
| Condition | `predicateExpr` | `string` | ✅ Yes | — | The rule an item must follow to stay in the list |

### Write a Condition

`item` is the item being checked. When the items are objects, you can also write the name of a field alone: `age` is the same as `item.age`.

The results below are for this list:

| name | city | age | tags | email |
|------|------|-----|------|-------|
| Jane | Rabat | 30 | `["vip"]` | jane@example.com |
| Omar | Fes | 15 | `[]` | — |
| Sara | Rabat | 22 | `["new"]` | sara@example.com |

| You want | Condition | Items kept |
|----------|-----------|------------|
| At least a value | `age >= 18` | Jane, Sara |
| An exact text | `city === 'Rabat'` | Jane, Sara |
| Anything but a text | `city !== 'Rabat'` | Omar |
| Two rules, both true | `age > 25 && city === 'Rabat'` | Jane |
| Two rules, one is enough | `city === 'Fes' \|\| age > 25` | Jane, Omar |
| One of several values | `['Fes', 'Tanger'].includes(city)` | Omar |
| A text that contains another | `name.toLowerCase().includes('sar')` | Sara |
| A text that starts with | `name.startsWith('J')` | Jane |
| A list that contains a value | `tags.includes('vip')` | Jane |
| A field that is filled in | `item.email` | Jane, Sara |
| A field that is missing | `!item.email` | Omar |

Write `item.` before a field that some items do not have, as in the last two rows.

### What You Can Use in a Condition

| Kind | Available |
|------|-----------|
| Compare | `===`, `!==`, `>`, `>=`, `<`, `<=` |
| Join | `&&` (and), `\|\|` (or), `!` (not), parentheses |
| Calculate | `+`, `-`, `*`, `/`, `%` |
| Values | Numbers, texts between quotes, `true`, `false`, `null`, lists between `[` and `]` |
| On texts | `includes`, `startsWith`, `endsWith`, `toLowerCase`, `toUpperCase`, `trim`, `slice`, `substring`, `indexOf`, `split`, `replace`, `replaceAll`, `length` |
| On lists | `includes`, `indexOf`, `slice`, `concat`, `join`, `length` |
| Other | `Number()`, `String()`, `Boolean()`, `Math.round()`, `Math.max()`, `Math.min()`, `Math.abs()` |

A condition can have up to 1000 characters. For longer code, use a **Function** node.

### Which List Is Filtered

| Previous step returns | Data | The node filters |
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
| `input` | `any` | Starts the node. When it is a list, it is also the list to filter |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The items that match. The list is empty when no item matches |
| `error` | `Error` | There is no data, the data is not a list, or the condition is not written correctly |

### Output Structure

The result is a list. The items themselves do not change:

```json
[5, 10]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Keep the Adults

The previous step returns this list:

```json
[
  { "name": "Jane", "age": 30 },
  { "name": "Omar", "age": 15 },
  { "name": "Sara", "age": 22 }
]
```

1. Connect the previous step to **Filter Array**.
2. Leave **Data** empty.
3. Type `age >= 18` in **Condition**.

Result:

```json
[
  { "name": "Jane", "age": 30 },
  { "name": "Sara", "age": 22 }
]
```

---

### Example: Leave Out Contacts Without an Email

| Field | Value |
|-------|-------|
| Data | `[{"name": "Jane", "email": "jane@example.com"}, {"name": "Omar"}]` |
| Condition | `item.email` |

Result: `[{"name": "Jane", "email": "jane@example.com"}]`

---

### Example: Use a List Inside an Object

The previous step returns this object, and the list is in `orders`:

```json
{ "status": 200, "orders": [{ "id": 1, "total": 250 }, { "id": 2, "total": 40 }] }
```

1. Add a **Function** node before **Filter Array** with this code:

```javascript
return input.orders;
```

2. In **Filter Array**, leave **Data** empty and type `total > 100` in **Condition**.

Result:

```json
[{ "id": 1, "total": 250 }]
```

---

### Example: Compare Numbers Written as Text

The items have prices such as `"40"`, between quotes.

| Field | Value |
|-------|-------|
| Data | `[{"price": "40"}, {"price": "120"}]` |
| Condition | `Number(item.price) > 100` |

Result: `[{"price": "120"}]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep the adults of a list
```

Start the workflow, then click the **Manual Trigger**. The items that match appear in the **Log** node.

### Common Patterns

- **First matches only:** Filter Array → Limit
- **Total of some items:** Filter Array → Reduce
- **Clean contacts:** Filter Array → Deduplicate

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is an empty list

**Cause:** No item matches. Often the name of the field is different, or a number is compared with a text: `age === '30'` is false when `age` is the number `30`.

**Solution:** Check the spelling and the capital letters of the field, and write numbers without quotes.

#### An item is missing from the result

**Cause:** The item does not have the field used in the condition.

**Solution:** Write `item.` before the field, for example `!item.email`.

#### The list in **Data** is not used

**Cause:** The previous step returns a list, and that list is used first.

**Solution:** Connect the node to a step that does not return a list, or leave **Data** empty.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Array filtering failed: '=' is not available, use '===' to compare` | The condition has one `=` | Write `===` |
| `Array filtering failed: Unexpected …` | The condition is not complete, or has a word that is not allowed, such as `and` | Check the condition with [Write a Condition](#write-a-condition) |
| `Array filtering failed: …() is not available` | The condition uses a function that is not in the list | See [What You Can Use in a Condition](#what-you-can-use-in-a-condition), or use a **Function** node |
| `Data must be an array for filtering` | The data is not a list, or the text in **Data** is not valid JSON | Write the list between `[` and `]`, with double quotes around the texts. For a list inside an object, see [Use a List Inside an Object](#example-use-a-list-inside-an-object) |
| `Data is required for array filtering` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `predicateExpr: String is required` | **Condition** is empty | Type a condition |
| `data: Invalid string` | An expression in **Data** points to a list | Leave **Data** empty and follow [Use a List Inside an Object](#example-use-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Sort](/docs/sort) - Put the items of a list in order
- [Limit](/docs/limit) - Keep only the first items of a list
- [Deduplicate](/docs/deduplicate) - Remove the duplicates of a list
- [Reduce](/docs/reduce) - Turn a list into one value
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
