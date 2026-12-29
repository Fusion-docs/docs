---
node_id: "google-chat-update-message"
title: Update Message
description: Update an existing Google Chat message using its resource name.
category: integrations
subcategory: google
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- integration
- google-chat
- message
- update
related_nodes:
- google-chat-message
- google-chat-message-trigger
- google-chat-space
---


<!-- SECTION: header -->

# Update Message

> **Category:** Integrations | **Type:** Action Node

Update an existing Google Chat message by its resource name. Use this node to correct a message or refresh information already posted to a Chat space.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- A Google Cloud project with the Google Chat API enabled and a configured Chat app.
- Authorized access to the target message and permission to update it.
- OAuth user credentials authorized for `https://www.googleapis.com/auth/chat.messages`, or suitable supported app credentials.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `clientId` | string | No | — | OAuth client ID. |
| `clientSecret` | string | No | — | OAuth client secret; store securely. |
| `refreshToken` | string | No | — | OAuth refresh token; store securely. |
| `accessToken` | string | No | — | OAuth access token; store securely. |
| `serviceAccountKey` | any | No | — | Service account JSON key; store securely. |
| `name` | string | Yes | — | Existing message resource name, in the form `spaces/{space}/messages/{message}`. |
| `text` | string | No | — | Replacement message text. |
| `cardsJson` | string | No | — | JSON string for card content, subject to the applicable Chat API authentication requirements. |
| `updateMask` | string | No (UI) | — | Field mask identifying the fields to update. Use `text` when changing only the text. |

### Outputs

| Port | Description |
| --- | --- |
| Success | Updated message object, including its resource name, text, and available metadata such as the last update time. |
| Error | Error details if the update fails. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Update a previously sent message

```fusion-workflow
src: example.workflow.json
title: Update Google Chat message text
```

1. Connect Manual Trigger to Update Message.
2. Enable and configure the Chat API in a Google Cloud project. Authorize user OAuth credentials for `https://www.googleapis.com/auth/chat.messages` and provide a valid access token securely.
3. Set Name to the resource name of a message you previously sent in a demo space. Set Text to `Hello from Fusion Automation! Message updated successfully.`.
4. Set Update Mask to `text` and leave Cards JSON empty. Connect Success to Log to inspect the result in an authorized environment.
5. Start the workflow and verify that the existing message text has changed.

The original Manual Trigger → Update Message workflow returned the updated message object, including the new text and `lastUpdateTime`. The Log node illustrates downstream inspection and was not separately executed. The example contains no live credentials, actual message identifiers, or personal sender details.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Google Chat - Message](/docs/google-chat-message) – Create and manage messages.
- [Google Chat - New Message Trigger](/docs/google-chat-message-trigger) – Receive new message events.
- [Google Chat - Space](/docs/google-chat-space) – Manage Chat spaces.

See the [Google Chat update message API reference](https://developers.google.com/workspace/chat/api/reference/rest/v1/spaces.messages/update) for permissions and update behavior.

<!-- /SECTION: related -->
