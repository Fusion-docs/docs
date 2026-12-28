---
node_id: "notion-pages"
title: "Notion Pages"
description: "Create, retrieve, or update a Notion page, or read one of its properties."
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
# Notion Pages

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Create, retrieve, or update a Notion page, or read one of its properties.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Create, retrieve, or update a Notion page, or read one of its properties.

### Use Cases

- Read a single database row property without relying on its display label.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read content to retrieve, Insert content to create, and Update content to change a page. |
| Action | Create, Retrieve, Update, Retrieve page property. |

Retrieve page property uses the Page ID and the Property ID. Use the ID returned in the schema, not the property's display name.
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

Replace the sample Page ID with a page shared with the integration. Run Once; Log shows the page.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Pages example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Replace the sample Page ID with a page shared with the integration. Run Once; Log shows the page.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. Retrieve page property uses the Page ID and the Property ID. Use the ID returned in the schema, not the property's display name.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
