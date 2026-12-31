---
node_id: "bluesky-trigger"
title: "Bluesky Trigger"
description: "Start a workflow on new Bluesky posts of an account or a search, and on mentions, replies, quotes, follows, likes and reposts of your account."
category: "triggers"
subcategory: "Bluesky"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - bluesky
  - social-media
  - trigger
  - polling
related_nodes:
  - bluesky
---

<!-- SECTION: overview -->
# Bluesky Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **on Bluesky activity**: a new post of an account, a new post matching a search, or a mention, reply, quote, new follower, like or repost of your account. Bluesky has no webhooks, so the node checks on a timer.

### Use Cases

- **Mentions to support:** When someone mentions your account, create a ticket or post the message in your team chat.
- **Brand monitoring:** When a new post matches your brand name or hashtag, save it to a spreadsheet.
- **Cross-posting:** When your account posts on Bluesky, share the post elsewhere.
- **New followers:** Welcome each new follower, or add them to a CRM.

### How it works

1. **Workflow starts:** The node logs in and reads the newest items. They are remembered: what exists already never starts the workflow.
2. **Every few minutes:** The node reads the newest items again, up to the first one it has already seen.
3. **The workflow runs** once per new item, oldest first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `identifier` | `string` | Yes | Handle (`alice.bsky.social`) or email of the account the node logs in with. Notification events are this account's. |
| `appPassword` | `string` | Yes | An app password, from **Settings → Privacy and security → App passwords**. Not the account password. |
| `serviceUrl` | `string` | No | The account's server. Leave empty for `https://bsky.social`. |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event` | `enum` | Yes | `newMention` | What starts the workflow (see below). |
| `actor` | `string` | No | | For `newPost`: the account to watch, by handle or DID. Empty: your own account. |
| `includeReplies` | `boolean` | No | `false` | For `newPost`: replies of the account start the workflow too. Reposts never do. |
| `query` | `string` | For `newSearchMatch` | | The search, with Bluesky's syntax, e.g. `"fusion ai"`, `#automation`, `from:alice.bsky.social`. |
| `intervalMinutes` | `number` | No | `2` | How often to check Bluesky, from 1 to 1440 minutes. |

| Event | When |
|-------|------|
| `newPost` | The watched account publishes a post. |
| `newSearchMatch` | A new post matches the search. |
| `newMention` | Your account is mentioned. |
| `newReply` | Someone replies to one of your posts. |
| `newQuote` | Someone quotes one of your posts. |
| `newFollower` | Someone follows your account. |
| `newLike` | Someone likes one of your posts. |
| `newRepost` | Someone reposts one of your posts. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new item (see below). |
| `error` | `object` | A check that failed while the workflow was running, as `{ name, message, status }`. Only the first failure of an outage is sent; the next successful check ends it. |

Problems when the workflow starts (wrong handle or app password, missing search) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `event` | The event, e.g. `newMention`. |
| `uri`, `cid` | The post's AT URI and CID (for notifications, the record that caused it: the reply, the like, the follow...). Use `uri` in the **Bluesky** node's `post` field. |
| `url` | The post's `bsky.app` link. `null` for likes, reposts and follows. |
| `text` | Text of the post (empty for likes, reposts and follows). |
| `author` | Who posted or acted: `{ did, handle, displayName }`. |
| `createdAt` | When it happened. |
| `replyTo` | For `newPost` and `newSearchMatch`: the AT URI of the post replied to, or `null`. |
| `subjectUri` | For notifications: the AT URI of your post that was liked, reposted, replied to or quoted. |
| `post` / `notification` | The whole item as Bluesky returns it. |

### Output Example

```json
{
  "event": "newMention",
  "uri": "at://did:plc:ragtjsm2j2vknwkz3zp4oxrd/app.bsky.feed.post/3lh5example9x",
  "cid": "bafyreihd3...",
  "url": "https://bsky.app/profile/bob.bsky.social/post/3lh5example9x",
  "text": "Thanks @acme.bsky.social for the quick fix!",
  "author": { "did": "did:plc:ragtjsm2j2vknwkz3zp4oxrd", "handle": "bob.bsky.social", "displayName": "Bob" },
  "subjectUri": null,
  "createdAt": "2026-12-31T09:12:44.000Z",
  "notification": { "reason": "mention", "isRead": false }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when your Bluesky account is mentioned
```

### How it flows

1. **Bluesky Trigger:** Starts the workflow when your account is mentioned.
2. **Log Node:** Displays the event.

### Example Configurations

#### Mentions of your account

```json
{
  "identifier": "acme.bsky.social",
  "appPassword": "{{ secrets.BLUESKY_APP_PASSWORD }}",
  "event": "newMention",
  "intervalMinutes": 2
}
```

#### New posts about a hashtag

```json
{
  "identifier": "acme.bsky.social",
  "appPassword": "{{ secrets.BLUESKY_APP_PASSWORD }}",
  "event": "newSearchMatch",
  "query": "#fusionai",
  "intervalMinutes": 5
}
```

To answer a mention, pass `{{ input.uri }}` to the **Bluesky** node's `replyToPost`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the app password in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only reads: it never posts or changes anything on the account.
- It logs in once and refreshes its session, so it does not hit Bluesky's login limit at every check.
- The app password and session tokens are never logged and are replaced by `[REDACTED]` if they show up in an error.
- When Bluesky limits requests, the node waits for the time Bluesky gives (or a minute) before checking again.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Bluesky error [401 ...]: Invalid identifier or password ...` when the workflow starts
- **Cause:** The handle or app password is wrong, or the app password was revoked.
- **Solution:** Create a new app password and update the secret.

#### `Bluesky Trigger: could not check for ...: Bluesky error [429 RateLimitExceeded] ...`
- **Cause:** Bluesky is limiting requests.
- **Solution:** The node pauses by itself. If it happens often, raise `intervalMinutes`.

#### Old posts did not start the workflow
- **Cause:** Items that exist when the workflow starts are remembered, not sent.
- **Solution:** This is expected: only items that appear after the start run the workflow.

#### A burst of posts was only partly received
- **Cause:** One check reads at most 150 new items.
- **Solution:** Lower `intervalMinutes` for a very busy search.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
