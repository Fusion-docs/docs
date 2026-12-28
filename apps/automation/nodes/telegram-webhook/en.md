---
node_id: "telegram-webhook"
title: "Telegram Webhook"
description: "Start a workflow each time your Telegram bot receives a message, an edited message or a button press. The node registers the webhook with Telegram for you."
category: "integrations"
subcategory: "messaging"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - telegram
  - bot
  - webhook
  - trigger
  - messaging
related_nodes:
  - telegram-bot
  - webhook
---

<!-- SECTION: overview -->
# Telegram Webhook

> **Category:** Integrations · Messaging &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow each time your **Telegram bot** receives an update: a **message** (text, photo, document, voice, location…), an **edited message**, or a **button press** (callback query). When the workflow starts, the node registers its address with Telegram (`setWebhook`); when it stops, it removes it (`deleteWebhook`).

### Use Cases

- **Chatbots:** Answer users with an LLM node and the **Telegram Bot** node.
- **Support:** Create a ticket for each message sent to the bot.
- **Commands:** Run a workflow when someone sends `/report` to the bot.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `botToken` | `string` | Yes | Bot token from **@BotFather**, e.g. `123456789:AAE...`. |

Nothing else to set: the node uses the platform's webhook feature, builds the address `<platform webhook URL>/telegram-webhook-<node ID>` and gives it to Telegram with `setWebhook`.

### How the webhook works

- **One webhook per bot.** Starting the workflow replaces any webhook already set on this bot (another workflow, another tool). Use one bot per workflow.
- **No polling at the same time.** While a webhook is set, `getUpdates` does not work for this bot.
- **Pending messages are dropped.** The node sets `drop_pending_updates`: messages sent to the bot while the workflow was stopped are lost.
- **Stopping removes the webhook.** After `stop`, the bot no longer receives anything until the workflow starts again.
- **Groups:** by default a bot in a group only sees commands and replies to it. To get all messages, turn off privacy mode in @BotFather (`/setprivacy` → Disable).

Updates received: `message`, `edited_message`, `callback_query`, `channel_post`, `edited_channel_post` (channel posts come out with `type: "other"`).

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
| `success` | `object` | One item per update (below). |
| `error` | `object` | `Webhook capability not available` when the platform has no webhook feature. |

#### New message

```json
{
  "messageId": 57,
  "from": {
    "id": 123456789,
    "is_bot": false,
    "first_name": "Yassine",
    "username": "yassine_k",
    "language_code": "fr"
  },
  "chat": {
    "id": 123456789,
    "first_name": "Yassine",
    "username": "yassine_k",
    "type": "private"
  },
  "date": 1798453200,
  "text": "/report today",
  "raw": {
    "message_id": 57,
    "text": "/report today",
    "...": "..."
  },
  "update": {
    "update_id": 918273645,
    "message": {
      "...": "..."
    }
  }
}
```

Also present when the message has them: `caption`, `photo` (array of sizes), `document`, `audio`, `video`, `voice`, `videoNote`, `sticker`, `location`, `contact`, `replyToMessage`. Files only come as `file_id`: download them with the Bot API `getFile`.

#### Edited message

```json
{
  "type": "edited_message",
  "messageId": 57,
  "from": {
    "id": 123456789
  },
  "chat": {
    "id": 123456789,
    "type": "private"
  },
  "editDate": 1798453260,
  "text": "/report yesterday",
  "raw": {
    "...": "..."
  },
  "update": {
    "...": "..."
  }
}
```

#### Button press (inline keyboard)

```json
{
  "type": "callback_query",
  "id": "4382bfdwdsb323b2d9",
  "from": {
    "id": 123456789
  },
  "message": {
    "message_id": 60,
    "...": "..."
  },
  "data": "confirm_order_1024",
  "raw": {
    "...": "..."
  },
  "update": {
    "...": "..."
  }
}
```

New messages have **no `type` field**; edited messages, button presses and other updates have one. Answer in the same chat with `{{ input.chat.id }}` (or `{{ input.message.chat.id }}` for button presses).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Answer Telegram messages
```

### How it flows

1. **Telegram Webhook:** Starts the workflow each time the bot receives an update.
2. **Log Node:** Displays the update. Add a **Telegram Bot** node to answer.

### Example Configurations

#### Trigger settings

```json
{
  "botToken": "{{ secrets.TELEGRAM_BOT_TOKEN }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the bot token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node does not use Telegram's `secret_token` check: anyone who knows the webhook address can send fake updates. Do not trust `from.id` for sensitive actions without another check.
- If the platform does not give a base URL, the node falls back to a hard-coded development tunnel address. Make sure the platform webhook URL is configured.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The bot receives nothing
- **Cause 1:** `setWebhook` failed (wrong token, URL not HTTPS). The error is only written to the server logs.
- **Solution:** Open `https://api.telegram.org/bot<token>/getWebhookInfo`: check `url` and `last_error_message`.
- **Cause 2:** Another workflow or tool set its own webhook on the same bot afterwards.
- **Solution:** Use one bot per workflow.
- **Cause 3:** In a group, privacy mode hides normal messages.
- **Solution:** `/setprivacy` → Disable in @BotFather, then remove and re-add the bot to the group.

#### `Webhook capability not available`
- **Cause:** The platform running the workflow has no webhook feature.
- **Solution:** Run the workflow on the Fusion cloud.

#### Messages sent while the workflow was stopped are missing
- **Cause:** The node drops pending updates when it sets the webhook.
- **Solution:** Keep the workflow running.

#### `getUpdates` returns `Conflict: can't use getUpdates method while webhook is active`
- **Cause:** The webhook is set.
- **Solution:** Stop the workflow (it deletes the webhook) or call `deleteWebhook`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
