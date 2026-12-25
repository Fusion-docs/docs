---
node_id: "notion-data-sources"
title: "Notion Data Sources"
description: "Read the structure of a Notion data source."
category: "business-commerce"
subcategory: "productivity-office"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags: []
related_nodes: []
---

<!-- SECTION: overview -->
# Notion Data Sources

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read the structure of a Notion data source.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | This example uses your read-only Notion token. The field already points to `NOTION_TOKEN`, the name the token needs in Fusion Secrets. The workflow also needs that secret imported in its settings. |
| Action | The example uses “Retrieve a data source”. |
| Data Source ID | The ID of a test data source that the integration can read. The JSON contains a sample ID. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

- **Input:** An event starts the read. The node uses its configured settings or the input object shown in the example.
- **Success:** The Notion response.
- **Error:** An invalid setting, missing access, or a Notion API error.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

The Integration Token field uses your own Notion integration token with Read content access, saved in Fusion Secrets as `NOTION_TOKEN`. The workflow imports that secret. The Data Source ID is a placeholder for a data source in a database shared with the integration.

Once starts the run and Notion Data Sources performs the read. Log shows the data source and its properties. A Notion data-source ID is different from its database ID.

```fusion-workflow
src: example.workflow.json
title: Notion Data Sources example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
