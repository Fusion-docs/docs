---
node_id: "limit"
title: "Limit"
description: "Keep only some items of a list: the first ones, or one page of results."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - limit
  - list
  - array
  - paging
  - offset
related_nodes:
  - split
  - join-text
  - loop
  - function
---

<!-- SECTION: header -->
# Limit

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Keep only some items of a list: the first ones, or one page of results. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and set how many items to keep in **Count**. To skip items at the start, set **Offset**. For example, the list `["a","b","c","d","e"]` with a count of 2 becomes `["a","b"]`.

### Key Features

- **First items:** Keep the number of items you choose
- **Paging:** Skip items to get the second page, the third page, and so on
- **Any kind of item:** Texts, numbers or objects are returned unchanged and in the same order

### Use Cases

- Test a workflow on a few items before you run it on the whole list
- Send only the 5 latest results in a message
- Handle a long list page by page

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Limit** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Limit** node and type `["a","b","c","d","e"]` in **Data**.
3. Type `2` in **Count** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The list `["a","b"]` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list, typed as `["a","b"]`. Leave it empty to use the list from the previous step |
| Count | `count` | `number` | ✅ Yes | — | How many items to keep. 0 or more |
| Offset | `offset` | `number` | ❌ No | `0` | How many items to skip at the start. 0 or more |

### Count and Offset

These results are for the list `["a","b","c","d","e"]`:

| Count | Offset | Result |
|-------|--------|--------|
| `2` | — | `["a","b"]` |
| `2` | `1` | `["b","c"]` |
| `10` | — | `["a","b","c","d","e"]`, because the list has only 5 items |
| `2` | `9` | `[]`, because there is no item left after 9 |

### Get One Page of Results

Set **Count** to the number of items per page. For **Offset**, use `(page − 1) × Count`:

| Page | Count | Offset |
|------|-------|--------|
| 1 | `10` | `0` |
| 2 | `10` | `10` |
| 3 | `10` | `20` |

### Which List Is Used

| Previous step returns | Data | The node uses |
|-----------------------|------|---------------|
| A list | Filled in or empty | The list from the previous step |
| Anything except a list | Filled in | The list in **Data** |
| An object that contains a list | Empty | See [Limit a List Inside an Object](#example-limit-a-list-inside-an-object) |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. If it is a list, the node uses it |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The items that were kept |
| `error` | `Error` | The data is missing or is not a list |

### Output Structure

The result is a list:

```json
["a", "b"]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Keep the First Two Items

```json
{
  "data": "[\"a\",\"b\",\"c\",\"d\",\"e\"]",
  "count": 2
}
```

In the form, type **Data** as `["a","b","c","d","e"]`.

Result: `["a","b"]`

---

### Example: Get the Second Page

The previous step returns `[1,2,3,4,5]`. Leave **Data** empty:

```json
{
  "count": 2,
  "offset": 2
}
```

Result: `[3,4]`

---

### Example: Limit a List Inside an Object

The previous step returns this object, and you want only the first user:

```json
{
  "total": 2,
  "users": [{ "name": "Jane" }, { "name": "Omar" }]
}
```

1. Add a **Function** node before **Limit** with this code:

   ```javascript
   return input.users;
   ```

2. In **Limit**, leave **Data** empty and set **Count** to `1`.

Result: `[{"name":"Jane"}]`

---

### Example: Keep the Last Items

To keep the end of a list, use a **Function** node instead of **Limit**. This code keeps the last 2 items:

```javascript
return input.slice(-2);
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep the first two items of a list
```

Start the workflow, then click the **Manual Trigger**. The shorter list appears in the **Log** node.

### Common Patterns

- **Test on a few items:** any step that returns a list → Limit → Loop
- **Short list in a message:** Limit → Join Text → Discord Webhook Send

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is an empty list

**Cause:** **Count** is `0`, or **Offset** is as large as the list or larger.

**Solution:** Increase **Count**, or lower **Offset**.

#### The node uses the wrong list

**Cause:** The previous step returns a list, and the node uses it before the list in **Data**.

**Solution:** Place the node after a step that does not return a list, or leave **Data** empty and use the incoming list.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data must be an array for limit operation` | **Data** is a simple text or an incorrect list, or it is empty and the previous step did not return a list | Type the list as `["a","b"]`, or place a step that returns a list before this node |
| `Data is required for limit operation` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `Count: Number must be greater than or equal to 0` | **Count** is negative | Use 0 or more |
| `data: Invalid string` | **Data** uses an expression that points to a list | Follow [Limit a List Inside an Object](#example-limit-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Split](/docs/split) - Split a text into a list
- [Join Text](/docs/join-text) - Join a list into one text
- [Loop](/docs/loop) - Go through the items of a list
- [Function](/docs/function) - Take a list out of an object

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
