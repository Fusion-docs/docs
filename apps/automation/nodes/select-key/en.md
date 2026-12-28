---
node_id: "select-key"
title: "Select Key"
description: "Read one value from an object or array using a path such as user.email or items.0.name."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - select-key
  - data-shaping
  - object
  - path
  - extract
related_nodes:
  - select-fields
  - set-field
  - map-keys
  - if-else
---

<!-- SECTION: header -->
# Select Key

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Read one value from the incoming data and pass only that value on. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**Select Key** takes an object or array, follows the `path` you give it, and outputs what it finds there. The output is the value itself, not an object that contains it.

### Key Features

- Reads nested values with dots, e.g. `customer.email`
- Reads array items by position, e.g. `items.0.name`
- Returns text, numbers, booleans or objects as they are

### Use Cases

- Take one field from an API response
- Pass a single value to a node that does not need the whole object
- Take the first item of a list

> To keep several fields, use [Select Fields](/docs/select-fields).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `path` | `string` | ✅ Yes | — | Path of the value to read, e.g. `user.email` or `items.0.name` |

### Path Syntax

| To read | Write | Don't write |
|---------|-------|-------------|
| A nested field | `user.email` | `$.user.email` |
| An item of a list | `items.0.name` | `items[0].name` |
| An item when the input itself is a list | `1.name` | `[1].name` |

Positions start at `0`, so `items.0` is the first item.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` or `array` | The data to read from |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The value found at `path`, or `null` if there is none |
| `error` | `Error` | The node could not run |

> ⚠️ A path that does not exist is **not an error**. The node outputs `null` on `success`, exactly as it does when the value is really `null`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

All the examples use this input:

```json
{
  "user": {
    "name": "Sara",
    "email": "sara@example.com",
    "age": 0,
    "active": false
  },
  "items": [
    { "name": "Pen", "price": 2 },
    { "name": "Book", "price": 12 }
  ]
}
```

| `path` | Output |
|--------|--------|
| `user.email` | `"sara@example.com"` |
| `items.0.name` | `"Pen"` |
| `user.age` | `0` |
| `user.active` | `false` |
| `user` | `{ "name": "Sara", "email": "sara@example.com", "age": 0, "active": false }` |
| `user.phone` | `null` (no such field) |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get one value from an object
```

The **Sample order** node creates a small order, and **Select Key** reads `customer.email` from it.

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows `sara@example.com`.
3. To read another value, stop the workflow, change `path` to `items.0.name`, save, and run it again. The result is `Notebook`.

### Common Patterns

- **Use one field of an API response:** HTTP Request → Select Key → next node
- **Handle a missing value:** Select Key → If-Else (value is not `null`) → next node

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The output is `null`

**Cause:** Nothing was found at `path`. The usual reasons are:

- The path uses brackets or `$`. Write `items.0.name`, not `items[0].name` or `$.items.0.name`.
- The field name is misspelled.
- The input is a list, and the path does not start with a position. Write `0.name`, not `name`.
- The input is **JSON text**, not an object. The node does not parse text.

**Solution:** Check the output of the previous node and correct the path. If it is JSON text, parse it first, for example with `return JSON.parse(input);` in a [Function](/docs/function) node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Select Fields](/docs/select-fields) - Keep several fields instead of one
- [Set Field](/docs/set-field) - Write a value at a path
- [Map Keys](/docs/map-keys) - Rename the keys of an object
- [If-Else](/docs/if-else) - Continue only when a value was found

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
