---
node_id: "slack-action"
title: "Slack Action"
description: "Perform Slack operations: send and manage messages, manage channels, upload files, add reactions and read users"
category: "integrations"
subcategory: "communication"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - slack
  - messaging
  - communication
  - channels
  - action
related_nodes:
  - slack-trigger
  - slack
  - function
---

<!-- SECTION: header -->
# Slack Action

> **Category:** Integrations | **Type:** Action Node

Work with [Slack](https://slack.com) from a workflow: send, reply to and manage messages, manage channels, upload files, add reactions and read users.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Slack Action** node connects to the Slack Web API with a bot token. Pick a resource in `operation`, then the action in the matching sub-operation field:

| `operation` | Sub-operation field | Actions |
|-------------|---------------------|---------|
| `channel` | `channelOperation` | `create`, `rename`, `get`, `list`, `members`, `invite` |
| `message` | `messageOperation` | `send`, `update`, `delete`, `get`, `reply`, `list` |
| `file` | `fileOperation` | `upload`, `info`, `list`, `delete` |
| `reaction` | `reactionOperation` | `add`, `remove`, `list` |
| `user` | `userOperation` | `get`, `list`, `getStatus` |

When the workflow starts, the node checks the token with Slack. Each time it receives input, it runs the configured action and sends Slack's response on `success`.

### Key Features

- **Messages:** Send, edit, delete and read messages, and reply in threads
- **Channels:** Create public or private channels, rename them, read their details and members, invite people
- **Files:** Upload a file from a URL and share it in a channel, read file details, list and delete files
- **Reactions:** Add or remove one of 42 emoji reactions on a message
- **Users:** Read a user's profile, list workspace members, read a user's presence
- **Expressions:** Channel IDs, text, timestamps, file and user fields accept expressions such as `{{input.ts}}`

### Use Cases

- Send alerts and notifications to a channel
- Reply in a thread to keep related updates together
- Create a channel and invite the team when a project starts
- Share a generated report as a file
- Mark a message with ✅ when a task is done
- Look up a user before routing a request

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Main Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Slack bot token (`xoxb-...`) of your Slack app |
| `operation` | `enum` | ✅ Yes | `channel`, `message`, `file`, `reaction` or `user` |

### Token

1. Create an app at [api.slack.com/apps](https://api.slack.com/apps).
2. Under **OAuth & Permissions**, add the bot scopes your actions need (see the table below).
3. Install the app in your workspace and copy the **Bot User OAuth Token** (`xoxb-...`).
4. Invite the bot to each channel it works in: `/invite @YourBot`.

| Actions | Bot scopes |
|---------|-----------|
| `message` → `send`, `reply`, `update`, `delete` | `chat:write` |
| `message` → `get`, `list` | `channels:history` (`groups:history` for private channels) |
| `channel` → `get`, `list`, `members` | `channels:read` (`groups:read` for private channels) |
| `channel` → `create`, `rename`, `invite` | `channels:manage` (`groups:write` for private channels) |
| `file` → `upload`, `delete` | `files:write` |
| `file` → `info`, `list` | `files:read` |
| `reaction` → `add`, `remove` | `reactions:write` |
| `reaction` → `list` | `reactions:read` |
| `user` → `get`, `list`, `getStatus` | `users:read` |

### Channel Settings (`operation: channel`)

| Field | Type | Description |
|-------|------|-------------|
| `channelOperation` | `enum` | `create`, `rename`, `get`, `list`, `members` or `invite` |
| `channelId` | `string` | ID of the channel, e.g. `C012AB3CD` |
| `channelName` | `string` | Name of the new channel: lowercase, no spaces, e.g. `project-updates` |
| `isPrivate` | `boolean` | Create a private channel instead of a public one |
| `newName` | `string` | New name of the channel: lowercase, no spaces |
| `inviteUserIds` | `string` | User IDs to invite, separated by commas, e.g. `U012AB3CD,U045EF6GH` |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `create` | `conversations.create` | `channelName`, `isPrivate` |
| `rename` | `conversations.rename` | `channelId`, `newName` |
| `get` | `conversations.info` | `channelId` |
| `list` | `conversations.list` | — (first page of public channels) |
| `members` | `conversations.members` | `channelId` |
| `invite` | `conversations.invite` | `channelId`, `inviteUserIds` |

### Message Settings (`operation: message`)

| Field | Type | Description |
|-------|------|-------------|
| `messageOperation` | `enum` | `send`, `update`, `delete`, `get`, `reply` or `list` |
| `messageChannelId` | `string` | ID of the channel or conversation that holds the message, e.g. `C012AB3CD` |
| `text` | `string` | Text of the message. Slack formatting such as `*bold*` and `<@U012AB3CD>` mentions works |
| `messageMessageTs` | `string` | Timestamp (`ts`) of the message, its ID in Slack, e.g. `1712345678.123456` |
| `threadTs` | `string` | Timestamp (`ts`) of the message to reply to |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `send` | `chat.postMessage` | `messageChannelId`, `text` |
| `reply` | `chat.postMessage` (in thread) | `messageChannelId`, `threadTs`, `text` |
| `update` | `chat.update` | `messageChannelId`, `messageMessageTs`, `text` |
| `delete` | `chat.delete` | `messageChannelId`, `messageMessageTs` |
| `get` | `conversations.history` | `messageChannelId`, `messageMessageTs` (returns that one message in `messages`) |
| `list` | `conversations.history` | `messageChannelId` (latest messages first) |

The `ts` of a sent message comes back in the response of `send` and `reply`. Use it to update, delete, react to or reply to that message later.

### File Settings (`operation: file`)

| Field | Type | Description |
|-------|------|-------------|
| `fileOperation` | `enum` | `upload`, `info`, `list` or `delete` |
| `fileUrl` | `string` | `http(s)` address of the file to upload. The node downloads it, then uploads it to Slack |
| `fileName` | `string` | Name the file gets in Slack, e.g. `report.pdf` |
| `fileChannelId` | `string` | Channel to share the uploaded file in, or to list the files of |
| `fileId` | `string` | ID of the file in Slack, e.g. `F012AB3CD` |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `upload` | `files.uploadV2` | `fileUrl`, `fileName`, `fileChannelId` |
| `info` | `files.info` | `fileId` |
| `list` | `files.list` | `fileChannelId` (files uploaded by the bot) |
| `delete` | `files.delete` | `fileId` |

### Reaction Settings (`operation: reaction`)

| Field | Type | Description |
|-------|------|-------------|
| `reactionOperation` | `enum` | `add`, `remove` or `list` |
| `reactionChannelId` | `string` | ID of the channel that holds the message |
| `reactionMessageTs` | `string` | Timestamp (`ts`) of the message to react to |
| `reaction` | `enum` | Emoji to add or remove (list below) |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `add` | `reactions.add` | `reactionChannelId`, `reactionMessageTs`, `reaction` |
| `remove` | `reactions.remove` | `reactionChannelId`, `reactionMessageTs`, `reaction` |
| `list` | `reactions.list` | — (items the bot reacted to) |

Available emojis: `thumbsup` · `thumbsdown` · `heart` · `fire` · `star` · `eyes` · `tada` · `rocket` · `white_check_mark` · `heavy_check_mark` · `x` · `warning` · `bulb` · `clap` · `pray` · `raised_hands` · `muscle` · `100` · `ok_hand` · `point_right` · `point_left` · `point_up` · `point_down` · `plus_one` · `minus_one` · `smile` · `joy` · `laughing` · `heart_eyes` · `thinking_face` · `face_with_monocle` · `confused` · `disappointed` · `slightly_frowning_face` · `cry` · `rage` · `scream` · `boom` · `zap` · `hourglass_flowing_sand` · `clock` · `alarm_clock`

### User Settings (`operation: user`)

| Field | Type | Description |
|-------|------|-------------|
| `userOperation` | `enum` | `get`, `list` or `getStatus` |
| `userUserId` | `string` | ID of the Slack user, e.g. `U012AB3CD` |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `get` | `users.info` | `userUserId` |
| `list` | `users.list` | — |
| `getStatus` | `users.getPresence` | `userUserId` (returns `presence`: `active` or `away`) |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions, e.g. `{{input.ts}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Slack's response to the action |
| `error` | `object` | Emitted when Slack returns an error |

### Output Example (`message` → `send`)

```json
{
  "ok": true,
  "channel": "C012AB3CD",
  "ts": "1712345678.123456",
  "message": {
    "type": "message",
    "text": "Hello from Fusion! :wave:",
    "user": "U045EF6GH",
    "bot_id": "B067GH8IJ",
    "ts": "1712345678.123456"
  }
}
```

### Output Example (`user` → `getStatus`)

```json
{
  "ok": true,
  "presence": "active"
}
```

See [Slack API methods](https://api.slack.com/methods) for the full response of each method.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send a Message

```json
{
  "token": "xoxb-your-bot-token",
  "operation": "message",
  "messageOperation": "send",
  "messageChannelId": "C012AB3CD",
  "text": "✅ Deployment to production completed."
}
```

### Example: Reply in a Thread

```json
{
  "token": "xoxb-your-bot-token",
  "operation": "message",
  "messageOperation": "reply",
  "messageChannelId": "C012AB3CD",
  "threadTs": "{{input.ts}}",
  "text": "All tests passed."
}
```

### Example: Create a Private Channel and Invite People

**Step 1, create the channel:**
```json
{
  "token": "xoxb-your-bot-token",
  "operation": "channel",
  "channelOperation": "create",
  "channelName": "project-{{input.projectId}}",
  "isPrivate": true
}
```

**Step 2, invite people (the channel ID comes from step 1):**
```json
{
  "token": "xoxb-your-bot-token",
  "operation": "channel",
  "channelOperation": "invite",
  "channelId": "{{input.channel.id}}",
  "inviteUserIds": "U012AB3CD,U045EF6GH"
}
```

### Example: Add a Reaction

```json
{
  "token": "xoxb-your-bot-token",
  "operation": "reaction",
  "reactionOperation": "add",
  "reactionChannelId": "C012AB3CD",
  "reactionMessageTs": "{{input.ts}}",
  "reaction": "white_check_mark"
}
```

### Example: Upload a Report

```json
{
  "token": "xoxb-your-bot-token",
  "operation": "file",
  "fileOperation": "upload",
  "fileUrl": "{{input.reportUrl}}",
  "fileName": "weekly-report.pdf",
  "fileChannelId": "C012AB3CD"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a message with Slack Action
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Slack Action** sends a message to a channel (`message` → `send`).
3. **Log** shows Slack's response, including the message `ts`.

Set `token` and `messageChannelId` before running it.

### Common Patterns

- **Alerts:** Schedule or monitoring → Function (build the text) → Slack Action (`send`)
- **Follow-up in thread:** Slack Action (`send`) → … → Slack Action (`reply` with `threadTs` = the first message's `ts`)
- **Bot replies:** [Slack Trigger](/docs/slack-trigger) (`message`) → Slack Action (`reply`)
- **Project setup:** Slack Action (`channel` → `create`) → Slack Action (`channel` → `invite`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to initialize Slack client: ...`

**Cause:** Slack refused the token when the workflow started.

**Solution:** Use the bot token (`xoxb-...`) from **OAuth & Permissions**, and reinstall the app after changing its scopes.

#### `not_in_channel` or `channel_not_found`

**Cause:** The channel ID is wrong, or the bot is not a member of the channel.

**Solution:** Invite the bot with `/invite @YourBot`. Use `channel` → `list` to find channel IDs.

#### `missing_scope`

**Cause:** The bot lacks a scope the action needs.

**Solution:** Add the scope from the table in **Token** above, then reinstall the app.

#### `message_not_found`

**Cause:** The timestamp does not match a message in that channel.

**Solution:** Take the `ts` from the response of `send` or `reply`, or from `message` → `list`.

#### `Channel ID is required`, `Message timestamp is required`, ...

**Cause:** A field the action needs is empty.

**Solution:** Fill in the fields listed for the action in **Configuration**.

#### `File upload failed: ...`

**Cause:** The file could not be downloaded from `fileUrl`, or Slack refused the upload.

**Solution:** Check that the URL is reachable and the bot has `files:write`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Slack Trigger](/docs/slack-trigger) - Start a workflow from Slack events
- [Slack](/docs/slack) - Slack node with more actions (direct messages, user groups, Block Kit)
- [Function](/docs/function) - Build message text from workflow data
- [Slack API methods](https://api.slack.com/methods) - Full reference of each method's response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-10 | Initial release |
| 1.0.1 | 2026-12-23 | Aligned with the node code, added example workflow |

<!-- /SECTION: changelog -->
