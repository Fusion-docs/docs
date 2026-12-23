---
node_id: "join-text"
title: "Join Text"
description: "Join the items of a list into one text, with a separator of your choice between them."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - join-text
  - text
  - list
  - array
  - separator
related_nodes:
  - trim
  - case-convert
  - replace
  - function
---

<!-- SECTION: header -->
# Join Text

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Join the items of a list into one text, with a separator of your choice between them. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and a **Separator**. It returns one text. For example, the list `["red","green","blue"]` with the separator `-` becomes `red-green-blue`.

### Key Features

- **Any separator:** A comma, a dash, a space, a word, or nothing
- **Flexible source:** Use the list from the previous step, or type it in the node
- **Mixed lists:** Texts, numbers and lists inside the list are joined together

### Use Cases

- Show a list of tags or names in a message
- Build a comma-separated list of emails
- Create a code from several parts, such as `2026-MA-0042`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Join Text** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Join Text** node and type `["red","green","blue"]` in **Data**.
3. Type `-` in **Separator** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. `red-green-blue` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to join, typed as `["a","b"]`. Leave it empty to use the list from the previous step |
| Separator | `separator` | `string` | ❌ No | Empty | The text to put between the items |

### Separators

These results are for the list `["red","green","blue"]`:

| Separator | Result |
|-----------|--------|
| `,` | `red,green,blue` |
| `,` followed by a space | `red, green, blue` |
| `-` | `red-green-blue` |
| Empty | `redgreenblue` |

### Which Data Is Joined

| Previous step returns | Data | The node uses |
|-----------------------|------|---------------|
| A list | Filled in or empty | The list from the previous step |
| Anything except a list | Filled in | The list in **Data** |
| Anything except a list | Empty | The result of the previous step, returned as text |

### How to Type a List

- Start with `[` and end with `]`.
- Put each text between double quotes: `["red","green"]`. Numbers need no quotes: `[1,2,3]`.
- Separate the items with commas, with no comma after the last one.

### What Happens to Each Item

| Item | In the result |
|------|---------------|
| Text or number | Added as it is |
| A list inside the list | Its items are joined with the others |
| An object | Added as JSON text |
| `null` | Left out |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. If it is a list, the node joins it |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The joined text |
| `error` | `Error` | There is nothing to join |

### Output Structure

The result is a text, not an object:

```json
"red-green-blue"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Join a List Typed in the Node

```json
{
  "data": "[\"red\",\"green\",\"blue\"]",
  "separator": ", "
}
```

In the form, type **Data** as `["red","green","blue"]`.

Result: `red, green, blue`

---

### Example: Join the List from the Previous Step

The previous step returns `["red", "green"]`. Leave **Data** empty and set only the separator:

```json
{
  "separator": ", "
}
```

Result: `red, green`

---

### Example: Join a List Inside an Object

The previous step returns this object, and you want to join `colors`:

```json
{
  "id": 7,
  "colors": ["red", "green"]
}
```

1. Add a **Function** node before **Join Text** with this code:

   ```javascript
   return input.colors;
   ```

2. In **Join Text**, leave **Data** empty and set **Separator**.

Result with the separator `-`: `red-green`

---

### Example: Join One Field of Every Object

The previous step returns a list of people, and you want only their names:

```json
[
  { "name": "Jane", "age": 30 },
  { "name": "Omar", "age": 25 }
]
```

Use the same steps, with this code in the **Function** node:

```javascript
return input.map((person) => person.name);
```

Result with the separator `-`: `Jane-Omar`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Join a list of colors into one text
```

Start the workflow, then click the **Manual Trigger**. The joined text appears in the **Log** node.

### Common Patterns

- **List in a message:** Function (take the list) → Join Text → Discord Webhook Send
- **Create a file name:** Join Text (separator: a space) → Case Convert (`kebab`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result still has `[`, `]` and quotes

**Cause:** The list in **Data** is not written correctly, so the node treats it as a simple text.

**Solution:** Check it against [How to Type a List](#how-to-type-a-list).

#### The result looks like `{"tick":1,"timestamp":…}`

**Cause:** **Data** is empty, so the node used the result of the **Manual Trigger**.

**Solution:** Type a list in **Data**, or place a step that returns a list before this node.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for join operation` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `data: Invalid string` | **Data** uses an expression that points to a list | Take the list with a **Function** node, as shown in [Join a List Inside an Object](#example-join-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Trim](/docs/trim) - Remove the spaces around a text
- [Case Convert](/docs/case-convert) - Change a text to lowercase, uppercase, kebab-case and more
- [Replace](/docs/replace) - Replace one text with another
- [Function](/docs/function) - Take a list out of an object

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
