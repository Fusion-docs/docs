---
node_id: "notion-users"
title: "Notion Users"
description: "List workspace users, retrieve a user by ID, or identify the bot behind an integration token."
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
# Notion Users

> **Category:** Business & Commerce | **Subcategory:** Productivity & Office | **Type:** Action Node

List workspace users, retrieve a user by ID, or identify the bot behind an integration token.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

List workspace users, retrieve a user by ID, or identify the bot behind an integration token.

### Use Cases

- Verify which integration a workflow is using without reading a real member record.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| Integration Token | Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON. Use an integration token. To list or retrieve users, enable Read user information at the level needed. The example reads only the token's bot and does not require access to email addresses. |
| Action | List, Retrieve by ID, Retrieve token bot. |

List accepts pageSize and startCursor in its input. An unknown user ID reports an error.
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

Run Once. Log identifies the integration's bot; it does not list workspace members.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Notion Users example
```

Save your own integration token in Fusion Secrets as `NOTION_TOKEN` and import that secret in the workflow settings. Never paste the token into the workflow JSON.

Run Once. Log identifies the integration's bot; it does not list workspace members.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

Check the integration's capabilities and the resource it was given access to. List accepts pageSize and startCursor in its input. An unknown user ID reports an error.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-27 | Documented the node and included a read-only example. |
<!-- /SECTION: changelog -->
