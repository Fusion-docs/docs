---
node_id: "split-items"
title: "Split Items"
description: "Sends each item in an array as a separate message."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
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

**Split Items** receives an array. **Item** sends one message per entry, in input order, without flattening nested values. **Done** signals completion, including for an empty array. Non-array input, including null, reaches **Error**.

### Use Cases

- A workflow can process each inventory item separately instead of passing the whole list to the next node.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No node settings, API keys, or external accounts are needed.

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
| `done` | Event | Signals completion, including for an empty array. |
| `error` | `Error` | The input was not an array or splitting failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Send one message per inventory item

Two separate messages, in order:

```text
{"sku":"A1"}
{"sku":"B2"}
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

Set the **Function** code to `return [{ sku: "A1" }, { sku: "B2" }];`. Start the unpublished draft and open Log. Once starts the workflow. Function sends `[{ "sku": "A1" }, { "sku": "B2" }]` to Split Items. The **Item** output sends both inventory records to Log separately, with SKU `A1` first and `B2` second.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

The **Item** output sends one message per list entry. A connection to **Done** receives the completion event instead.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Filter Array](/docs/filter-array) - Keeps only items that match a rule.
- [Flatten](/docs/flatten) - Flattens nested fields in an object.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |

<!-- /SECTION: changelog -->
