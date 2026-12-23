---
  node_id: "switch"
  title: "Switch"
  description: "Sends an input to a branch based on a condition."
  category: "orchestration"
  subcategory: "flow-control"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - switch
    - flow-control
  related_nodes:
    - filter
    - log
---

<!-- SECTION: overview -->
# Switch

> **Category:** Orchestration | **Type:** Utility Node

Sends an input to a branch based on a condition.

### Use Cases

Route records differently without running the same steps for each record.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Add an output named `express` with the condition `input.route === "express";`. Keep the `default` output for items that do not match.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: the order object from Function. The sample reaches either `express` or `default`.
<!-- /SECTION: inputs-outputs -->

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

- [Filter](/docs/filter)
- [Log](/docs/log)
<!-- /SECTION: related -->
