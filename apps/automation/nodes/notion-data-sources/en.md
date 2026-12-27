---
node_id: "notion-data-sources"
title: "Notion Data Sources"
description: "Create, retrieve, update, or query a Notion data source."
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
# Notion Data Sources

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Create, retrieve, update, or query a Notion data source.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Create, retrieve, update, or query a Notion data source.

### Use Cases

- Read a data source schema before mapping rows into another step.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read content to retrieve or query, Insert content to create, and Update content to change the schema. |
| Action | Create, Retrieve, Update, Query. |

Query expects Notion's snake-case fields, such as page_size and start_cursor, in its input body. A valid filter can return zero results.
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

Replace the sample Data Source ID with the source's ID, not the containing database ID. Run Once; Log shows the schema.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Data Sources example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Replace the sample Data Source ID with the source's ID, not the containing database ID. Run Once; Log shows the schema.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. Query expects Notion's snake-case fields, such as page_size and start_cursor, in its input body. A valid filter can return zero results.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
