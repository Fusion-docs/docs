---
node_id: "split-items"
title: "Split Items"
description: "Sends each item in an array as a separate message."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - split
  - array
  - list
  - data-shaping
related_nodes:
  - filter-array
  - flatten
---

<!-- SECTION: header -->
# Split Items

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Utility Node

Sends each item in an array as a separate message.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: an array. **Item** sends one message per entry. The node also exposes **Done** and **Error**.

### Use Cases

- Use it when the next step should run once per item instead of receiving the whole array.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No node settings are needed for this example.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `array` | List of items to send individually. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `item` | One item | Sends one message per item. |
| `done` | Event | Use this output for a step after splitting is complete. |
| `error` | `Error` | Splitting failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Send one message per inventory item

Two separate messages, in order:

```text
{"item":"Tea"}
{"item":"Paint"}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send one message per inventory item
```

1. Connect Once to Function. Set Function to `return [{ item: "Tea" }, { item: "Paint" }];`.
2. Connect Function to Split Items and wire Split Items’ **Item** output to Log.
3. Start the workflow. Log should show two separate messages, one for Tea and one for Paint.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If you get one event instead of one per entry, check that the input is an array and that the next node is connected to **Item**, not **Done**.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Filter Array](/docs/filter-array) - Keep only some items before splitting.
- [Flatten](/docs/flatten) - Flatten nested fields inside an object.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
