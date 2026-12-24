---
node_id: "switch"
title: "Switch"
description: "Sends an input to a branch based on a condition."
category: "Orchestration"
subcategory: "Flow Control"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - switch
  - branch
  - condition
  - flow-control
related_nodes:
  - if-else
  - filter-array
---

<!-- SECTION: header -->
# Switch

> **Category:** Orchestration | **Subcategory:** Flow Control | **Type:** Utility Node

Sends an input to a branch based on a condition.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: the order object from Function. The sample reaches either `express` or `default`.

### Use Cases

- Route records differently without running the same steps for each record.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| `conditions` | `array` | At least one for this example | `express` | Add an output named `express` and set its condition to `input.route === "express";`. |

Keep the `default` output for input that does not match your condition.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `object` in this example | Order object from Function. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `express` | Input object | Named output in this example for orders matching the condition. |
| `default` | Input object | Output used by the standard order in the example. |
| `error` | `Error` | The node could not evaluate the routing condition. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Route express and standard orders

The express Log shows:

```json
{
  "route": "express",
  "orderId": 101
}
```

Run with `{ "route": "standard", "orderId": 102 }` instead. Only the default Log shows order `102`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Route express and standard orders
```

1. Connect Once to Function. Set Function to `return { route: "express", orderId: 101 };`.
2. Connect Function to Switch. Connect `express` and `default` to separate Log nodes.
3. Start the workflow. Order `101` should appear only in the express Log. Change Function to `return { route: "standard", orderId: 102 };` and run again. Order `102` should appear only in the default Log.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If the wrong branch receives the order, check the route value in Function and the condition on the actual `express` output.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Choose between two outputs based on one condition.
- [Filter Array](/docs/filter-array) - Keep matching items in a list.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
