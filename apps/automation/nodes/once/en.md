---
  node_id: "once"
  title: "Once"
  description: "Starts one run of the connected workflow when you start it."
  category: "orchestration"
  subcategory: "flow-control"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - once
    - flow-control
  related_nodes:
    - log
    - schedule-trigger
---

<!-- SECTION: overview -->
# Once

> **Category:** Orchestration | **Type:** Trigger Node

Starts one run of the connected workflow when you start it.

### Use Cases

Use it to try a small workflow without waiting for a schedule or sending a request.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No settings are needed. Connect the **Success** output to the first step.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

No input port. The sample run emits one event with no payload; Log displays `null`.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Start a one-run workflow
```

1. Add Once and Log. Connect Once’s **Success** output to Log.
2. Start the workflow once.
3. One event should reach Log. `null` is expected here because the trigger does not send sample data.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If you need to pass a specific value to another node, add a Function after Once to create it. Do not treat `null` alone as a run failure.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Log](/docs/log)
- [Schedule Trigger](/docs/schedule-trigger)
<!-- /SECTION: related -->
