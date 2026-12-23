---
node_id: "once"
title: "Once"
description: "Starts one run of the connected workflow when you start it."
category: "Orchestration"
subcategory: "Flow Control"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - once
  - trigger
  - test
  - flow-control
related_nodes:
  - manual-trigger
  - schedule-trigger
---

<!-- SECTION: header -->
# Once

> **Category:** Orchestration | **Subcategory:** Flow Control | **Type:** Trigger Node

Starts one run of the connected workflow when you start it.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

No input port. The sample run emits one event with no payload; Log displays `null`.

### Use Cases

- Use it to try a small workflow without waiting for a schedule or sending a request.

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

This trigger has no input port.

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | Event | Fires once when the workflow starts; the demo has no payload. |
| `error` | `Error` | The trigger failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Start a one-run workflow

Expected output for this example:

```json
null
```

<!-- /SECTION: examples -->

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

- [Manual Trigger](/docs/manual-trigger) - Choose when to send a test event.
- [Schedule Trigger](/docs/schedule-trigger) - Run at recurring times.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
