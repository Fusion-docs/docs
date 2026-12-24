---
node_id: "log"
title: "Log"
description: "Shows the data it receives on the workflow canvas."
category: "Utilities & Misc"
subcategory: "General Utilities"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - log
  - debugging
  - inspect
  - output
related_nodes:
  - manual-trigger
  - function
---

<!-- SECTION: header -->
# Log

> **Category:** Utilities & Misc | **Subcategory:** General Utilities | **Type:** Display Node

Shows the data it receives on the workflow canvas.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: the data to display. This example shows an object with a short message and an order ID.

### Use Cases

- Check a workflow’s output without adding an external service.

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
| `input` | `any` | Value to display on the workflow canvas. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | Event | The node exposes this output; the example ends at Log. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### See an order in Log

Expected output for this example:

```json
{
  "message": "Order received",
  "orderId": 101
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: See an order in Log
```

1. Connect Once to Function and set Function to `return { message: "Order received", orderId: 101 };`.
2. Connect Function’s **Success** output to Log and start the workflow.
3. Log should display `Order received` and order ID `101`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If Log stays empty, check that the preceding node ran and that its output is connected to Log. Leave space below Log so the displayed result stays readable.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger) - Start a test workflow when you choose.
- [Function](/docs/function) - Produce a sample value to inspect.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
