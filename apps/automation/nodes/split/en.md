---
node_id: "split"
title: "Split"
description: "Split a text into a list, using a separator such as a comma or a space."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - split
  - text
  - list
  - array
  - separator
related_nodes:
  - join-text
  - trim
  - loop
  - function
---

<!-- SECTION: header -->
# Split

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Split a text into a list, using a separator such as a comma or a space. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a text and the **Separator** found between its parts. It returns a list with one item for each part. For example, `red,green,blue` with the separator `,` becomes `["red","green","blue"]`.

To do the opposite, use the [Join Text](/docs/join-text) node.

### Key Features

- **Any separator:** A comma, a space, a dash or a whole word
- **Optional limit:** Keep only the first parts
- **Flexible source:** Type the text, choose it from an earlier step, or use the whole result of the previous step

### Use Cases

- Turn a comma-separated list of emails or tags into a list
- Separate a first name from a last name
- Go through the parts of a text one by one with a **Loop** node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Split** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Split** node and type `red,green,blue` in **Data**.
3. Type `,` in **Separator** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The list `["red","green","blue"]` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The text to split. Leave it empty to use the result of the previous step |
| Separator | `separator` | `string` | ✅ Yes | — | The text found between the parts. It does not appear in the result |
| Limit | `limit` | `number` | ❌ No | No limit | How many parts to keep, from the start. The other parts are left out |

### Separators

| Text | Separator | Limit | Result |
|------|-----------|-------|--------|
| `red,green,blue` | `,` | — | `["red","green","blue"]` |
| `red,green,blue` | `,` | `2` | `["red","green"]` |
| `red, green, blue` | `,` followed by a space | — | `["red","green","blue"]` |
| `Hello Fusion World` | A space | — | `["Hello","Fusion","World"]` |
| `Hello` | `,` | — | `["Hello"]` |

> Type the separator exactly as it is in the text, spaces included. If the text has a space after each comma, add that space to the separator.

### Which Text Is Split

| Previous step returns | Data | The node splits |
|-----------------------|------|-----------------|
| Anything except a list | Filled in | The text in **Data** |
| A text | Empty | That text |
| An object | Empty | The whole object as JSON text. To split one field, see [Split One Field from the Previous Step](#example-split-one-field-from-the-previous-step) |
| A list | Filled in or empty | The whole list as JSON text. Place this node after a step that returns a text or an object |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the text to split when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string[]` | The list of parts, always as texts |
| `error` | `Error` | There is no text to split |

### Output Structure

The result is a list:

```json
["red", "green", "blue"]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Split a List of Emails

```json
{
  "data": "jane@example.com;omar@example.com",
  "separator": ";"
}
```

Result: `["jane@example.com","omar@example.com"]`

---

### Example: Split One Field from the Previous Step

The previous step returns this object, and you want to split `tags`:

```json
{
  "id": 7,
  "tags": "new;urgent"
}
```

1. In **Split**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `tags`.
3. Type `;` in **Separator**.

Result: `["new","urgent"]`

---

### Example: Use Only One Part

To keep the last name of `Jane Doe`, split the text on a space, then add a **Function** node after **Split**:

```javascript
return input[1];
```

Items are numbered from 0, so `input[0]` is `Jane` and `input[1]` is `Doe`.

---

### Example: Split a Text into Lines

To split a text on its line breaks, use a **Function** node instead of **Split**:

```javascript
return input.split("\n");
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Split a text into a list of colors
```

Start the workflow, then click the **Manual Trigger**. The list appears in the **Log** node.

### Common Patterns

- **Handle each part:** Split → Loop → any action
- **Change the separator:** Split (`;`) → Join Text (`,`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The parts start with a space

**Cause:** The text has a space after each separator.

**Solution:** Add the space to **Separator**. For `red, green`, type a comma followed by a space.

#### The result has only one item

**Cause:** The separator is not in the text.

**Solution:** Check that **Separator** is exactly the same as in the text, including spaces and capital letters.

#### The result looks like `["{\"tick\":1", …]`

**Cause:** **Data** is empty, so the node used the result of the **Manual Trigger**.

**Solution:** Type a text in **Data**, or place a step that returns a text before this node.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Please fill out this field.` | **Separator** is empty | Type a separator |
| `Data is required for split operation` | **Data** is empty and the previous step returned nothing | Type a text in **Data**, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Join Text](/docs/join-text) - Join a list into one text
- [Trim](/docs/trim) - Remove the spaces around a text
- [Loop](/docs/loop) - Go through the items of a list
- [Function](/docs/function) - Take one item out of a list

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
