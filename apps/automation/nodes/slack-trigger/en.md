---
node_id: "slack-trigger"
title: "Slack Trigger"
description: "Trigger workflows on Slack events — messages, reactions, channel changes, and member activity — using Slack Socket Mode"
category: "triggers"
subcategory: "communication"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - slack
  - trigger
  - events
  - real-time
  - socket-mode
related_nodes:
  - slack-action
  - function
  - kafka-trigger
---

<!-- SECTION: header -->
# Slack Trigger

> **Category:** Triggers | **Type:** Trigger Node

Listen to real-time Slack events using Socket Mode and trigger a workflow for each incoming event — messages, reactions, channel lifecycle events, and member activity.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Slack Trigger** node connects to Slack using the **Bolt SDK in Socket Mode**, which establishes a persistent WebSocket connection without requiring a public HTTPS endpoint. It listens for multiple event types simultaneously and emits a trigger output for each received event with a structured payload.

Bot messages are automatically filtered out to prevent feedback loops. An optional `channelId` filter limits events to a specific channel.

### Key Features

- **Socket Mode:** Real-time WebSocket connection — no public URL required
- **7 Event Types:** message, reaction_added, reaction_removed, channel_created, channel_deleted, member_joined_channel, member_left_channel
- **Channel Filter:** Optionally restrict triggers to a specific channel
- **Bot Message Filtering:** Messages from bots are automatically ignored
- **Structured Payloads:** Each event type has a consistent, typed output structure
- **Pause / Resume:** Stop and restart the WebSocket connection without losing configuration

### Use Cases

- Respond to incoming Slack messages with automated replies
- Trigger an approval workflow when a specific reaction is added
- Log channel membership changes for audit purposes
- Notify a system when a new Slack channel is created
- Build a Slack bot that reacts to user messages in real time

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Slack Bot Token (`xoxb-...`) — requires event subscription scopes |
| `signingSecret` | `string` | ✅ Yes | Slack App signing secret — found in **api.slack.com → Basic Information** |
| `appToken` | `string` | ✅ Yes | Slack App-level token (`xapp-...`) — required for Socket Mode, generate in **App-Level Tokens** |

### Filter Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `channelId` | `string` | ❌ No | — | If set, only message, reaction and member events from this channel trigger the workflow. `channel_created` and `channel_deleted` fire for every channel |

### Setting Up Slack Socket Mode

1. Go to **api.slack.com → Your App → Socket Mode** and enable it
2. Generate an **App-Level Token** with the `connections:write` scope — this is your `appToken`
3. In **Event Subscriptions**, subscribe to the events listed below
4. In **OAuth & Permissions**, add the required Bot Token Scopes
5. Install the app in your workspace and copy the `Bot User OAuth Token`

### Required Event Subscriptions & Scopes

| Event | Required Bot Scope |
|-------|--------------------|
| `message.channels` | `channels:history` |
| `message.groups` (private channels) | `groups:history` |
| `message.im` (direct messages) | `im:history` |
| `reaction_added` / `reaction_removed` | `reactions:read` |
| `channel_created` | `channels:read` |
| `channel_deleted` | `channels:read` |
| `member_joined_channel` / `member_left_channel` | `channels:read` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This is a trigger node — it activates automatically when a Slack event is received. It does not accept inputs from other nodes.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted for each received Slack event |
| `error` | `Error` | Emitted on WebSocket or Bolt SDK errors |

### Output Schemas by Event Type

**`message`** (new message posted by a user)
```json
{
  "operation": "message",
  "channel": "C08XXXXXXXX",
  "user": "U08XXXXXXXX",
  "text": "Can you run the staging deployment?",
  "ts": "1741600000.000100",
  "thread_ts": null,
  "event_ts": "1741600000.000100"
}
```

> Bot messages are automatically filtered — only human-posted messages are emitted.

**`reaction_added`**
```json
{
  "operation": "reaction_added",
  "user": "U08XXXXXXXX",
  "reaction": "white_check_mark",
  "channel": "C08XXXXXXXX",
  "message_ts": "1741600000.000100",
  "event_ts": "1741600010.000200"
}
```

**`reaction_removed`**
```json
{
  "operation": "reaction_removed",
  "user": "U08XXXXXXXX",
  "reaction": "x",
  "channel": "C08XXXXXXXX",
  "message_ts": "1741600000.000100",
  "event_ts": "1741600015.000300"
}
```

**`channel_created`**
```json
{
  "operation": "channel_created",
  "channel": "C09XXXXXXXX",
  "channel_name": "project-alpha",
  "creator": "U08XXXXXXXX",
  "event_ts": "1741600020"
}
```

**`channel_deleted`**
```json
{
  "operation": "channel_deleted",
  "channel": "C09XXXXXXXX",
  "event_ts": "1741600030000"
}
```

**`member_joined_channel`**
```json
{
  "operation": "member_joined_channel",
  "user": "U09YYYYYYYY",
  "channel": "C08XXXXXXXX",
  "channel_type": "C",
  "inviter": "U08XXXXXXXX",
  "event_ts": "1741600040.000500"
}
```

**`member_left_channel`**
```json
{
  "operation": "member_left_channel",
  "user": "U09YYYYYYYY",
  "channel": "C08XXXXXXXX",
  "channel_type": "C",
  "event_ts": "1741600050.000600"
}
```

| Field | Description |
|-------|-------------|
| `operation` | The event type that fired the trigger |
| `channel` | Slack channel ID where the event occurred |
| `user` | Slack user ID of the actor |
| `ts` / `event_ts` | Slack timestamp of the event (used to reference messages) |
| `thread_ts` | Thread timestamp if the message is part of a thread |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Listen to All Messages in a Channel

Trigger for every human message in channel `C08XXXXXXXX`.

**Configuration:**
```json
{
  "token": "xoxb-your-bot-token",
  "signingSecret": "your-signing-secret",
  "appToken": "xapp-your-app-token",
  "channelId": "C08XXXXXXXX"
}
```

**Output (on new message):**
```json
{
  "operation": "message",
  "channel": "C08XXXXXXXX",
  "user": "U08XXXXXXXX",
  "text": "deploy staging",
  "ts": "1741600000.000100",
  "thread_ts": null,
  "event_ts": "1741600000.000100"
}
```

---

### Example: Listen Across All Channels

Leave `channelId` empty to receive events from all channels the bot is a member of.

**Configuration:**
```json
{
  "token": "xoxb-your-bot-token",
  "signingSecret": "your-signing-secret",
  "appToken": "xapp-your-app-token"
}
```

---

### Example: React to Specific Reactions

Use a Function node after the trigger to filter for a specific reaction and act on it.

**Trigger Configuration:**
```json
{
  "token": "xoxb-your-bot-token",
  "signingSecret": "your-signing-secret",
  "appToken": "xapp-your-app-token",
  "channelId": "C08XXXXXXXX"
}
```

**Function node (filter + route):**
```js
if (input.operation !== 'reaction_added') return null;
if (input.reaction !== 'white_check_mark') return null;
return { approved: true, messageTs: input.message_ts, approver: input.user };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Log Slack events
```

### How It Flows

1. **Slack Trigger** listens to Slack in Socket Mode and fires for each event (message, reaction, channel or member event).
2. **Log** shows the event payload, e.g. `operation`, `channel`, `user` and `text`.

Set `token`, `signingSecret` and `appToken`, start the workflow, then post a message in a channel the bot is in.

### Common Patterns

- **Bot reply:** Slack Trigger (`message`) → Function (parse the text) → [Slack Action](/docs/slack-action) (`reply` with `threadTs` = `ts`)
- **Approval gate:** [Slack Action](/docs/slack-action) (post a request) → Slack Trigger (`reaction_added`) → Function (keep `reaction` = `white_check_mark`) → continue
- **Welcome message:** Slack Trigger (`member_joined_channel`) → [Slack Action](/docs/slack-action) (`send`)
- **Audit log:** Slack Trigger (any event) → database insert

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Node starts but never triggers

**Cause:** The Slack app is not subscribed to the relevant events, or the bot is not a member of the target channel.

**Solution:** In **api.slack.com → Event Subscriptions**, verify the required events are subscribed. Invite the bot to the target channel with `/invite @YourBot`.

#### `invalid_app_token` error

**Cause:** The `appToken` is missing or incorrect.

**Solution:** Generate an App-Level Token in **api.slack.com → Basic Information → App-Level Tokens** with the `connections:write` scope. The token must start with `xapp-`.

#### `signing_secret_verification_failed`

**Cause:** The `signingSecret` does not match the app's signing secret.

**Solution:** Copy the signing secret from **api.slack.com → Basic Information → App Credentials**.

#### Messages from some apps still trigger the workflow

**Cause:** The trigger skips messages that carry a `bot_id`. Messages from Slackbot or from some workflow apps carry a user ID instead.

**Solution:** Filter them after the trigger, for example with a Function node on `user` (Slackbot is `USLACKBOT`).

#### `channelId` filter not working

**Cause:** The channel ID format may be wrong (e.g. using a channel name instead of ID).

**Solution:** Channel IDs start with `C` (e.g. `C08XXXXXXXX`). Use the [Slack Action](/docs/slack-action) `channel → list` to retrieve the correct ID.

### Error Codes

| Code | Message | Solution |
|------|---------|----------|
| `invalid_auth` | Invalid Bot Token | Check `token` value and scopes |
| `invalid_app_token` | Invalid App-Level Token | Regenerate `appToken` with `connections:write` scope |
| `not_allowed_token_type` | Wrong token type | Use `xoxb-` for `token` and `xapp-` for `appToken` |
| `channel_not_found` | Channel not in bot's scope | Invite the bot to the channel |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Slack Action](/docs/slack-action) - Send messages, manage channels, upload files
- [Kafka Trigger](/docs/kafka-trigger) - Real-time event trigger via Kafka
- [Redis Subscribe](/docs/redis-subscribe) - Pub/Sub trigger via Redis

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-10 | Initial release |
| 1.0.1 | 2026-12-23 | Added example workflow, clarified the channel filter |

<!-- /SECTION: changelog -->
