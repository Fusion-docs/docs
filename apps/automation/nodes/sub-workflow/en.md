---
node_id: "sub-workflow"
title: "Sub-workflow"
description: "Call a saved Fusion tool from another workflow."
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
# Sub-workflow

> **Category:** Utilities | **Type:** Action Node

Call a saved Fusion tool from another workflow.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---|---|
| Tool | Select the saved tool to call. Fusion stores its tool graph ID. |
| Arguments | Supply the input arguments declared by the tool. Map values from the incoming event or enter fixed values. |
| Timeout | Sets the call’s wait limit in milliseconds. |
<!-- /SECTION: configuration -->
---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The input starts the call and provides values for argument expressions. Success returns the call’s result or a running status and result reference when the result is not ready. Error carries configuration or execution failures.
<!-- /SECTION: inputs-outputs -->
---

<!-- SECTION: workflow-example -->
## Workflow Example

Select a private workspace tool that accepts a text argument named `sku`. Set the argument to `A1`. Once calls the tool, and Log displays the call’s response, including a result reference when the tool is still running.

```fusion-workflow
src: example.workflow.json
title: Call a saved tool with a sample SKU
```
<!-- /SECTION: workflow-example -->
