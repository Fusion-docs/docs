---
node_id: "notion-comments"
title: "Notion Comments"
description: "List, retrieve, and create Notion comments or replies."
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
# Notion Comments

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

List, retrieve, and create Notion comments or replies.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

List, retrieve, and create Notion comments or replies.

### Use Cases

- Load a test page's comments before responding to its discussion.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read comments to list or retrieve, and Insert comments to create or reply. |
| Action | List, Retrieve, Create. |

Use Page Size and Start Cursor in the node settings. For a reply, provide an existing discussion ID and rich-text content.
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

Open the Notion Comments node and replace the sample Block ID with a page or block shared with the integration. Run Once; Log displays up to five comments.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Comments example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Open the Notion Comments node and replace the sample Block ID with a page or block shared with the integration. Run Once; Log displays up to five comments.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. Use Page Size and Start Cursor in the node settings. For a reply, provide an existing discussion ID and rich-text content.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
