---
node_id: "filter"
title: "Filter"
description: "Keeps only the items that match a condition."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - filter
  - condition
  - data-shaping
  - list
related_nodes:
  - filter-array
  - sort
---

<!-- SECTION: header -->
# Filter

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Utility Node

Keeps only the items that match a condition.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: the sample array from Function. **Success** returns the matching items.

### Use Cases

- Keep records you want to process and leave the rest out of the next step.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| `inputSource` | `string` | Set for this example | `Node Input` | Read the list from the preceding node. |
| `condition` | `string` | Yes for filtering | `item.status === "ready";` | Keep an item only if the condition returns true. |

The table shows the values used in the test, not the builder defaults.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `array` in this example | List of records to test. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | `array` in this example | Items that match the condition. |
| `error` | `Error` | The node could not evaluate the filter. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Keep only ready articles

Expected output for this example:

```json
[
  {
    "title": "Ready article",
    "status": "ready"
  }
]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep only ready articles
```

1. Start with Once and set Function to return `[{ title: "Ready article", status: "ready" }, { title: "Draft article", status: "draft" }]`.
2. Wire Function to Filter and Filter’s **Success** output to Log.
3. Start the workflow. Log should show the ready article only.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If the result is empty, compare the item’s actual field name and value with the condition. `"Ready"` is not the same as `"ready"`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Filter Array](/docs/filter-array) - Filter an array with a condition.
- [Sort](/docs/sort) - Put the remaining items in order.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
