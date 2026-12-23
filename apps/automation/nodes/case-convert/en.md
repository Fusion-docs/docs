---
node_id: "case-convert"
title: "Case Convert"
description: "Convert a text to lowercase, uppercase, camelCase, PascalCase, kebab-case or snake_case."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - case-convert
  - text
  - lowercase
  - uppercase
  - camelcase
  - snake-case
related_nodes:
  - replace
  - regex-replace
  - map-keys
  - function
---

<!-- SECTION: header -->
# Case Convert

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Change the case of a text: lowercase, uppercase, camelCase, PascalCase, kebab-case or snake_case. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a text and choose a **Mode**. It returns the converted text. For example, `Hello Fusion World` becomes `hello_fusion_world` in `snake` mode.

### Key Features

- **Six modes:** `lower`, `upper`, `camel`, `pascal`, `kebab` and `snake`
- **Flexible source:** Type the text, choose it from an earlier step, or use the whole result of the previous step
- **Plain text output:** Ready to use in the next step

### Use Cases

- Turn a title into a file name or a URL, such as `my-first-article`
- Create variable or column names from labels
- Put emails or codes in the same case before you compare them

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Case Convert** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Case Convert** node and type `Hello Fusion World` in **Data**.
3. Choose `snake` in **Mode** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. `hello_fusion_world` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The text to convert. Leave it empty to use the result of the previous step |
| Mode | `mode` | `string` | ✅ Yes | — | The case to convert to |

### Modes

These results are for the text `Hello Fusion World`:

| Mode | Result | Often used for |
|------|--------|----------------|
| `lower` | `hello fusion world` | Emails, comparisons |
| `upper` | `HELLO FUSION WORLD` | Codes, headings |
| `camel` | `helloFusionWorld` | JavaScript variables, JSON fields |
| `pascal` | `HelloFusionWorld` | Class names |
| `kebab` | `hello-fusion-world` | URLs, file names |
| `snake` | `hello_fusion_world` | Database columns, Python variables |

### Which Text Is Converted

| Previous step returns | Data | The node converts |
|-----------------------|------|-------------------|
| Anything except a list | Filled in | The text in **Data** |
| A text | Empty | That text |
| An object | Empty | The whole object as JSON text, including its field names |
| A list | Filled in or empty | The whole list as JSON text |

### Tips

- **Separate words with spaces** for `camel` and `pascal`. To convert `hello_fusion_world`, first change `_` to a space with a **Replace** node.
- **`kebab` and `snake`** also accept words written as `helloFusionWorld`.
- **Punctuation and accents** are kept. Remove punctuation first if you are creating a URL or a file name.
- **Spaces at the start or end** become `-` or `_` in `kebab` and `snake`. Remove them first with a **Trim** node.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the text to convert when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The converted text |
| `error` | `Error` | There is no text to convert |

### Output Structure

The result is a text, not an object:

```json
"hello_fusion_world"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Create a URL from a Title

```json
{
  "data": "My First Article",
  "mode": "kebab"
}
```

Result: `my-first-article`

---

### Example: Create a Column Name from a Field Name

```json
{
  "data": "customerFirstName",
  "mode": "snake"
}
```

Result: `customer_first_name`

---

### Example: Convert One Field from the Previous Step

The previous step returns this object, and you want to convert only `email`:

```json
{
  "id": 7,
  "email": "Jane.Doe@Example.com"
}
```

1. In **Case Convert**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `email`.
3. Choose `lower` in **Mode**.

Result: `jane.doe@example.com`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Convert a text to snake_case
```

Start the workflow, then click the **Manual Trigger**. The converted text appears in the **Log** node.

### Common Patterns

- **Clean URL:** Trim → Regex Replace (remove punctuation) → Case Convert (`kebab`)
- **From snake_case to camelCase:** Replace (`_` to a space) → Case Convert (`camel`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result looks like `{"TICK":1,"TIMESTAMP":…}`

**Cause:** **Data** is empty, so the node converted the result of the **Manual Trigger**.

**Solution:** Type a text in **Data**, or place a step that returns a text before this node.

#### The field names of my object changed too

**Cause:** The node received a whole object and converted it as one text.

**Solution:** Use **Expression** to choose only the field you need, as shown in [Convert One Field from the Previous Step](#example-convert-one-field-from-the-previous-step).

#### `_` or `-` is still there in `camel` or `pascal`

**Cause:** These modes expect words separated by spaces.

**Solution:** Change `_` or `-` to a space with a **Replace** node first.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for case conversion` | **Data** is empty and the previous step returned nothing | Type a text in **Data**, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Replace](/docs/replace) - Replace one text with another
- [Regex Replace](/docs/regex-replace) - Replace text that matches a pattern
- [Map Keys](/docs/map-keys) - Rename the fields of an object
- [Function](/docs/function) - Change a text with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
