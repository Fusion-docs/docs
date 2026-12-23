---
node_id: "map-keys"
title: "Map Keys"
description: "Copy values from an object, including nested paths, to new key names — keeping only the mapped keys or the whole object."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - map-keys
  - rename
  - mapping
  - transform
  - data-shaping
  - etl
related_nodes:
  - function
  - set-variable
  - merge
  - log
---

<!-- SECTION: header -->
# Map Keys

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Utility Node

Rename fields and flatten nested values without writing code. Each mapping reads a value by path — such as `user.email` — and writes it under a new key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

For every incoming object, the node walks through your mappings in order. For each one it reads the value at `path` and, if it exists, writes it to `newKey` in the result.

- With **`loose` off** (default), the output contains **only** the mapped keys.
- With **`loose` on**, the output is the **whole input** plus the mapped keys. The original keys stay — the value is copied, not moved.

Everything runs locally; no external service is called.

### Key Features

- **Dot paths:** Read nested values, e.g. `customer.address.city`
- **Array indexes:** `items.0.name` reads the first item
- **Literal dotted keys:** A key that really contains a dot (`"a.b"`) is matched first
- **Strict or loose output:** Keep only the mapped fields, or everything
- **Map support:** JavaScript `Map` objects are read too

### Use Cases

- Rename API fields to match a database or CRM schema
- Flatten nested responses before writing to a spreadsheet
- Pick out just the fields the next node needs
- Give the same value several names

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `mappings` | `array` | ✅ Yes | — | List of `{ path, newKey }` pairs |
| `loose` | `boolean` | ❌ No | `false` | Keep the other keys too. Off: return only the mapped keys |

Each mapping has:

| Field | Type | Description |
|-------|------|-------------|
| `path` | `string` | Where to read, e.g. `user.email` or `items.0.id` |
| `newKey` | `string` | The key to write to, at the top level of the output |

### How a Path Is Resolved

1. If the object has a key named exactly `path` (dots included), that value is used.
2. Otherwise `path` is split on `.` and followed level by level.
3. If any level is missing, the mapping is **skipped** — no key is written.

### Rules Worth Knowing

- **`newKey` is literal.** `newKey: "contact.email"` creates a top-level key named `contact.email`; it does not build a nested object.
- **Missing values are skipped**, but `null`, `0`, `""` and `false` are copied — only `undefined` is dropped.
- **Order matters.** If two mappings share a `newKey`, the later one wins.
- **In loose mode, mapped keys win** over input keys with the same name.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | The object to map. Must be a non-null object |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The mapped object |
| `error` | `Error` | Emitted when the input isn't an object |

### Example

Input:

```json
{
  "id": 42,
  "user": { "email": "ana@example.com", "name": "Ana" },
  "items": [{ "sku": "A-1" }]
}
```

Mappings:

```json
[
  { "path": "user.email", "newKey": "email" },
  { "path": "items.0.sku", "newKey": "firstSku" },
  { "path": "user.phone", "newKey": "phone" }
]
```

Output with `loose: false`:

```json
{
  "email": "ana@example.com",
  "firstSku": "A-1"
}
```

`phone` is absent because `user.phone` doesn't exist.

Output with `loose: true`:

```json
{
  "id": 42,
  "user": { "email": "ana@example.com", "name": "Ana" },
  "items": [{ "sku": "A-1" }],
  "email": "ana@example.com",
  "firstSku": "A-1"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Rename API Fields

```json
{
  "mappings": [
    { "path": "first_name", "newKey": "firstName" },
    { "path": "last_name", "newKey": "lastName" }
  ],
  "loose": false
}
```

---

### Example: Add Friendly Names, Keep Everything

```json
{
  "mappings": [
    { "path": "url", "newKey": "imageUrl" }
  ],
  "loose": true
}
```

After **Lorem Picsum**, this keeps the full result and adds `imageUrl`.

---

### Example: Flatten a Nested Response

```json
{
  "mappings": [
    { "path": "data.customer.id", "newKey": "customerId" },
    { "path": "data.customer.address.city", "newKey": "city" },
    { "path": "data.total.amount", "newKey": "total" }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

The sample takes the output of **Lorem Picsum** and maps four of its fields — `url` → `imageUrl`, `image_id` → `id`, `width` → `imageWidth`, `height` → `imageHeight` — before logging them. `loose` is off, so only these four keys are kept.

```fusion-workflow
src: example.workflow.json
title: Rename Lorem Picsum fields with Map Keys
```

### Common Patterns

- **API to database:** HTTP Request → Map Keys → Database insert
- **Flatten for sheets:** API response → Map Keys → Spreadsheet append row
- **Trim payloads:** Large object → Map Keys (strict) → Webhook / LLM prompt

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Input data must be a non-null object.`

**Cause:** The input is a string, number, boolean or `null`.

**Solution:** Map Keys only works on objects. Wrap the value first with a **Function** node, e.g. `({ value: input })`.

#### A key is missing from the output

**Cause:** The path didn't resolve — a typo, wrong letter case, or a missing level.

**Solution:** Log the input and copy the path exactly. Paths are case-sensitive.

#### I expected a nested object but got a key with dots

**Cause:** `newKey` is written as-is, at the top level.

**Solution:** Use flat names, or build nested objects with a **Function** node.

#### The old key is still there

**Cause:** `loose` is on, which copies values and keeps all original keys.

**Solution:** Turn `loose` off and map every key you want to keep.

#### Applying it to an array of records

**Cause:** An array is passed as a single object, so `0.name`-style paths are needed.

**Solution:** Split the array with a **Loop** node and map each record.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Input data must be a non-null object.` | Input isn't an object | Wrap it in an object |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Custom transformations in JavaScript
- [Set Variable](/docs/set-variable) - Store a value for later nodes
- [Merge](/docs/merge) - Combine objects from several branches
- [Log](/docs/log) - Inspect input and output

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
