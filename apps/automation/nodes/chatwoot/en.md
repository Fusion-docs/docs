---
node_id: "chatwoot"
title: "Chatwoot"
description: "Send messages and manage conversations, contacts, agents, teams and labels in Chatwoot."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - chatwoot
  - customer-support
  - live-chat
  - helpdesk
  - contacts
related_nodes:
  - zendesk
  - intercom
  - freshdesk
---

<!-- SECTION: overview -->
# Chatwoot

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Chatwoot**, the open-source customer support platform: send messages and private notes, manage conversations (status, priority, assignment, labels), contacts, agents, teams, labels and canned responses. Works with Chatwoot Cloud and with your own Chatwoot. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Automatic answers:** Send the answer of an AI agent in a conversation, or leave it as a private note for the agents.
- **Routing:** Assign a conversation to the right team, set its priority and add labels.
- **CRM sync:** Create or update contacts from another system.
- **Follow-up:** List pending conversations and alert the team.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `message` | `send` (default), `getAll`, `delete` |
| `conversation` | `getAll`, `get`, `filter`, `create`, `setStatus`, `setPriority`, `assign`, `getLabels`, `addLabels`, `setLabels`, `setCustomAttributes` |
| `contact` | `getAll`, `get`, `search`, `filter`, `create`, `update`, `delete`, `getConversations`, `getLabels`, `addLabels`, `setLabels`, `getNotes`, `addNote` |
| `inbox` | `getAll`, `get` |
| `agent` | `getAll`, `create`, `update`, `delete` |
| `team` | `getAll`, `get`, `create`, `update`, `delete`, `getMembers`, `addMembers`, `removeMembers` |
| `label` | `getAll`, `get`, `create`, `update`, `delete` |
| `cannedResponse` | `getAll`, `create`, `update`, `delete` |
| `profile` | `get` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | Yes | `https://app.chatwoot.com` (default) for Chatwoot Cloud, or the address of your own Chatwoot. |
| `apiToken` | `string` | Yes | Access token, sent as `api_access_token`. In Chatwoot: **Profile Settings → Access Token**. |
| `accountId` | `string` | Yes, except `profile` | Number in the Chatwoot address: `/app/accounts/<ID>/...`. |

> On **Chatwoot Cloud**, the API needs a paid plan. It is always open on your own server.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `message`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `messageOperation`, `contactOperation`. |

### Message

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `conversationId` | all | Yes | Number of the conversation, as shown in Chatwoot. |
| `content` | send | Yes, without a file | Text of the message. |
| `privateNote` | send | No | On: only the agents see it. Off (default): sent to the customer. |
| `messageType` | send | No | `outgoing` (default), or `incoming` for API inboxes only. |
| `fileName`, `fileContent`, `mimeType` | send | No | File to attach: name with extension, content in base64, type (found from the name when empty). |
| `messageId` | delete | Yes | Message to delete. |

### Conversation

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `conversationId` | all but getAll, filter, create | Yes | Number of the conversation. |
| `contactId`, `inboxId` | create | Yes | Contact and inbox. `content` adds a first message. |
| `status` | create, setStatus | No | `open` (default), `pending`, `resolved` or `snoozed`. |
| `snoozedUntil` | setStatus | No | When a snoozed conversation opens again, e.g. `2027-01-15T09:00:00Z`. |
| `priority` | setPriority | No | `none` (default, removes it), `low`, `medium`, `high` or `urgent`. |
| `agentId`, `teamId` | assign | One of them | Agent and team. `0` removes the current one. |
| `statusFilter`, `assigneeType`, `inboxId`, `teamId`, `labels` | getAll | No | Filters. Without `statusFilter`, only **open** conversations are listed. |

### Contact

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `contactId` | all but getAll, search, filter, create | Yes | Contact. |
| `name`, `email`, `phoneNumber`, `identifier` | create, update | At least one value | `phoneNumber` with `+` and the country code. |
| `customAttributesJson` | create, update | No | JSON of custom attributes. The other attributes are kept. Also for conversation `create` and `setCustomAttributes`. |
| `inboxId` | create | No | Links the contact to an inbox. |
| `content` | addNote | Yes | Text of the note. |

### Labels, Teams, Agents, Canned Responses

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `labels` | conversation and contact addLabels, setLabels | Separated by commas. `addLabels` keeps the current labels; `setLabels` replaces them, and removes all of them when empty. |
| `title`, `color`, `description` | label create, update | Letters, numbers, `-` and `_` in the title, no space. |
| `name`, `description` | team create, update | Team name and description. |
| `userIds` | team addMembers, removeMembers | Agent IDs, separated by commas. |
| `name`, `email`, `agentRole` | agent create, update | `agentRole`: `agent` or `administrator`. The new agent receives an invitation by email. |
| `shortCode`, `content` | cannedResponse create, update | Code typed after `/`, and the answer. |
| `labelId`, `teamId`, `agentId`, `cannedResponseId` | get, update, delete | From the `getAll` of the resource. |

### Lists

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `returnAll` | message, conversation, contact lists | On: read every page. Off (default): only `limit` results. |
| `limit` | message, conversation, contact lists | Number of results, 50 when empty. For messages: the most recent ones, returned from the oldest to the newest. |
| `query` | contact search, cannedResponse getAll | Text to look for. |
| `filterJson` | conversation and contact filter | List of Chatwoot conditions (see the example below). |
| `sort` | conversation and contact lists | conversation: `last_activity_at_desc`, `created_at_asc`… contact: `name`, `-last_activity_at`… |
| `extraJson` | send, create, update | Other fields of the Chatwoot API, added to the request. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, count?, total?, data }`. `count` is the number of results returned, `total` the number found by Chatwoot when it gives one. |
| `error` | `Error` | Missing field, or the Chatwoot error, e.g. `Chatwoot error (422): Email has already been taken.` |

#### message → send (shortened)

```json
{
  "success": true,
  "resource": "message",
  "operation": "send",
  "data": {
    "id": 2,
    "content": "Hello, how can I help you?",
    "inbox_id": 1,
    "conversation_id": 12,
    "message_type": 1,
    "content_type": "text",
    "status": "sent",
    "private": false
  }
}
```

In the messages of Chatwoot, `message_type` is `0` for incoming, `1` for outgoing and `2` for an activity.

#### conversation → setStatus

```json
{
  "success": true,
  "resource": "conversation",
  "operation": "setStatus",
  "data": {
    "success": true,
    "conversation_id": 12,
    "current_status": "resolved",
    "snoozed_until": null
  }
}
```

#### conversation → addLabels

```json
{
  "success": true,
  "resource": "conversation",
  "operation": "addLabels",
  "count": 2,
  "data": [
    "billing",
    "vip"
  ]
}
```

The passwords and tokens of the inboxes and of the profile are removed from the output.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a Chatwoot message
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Chatwoot Node:** Sends the message in the conversation.
3. **Log Node:** Displays the result.

### Example Configurations

#### Send a message

```json
{
  "baseUrl": "https://app.chatwoot.com",
  "apiToken": "{{ secrets.CHATWOOT_TOKEN }}",
  "accountId": "1",
  "resource": "message",
  "messageOperation": "send",
  "conversationId": "{{ input.conversationId }}",
  "content": "{{ input.answer }}"
}
```

#### Assign to a team

```json
{
  "baseUrl": "https://app.chatwoot.com",
  "apiToken": "{{ secrets.CHATWOOT_TOKEN }}",
  "accountId": "1",
  "resource": "conversation",
  "conversationOperation": "assign",
  "conversationId": "{{ input.conversationId }}",
  "teamId": "2"
}
```

#### List the pending conversations with a filter

```json
{
  "baseUrl": "https://app.chatwoot.com",
  "apiToken": "{{ secrets.CHATWOOT_TOKEN }}",
  "accountId": "1",
  "resource": "conversation",
  "conversationOperation": "filter",
  "filterJson": "[{\"attribute_key\": \"status\", \"filter_operator\": \"equal_to\", \"values\": [\"pending\"], \"query_operator\": null}]",
  "returnAll": true
}
```

#### Create a contact

```json
{
  "baseUrl": "https://app.chatwoot.com",
  "apiToken": "{{ secrets.CHATWOOT_TOKEN }}",
  "accountId": "1",
  "resource": "contact",
  "contactOperation": "create",
  "name": "John Smith",
  "email": "john.smith@example.com",
  "phoneNumber": "+212600000000",
  "customAttributesJson": "{\"plan\": \"pro\"}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token has the same rights as its user. Create a dedicated agent for Fusion instead of using an administrator, unless you manage agents, teams or labels.
- An `outgoing` message that is not private is **sent to the customer**. Test with an API inbox first.
- Conversations and contacts are personal data: do not log or forward more than needed.
- contact `delete` cannot be undone, and also removes the conversations of the contact.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Chatwoot error (401)`
- **Cause:** Wrong token, wrong Account ID, or the user may not do this. On your own server, the proxy can also remove the `api_access_token` header.
- **Solution:** Check the token and the Account ID. With nginx, set `underscores_in_headers on;`.

#### `Chatwoot error (403): API access is not enabled for this account`
- **Cause:** The Chatwoot Cloud plan has no API access.
- **Solution:** Change the plan, or use your own Chatwoot.

#### `Chatwoot error (404)`
- **Cause:** Unknown ID, or an ID of another account.
- **Solution:** Read the ID again with `getAll`. For a conversation, use the number shown in Chatwoot.

#### `Agent ... does not exist in this account`
- **Cause:** The agent ID is wrong. Chatwoot would remove the current agent without an error, so the node stops before.
- **Solution:** Use an ID from agent → `getAll`.

#### `Chatwoot cannot be reached`
- **Cause:** Chatwoot is stopped, or the Fusion server cannot reach this address. In Docker, `localhost` is the container itself.
- **Solution:** Use an address that the Fusion server can reach, e.g. `http://host.docker.internal:3000`.

#### Conversations are missing in `getAll`
- **Cause:** Only open conversations are listed by default, and 50 at most.
- **Solution:** Set `statusFilter` to `all` and turn on `returnAll`.

#### An incoming message is refused
- **Cause:** `incoming` only works in an inbox of type API.
- **Solution:** Use `outgoing`, or an API inbox.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
