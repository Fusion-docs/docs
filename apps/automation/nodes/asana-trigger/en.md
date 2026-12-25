---
node_id: "asana-trigger"
title: "Asana Trigger"
description: "Start a workflow when a task or a project changes in Asana."
category: "Triggers & Ingress"
subcategory: "App & SaaS Webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - asana
  - trigger
  - task
  - project
related_nodes:
  - asana
  - webhook
  - if-else
  - log
---

<!-- SECTION: header -->
# Asana Trigger

> **Category:** Triggers & Ingress | **Subcategory:** App & SaaS Webhooks | **Type:** Trigger Node

Start a workflow when something changes in a project or a task of [Asana](https://asana.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

When the workflow starts, the node asks Asana to send it the changes of one project or one task. Then each change that you chose starts the next steps. When the workflow stops, the node removes this connection from Asana.

### Key Features

- **No setup in Asana:** The node creates the connection itself
- **Choose the events:** Only the types that you select start the workflow
- **Safe:** The node checks that each call really comes from Asana

### Use Cases

- Send a message when a task is completed
- Copy each new task to another tool
- Keep a history of the changes of a project

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag an **Asana Trigger** and a **Log** node to the canvas, and connect the `success` output to **Log**.
2. Open the **Asana Trigger**. Type your **Access Token** and the **Resource ID** of a project.
3. Save and start the workflow.
4. Wait a few seconds, then add a task to the project in Asana. The event appears in the **Log** node, usually in less than one minute.

Asana must be able to reach your Fusion server from the internet. A server that runs only on your computer does not receive the events.

### Get Your Token

1. Sign in to Asana and open the [developer console](https://app.asana.com/0/my-apps).
2. Under **Personal access tokens**, create a token and give it a name.
3. Copy it immediately. Asana shows it only once.

### Find the Resource ID

Open the project or the task in your browser. The address contains its ID:

```text
https://app.asana.com/1/WORKSPACE_ID/project/PROJECT_ID/task/TASK_ID
```

With the ID of a project, you receive the changes of all its tasks. With the ID of a task, you receive only the changes of this task.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Token | `accessToken` | `string` | ✅ Yes | — | Your personal access token |
| Resource ID | `resourceGid` | `string` | ✅ Yes | — | The ID of the project or task to watch |
| Event Types | `eventTypes` | `array` | ❌ No | `task:added`, `task:changed` | The events that start the workflow: see below |

### Event Types

| Event | When it happens |
|-------|-----------------|
| `task:added` | A task is created, or added to the project |
| `task:changed` | A task is changed: its name, its date, its assignee, etc. |
| `task:completed` | A task is marked as done |
| `task:uncompleted` | A completed task is opened again |
| `task:deleted` | A task is deleted |
| `project:added` | A project is created |
| `project:changed` | The project is changed |
| `project:archived` | The project is archived |
| `project:unarchived` | The project is taken out of the archives |
| `project:deleted` | The project is deleted |

A completed task is also a changed task. If you choose `task:completed` and `task:changed`, it starts the workflow only once, as `task:completed`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input. It starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | An event. If several changes arrive together, each one starts the workflow separately |
| `error` | `string` | Asana refused the connection, or a change could not be read |

### Output Structure

```json
{
  "eventType": "task:completed",
  "action": "changed",
  "resource": { "gid": "1200000000000001", "resource_type": "task" },
  "parent": {},
  "user": { "gid": "1200000000000002", "resource_type": "user" },
  "timestamp": "2027-01-15T10:00:00.000Z",
  "event": {
    "action": "changed",
    "resource": { "gid": "1200000000000001", "resource_type": "task" },
    "change": { "field": "completed", "action": "changed" }
  }
}
```

| Field | Description |
|-------|-------------|
| `eventType` | The event, as in **Event Types** |
| `resource` | The task or the project that changed. `gid` is its ID |
| `parent` | For `task:added`, the project where the task was added |
| `user` | The person who made the change |
| `timestamp` | When the change was made |
| `event` | The event exactly as Asana sent it. `change.field` is the field that changed |

Asana sends only the IDs. To get the name and the other fields of the task, add an **Asana** node with `getTask`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: New Tasks of a Project

| Field | Value |
|-------|-------|
| Resource ID | The ID of the project |
| Event Types | `task:added` |

---

### Example: Read the Completed Task

1. In **Event Types**, keep only `task:completed`.
2. Add an **Asana** node after the trigger and choose `getTask`.
3. Click **Expression** next to **Task ID**, open **Asana Trigger**, then `success`, and choose `resource`, then `gid`.

The result contains the name, the date and the assignee of the task.

---

### Example: Only the Changes of the Due Date

1. In **Event Types**, keep only `task:changed`.
2. Add an **If-Else** node that checks that `event.change.field` is equal to `due_on`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read each task that is completed in Asana
```

Type your token in the two nodes and the ID of your project first. Start the workflow, then complete a task of this project in Asana. The task appears in the **Log** node.

### Common Patterns

- **Tell the team:** Asana Trigger → Asana (read the task) → Slack
- **Keep a history:** Asana Trigger → Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Nothing happens when a task changes

**Cause:** The event is not in **Event Types**, the task is not in the watched project, or Asana has not sent it yet.

**Solution:** Check **Event Types** and **Resource ID**. Asana usually sends an event in less than one minute, but it can take 10 minutes.

#### One change starts the workflow several times

**Cause:** Asana sends one event for each field that changes. A long text can also send several events while you type.

**Solution:** Choose a more precise event than `task:changed`, or check `event.change.field` with an **If-Else** node.

#### The workflow changes a task and starts again without end

**Cause:** A change made by the workflow is also an event.

**Solution:** Use `task:added` or `task:completed` instead of `task:changed`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Asana API error (401): Not Authorized` | **Access Token** is wrong or was deleted | Copy the token again, or create a new one |
| `Could not create the Asana webhook: Asana API error (400): The remote server …` | Asana cannot reach your Fusion server | Check that the server is open to the internet, then start the workflow again |
| `Could not create the Asana webhook: Asana API error (403): …` | You do not have access to this project, or Asana refuses the address of your server | Open the project with the account of the token, and check the address of the server |
| `Could not create the Asana webhook: Asana API error (404): …` | **Resource ID** does not exist | Copy the ID from the address of the project or task |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Asana](/docs/asana) - Read and change tasks and projects
- [Webhook Trigger](/docs/webhook) - Receive calls from any other service
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Log](/docs/log) - Show the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
