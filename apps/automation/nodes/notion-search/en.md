---
node_id: "notion-search"
title: "Notion Search"
description: "Search the pages and data sources a Notion integration can access."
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
# Notion Search

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search the pages and data sources a Notion integration can access.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | The reader’s own read-only Notion token is saved in Fusion Secrets as `NOTION_TOKEN` and imported in the workflow’s settings. The Integration Token field already points to that name. |
| Input | A JSON object with a title query. The example uses “Sample table”. |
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

Once starts the run. Function supplies the sample query to Notion Search. Log shows the pages and data sources returned for the sample query “Sample table”.

The example uses a read-only integration secret.

```fusion-workflow
src: example.workflow.json
title: Notion Search example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
