---
node_id: "usda-get-foods-list"
title: "USDA Get Foods List"
description: "Get multiple food items by their FoodData Central IDs (max 20)"
category: "healthcare-life-sciences"
subcategory: "food-data"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["usda-get-foods-list"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# USDA Get Foods List

> **Category:** Healthcare & Life Sciences | **Type:** Action Node

Get multiple food items by their FoodData Central IDs (max 20).
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Bind a USDA FoodData Central API key. Enter two known FDC IDs from the FoodData Central catalog as a list, not food names.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `fdcIds` | list | Yes | — | Sets fdcIds. |
| `apiKey` | text | Yes | `"DEMO_KEY"` | Sets apiKey. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Get two foods by their FoodData Central IDs
```

Bind a USDA FoodData Central API key. Enter two known FDC IDs from the FoodData Central catalog as a list, not food names.

Log shows the returned food records for the requested IDs.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
