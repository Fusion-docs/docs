---
node_id: "azure-communication-create-thread"
title: "ACS Create Chat Thread"
description: "Create a chat thread in Azure Communication Services with a topic and a list of participants."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - azure
  - communication-services
  - acs
  - chat
related_nodes:
  - azure-communication-auth
  - azure-communication-chat-message-trigger
  - http-request
---

<!-- SECTION: overview -->
# ACS Create Chat Thread

> **Category:** Azure Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **chat thread** (conversation) in **Azure Communication Services (ACS)** with a **topic** and **participants**. The answer gives the `threadId`, used to send messages and to watch the thread with **ACS Chat Message Trigger**.

### Use Cases

- **Support:** Open a chat between a customer and an agent when a ticket is created.
- **Teams of users:** Create a group conversation for a project or an event.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authType` | `enum` | Yes | `connectionString` or `userToken`. |
| `connectionString` | `string` | With `connectionString` | Connection string of the ACS resource (**Keys** in the Azure portal). |
| `endpoint` | `string` | With `userToken` | Resource address, e.g. `https://myresource.communication.azure.com`. |
| `userToken` | `string` | With `userToken` | Access token of an ACS user with the `chat` scope (from **ACS Auth**). |

- **`userToken`:** the user of the token creates the thread and becomes a participant. Recommended.
- **`connectionString`:** the node creates a **new temporary ACS user** to create the thread. This user is a participant, but its token is not returned, so the workflow cannot use it afterwards: add the users who must chat in `participants`.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `topic` | `string` | Yes | Title of the thread. |
| `participants` | `array` | No | Users to add: `{ "id": "8:acs:...", "displayName": "Amina" }`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.userId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `threadId` and `raw` (full SDK answer: the thread with `id`, `topic`, `createdOn`, `createdBy`, and any `invalidParticipants`). |
| `error` | `Error` | `connectionString is required ...`, `endpoint and userToken are required ...`, or the Azure SDK error. |

```json
{
  "threadId": "19:acsV1_vJp0wQ1gR2k3s4T5u6V7w8X9y0Z@thread.v2",
  "raw": {
    "chatThread": {
      "id": "19:acsV1_vJp0wQ1gR2k3s4T5u6V7w8X9y0Z@thread.v2",
      "topic": "Order #1042 support",
      "createdOn": "2026-12-24T12:05:00.000Z",
      "createdBy": {
        "kind": "communicationUser",
        "communicationUserId": "8:acs:1b5cc06b-..._0000001a-..."
      }
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a chat thread
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **ACS Create Chat Thread Node:** Creates the thread.
3. **Log Node:** Displays the `threadId`.

### Example Configurations

#### With a user token

```json
{
  "authType": "userToken",
  "endpoint": "https://myresource.communication.azure.com",
  "userToken": "{{ input.token.token }}",
  "topic": "Order #1042 support",
  "participants": [
    {
      "id": "8:acs:1b5cc06b-..._0000002b-...",
      "displayName": "Support agent"
    }
  ]
}
```

#### With the connection string

```json
{
  "authType": "connectionString",
  "connectionString": "{{ secrets.ACS_CONNECTION_STRING }}",
  "topic": "Project kickoff",
  "participants": [
    {
      "id": "8:acs:1b5cc06b-..._0000001a-...",
      "displayName": "Amina"
    },
    {
      "id": "8:acs:1b5cc06b-..._0000002b-...",
      "displayName": "Youssef"
    }
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the connection string and tokens in Fusion's **Secrets** vault.

- With `connectionString`, the node writes the start of the connection string in the server logs: restrict access to the logs, or prefer `userToken`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `401` with `userToken`
- **Cause:** The token expired (24 hours) or has no `chat` scope.
- **Solution:** Get a new token with **ACS Auth** (`scopes: ["chat"]`).

#### `Invalid connection string: missing endpoint`
- **Cause:** The connection string is incomplete.
- **Solution:** Copy it again from **Keys**; it must contain `endpoint=` and `accesskey=`.

#### Participants are missing in the thread
- **Cause:** Some IDs are wrong (listed in `raw.invalidParticipants`).
- **Solution:** Use `communicationUserId` values from **ACS Auth**.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
