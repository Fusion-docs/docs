---
node_id: "slack"
title: "Slack"
description: "Work with Slack from a workflow: channels, files, messages, reactions, users and user groups, through the Slack Web API."
category: "Communication"
subcategory: "Slack"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - slack
  - chat
  - messaging
  - channels
  - notifications
  - collaboration
related_nodes:
  - slack-action
  - slack-trigger
  - function
---

<!-- SECTION: header -->
# Slack

> **Category:** Communication | **Subcategory:** Slack | **Type:** Action Node

Work with [Slack](https://slack.com) from a workflow: send and manage messages, manage channels and direct messages, upload files, add reactions, and read users and user groups.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node calls the [Slack Web API](https://api.slack.com/methods) with the `@slack/web-api` client and a Slack app token. Choose a resource in `operation`, then the action in that resource's settings:

| `operation` | Actions |
|-------------|---------|
| `message` (default) | `send`, `update`, `delete`, `get`, `reply`, `list`, `search` |
| `channel` | `archive`, `unarchive`, `create`, `rename`, `get`, `list`, `history`, `replies`, `invite`, `join`, `kick`, `leave`, `members`, `setTopic`, `setPurpose`, `open`, `close` |
| `file` | `upload`, `info`, `list`, `delete` |
| `reaction` | `add`, `remove`, `list` |
| `user` | `get`, `list`, `getProfile`, `getStatus`, `updateProfile` |
| `userGroup` | `create`, `update`, `enable`, `disable`, `list`, `get` |

When the workflow starts, the node connects to Slack with the token and checks it (`api.test`). Each execution then makes one Slack call and returns Slack's response.

### Key Features

- **42 actions** on six Slack resources
- **Rich messages:** plain text with Slack formatting, or Block Kit layouts
- **Threads:** reply to a message, read a thread's replies
- **Values from the input:** every setting can also come from the incoming data
- **One node for everything:** no separate node per action

### Use Cases

- Post alerts, reports or approvals to a channel from any workflow
- Reply in a thread when a ticket or an order changes
- Create a channel for each new project and invite the team
- Search past messages, or read a channel's history, for an LLM to summarise
- Keep a user group in sync with a team in another tool

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Main Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `token` | `string` | Yes | — | Slack bot token (`xoxb-...`) of your Slack app |
| `operation` | `enum` | No | `message` | Resource to work on: `channel`, `file`, `message`, `reaction`, `user` or `userGroup` |
| `message` | `object` | — | — | Settings for `message` (shown when `operation` is `message`) |
| `channel` | `object` | — | — | Settings for `channel` |
| `file` | `object` | — | — | Settings for `file` |
| `reaction` | `object` | — | — | Settings for `reaction` |
| `user` | `object` | — | — | Settings for `user` |
| `userGroup` | `object` | — | — | Settings for `userGroup` |

Each settings object has its own `operation` field (the action) and the fields that action uses. The builder only shows the fields of the selected action.

### Token

Create a Slack app at [api.slack.com/apps](https://api.slack.com/apps), add the scopes your actions need under **OAuth & Permissions**, install the app in the workspace and copy the **Bot User OAuth Token**. Examples of scopes:

| Actions | Scopes |
|---------|--------|
| Send, update, delete messages | `chat:write` |
| Read messages and history | `channels:history`, `groups:history` |
| Manage channels | `channels:manage`, `channels:read`, `groups:write` |
| Files | `files:write`, `files:read` |
| Reactions | `reactions:write`, `reactions:read` |
| Users | `users:read`, `users.profile:read` |
| User groups | `usergroups:write`, `usergroups:read` |

Slack's `search.messages` method (`message` → `search`) is available with a user token (`xoxp-...`) that has the `search:read` scope.

To post in a channel, the app must be a member of it: invite it with `/invite @your-app`, or use `channel` → `join`.

> ⚠️ Store the token as a workflow secret and never save a real token inside a workflow file.

### Message Settings (`operation: message`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | `send`, `update`, `delete`, `get`, `reply`, `list` or `search` |
| `channelId` | `string` | ID of the channel or conversation, e.g. `C012AB3CD` |
| `messageTs` | `string` | Timestamp (`ts`) of the message, its ID in Slack, e.g. `1712345678.123456` |
| `threadTs` | `string` | Timestamp of the message to reply to |
| `text` | `string` | Text of the message. Slack formatting such as `*bold*` and `<@U012AB3CD>` mentions works |
| `blocks` | `string` | Block Kit layout of the message, as a JSON array |
| `userId` | `string` | User whose messages to list |
| `count` | `number` | Number of messages to return |
| `page` | `number` | Page of results, starting at 1 |
| `searchQuery` | `string` | Text to search for, with Slack search syntax, e.g. `invoice in:#finance` |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `send` | `chat.postMessage` | `channelId`, `text` and/or `blocks`, optional `threadTs` |
| `update` | `chat.update` | `channelId`, `messageTs`, `text` and/or `blocks` |
| `delete` | `chat.delete` | `channelId`, `messageTs` |
| `get` | `conversations.history` (the message at `messageTs`) | `channelId`, `messageTs` |
| `reply` | `chat.postMessage` in the thread | `channelId`, `threadTs`, `text` and/or `blocks` |
| `list` | `conversations.history` | `channelId`, `count` |
| `search` | `search.messages` | `searchQuery`, `count` |

`send`, `update` and `reply` need `text`, `blocks`, or both.

### Channel Settings (`operation: channel`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | Action on the channel (see below) |
| `channelId` | `string` | ID of the channel, e.g. `C012AB3CD` |
| `name` | `string` | Name of the new channel: lowercase, no spaces, e.g. `project-updates` |
| `isPrivate` | `boolean` | Create a private channel |
| `teamId` | `string` | Workspace to create the channel in (Enterprise Grid only) |
| `newName` | `string` | New name of the channel |
| `topic` | `string` | New topic |
| `purpose` | `string` | New description of the channel |
| `messageTs` | `string` | Timestamp of a thread's first message |
| `userIds` | `string[]` | User IDs to invite |
| `userId` | `string` | User to remove, or to open a direct message with |
| `directMessageId` | `string` | ID of the direct message to close, e.g. `D012AB3CD` |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `create` | `conversations.create` | `name`, `isPrivate`, `teamId` |
| `get` | `conversations.info` | `channelId` |
| `list` | `conversations.list` | — |
| `history` | `conversations.history` | `channelId` |
| `replies` | `conversations.replies` | `channelId`, `messageTs` |
| `members` | `conversations.members` | `channelId` |
| `rename` | `conversations.rename` | `channelId`, `newName` |
| `setTopic` | `conversations.setTopic` | `channelId`, `topic` |
| `setPurpose` | `conversations.setPurpose` | `channelId`, `purpose` |
| `invite` | `conversations.invite` | `channelId`, `userIds` |
| `kick` | `conversations.kick` | `channelId`, `userId` |
| `join` | `conversations.join` | `channelId` |
| `leave` | `conversations.leave` | `channelId` |
| `archive` | `conversations.archive` | `channelId` |
| `unarchive` | `conversations.unarchive` | `channelId` |
| `open` | `conversations.open` (direct message) | `userId` |
| `close` | `conversations.close` (direct message) | `directMessageId` |

### File Settings (`operation: file`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | `upload`, `info`, `list` or `delete` |
| `fileId` | `string` | ID of the file, e.g. `F012AB3CD` |
| `channelId` | `string` | Channel to share the uploaded file in, or to list the files of |
| `fileUrl` | `string` | File to upload |
| `fileName` | `string` | Name the file gets in Slack, e.g. `report.pdf` |
| `title` | `string` | Title shown above the file |
| `initialComment` | `string` | Message posted with the file |
| `altText` | `string` | Description of an image for screen readers |
| `blocks` | `string` | Block Kit layout posted with the file, as a JSON array |
| `count` | `number` | Number of files per page |
| `page` | `number` | Page of results, starting at 1 |
| `userId` | `string` | Only list the files of this user |
| `teamId` | `string` | Only list the files of this workspace (Enterprise Grid only) |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `upload` | `files.uploadV2` | `fileUrl`, `fileName`, `channelId`, `initialComment`, `altText`, `blocks` |
| `info` | `files.info` | `fileId` |
| `list` | `files.list` | `channelId`, `userId`, `count`, `page`, `teamId` |
| `delete` | `files.delete` | `fileId` |

For `list`, `userId` and `teamId` default to the token's own user and workspace.

### Reaction Settings (`operation: reaction`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | `add`, `remove` or `list` |
| `channelId` | `string` | Channel that holds the message |
| `messageTs` | `string` | Timestamp of the message |
| `reaction` | `string` | Emoji name without colons, e.g. `thumbsup` or `white_check_mark` |
| `userId` | `string` | User whose reactions to list |
| `count` | `number` | Number of reactions per page |
| `page` | `number` | Page of results, starting at 1 |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `add` | `reactions.add` | `channelId`, `messageTs`, `reaction` |
| `remove` | `reactions.remove` | `channelId`, `messageTs`, `reaction` |
| `list` | `reactions.list` | `userId` (default: the token's own user), `count`, `page` |

### User Settings (`operation: user`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | `get`, `list`, `getProfile`, `getStatus` or `updateProfile` |
| `userId` | `string` | ID of the Slack user, e.g. `U012AB3CD` |
| `includeLocale` | `boolean` | Also return the user's language setting |
| `profileJson` | `string` | Profile fields to change, as a JSON object, e.g. `{"status_text": "In a meeting"}` |
| `count` | `number` | Number of users to return |
| `teamId` | `string` | Only list the users of this workspace (Enterprise Grid only) |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `get` | `users.info` | `userId` |
| `list` | `users.list` | `count`, `teamId` |
| `getProfile` | `users.profile.get` | `userId` |
| `getStatus` | `users.getPresence` (`active` or `away`) | `userId` |
| `updateProfile` | `users.profile.set` | `userId`, `profileJson` |

### User Group Settings (`operation: userGroup`)

| Field | Type | Description |
|-------|------|-------------|
| `operation` | `enum` | `create`, `update`, `enable`, `disable`, `list` or `get` |
| `userGroupId` | `string` | ID of the user group, e.g. `S012AB3CD` |
| `name` | `string` | Name of the group, e.g. `Marketing team` |
| `handle` | `string` | Mention name, without `@`, e.g. `marketing` |
| `description` | `string` | What the group is for |
| `includeUsers` | `boolean` | Also return the members of each group |
| `count` | `number` | Number of groups to return |
| `page` | `number` | Page of results, starting at 1 |
| `teamId` | `string` | Workspace of the group (Enterprise Grid only) |

| Action | Slack method | Fields used |
|--------|--------------|-------------|
| `create` | `usergroups.create` | `name`, `handle`, `description`, `teamId` |
| `update` | `usergroups.update` | `userGroupId`, `name`, `handle`, `description`, `teamId` |
| `enable` | `usergroups.enable` | `userGroupId` |
| `disable` | `usergroups.disable` | `userGroupId` |
| `list` | `usergroups.list` | `includeUsers` |
| `get` | `usergroups.list`, then the group with `userGroupId` | `userGroupId` |

### Values from the Input

Every resource setting can also come from the incoming data, using the same structure as the configuration. A value found in the input is used before the configured one. For example, with `operation: message` and `message.operation: send` configured, this input sends its own text to its own channel:

```json
{
  "message": {
    "channelId": "C012AB3CD",
    "text": "Order #1042 has shipped :package:"
  }
}
```

The top-level `operation` and the `token` always come from the configuration.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Starts the call. Its fields can override the configured settings (see above). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Slack's response to the call |
| `error` | `Error` | The call failed. The message starts with `Slack operation failed:` |

### Output Example (`message` → `send`)

```json
{
  "ok": true,
  "channel": "C012AB3CD",
  "ts": "1766484000.123456",
  "message": {
    "type": "message",
    "text": "Daily report is ready :white_check_mark:",
    "user": "U0APPBOT1",
    "bot_id": "B012AB3CD",
    "ts": "1766484000.123456"
  }
}
```

Keep `ts`: it is the message's ID, used by `update`, `delete`, `reply` and reactions.

`userGroup` → `get` returns the user group object itself (`id`, `name`, `handle`, `description`…).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send a Message

```yaml
token: "{{secrets.SLACK_BOT_TOKEN}}"
operation: "message"
message:
  operation: "send"
  channelId: "C012AB3CD"
  text: "Daily report is ready :white_check_mark:"
```

### Example: Reply in a Thread

```yaml
operation: "message"
message:
  operation: "reply"
  channelId: "C012AB3CD"
  threadTs: "{{input.ts}}"
  text: "Done, the order has been shipped."
```

### Example: Block Kit Message

```yaml
operation: "message"
message:
  operation: "send"
  channelId: "C012AB3CD"
  text: "New order"
  blocks: '[{"type":"section","text":{"type":"mrkdwn","text":"*New order* #1042 — 3 items"}}]'
```

`text` is used for notifications when `blocks` is set.

### Example: Create a Private Channel and Invite People

First node:

```yaml
operation: "channel"
channel:
  operation: "create"
  name: "project-apollo"
  isPrivate: true
```

Second node, with the new channel's ID from the first node's output:

```yaml
operation: "channel"
channel:
  operation: "invite"
  channelId: "{{input.channel.id}}"
  userIds: ["U012AB3CD", "U045EF6GH"]
```

### Example: Add a Reaction

```yaml
operation: "reaction"
reaction:
  operation: "add"
  channelId: "C012AB3CD"
  messageTs: "1766484000.123456"
  reaction: "white_check_mark"
```

### Example: Set a User's Status Text

```yaml
operation: "user"
user:
  operation: "updateProfile"
  userId: "U012AB3CD"
  profileJson: '{"status_text": "In a meeting", "status_emoji": ":calendar:"}'
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a Slack message
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Slack** sends a message to a channel (`message` → `send`).
3. **Log** shows Slack's response, including the message `ts`.

Set `token` and `channelId` before running it.

### Common Patterns

- **Alerts:** Monitoring or schedule → Function (build the text) → Slack (`send`)
- **Follow-up in thread:** Slack (`send`) → … → Slack (`reply` with the first message's `ts`)
- **Summaries:** Slack (`channel` → `history`) → LLM (summarise) → Slack (`send`)
- **Project setup:** Slack (`channel` → `create`) → Slack (`channel` → `invite`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to connect to Slack API. Please check your token.` / `invalid_auth`

**Cause:** The token is missing, wrong or revoked.

**Solution:** Copy the Bot User OAuth Token again from your Slack app, and check that the secret resolves.

#### `Slack operation failed: An API error occurred: not_in_channel`

**Cause:** The app is not a member of the channel.

**Solution:** Invite the app in Slack (`/invite @your-app`), or run `channel` → `join` first.

#### `Slack operation failed: An API error occurred: missing_scope`

**Cause:** The token lacks a scope the action needs.

**Solution:** Add the scope in the Slack app's **OAuth & Permissions**, then reinstall the app.

#### `Slack operation failed: An API error occurred: channel_not_found`

**Cause:** Wrong `channelId`, or a private channel the app cannot see.

**Solution:** Copy the ID from the channel details in Slack (it starts with `C` or `G`), and add the app to private channels.

#### `... is required for ...` (e.g. `Channel ID is required for sending`)

**Cause:** A field the action needs is empty in both the configuration and the input.

**Solution:** Fill the field shown in the message.

#### `Slack operation failed: An API error occurred: not_allowed_token_type`

**Cause:** The action needs another token type — `search.messages` needs a user token (`xoxp-`).

**Solution:** Use a user token with the needed scope for that node.

#### `Slack operation failed: An API error occurred: ratelimited`

**Cause:** Too many calls in a short time.

**Solution:** Space out executions.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `invalid_auth` / `Failed to connect to Slack API` | Bad token | Check the token |
| `not_in_channel` | App not in the channel | Invite the app or `join` |
| `missing_scope` | Scope missing | Add the scope, reinstall |
| `channel_not_found` | Wrong ID or no access | Check the ID |
| `message_not_found` | Wrong `messageTs` | Use the `ts` returned by Slack |
| `ratelimited` | Too many calls | Slow down |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Slack Action](/docs/slack-action) - Slack actions node
- [Slack Trigger](/docs/slack-trigger) - Start a workflow from Slack events
- [Function](/docs/function) - Build message text or Block Kit JSON
- [Slack API methods](https://api.slack.com/methods) - Full reference of each method's response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
