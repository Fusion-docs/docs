---
node_id: "trim"
title: "Trim"
description: "Remove spaces, tabs and line breaks from the start, the end or both ends of a text."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - trim
  - text
  - spaces
  - whitespace
  - clean
related_nodes:
  - case-convert
  - replace
  - regex-replace
  - function
---

<!-- SECTION: header -->
# Trim

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Remove the spaces around a text: at the start, at the end, or on both sides. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a text and choose which side to clean. It returns the cleaned text. Spaces between words are kept.

### Key Features

- **Three modes:** Clean both ends, only the start, or only the end
- **More than spaces:** Tabs and line breaks around the text are removed too
- **Flexible source:** Type the text, choose it from an earlier step, or use the whole result of the previous step

### Use Cases

- Clean names and emails typed in a form
- Remove line breaks at the end of a text read from a file
- Prepare a text before you compare it or save it to a database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Trim** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Trim** node and type a text with spaces before and after it in **Data**.
3. Leave **Mode** on `both` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The text appears in the **Log** node without the spaces around it.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The text to clean. Leave it empty to use the result of the previous step |
| Mode | `mode` | `string` | ❌ No | `both` | Which side to clean |

### Modes

These results are for the text `···Hello Fusion···`, where each `·` stands for one space:

| Mode | What it removes | Result |
|------|-----------------|--------|
| `both` | Spaces at the start and at the end | `Hello Fusion` |
| `start` | Spaces at the start only | `Hello Fusion···` |
| `end` | Spaces at the end only | `···Hello Fusion` |

### Which Text Is Cleaned

| Previous step returns | Data | The node cleans |
|-----------------------|------|-----------------|
| Anything except a list | Filled in | The text in **Data** |
| A text | Empty | That text |
| An object | Empty | The whole object as JSON text. To clean one field, see [Clean One Field from the Previous Step](#example-clean-one-field-from-the-previous-step) |
| A list | Filled in or empty | The whole list as JSON text. To clean each item, see [Clean Every Text in a List](#example-clean-every-text-in-a-list) |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the text to clean when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The cleaned text |
| `error` | `Error` | There is no text to clean |

### Output Structure

The result is a text, not an object:

```json
"Hello Fusion"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Clean Both Ends

```json
{
  "data": "   Hello Fusion   ",
  "mode": "both"
}
```

Result: `"Hello Fusion"`

---

### Example: Clean One Field from the Previous Step

The previous step returns this object, and you want to clean only `email`:

```json
{
  "id": 7,
  "email": "  jane@example.com  "
}
```

1. In **Trim**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `email`.
3. Leave **Mode** on `both`.

Result: `"jane@example.com"`

---

### Example: Clean Every Text in a List

To clean each item of a list such as `[" red ", " green "]`, use a **Function** node instead of **Trim**:

```javascript
return input.map((text) => text.trim());
```

Result: `["red", "green"]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Remove spaces around a text
```

Start the workflow, then click the **Manual Trigger**. The cleaned text appears in the **Log** node.

### Common Patterns

- **Clean an email:** Trim → Case Convert (`lower`)
- **Create a URL from a title:** Trim → Case Convert (`kebab`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result looks like `{"tick":1,"timestamp":…}`

**Cause:** **Data** is empty, so the node used the result of the **Manual Trigger**.

**Solution:** Type a text in **Data**, or place a step that returns a text before this node.

#### There are still too many spaces between the words

**Cause:** The node only cleans the start and the end of the text.

**Solution:** Use a **Regex Replace** node with the pattern `\s+` and a single space as the replacement.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for trim operation` | **Data** is empty and the previous step returned nothing | Type a text in **Data**, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Case Convert](/docs/case-convert) - Change a text to lowercase, uppercase, snake_case and more
- [Replace](/docs/replace) - Replace one text with another
- [Regex Replace](/docs/regex-replace) - Replace text that matches a pattern
- [Function](/docs/function) - Change a text or a list with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
