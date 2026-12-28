---
node_id: "todoist-section-action"
title: "Todoist Section"
description: "Create, read, rename and delete sections inside Todoist projects."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - sections
  - productivity
  - project-management
related_nodes:
  - todoist-project-action
  - todoist-task-action
---

<!-- SECTION: header -->
# Todoist Section

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Create and manage sections inside [Todoist](https://todoist.com) projects.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Section** node manages the sections of a project (the columns of a board, or the groups of a list).

### Key Features

- **5 operations:** `Create`, `Get`, `Get Many`, `Update` (rename), `Delete`
- **Pages:** `Get Many` with a limit and a cursor

### Use Cases

- Create `To do`, `In progress`, `Done` in a new project
- List the sections of a project to place tasks in them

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
| `projectId` | `string` | Create | Project of the new section (required) |
| `sectionId` | `string` | Get, Update, Delete | Section ID |
| `name` | `string` | Create, Update | Section name (required for both) |
| `order` | `number` | Create | Position of the section |
| `getManyProjectId` | `string` | Get Many | Sections of one project. Empty: all sections. |
| `getManyLimit` | `number` | Get Many | Page size, 1 to 200 |
| `getManyCursor` | `string` | Get Many | `nextCursor` of the previous page |

`Update` only renames the section.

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
| `Create`, `Get`, `Update` | The section |
| `Get Many` | `{ "results": [sections], "nextCursor": "…" or null }` |
| `Delete` | `true` |

### Output Example (`Create`)

```json
{
  "id": "6Jf8VQXxpwv56VQ8",
  "projectId": "6Jf8VQXxpwv56VQ7",
  "name": "In progress",
  "sectionOrder": 2,
  "isArchived": false
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Create a Section

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "projectId": "6Jf8VQXxpwv56VQ7",
  "name": "In progress",
  "order": 2
}
```

### Example 2: Sections of a Project

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Get Many",
  "getManyProjectId": "6Jf8VQXxpwv56VQ7",
  "getManyLimit": 50
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Todoist section
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Section** creates `In progress` in the project.
3. **Log** shows the section.

Set your token and a project ID, then run the workflow.

### Common Patterns

- **Project Create → Section Create (×3) → Task Create**: set up a board
- **Section Get Many → Task Move**: move a task to a section

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `projectId is required for Create` / `name is required for …` / `sectionId is required for …`

**Cause:** The field needed by the operation is empty.

**Solution:** Fill it.

#### `HTTP 401: …`

**Cause:** Wrong or revoked token.

**Solution:** Copy the token again from Todoist.

#### `HTTP 404` / `HTTP 400: … | Todoist response: …`

**Cause:** Wrong project or section ID.

**Solution:** Check the IDs with `Get Many`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Project](/docs/todoist-project-action) - Manage projects
- [Todoist Task Action](/docs/todoist-task-action) - Manage tasks

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
