---
node_id: "notion-users"
title: "Notion Users"
description: "Read Notion user details or identify the bot behind an integration token."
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
# Notion Users

> **Category:** Business & Commerce&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read Notion user details or identify the bot behind an integration token.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
|---------|--------------|
| Integration Token | This example uses your read-only Notion token. The field already points to `NOTION_TOKEN`, the name the token needs in Fusion Secrets. The workflow also needs that secret imported in its settings. |
| Action | The example uses “Retrieve your token's bot user”. |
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

Once starts the run and Notion Users performs the read. Log shows the integration’s bot user. The example does not list workspace members.

The example uses a read-only integration secret.

```fusion-workflow
src: example.workflow.json
title: Notion Users example
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0:** Added the node overview and a read-only example.
<!-- /SECTION: changelog -->
