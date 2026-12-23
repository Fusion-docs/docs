---
  node_id: "split-items"
  title: "Split Items"
  description: "Sends each item in an array as a separate message."
  category: "data-transformation-etl"
  subcategory: "data-shaping"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - split-items
    - data-shaping
  related_nodes:
    - log
    - filter
---

<!-- SECTION: overview -->
# Split Items

> **Category:** Data Transformation (ETL) | **Type:** Utility Node

Sends each item in an array as a separate message.

### Use Cases

Use it when the next step should run once per item instead of receiving the whole array.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No settings are needed. Connect the **Item** output to the step that should run for each item.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: an array. **Item** sends one message per entry. The node also exposes **Done** and **Error**.
<!-- /SECTION: inputs-outputs -->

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

- [Log](/docs/log)
- [Filter](/docs/filter)
<!-- /SECTION: related -->
