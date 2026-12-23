---
  node_id: "log"
  title: "Log"
  description: "Shows the data it receives on the workflow canvas."
  category: "utilities-misc"
  subcategory: "general-utilities"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - log
    - general-utilities
  related_nodes:
    - once
---

<!-- SECTION: overview -->
# Log

> **Category:** Utilities & Misc | **Type:** Display Node

Shows the data it receives on the workflow canvas.

### Use Cases

Check a workflow’s output without adding an external service.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No settings are needed for this example. Wire the result you want to see to Log.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: the data to display. This example shows an object with a short message and an order ID.
<!-- /SECTION: inputs-outputs -->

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

- [Once](/docs/once)
<!-- /SECTION: related -->
