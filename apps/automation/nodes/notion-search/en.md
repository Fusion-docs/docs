---
node_id: "notion-search"
title: "Notion Search"
description: "Search the pages and data sources shared with a Notion integration."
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
# Notion Search

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

Search the pages and data sources shared with a Notion integration.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Search the pages and data sources shared with a Notion integration.

### Use Cases

- Find the ID of a known page or data source before another Notion step.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use Read content and share the relevant pages or databases with the integration. |
| Input | Search. |

Use page_size and start_cursor in the input body. Use filter and sort as needed. Title matching follows Notion's behavior, not exact equality.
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

In Function, replace “ABA Test Records” with a known test database title if needed. Run Once; Log shows matching pages or data sources.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Search example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

In Function, replace “ABA Test Records” with a known test database title if needed. Run Once; Log shows matching pages or data sources.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. Use page_size and start_cursor in the input body. Use filter and sort as needed. Title matching follows Notion's behavior, not exact equality.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
