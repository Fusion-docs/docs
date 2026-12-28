---
node_id: "telegram-bot"
title: "Telegram Bot"
description: "Send a text message to a Telegram chat, group or channel with your bot, using the Telegram Bot API."
category: "integrations"
subcategory: "messaging"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - telegram
  - bot
  - messaging
  - notifications
related_nodes:
  - telegram-webhook
  - slack
---

<!-- SECTION: overview -->
# Telegram Bot

> **Category:** Integrations · Messaging &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send a **text message** with your **Telegram bot** to a user, a group or a channel, through the Telegram Bot API (`sendMessage`). The text can be plain or formatted (HTML or Markdown), and can reply to an earlier message.

### Use Cases

- **Alerts:** Send a message to a team group when a workflow finds a problem.
- **Bots:** Answer users who write to your bot (with the **Telegram Webhook** trigger).
- **Channel posts:** Publish a daily summary to a channel.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | Yes | Bot token from **@BotFather** (`/newbot`), e.g. `123456789:AAE...`. |
| `chatId` | `string` | Yes* | Chat to send to: a user or group ID (e.g. `123456789`, groups are negative like `-1001234567890`) or a public channel `@mychannel`. |
| `message` | `string` | Yes* | Text to send (max 4096 characters). |
| `parseMode` | `enum` | No | `HTML`, `Markdown` or `MarkdownV2`. Empty = plain text. |
| `disableWebPagePreview` | `boolean` | No | Do not show link previews. |
| `disableNotification` | `boolean` | No | Send silently. |
| `replyToMessageId` | `number` | No | ID of a message in the same chat to reply to. |

\* Can also come from the input (see below).

### Values taken from the input

The input data **wins over the node settings** for these fields: `token`, `chatId`, `message`, `parseMode`, `disableWebPagePreview`, `disableNotification`, `replyToMessageId`. For the text:

1. if the input is a **string**, it is the message;
2. else `input.message` if present;
3. else the `message` setting;
4. else the whole input as JSON text.

So after a **Telegram Webhook**, use expressions to answer in the same chat: `chatId: {{ input.chat.id }}`.

### Before sending

- A user must **start** the bot (send it `/start`) before it can write to them.
- To post in a channel, add the bot as an **administrator** of the channel.
- To get a chat ID: write to the bot, then open `https://api.telegram.org/bot<token>/getUpdates` (only when no webhook is set) or use the **Telegram Webhook** output (`chat.id`).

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
| `success` | `object` | Result (below), **also used for errors** (`success: false`). |

#### Sent

```json
{
  "success": true,
  "messageId": 42,
  "chat": {
    "id": 123456789,
    "first_name": "Yassine",
    "type": "private"
  },
  "date": 1798453200,
  "message": "Workflow finished: 12 new orders",
  "response": {
    "ok": true,
    "result": {
      "message_id": 42,
      "chat": {
        "id": 123456789,
        "type": "private"
      },
      "date": 1798453200,
      "text": "Workflow finished: 12 new orders"
    }
  }
}
```

#### Failed

```json
{
  "success": false,
  "error": "Telegram API error: Bad Request: chat not found",
  "chatId": "123456789",
  "message": "Workflow finished: 12 new orders"
}
```

> **Errors do not go to the `error` output.** The node catches them and returns `success: false` on the normal output. Add an **If-Else** on `{{ input.success }}` to handle failures.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a Telegram message
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Telegram Bot Node:** Sends a message to a chat.
3. **Log Node:** Displays the result.

### Example Configurations

#### Notify a group

```json
{
  "token": "{{ secrets.TELEGRAM_BOT_TOKEN }}",
  "chatId": "-1001234567890",
  "message": "<b>Workflow finished</b>: 12 new orders",
  "parseMode": "HTML",
  "disableNotification": true
}
```

#### Reply to the user who wrote (after Telegram Webhook)

```json
{
  "token": "{{ secrets.TELEGRAM_BOT_TOKEN }}",
  "chatId": "{{ input.chat.id }}",
  "message": "Thanks, we got your message!",
  "replyToMessageId": "{{ input.messageId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the bot token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Anyone with the token controls the bot. If it leaks, revoke it in @BotFather (`/revoke`).
- The node writes its settings, **including the token**, to the server logs at each run. Keep log access restricted.
- The token can also be taken from the input (`input.token`): do not pass untrusted data straight into this node.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Telegram API error: Unauthorized`
- **Cause:** Wrong or revoked token.
- **Solution:** Copy the token again from @BotFather.

#### `Telegram API error: Bad Request: chat not found`
- **Cause:** Wrong `chatId`, or the user never started the bot, or the bot is not in the group or channel.
- **Solution:** Check the ID, send `/start` to the bot, add the bot to the group or as channel admin.

#### `Telegram API error: Forbidden: bot was blocked by the user`
- **Solution:** The user must unblock the bot.

#### `Telegram API error: Bad Request: can't parse entities`
- **Cause:** Invalid HTML or Markdown in the text (e.g. an unclosed tag, or `_`, `*`, `.` not escaped in `MarkdownV2`).
- **Solution:** Fix the formatting or leave `parseMode` empty.

#### `Telegram API error: Too Many Requests: retry after N`
- **Cause:** Sending too fast (about 30 messages per second overall, 20 per minute in one group).
- **Solution:** Slow down the loop.

#### The message is JSON text
- **Cause:** The input is an object without a `message` field and `message` is empty.
- **Solution:** Set `message`, or map the text into `input.message`.

#### The workflow continues after a failed send
- **Cause:** Errors are returned with `success: false` on the success output.
- **Solution:** Check `success` with an If-Else node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
