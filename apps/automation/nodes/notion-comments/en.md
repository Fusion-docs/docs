---
node_id: "notion-comments"
title: "Notion Comments"
description: "Read comments on a Notion page or block."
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
# Notion Comments

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read comments on a Notion page or block.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | The reader’s own read-only Notion token is saved in Fusion Secrets as `NOTION_TOKEN` and imported in the workflow’s settings. The Integration Token field already points to that name. |
| Action | The example uses “List comments”. |
| Block ID | The ID of a test page or block that the integration can read. The JSON contains a sample ID. |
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

Once starts the run. Function provides a small page size and Notion Comments reads the test page. Log shows a list of comments. An empty list is expected if the test page has no comments.

The example uses a read-only integration secret. The sample ID represents an object that the integration can read.

```fusion-workflow
src: example.workflow.json
title: Notion Comments example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
