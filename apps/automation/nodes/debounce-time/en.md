---
  node_id: "debounce-time"
  title: "Debounce Time"
  description: "Waits for a quiet period before passing on the most recent input."
  category: "orchestration"
  subcategory: "timing-rate-control"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - debounce-time
    - timing-rate-control
  related_nodes:
    - once
    - log
---

<!-- SECTION: overview -->
# Debounce Time

> **Category:** Orchestration | **Type:** Action Node

Waits for a quiet period before passing on the most recent input.

### Use Cases

Cut down repeated work when inputs arrive in quick succession, such as search terms typed one letter at a time.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Set **Duration** to `500` milliseconds. This is the wait used in the example, not a required value.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: one message at a time. **Success** sends the last message after the quiet period.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep the last search term
```

1. Start with Once. In Function, return `[{ key: "search", query: "t" }, { key: "search", query: "tea" }]`.
2. Connect Function to Split Items. Connect its **Item** output to Debounce Time, and send **Success** to Log.
3. Start the workflow. Log should show the object with `query: "tea"`, not the earlier `"t"`.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If both terms pass through, make sure they reach Debounce Time less than 500 milliseconds apart. If nothing arrives, check that Split Items is wired from **Item**, not **Done**.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Once](/docs/once)
- [Log](/docs/log)
<!-- /SECTION: related -->
