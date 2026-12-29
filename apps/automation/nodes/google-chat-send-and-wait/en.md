---
node_id: "google-chat-send-and-wait"
title: Send Message And Wait
description: Send a Google Chat message and wait for the first reply in its thread.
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
- polling
related_nodes:
- google-chat-message
- google-chat-message-trigger
- google-chat-space
---


<!-- SECTION: header -->

# Send Message And Wait

> **Category:** Integrations | **Type:** Action Node

Send a message to a Google Chat space and wait for the first reply in the same thread. Use the reply to continue a workflow that requires human input, such as a confirmation or acknowledgement.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- A Google Cloud project with the Google Chat API enabled and a configured Chat app.
- Authorized access to the target space.
- OAuth user credentials with permission to create and read messages (for example, `chat.messages.create` and `chat.messages.readonly`). A supported service account may also be configured using the permissions appropriate to its authentication mode.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `clientId` | string | No | — | OAuth client ID. |
| `clientSecret` | string | No | — | OAuth client secret. Store securely. |
| `refreshToken` | string | No | — | OAuth refresh token. Store securely. |
| `accessToken` | string | No | — | OAuth access token. Store securely. |
| `serviceAccountKey` | any | No | — | Service account JSON key. Store securely. |
| `parent` | string | Yes | — | Target space resource name, in the form `spaces/{space}`. |
| `text` | string | Yes | — | Message content to send. |
| `timeoutMs` | number | No | 30000 | Maximum time to wait for a reply, in milliseconds. |
| `pollIntervalMs` | number | No | 2000 | Interval between reply checks, in milliseconds. |

### Outputs

| Port | Description |
| --- | --- |
| Success | Expected reply information when the wait completes successfully. The exact successful response schema was not confirmed in the example. |
| Error | Error details if an operation fails. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Request an acknowledgement in Google Chat

```fusion-workflow
src: example.workflow.json
title: Send a message and wait for an acknowledgement
```

1. Connect Manual Trigger to Send Message And Wait.
2. Configure the Google Chat API and Chat app in your Google Cloud project. Authorize the scopes `https://www.googleapis.com/auth/chat.messages.create` and `https://www.googleapis.com/auth/chat.messages.readonly` using your project's OAuth client. Supply the access token securely.
3. Set Space to a demo space that you can access, and Text to `Please reply to this message to confirm receipt.`.
4. Set Timeout (ms) to `120000` and Poll Interval (ms) to `3000`.
5. Start the workflow. In Google Chat, reply in the same thread with `Message received successfully!`. Connect Success to Log to inspect the reply in an authorized environment.

**Expected behavior:** The node sends the message, waits for a reply in its thread, and returns the reply information.

**Example execution note:** The message appeared in Google Chat, but the node returned `Google Chat messages.create failed: Google Chat app not found`. The complete send-and-wait operation and the reply output could not be confirmed. The Log node is illustrative and was not executed separately.

No credentials or actual space identifiers are included in the repository graph. Enter your own settings before running the example.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Google Chat - Message](/docs/google-chat-message) – Create and manage messages.
- [Google Chat - New Message Trigger](/docs/google-chat-message-trigger) – Trigger a workflow when new messages arrive.
- [Google Chat - Space](/docs/google-chat-space) – Manage Chat spaces.

For authentication and setup, see [Configure a Google Chat app](https://developers.google.com/workspace/chat/configure-chat-api).

<!-- /SECTION: related -->
