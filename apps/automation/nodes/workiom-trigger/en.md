---
node_id: "workiom-trigger"
title: "Workiom Trigger"
description: "Start a workflow when a record is created or updated in a Workiom list, through a Workiom webhook subscription that the node creates and removes itself."
category: "triggers"
subcategory: "Workiom"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - workiom
  - no-code
  - records
  - trigger
  - webhook
related_nodes:
  - workiom
---

<!-- SECTION: overview -->
# Workiom Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when a record is created or updated in a Workiom list**. You give an API key, the app and the list: the node creates the Workiom webhook subscription when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Workiom.

### Use Cases

- **New lead:** When a record is added to a Leads list, notify the sales team and create the contact in your CRM.
- **Status changes:** When a task is updated, sync it to another tool or send a message to its owner.
- **Audit:** Keep a copy of every change in a database or a spreadsheet.

### How it works

1. **Workflow starts:** The node opens its own address and subscribes it in Workiom for the chosen list and event. The address carries a random token, new for each run.
2. **A record changes:** Workiom calls that address with the record.
3. **The node checks the token** before anything else. A call without the right token is refused and never starts the workflow.
4. **The workflow runs** once per call.
5. **Workflow stops:** The node deletes the Workiom subscription and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Workiom API key, used to create the subscription when the workflow starts and delete it when it stops. |

To get the key: in Workiom, open **Account settings → Developer → Create new API key**.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `appId` | `string` | Yes | | ID of the app that holds the list: `apps[].id` in the output of the **Workiom** node's `listApps`. |
| `listId` | `string` | Yes | | ID of the list to watch: `apps[].lists[].id` in the output of `listApps`. |
| `event` | `enum` | Yes | `recordCreated` | `recordCreated`: a record is added to the list. `recordUpdated`: a record of the list is changed. |

### Requirements

- Workiom must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/workiom-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per Workiom call (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message }`, e.g. the node could not answer Workiom. |

Problems when the workflow starts (bad key, wrong IDs, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `event` | `recordCreated` or `recordUpdated`. |
| `listId` | ID of the watched list. |
| `recordId` | ID of the record (`_id`), to use with the **Workiom** node's `updateRecord`. |
| `record` | The record as Workiom sends it, with its values keyed by field ID. |
| `payload` | The whole body Workiom sent. |

### Output Example

```json
{
  "event": "recordCreated",
  "listId": "64f1c2a9e1b2c3d4e5f60720",
  "recordId": "65a0b1c2d3e4f5a6b7c8d9e0",
  "record": { "_id": "65a0b1c2d3e4f5a6b7c8d9e0", "1425": "Ahmad" },
  "payload": { "_id": "65a0b1c2d3e4f5a6b7c8d9e0", "1425": "Ahmad" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a Workiom record is created
```

### How it flows

1. **Workiom Trigger:** Starts the workflow when a record is added to the list.
2. **Log Node:** Displays the event.

### Example Configurations

#### New records of a list

```json
{
  "apiKey": "{{ secrets.WORKIOM_API_KEY }}",
  "appId": "64f1c2a9e1b2c3d4e5f60718",
  "listId": "64f1c2a9e1b2c3d4e5f60720",
  "event": "recordCreated"
}
```

Use the event in the next node with expressions, e.g. `{{ input.recordId }}` or `{{ input.record["1425"] }}`. The **Workiom** node's `getList` gives the field ID of each field name.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- **Token in the address:** Workiom does not sign its webhook calls, so the node adds a random token to the address it subscribes. Only calls with this token start the workflow; the check runs in constant time.
- **New token per run:** the subscription is created when the workflow starts, with a new token, and deleted when it stops. A subscription left by a crashed run of the same node is deleted at the next start.
- The API key is never logged and is replaced by `[REDACTED]` if Workiom sends it back in an error.
- Records can hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Workiom Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Workiom cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Workiom Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Workiom error [401]: ...` when the workflow starts
- **Cause:** The key is wrong or was deleted.
- **Solution:** Create a new key in **Account settings → Developer** and update the secret.

#### `Workiom error [404]: ...` or `[403]: ...` when the workflow starts
- **Cause:** The app or list ID is wrong, or the key's user cannot access it.
- **Solution:** Get the IDs again with the **Workiom** node's `listApps`.

#### `Workiom Trigger: could not delete the Workiom subscription: ...`
- **Cause:** Workiom refused the delete when the workflow stopped. The address is closed anyway.
- **Solution:** Remove the leftover subscription in Workiom, or start the workflow again: the node deletes its leftover subscription at start.

#### No event after a record change
- **Cause:** The workflow is not running, or the change is not the chosen event or list.
- **Solution:** Start the workflow and check `event` and `listId`. While the workflow is **paused**, the node answers Workiom that it is unavailable (`503`); events sent while it is **stopped** are not received.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
