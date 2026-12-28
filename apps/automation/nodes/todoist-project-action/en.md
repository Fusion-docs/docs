---
node_id: "todoist-project-action"
title: "Todoist Project"
description: "Create, read, update, archive, unarchive and delete Todoist projects, and list their collaborators."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - projects
  - productivity
  - project-management
related_nodes:
  - todoist-task-action
  - todoist-section-action
---

<!-- SECTION: header -->
# Todoist Project

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Create and manage [Todoist](https://todoist.com) projects.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Project** node manages projects: create, read, update, archive, unarchive, delete, and list the collaborators of a shared project.

### Key Features

- **8 operations:** `Create`, `Get`, `Get Many`, `Update`, `Archive`, `Unarchive`, `Delete`, `Get Collaborators`
- **Style:** color, favorite, view (`list`, `board`, `calendar`)

### Use Cases

- Create a project for each new client
- Archive a project when a deal is closed
- Find the ID of a project before creating tasks in it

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
| `operation` | `enum` | All | `Create` (default), `Archive`, `Delete`, `Get`, `Get Collaborators`, `Get Many`, `Unarchive`, `Update` |
| `projectId` | `string` | All but Create and Get Many | Project ID |
| `name` | `string` | Create | Project name (required) |
| `nameOptional` | `string` | Update | New project name |
| `color` | `enum` | Create, Update | One of the 20 Todoist colors, e.g. `blue`, `berry_red`, `grey` |
| `isFavorite` | `boolean` | Create, Update | Show the project in Favorites |
| `viewStyle` | `enum` | Create, Update | `list`, `board` or `calendar` |

`Update` needs at least one of `nameOptional`, `color`, `isFavorite`, `viewStyle`.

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
| `Create`, `Get`, `Update`, `Archive`, `Unarchive` | The project |
| `Get Many` | `{ "results": [projects], "nextCursor": "…" or null }`: first page only |
| `Get Collaborators` | `{ "results": [users], "nextCursor": "…" or null }`: first page only |
| `Delete` | `true` |

### Output Example (`Create`)

```json
{
  "id": "6Jf8VQXxpwv56VQ7",
  "name": "Client - Acme",
  "color": "blue",
  "isFavorite": true,
  "viewStyle": "board",
  "isArchived": false,
  "isShared": false,
  "url": "https://app.todoist.com/app/project/6Jf8VQXxpwv56VQ7"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Create a Board Project

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "name": "Client - Acme",
  "color": "blue",
  "isFavorite": true,
  "viewStyle": "board"
}
```

### Example 2: Archive a Project

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Archive",
  "projectId": "{{ input.id }}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Todoist project
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Project** creates the board project `Client - Acme`.
3. **Log** shows the project and its `id`.

### Common Patterns

- **Project Create → Section Create → Task Create**: set up a full project
- **CRM deal won → Project Create**: one project per new client

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `name is required for Create` / `projectId is required for …`

**Cause:** The field needed by the operation is empty.

**Solution:** Fill it. Get project IDs with `Get Many`.

#### `Update requires at least one field to update`

**Cause:** Nothing to change was set.

**Solution:** Set `nameOptional`, `color`, `isFavorite` or `viewStyle`.

#### `HTTP 401: …`

**Cause:** Wrong or revoked token.

**Solution:** Copy the token again from Todoist.

#### `HTTP 403` / `HTTP 400` on `Create`

**Cause:** The project limit of your Todoist plan is reached, or a value is refused.

**Solution:** Read the Todoist response in the message; archive old projects or change plan.

#### `Get Many` misses projects

**Cause:** The node returns only the first page and has no cursor field.

**Solution:** Check `nextCursor`: if it is not `null`, more projects exist. Fetch them with an HTTP Request node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Task Action](/docs/todoist-task-action) - Manage tasks
- [Todoist Section](/docs/todoist-section-action) - Manage sections

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
