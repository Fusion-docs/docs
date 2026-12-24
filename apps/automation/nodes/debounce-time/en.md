---
node_id: "debounce-time"
title: "Debounce Time"
description: "Waits for a quiet period before passing on the most recent input."
category: "Orchestration"
subcategory: "Timing & Rate Control"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - debounce
  - timing
  - rate-control
  - input
related_nodes:
  - interval
  - wait-until
---

<!-- SECTION: header -->
# Debounce Time

> **Category:** Orchestration | **Subcategory:** Timing & Rate Control | **Type:** Action Node

Waits for a quiet period before passing on the most recent input.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: one message at a time. **Success** sends the last message after the quiet period.

### Use Cases

- Cut down repeated work when inputs arrive in quick succession, such as search terms typed one letter at a time.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| `duration` | `number` | Set for this example | 500 ms | Wait this long after the last input before passing it on. |

The table shows the values used in the test, not the builder defaults.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `any` | Incoming message. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | `any` | Most recent input after the quiet period. |
| `error` | `Error` | The node could not process the event. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Keep the last search term

Expected output for this example:

```json
{
  "key": "search",
  "query": "tea"
}
```

<!-- /SECTION: examples -->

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

- [Interval](/docs/interval) - Send a message at a fixed interval.
- [Wait Until](/docs/wait-until) - Delay an item until a chosen time.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
