---
node_id: "todoist-label-action"
title: "Todoist Label"
description: "Create, read, update and delete Todoist personal labels."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - labels
  - productivity
  - project-management
related_nodes:
  - todoist-task-action
  - todoist-project-action
---

<!-- SECTION: header -->
# Todoist Label

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Create and manage [Todoist](https://todoist.com) personal labels.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Label** node manages the labels of your Todoist account (name, color, favorite, order). Labels are then put on tasks with [Todoist Task Action](/docs/todoist-task-action) (`labelNames`).

### Key Features

- **5 operations:** `Create`, `Get`, `Get Many`, `Update`, `Delete`
- **20 Todoist colors**
- **Favorites and order**

### Use Cases

- Create the labels of a new team or client
- Rename or recolor labels in bulk
- List labels to fill a form

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Todoist API token |

Get it in Todoist: **Settings** → **Integrations** → **Developer** → **API token**. Store it in Fusion's **Secrets** vault.

### Parameters

| Parameter | Type | Shown for | Description |
|-----------|------|-----------|-------------|
| `operation` | `enum` | All | `Create` (default), `Get`, `Get Many`, `Update`, `Delete` |
| `labelId` | `string` | Get, Update, Delete | Label ID |
| `name` | `string` | Create | Label name (required) |
| `nameOptional` | `string` | Update | New label name |
| `color` | `enum` | Create, Update | `berry_red`, `red`, `orange`, `yellow`, `olive_green`, `lime_green`, `green`, `mint_green`, `teal`, `sky_blue`, `light_blue`, `blue`, `grape`, `violet`, `lavender`, `magenta`, `salmon`, `charcoal`, `grey`, `taupe` |
| `isFavorite` | `boolean` | Create, Update | Show the label in Favorites |
| `order` | `number` | Create, Update | Position in the label list |

`Update` needs at least one of `nameOptional`, `color`, `isFavorite`, `order`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use upstream values in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Todoist answer (see below) |
| `error` | `object` | Emitted when a required field is missing or Todoist refuses the request |

| Operation | `success` contains |
|-----------|--------------------|
| `Create`, `Get`, `Update` | The label |
| `Get Many` | `{ "results": [labels], "nextCursor": "…" or null }`: first page only |
| `Delete` | `true` |

### Output Example (`Create`)

```json
{
  "id": "2156154810",
  "name": "client",
  "color": "blue",
  "order": 1,
  "isFavorite": false
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Create a Blue Label

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "name": "client",
  "color": "blue"
}
```

### Example 2: Rename a Label

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Update",
  "labelId": "2156154810",
  "nameOptional": "key-client"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Todoist label
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Label** creates the blue label `client`.
3. **Log** shows the label.

### Common Patterns

- **Label Create → Task Create**: create a label, then use it on a task
- **Label Get Many → Loop → Label Update**: change many labels

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `name is required for Create` / `labelId is required for …`

**Cause:** The field needed by the operation is empty.

**Solution:** Fill it.

#### `Update requires at least one field to update`

**Cause:** Nothing to change was set.

**Solution:** Set `nameOptional`, `color`, `isFavorite` or `order`.

#### `HTTP 401: …`

**Cause:** Wrong or revoked token.

**Solution:** Copy the token again from Todoist.

#### `HTTP 400: … | Todoist response: …`

**Cause:** Todoist refused a value, e.g. a name already used.

**Solution:** Read the Todoist response in the message.

#### `Get Many` misses labels

**Cause:** The node returns only the first page and has no cursor field.

**Solution:** Check `nextCursor`: if it is not `null`, more labels exist. Fetch them with an HTTP Request node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Task Action](/docs/todoist-task-action) - Put labels on tasks
- [Todoist Project](/docs/todoist-project-action) - Manage projects

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
