---
node_id: "zulip"
title: "Zulip"
description: "Send, read, edit and delete Zulip messages, and manage channels and topics."
category: "Data Transformation (ETL)"
subcategory: "zulip"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - zulip
  - chat
  - messages
  - channels
  - team
related_nodes:
  - slack
  - schedule-trigger
  - if-else
---

<!-- SECTION: header -->
# Zulip

> **Category:** Data Transformation (ETL) | **Subcategory:** zulip | **Type:** Action Node

Send and read messages in Zulip, and manage your channels. You need a free Zulip organization and a bot.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[Zulip](https://zulip.com) is a team chat app. Messages are sorted in **channels**, and each channel has **topics**. In the node, a channel is called a **stream**, which is its old name.

The **Zulip** node acts as a bot: the messages it sends appear under the name of the bot.

### Use Cases

- Send a message to your team when a workflow ends
- Create a channel for each new project
- Read the last messages of a channel

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Create a Bot

1. Create a free organization on [zulip.com/new](https://zulip.com/new/), or open yours.
2. Open your personal settings, then **Bots**.
3. Add a new bot, choose the **Generic bot** type and give it a name.
4. Copy the email and the API key of the bot into the node.

> ⚠️ Keep the API key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `sendMessage` | What to do, see below |
| `realm` | `string` | ✅ Yes | — | Address of your organization, e.g. `https://yourorg.zulipchat.com` |
| `email` | `string` | ✅ Yes | — | Email of the bot |
| `apiKey` | `string` | ✅ Yes | — | API key of the bot |
| `stream` | `string` | See below | — | Name of the channel |
| `streamId` | `string` | See below | — | ID of the channel |
| `topic` | `string` | See below | — | Topic of the message |
| `content` | `string` | See below | — | Text of the message |
| `toEmail` | `string` | See below | — | Email of the person who receives the private message. The bot must be allowed to see it |
| `messageId` | `string` | See below | — | ID of the message |
| `emojiName` | `string` | See below | — | Name of the emoji, e.g. `tada` |
| `description` | `string` | ❌ No | — | Description of the new channel |
| `limit` | `number` | ❌ No | `20` | Number of messages to read, from 1 to 5000 |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `sendMessage` | Sends a message to a channel | `stream`, `topic`, `content` |
| `sendPrivateMessage` | Sends a message to one person | `toEmail`, `content` |
| `getMessages` | Reads the last messages of a channel | `stream`, `limit` |
| `updateMessage` | Changes the text of a message | `messageId`, `content` |
| `deleteMessage` | Deletes a message | `messageId` |
| `addReaction` | Adds an emoji to a message | `messageId`, `emojiName` |
| `listStreams` | Lists the channels | — |
| `getStream` | Reads a channel | `stream` |
| `createStream` | Creates a channel | `stream`, `description` |
| `listTopics` | Lists the topics of a channel | `streamId` |

- **Message ID:** `sendMessage` returns it in `id`, and `getMessages` returns it for each message.
- **Channel ID:** `listStreams` and `getStream` return it in `stream_id`.

> ⚠️ The node cannot delete a channel. You can archive it in Zulip.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from Zulip, with `"result": "success"` |
| `error` | `Error` | Zulip refused the request |

### Main Fields of `success`

| Operation | Field | Content |
|-----------|-------|---------|
| `sendMessage` | `id`, `message_url` | ID and link of the new message |
| `getMessages` | `messages` | List of messages, with `id`, `content`, `sender_full_name`, `subject` (the topic) and `timestamp` |
| `listStreams` | `streams` | List of channels, with `name`, `stream_id` and `description` |
| `getStream` | `stream` | The channel |
| `createStream` | `subscribed` | The new channel |
| `listTopics` | `topics` | List of topics, with `name` and `max_id`, the ID of the last message |

`addReaction`, `updateMessage` and `deleteMessage` only confirm the change.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Send a Message

```json
{
  "operation": "sendMessage",
  "stream": "fusion-test",
  "topic": "Docs test",
  "content": "Hello from Fusion"
}
```

**Result:**

```json
{
  "result": "success",
  "msg": "",
  "id": 654844358,
  "message_url": "https://yourorg.zulipchat.com/#narrow/channel/669540-fusion-test/topic/Docs.20test/near/654844358"
}
```

### Example 2: Read the Messages of a Channel

```json
{
  "operation": "getMessages",
  "stream": "fusion-test",
  "limit": 20
}
```

**Result** (shortened):

```json
{
  "result": "success",
  "messages": [
    {
      "id": 654844358,
      "content": "<p>Hello from Fusion</p>",
      "timestamp": 1798159305,
      "subject": "Docs test",
      "sender_full_name": "fusion-test",
      "stream_id": 669540
    }
  ]
}
```

The text comes back in HTML.

### Example 3: List the Topics of a Channel

```json
{
  "operation": "listTopics",
  "streamId": "669540"
}
```

**Result:**

```json
{
  "result": "success",
  "msg": "",
  "topics": [
    { "name": "Docs test", "max_id": 654844358 }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Zulip channels
```

1. Open the **Zulip** node, fill in `realm`, `email` and `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows your channels.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Zulip API error 400 (BAD_REQUEST): Invalid message(s)`

**Cause:** The message in `messageId` does not exist, or it is already deleted.

**Solution:** Use `getMessages` to find the right ID.

#### `Zulip API error 400 (BAD_REQUEST): Invalid email '...'`

**Cause:** The bot does not find this email. Either nobody in your organization uses it, or the person hides their email. Zulip can hide it even if you typed the right address.

**Solution:** Check the address. If it is right, ask the person to open **Personal settings** → **Account & privacy** in Zulip, and to [change who can access their email address](https://zulip.com/help/configure-email-visibility) so that the bot can see it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Slack](/docs/slack) - Send messages with another chat app
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
