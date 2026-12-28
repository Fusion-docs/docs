---
node_id: "tool-input"
title: "Tool Input"
description: "Start a Fusion tool when it receives a call and pass the caller's arguments to the workflow."
category: "orchestration"
subcategory: "inter-workflow"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags: []
related_nodes: []
---

<!-- SECTION: overview -->
# Tool Input

> **Category:** Orchestration | **Type:** Trigger Node

Use Tool Input at the start of a Fusion tool. A workflow calling the tool, or an AI client connected through MCP, supplies the arguments that the tool needs.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Add one entry under **Arguments** for each value the tool accepts. Tool Input itself does not require an API key. Any later node that calls an external service may require its own credentials.

| Parameter | What it does |
|---|---|
| **Name** | The key the caller uses to supply the value. |
| **Type** | The expected type of the argument. |
| **Description** | Tells the caller what the value represents. |
| **Required** | Marks an argument that the caller must supply. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Tool Input has no upstream canvas input. Its arguments come from the tool call. **Success** passes the argument object to the next node. Connect **Error** if the workflow needs a separate path for input failures.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

### Receive a SKU

```fusion-workflow
src: example.workflow.json
title: Receive a SKU in a tool
```

1. Import the example and open it as a tool.
2. In **Tool Input**, add the required string argument `sku`. Give it a short description, such as "SKU to return".
3. Start the tool. In a separate workflow, connect **Once** to the imported tool from the **Tools** picker, set `sku` to `A1`, and start the caller.
4. In the tool's **Tool Input** log, check that the success event contains `{"sku":"A1"}`.
<!-- /SECTION: workflow-example -->
