---
node_id: "tool-output"
title: "Tool Output"
description: "Send a workflow result back to the caller of a Fusion tool."
category: "utilities"
subcategory: "workflow-control"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: []
related_nodes: []
---

<!-- SECTION: overview -->
# Tool Output

> **Category:** Utilities | **Type:** Action Node

Send a workflow result back to the caller of a Fusion tool.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No separate provider or API credentials are required. Connect the last step that produces the value the caller should receive.
<!-- /SECTION: configuration -->
---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The input is the value to send to the caller, such as an object of selected output fields. Success reports the delivery event in the tool workflow.
<!-- /SECTION: inputs-outputs -->
---

<!-- SECTION: workflow-example -->
## Workflow Example

Build a private tool that receives a text `sku` argument. Connect the result value to Tool Output. Call the tool with `A1` and inspect the delivery event in the tool run.

```fusion-workflow
src: example.workflow.json
title: Send a sample SKU result from a Fusion tool
```
<!-- /SECTION: workflow-example -->
