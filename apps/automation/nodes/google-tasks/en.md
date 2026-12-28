---
node_id: "google-tasks"
title: "Google Tasks"
description: "Create, read, update, move and delete the tasks and the task lists of Google Tasks."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-tasks
  - tasks
  - to-do
  - productivity
related_nodes:
  - google-calendar
  - gmail
---

<!-- SECTION: header -->
# Google Tasks

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Manage the tasks and the task lists of a Google account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation on Google Tasks each time it is started.

### Use Cases

- Add a task when an email or a form arrives.
- Send the open tasks of the day each morning.
- Close a task when a workflow has done the work.

### How It Works

1. The node signs in to Google with the token.
2. It runs the chosen operation.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id from Google Cloud Console |
| `clientSecret` | `string` | Yes | — | OAuth client secret of the same client |
| `redirectUri` | `string` | No | `http://localhost` | Redirect URI registered on the OAuth client |
| `refreshToken` | `string` | Yes\* | — | Refresh token; the node uses it to get a new access token |
| `accessToken` | `string` | No\* | — | Access token, to use instead of the refresh token |

> **A token is required, even though the form says otherwise.** The form shows `RefreshToken` and `AccessToken` as **(Optional)** because either one is enough, but the node does not work with both empty. The client id and the client secret identify the application; only the token gives access to a Google account. Fill `refreshToken`: an access token expires quickly.

### Getting the token

1. In Google Cloud Console, enable the API of this service and create an OAuth client.
2. In Fusion Automation, open **Google token helper** in the left menu. Register the redirect URI it shows on your OAuth client.
3. Enter the client id and the client secret, and select the scope **tasks**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `listTaskLists` | What to do, see the table below |
| `taskListId` | `string` | No | — | Id of the task list. Google also accepts `@default` for the main list |
| `taskId` | `string` | No | — | Id of the task |
| `taskListData` | `object` | No | — | `title` of the list |
| `taskData` | `object` | No | — | Content of the task |
| `taskFilters` | `object` | No | — | Filters for `listTasks` |
| `createTaskData` | `object` | No | — | Position of the new task: `parent`, `previous` |
| `moveTaskData` | `object` | No | — | New position of the task: `parent`, `previous` |

| Operation | Fields to fill |
|-----------|----------------|
| `listTaskLists` | None |
| `getTaskList`, `deleteTaskList` | `taskListId` |
| `createTaskList` | `taskListData` |
| `updateTaskList` | `taskListId`, `taskListData` |
| `listTasks` | `taskListId`, and `taskFilters` if needed |
| `getTask`, `deleteTask` | `taskListId`, `taskId` |
| `createTask` | `taskListId`, `taskData`, and `createTaskData` if needed |
| `updateTask` | `taskListId`, `taskId`, `taskData` |
| `moveTask` | `taskListId`, `taskId`, `moveTaskData` |
| `clearCompletedTasks` | `taskListId` |

### Content of a task

`taskData` takes `title`, `notes`, `due`, `status` (`needsAction` or `completed`), `completed`, `deleted` and `hidden`. Dates use the RFC 3339 format, for example `2026-12-31T00:00:00Z`. Google Tasks keeps the **day** of `due` and drops the time.

### Filters

`taskFilters` takes `dueMin`, `dueMax`, `completedMin`, `completedMax`, `updatedMin`, `maxResults`, `pageToken`, `showCompleted`, `showDeleted` and `showHidden`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

Example for `listTaskLists`:

```json
{
  "kind": "tasks#taskLists",
  "etag": "\"abc123\"",
  "items": [
    {
      "kind": "tasks#taskList",
      "id": "your-task-list-id",
      "etag": "\"def456\"",
      "title": "My Tasks",
      "updated": "2026-12-28T11:07:37.623Z",
      "selfLink": "https://www.googleapis.com/tasks/v1/users/@me/lists/your-task-list-id"
    }
  ],
  "firstTaskListId": "your-task-list-id"
}
```

- `items` holds the task lists. Use the `id` of a list as `taskListId` in the other operations.
- `firstTaskListId` is the id of the first list, ready for the next node with `{{input.firstTaskListId}}`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read the task lists

```json
{
  "operation": "listTaskLists"
}
```

### Add a task

```json
{
  "operation": "createTask",
  "taskListId": "@default",
  "taskData": {
    "title": "Call {{input.customer}}",
    "notes": "{{input.message}}",
    "due": "2026-12-31T00:00:00Z"
  }
}
```

### Read the open tasks

```json
{
  "operation": "listTasks",
  "taskListId": "@default",
  "taskFilters": {
    "showCompleted": false,
    "maxResults": 20
  }
}
```

### Close a task

```json
{
  "operation": "updateTask",
  "taskListId": "@default",
  "taskId": "{{input.id}}",
  "taskData": {
    "status": "completed"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read the task lists of a Google account
```

The workflow is **Manual Trigger -> Google Tasks -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `No access, refresh token, API key or refresh handler callback is set`

`refreshToken` and `accessToken` are both empty. Fill `refreshToken` and run the workflow again.

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **Google Tasks API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### A task is missing from the list

The completed tasks that were cleared are hidden. Set `showCompleted` and `showHidden` to `true` in `taskFilters`.

#### The time of the due date is lost

This is a limit of Google Tasks. Use [Google Calendar](/docs/google-calendar) when the time matters.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-calendar](/docs/google-calendar)
- [gmail](/docs/gmail)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
