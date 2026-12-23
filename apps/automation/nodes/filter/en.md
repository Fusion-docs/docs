---
  node_id: "filter"
  title: "Filter"
  description: "Keeps only the items that match a condition."
  category: "data-transformation-etl"
  subcategory: "data-shaping"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - filter
    - data-shaping
  related_nodes:
    - log
    - switch
---

<!-- SECTION: overview -->
# Filter

> **Category:** Data Transformation (ETL) | **Type:** Utility Node

Keeps only the items that match a condition.

### Use Cases

Keep records you want to process and leave the rest out of the next step.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Set **Input Source** to **Node Input**. Set the condition to `item.status === "ready";`.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: the sample array from Function. **Success** returns the matching items.
<!-- /SECTION: inputs-outputs -->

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

- [Log](/docs/log)
- [Switch](/docs/switch)
<!-- /SECTION: related -->
