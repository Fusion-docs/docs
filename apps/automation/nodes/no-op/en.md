---
node_id: "no-op"
title: "No Operation"
description: "Ends a branch when an item arrives."
category: "orchestration"
subcategory: "Workflow Control"
version: "1.0.0"
language: "en"
last_updated: "2026-11-09"
author: "Fusion Team"
tags:
  - no-op
  - flow control
  - placeholder
related_nodes:
  - stop-workflow
  - if-else
  - merge
---

<!-- SECTION: overview -->
# No Operation

> **Category:** Orchestration &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** End Node

Each item that reaches No Operation ends here. Other branches continue running.

### Use Cases

- **End a branch on purpose:** an If/Else's `false` side that should do nothing, labelled "Ignore drafts".
- **A placeholder:** hold a spot in a workflow you are still building.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

The node has no settings.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any item. |

### Outputs

None.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Common Patterns

- **Ignore a case:** If/Else → (false) No Operation "Ignore drafts"

### Example: Skip articles that are not ready

Once triggers the example, and Function creates a sample article. If/Else checks the article’s `status`. With the default `not ready` status, the item reaches No Operation and the branch ends without output. Change the sample status to `ready` and run again to send the item to Log instead.

```fusion-workflow
src: example.workflow.json
title: Skip articles that are not ready
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Nothing can go wrong in this node: it does nothing.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Stop Workflow](/docs/stop-workflow) – Stop the workflow instead
- [If/Else](/docs/if-else) – Split items into branches

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-11-09 | Initial release |

<!-- /SECTION: changelog -->
