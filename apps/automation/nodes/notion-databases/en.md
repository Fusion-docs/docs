---
node_id: "notion-databases"
title: "Notion Databases"
description: "Create, retrieve, or update a Notion database."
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
# Notion Databases

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Create, retrieve, or update a Notion database.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Create, retrieve, or update a Notion database.

### Use Cases

- Read a database's data source IDs before building a row query.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read content to retrieve, Insert content to create, and Update content to change the database. |
| Action | Create, Retrieve, Update. |

Use the Database ID for the database container. For schema and row queries, use Notion Data Sources and a Data Source ID.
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

Replace the sample Database ID with a database shared with the integration. Run Once; Log shows its title and data sources.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Databases example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Replace the sample Database ID with a database shared with the integration. Run Once; Log shows its title and data sources.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. Use the Database ID for the database container. For schema and row queries, use Notion Data Sources and a Data Source ID.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
