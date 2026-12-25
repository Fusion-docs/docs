---
node_id: "asana"
title: "Asana"
description: "Create, read and update the tasks, projects, comments and tags of Asana."
category: "Business & Commerce"
subcategory: "Project Management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - asana
  - task
  - project
  - comment
related_nodes:
  - asana-trigger
  - trello
  - clickup
  - function
---

<!-- SECTION: header -->
# Asana

> **Category:** Business & Commerce | **Subcategory:** Project Management | **Type:** Action Node

Manage the tasks and projects of your team in [Asana](https://asana.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: create a task, list the tasks of a project, add a comment, and so on. In Asana, everything has a number, its ID (`gid`). You use this ID to say which task or project you want.

### Key Features

- **Tasks and subtasks:** Create, read, change, complete and delete them
- **Projects:** Create them, and put tasks in them
- **Comments and tags:** Add them to a task, read them and remove them
- **People:** List the members of a workspace

### Use Cases

- Create a task for each form or email received
- Close a task when the work is finished in another tool
- Send the open tasks of a project every morning

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Asana** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Asana** node. Type your **Access Token** and choose the operation `getWorkspaces`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your workspaces. Copy the `gid` in **Workspace ID** for the other operations.

### Get Your Token

1. Sign in to Asana and open the [developer console](https://app.asana.com/0/my-apps).
2. Under **Personal access tokens**, create a token and give it a name.
3. Copy it immediately. Asana shows it only once.

The node can see and change everything that you can in Asana.

### Find the IDs

Open the project or the task in your browser. The address contains the IDs:

```text
https://app.asana.com/1/WORKSPACE_ID/project/PROJECT_ID/task/TASK_ID
```

The ID of a comment, a tag or a user comes from the result of another operation, such as `getTaskComments`, `getTags` or `getUsers`.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `getTasks` | List tasks | **Task Filters**: see below |
| `createTask` | Create a task | **Workspace ID**, **Task Data** with **Task Name** |
| `getTask` | Read a task | **Task ID** |
| `updateTask` | Change a task. The empty fields are not changed | **Task ID**, **Task Data** |
| `deleteTask` | Move a task to the trash | **Task ID** |
| `addTaskToProject` | Put a task in a project | **Task ID**, **Project ID** |
| `removeTaskFromProject` | Take a task out of a project | **Task ID**, **Project ID** |
| `getSubtasks` | List the subtasks of a task | **Task ID** |
| `createSubtask` | Add a subtask | **Task ID** of the parent, **Subtask Data** |
| `setSubtaskParent` | Move a subtask under another task | **Task ID**, **New Parent Task ID** |
| `getTaskComments` | Read the comments and the history of a task | **Task ID** |
| `createTaskComment` | Add a comment to a task | **Task ID**, **Comment Data** |
| `getComment` | Read a comment | **Comment ID** |
| `deleteComment` | Delete a comment | **Comment ID** |
| `getTags` | List the tags | **Workspace ID** |
| `createTag` | Create a tag | **Workspace ID**, **Tag Data** |
| `getTag` | Read a tag | **Tag ID** |
| `getTaskTags` | List the tags of a task | **Task ID** |
| `addTagToTask` | Put a tag on a task | **Task ID**, **Tag ID** |
| `removeTagFromTask` | Remove a tag from a task | **Task ID**, **Tag ID** |
| `getProjects` | List the projects. Turn on **Include Archived** to get only the archived ones, or leave it empty to get all | **Workspace ID** |
| `createProject` | Create a project | **Workspace ID**, **Project Data** with **Project Name** |
| `getProject` | Read a project | **Project ID** |
| `updateProject` | Change a project | **Project ID**, **Project Data** |
| `deleteProject` | Delete a project | **Project ID** |
| `getWorkspaces` | List your workspaces | — |
| `getWorkspace` | Read a workspace | **Workspace ID** |
| `getCurrentUser` | Read your own account | — |
| `getUser` | Read a member | **User ID** |
| `getUsers` | List the members | **Workspace ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Token | `accessToken` | `string` | ✅ Yes | — | Your personal access token |
| Workspace ID | `workspaceGid` | `string` | See the table above | — | The ID of your workspace |
| Operation | `operation` | `string` | ✅ Yes | `getTasks` | What to do: see the table above |
| Task ID | `taskGid` | `string` | See the table above | — | The ID of the task |
| Project ID | `projectGid` | `string` | See the table above | — | The ID of the project |
| Comment ID | `storyGid` | `string` | See the table above | — | The ID of the comment |
| Tag ID | `tagGid` | `string` | See the table above | — | The ID of the tag |
| User ID | `userGid` | `string` | For `getUser` | — | The ID of the member |

All the lists have a **Limit**, from 1 to 100, in their filters.

### Task Data

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Task Name | `name` | `string` | The title of the task. Required for `createTask` |
| Description | `notes` | `string` | The text of the task |
| Assignee | `assignee` | `string` | The email or the ID of the person, or `me` |
| Project IDs | `projects` | `array` | The projects of the new task. Only for `createTask` |
| Due Date | `due_on` | `string` | The last day, such as `2027-01-15` |
| Start Date | `start_on` | `string` | The first day. It needs a **Due Date** |
| Completed | `completed` | `boolean` | On: the task is done. Off: it is open |

**Subtask Data** has the same name, description, assignee, due date and completed fields.

### Task Filters

`getTasks` uses only one of these filters: the first one that is filled in, in this order.

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Project ID | `project` | `string` | The tasks of a project |
| Section ID | `section` | `string` | The tasks of a section, a column of the project |
| Tag ID | `tag` | `string` | The tasks that have this tag |
| Assignee | `assignee` | `string` | The tasks of a person. It also needs **Workspace ID** |

With no filter, the node lists your own tasks of the workspace. You can also add:

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Completed Since | `completed_since` | `string` | The open tasks, and those completed after this date. Type `now` to get only the open tasks |
| Modified Since | `modified_since` | `string` | The tasks changed after this date, such as `2027-01-01T00:00:00Z` |
| Limit | `limit` | `number` | The maximum number of tasks, from 1 to 100 |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Asana |
| `error` | `Error` | A field is missing, or Asana refused the operation |

### Output Structure

The answer is always in `data`.

**`createTask`, `getTask` and `updateTask`:** the task, with more fields than here.

```json
{
  "data": {
    "gid": "1200000000000001",
    "name": "Call the customer",
    "notes": "Ask about the order",
    "completed": false,
    "due_on": "2027-01-15",
    "assignee": { "gid": "1200000000000002", "name": "Sara Alami" },
    "permalink_url": "https://app.asana.com/1/…/task/1200000000000001"
  }
}
```

**`getTasks`:** only the ID and the name of each task. To read more, use `getTask`.

```json
{
  "data": [
    { "gid": "1200000000000001", "name": "Call the customer", "resource_type": "task" }
  ]
}
```

| Operation | Result |
|-----------|--------|
| The other lists | `{ "data": […] }`, with the ID and the name of each element |
| `getTaskComments` | `{ "data": […] }`. The comments have `"type": "comment"`, and the history has `"type": "system"` |
| `addTaskToProject`, `addTagToTask` | `{ "data": {} }` |
| `deleteTask`, `deleteProject`, `deleteComment` and the two `remove…` | `{ "success": true }`, with the IDs that you gave |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Task

| Field | Value |
|-------|-------|
| Workspace ID | The ID of your workspace |
| Operation | `createTask` |
| Task Data → Task Name | `Call the customer` |
| Task Data → Assignee | `me` |
| Task Data → Due Date | `2027-01-15` |

The task appears in **My tasks** in Asana.

---

### Example: Complete a Task

| Field | Value |
|-------|-------|
| Operation | `updateTask` |
| Task ID | The ID of the task |
| Task Data → Completed | On |

---

### Example: Comment on the Task That You Just Created

1. After the **Asana** node that creates the task, add a second **Asana** node.
2. Choose `createTaskComment`.
3. Click **Expression** next to **Task ID**, open the first **Asana** node, then `success`, and choose `data`, then `gid`.
4. In **Comment Data**, type the **Comment Text**.

---

### Example: Get the Open Tasks of a Project

| Field | Value |
|-------|-------|
| Operation | `getTasks` |
| Task Filters → Project ID | The ID of the project |
| Task Filters → Completed Since | `now` |

Add a **Function** node after it to keep only the names:

```javascript
return { names: input.data.map((task) => task.name) };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a task in Asana and get its link
```

Start the workflow, then click the **Manual Trigger**. The ID and the link of the new task appear in the **Log** node. Type your own token and workspace ID first.

### Common Patterns

- **Form to task:** Webhook Trigger → Asana (create a task)
- **Morning report:** Schedule Trigger → Asana (list the open tasks) → Function → Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The list of tasks is not complete

**Cause:** **Limit** stops the list at 100 tasks or less.

**Solution:** Use **Completed Since**, or list the project section by section.

#### The tasks have no date and no assignee

**Cause:** The lists give only the ID and the name.

**Solution:** Use `getTask` with the ID of the task.

### Error Reference

Each message starts with `Asana operation failed:`.

| Message | Cause | Solution |
|---------|-------|----------|
| `Asana API error (401): Not Authorized` | **Access Token** is wrong or was deleted | Copy the token again, or create a new one |
| `Asana API error (404): … Not a recognized ID …` | This ID does not exist | Copy the ID from the address of the task or project |
| `Asana API error (400): due_on: Day must be in yyyy-mm-dd format …` | The date is not written correctly | Write it like `2027-01-15` |
| `Asana API error (400): You should specify one of workspace, parent, projects` | `createTask` has no workspace and no project | Fill in **Workspace ID** |
| `Asana API error (400): Need to specify a workspace to paginate!` | `getTags` has no workspace | Fill in **Workspace ID** |
| `Workspace ID is required. …` | **Workspace ID** is empty | Fill it in |
| `Please provide at least one filter: …` | `getTasks` has no filter and no workspace | Fill in a filter or **Workspace ID** |
| `Task ID is required` | **Task ID** is empty. The same message exists for the project, comment, tag and user | Fill in the ID |
| `Task name is required` | **Task Name** is empty. The same message exists for the project, tag and subtask | Fill in the name |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Asana Trigger](/docs/asana-trigger) - Start a workflow when a task changes
- [Trello](/docs/trello) - Manage cards in Trello
- [ClickUp](/docs/clickup) - Manage tasks in ClickUp
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
