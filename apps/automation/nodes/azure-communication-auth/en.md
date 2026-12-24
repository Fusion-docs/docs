---
node_id: "azure-communication-auth"
title: "ACS Auth (Identity)"
description: "Create Azure Communication Services users and access tokens, refresh tokens, revoke them or delete users, to let apps use ACS chat and calling."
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
  - identity
  - tokens
related_nodes:
  - azure-communication-create-thread
  - azure-communication-chat-message-trigger
  - http-request
---

<!-- SECTION: overview -->
# ACS Auth (Identity)

> **Category:** Azure Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **identities** of **Azure Communication Services (ACS)**: create a user with an **access token**, get a new token for an existing user, **revoke** a user's tokens, or **delete** a user. ACS tokens let an app (web, mobile) or another node use ACS **chat** and **calling** (VoIP) as that user.

### Use Cases

- **App login:** Create an ACS user and token when someone signs up in your app.
- **Chat:** Get a token for the **ACS Create Chat Thread** and **ACS Chat Message Trigger** nodes (`userToken` mode).
- **Security:** Revoke the tokens of a user who left, or delete the user.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connectionString` | `string` | Yes | Connection string of the Communication Services resource: `endpoint=https://<name>.communication.azure.com/;accesskey=<key>`. In the Azure portal: **Communication Services resource → Settings → Keys**. |

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `createUserAndToken` (default), `getToken`, `revokeTokens` or `deleteUser`. |
| `userId` | `string` | getToken, revokeTokens, deleteUser | Yes | ACS user ID, e.g. `8:acs:1b5cc06b-..._0000001a-...`. |
| `scopes` | `array` | createUserAndToken, getToken | No | What the token allows: `chat`, `voip`, `chat.join`, `chat.join.limited`, `voip.join`. Default `["chat", "voip"]`. |

Tokens are valid for **24 hours**.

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
| `success` | `object` | See below. |
| `error` | `Error` | The Azure SDK error, e.g. `401` (wrong key) or `404` (unknown user). |

#### createUserAndToken

```json
{
  "user": {
    "communicationUserId": "8:acs:1b5cc06b-f352-4571-b1e6-d9b259b7c776_0000001a-2b3c-4d5e-6f70-8192a3b4c5d6"
  },
  "token": {
    "token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
    "expiresOn": "2026-12-25T12:00:00.000Z"
  }
}
```

#### getToken

```json
{
  "user": {
    "communicationUserId": "8:acs:1b5cc06b-..._0000001a-..."
  },
  "token": {
    "token": "eyJhbGciOiJSUzI1NiIsImtpZCI6...",
    "expiresOn": "2026-12-25T12:00:00.000Z"
  }
}
```

#### revokeTokens / deleteUser

```json
{
  "revoked": true,
  "userId": "8:acs:1b5cc06b-..._0000001a-..."
}
```

```json
{
  "deleted": true,
  "userId": "8:acs:1b5cc06b-..._0000001a-..."
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create an ACS user and token
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **ACS Auth Node:** Creates a user and a token.
3. **Log Node:** Displays the user ID.

### Example Configurations

#### New chat user

```json
{
  "connectionString": "{{ secrets.ACS_CONNECTION_STRING }}",
  "operation": "createUserAndToken",
  "scopes": [
    "chat"
  ]
}
```

#### New token for an existing user

```json
{
  "connectionString": "{{ secrets.ACS_CONNECTION_STRING }}",
  "operation": "getToken",
  "userId": "{{ input.acsUserId }}",
  "scopes": [
    "chat"
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the connection string in Fusion's **Secrets** vault: it gives full access to the ACS resource.

- The output contains **access tokens**: do not log them or send them to untrusted systems.
- Give each user only the scopes they need (e.g. `chat` without `voip`).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `401` / authentication error
- **Cause:** Wrong or rotated access key in the connection string.
- **Solution:** Copy the connection string again from **Keys**.

#### `userId is required for ...`
- **Cause:** `userId` is empty.
- **Solution:** Use the `communicationUserId` returned by `createUserAndToken`.

#### The token stops working
- **Cause:** Tokens expire after 24 hours, or they were revoked.
- **Solution:** Get a new one with `getToken`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
