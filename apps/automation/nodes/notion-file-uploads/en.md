---
node_id: "notion-file-uploads"
title: "Notion File Uploads"
description: "List and manage file uploads made through a Notion integration."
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
# Notion File Uploads

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List and manage file uploads made through a Notion integration.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | This example uses your read-only Notion token. The field already points to `NOTION_TOKEN`, the name the token needs in Fusion Secrets. The workflow also needs that secret imported in its settings. |
| Action | The example uses “List file uploads”. |
| Status | The example lists uploads with the “pending” status. |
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

The Integration Token field uses your own Notion integration token with Read content access, saved in Fusion Secrets as `NOTION_TOKEN`. The workflow imports that secret.

Once starts the run. Function provides a small page size and Notion File Uploads lists the test bot’s pending uploads. Log shows the integration’s pending uploads. If it has none, the list is empty. The example does not upload a file.

```fusion-workflow
src: example.workflow.json
title: Notion File Uploads example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
