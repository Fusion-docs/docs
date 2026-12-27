---
node_id: "notion-blocks"
title: "Notion Blocks"
description: "Read a block or its children, append children, update a block, or move it to the trash."
category: "business-commerce"
subcategory: "productivity-office"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags: []
related_nodes: []
---

<!-- SECTION: header -->
# Notion Blocks

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Read a block or its children, append children, update a block, or move it to the trash.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Read a block or its children, append children, update a block, or move it to the trash.

### Use Cases

- Read a known block or loop through the blocks on a test page.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read content for retrieval, Insert content to append, and Update content to change or trash a block. |
| Action | Retrieve block, Retrieve children, Append children, Update, Delete. |

For child pagination, pass an input object with pageSize and startCursor as needed; use an empty object when no paging settings are needed. Test changes only on disposable blocks.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

An event triggers the operation. Supply the action's settings and any input data it requires.

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | Object | The Notion result for the selected operation. |
| `error` | `Error` | Invalid settings, missing access, or a Notion API error. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

Replace the sample Block ID with a block on a page shared with the integration. Run Once. Log shows the block.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Blocks example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Replace the sample Block ID with a block on a page shared with the integration. Run Once. Log shows the block.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. For child pagination, pass an input object with pageSize and startCursor as needed; use an empty object when no paging settings are needed. Test changes only on disposable blocks.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
