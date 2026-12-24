---
node_id: "notion-pages"
title: "Notion Pages"
description: "Read a Notion page and its properties."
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
# Notion Pages

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read a Notion page and its properties.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | The reader’s own read-only Notion token is saved in Fusion Secrets as `NOTION_TOKEN` and imported in the workflow’s settings. The Integration Token field already points to that name. |
| Action | The example uses “Retrieve a page”. |
| Page ID | The ID of a test page that the integration can read. The JSON contains a sample ID. |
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

Once starts the run and Notion Pages performs the read. Log shows the requested page and its ID.

The example uses a read-only integration secret. The sample ID represents an object that the integration can read.

```fusion-workflow
src: example.workflow.json
title: Notion Pages example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
