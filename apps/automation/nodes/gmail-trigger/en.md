---
node_id: "gmail-trigger"
title: "Gmail - New Message Trigger"
description: "Poll Gmail and emit newly detected messages"
category: "Triggers & Ingress"
subcategory: "App & SaaS Webhooks"
version: "1.1.1"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - trigger
  - gmail
  - email
  - google
  - polling
related_nodes:
  - gmail
---

<!-- SECTION: header -->

# Gmail - New Message Trigger

> **Category:** Triggers & Ingress | **Subcategory:** App & SaaS Webhooks | **Type:** Trigger Node

Polls Gmail on an interval and emits messages not seen before.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->

## Overview

The **Gmail - New Message Trigger** node uses OAuth2 credentials to periodically list messages, tracks IDs in memory, and emits only newly discovered ones.

### Key Features

- Polling-based new message trigger
- Optional label and query filtering
- Warmup behavior to avoid emitting existing emails on first poll
- Metadata fallback on restricted scopes
- Error output emission for authentication/query scope issues

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->

## Configuration

### Parameters

| Parameter      | Type       | Required | Default                     | Description                                                        |
| -------------- | ---------- | -------- | --------------------------- | ------------------------------------------------------------------ |
| `clientId`     | `string`   | ✅ Yes   | —                           | Google OAuth client ID. Required — see *Why the credentials*        |
| `clientSecret` | `string`   | ✅ Yes   | —                           | Google OAuth client secret. Required                                |
| `redirectUri`  | `url`      | ❌ No    | `urn:ietf:wg:oauth:2.0:oob` | OAuth redirect URI. Leave empty for the out-of-band default         |
| `refreshToken` | `string`   | ✅ Yes   | —                           | OAuth refresh token identifying the mailbox to poll                 |
| `userId`       | `string`   | ✅ Yes   | `me`                        | Mailbox to poll. `me` is the mailbox the refresh token belongs to   |
| `labelIds`     | `string[]` | ❌ No    | —                           | Only emit messages carrying these label **IDs**, e.g. `INBOX`       |
| `q`            | `string`   | ❌ No    | —                           | Gmail search query. Not supported under metadata-only scopes        |
| `intervalMs`   | `number`   | ✅ Yes   | `15000`                     | Poll interval in milliseconds                                       |

### Why the credentials are required

A refresh token alone cannot authenticate. On every **poll** the node exchanges the
refresh token for a short-lived access token, and Google's token endpoint requires
`client_id` and `client_secret` in that exchange — so all three are mandatory.

`redirectUri` is only needed if your OAuth client requires a specific one. Left
empty, the trigger uses the out-of-band default (`urn:ietf:wg:oauth:2.0:oob`),
which is not itself a URL and so cannot be typed into the field.

### How to get the login values

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project and enable the **Gmail API**.
2. Set up the consent screen as **External**, and add the Gmail address to follow under **Test users**.
3. Under **Clients**, create a client of the type **Web application** with this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

4. Copy the **Client ID** and the **Client Secret**.
5. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
6. Enter this scope and click **Authorize APIs**. It lets the node read emails, but not send or delete them:

   ```
   https://www.googleapis.com/auth/gmail.readonly
   ```

7. Click **Exchange authorization code for tokens** and copy the **Refresh token**.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Finding label IDs

`labelIds` filters on label **IDs** (e.g. `Label_123`), not names. Run the
[Gmail](/docs/gmail) node's `listLabels` operation to get every label's `id` and
`name`. System labels use fixed IDs such as `INBOX`, `UNREAD`, and `STARRED`.

### Searching with `q`

`q` works like the search box of Gmail, so it also finds close matches. For example, `subject:fusion-test` also finds an email with the subject "Fusion Test updated". Add an If-Else node after the trigger if you need the exact subject.

### Choosing a poll interval

Each poll costs one API call, plus one more per new message discovered, against the
mailbox's quota. `intervalMs` is not lower-bounded, so a small value will burn quota
quickly — the 15s default is a reasonable floor for most mailboxes.

### Trigger Behavior

1. First poll runs in warmup mode and stores current message IDs.
2. Scheduled polls list messages (up to 50 each run).
3. New IDs are fetched in detail (`full`, with metadata fallback if needed).
4. Emits an array of new messages.
5. Emits to `error` output for known auth/scope errors.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->

## Inputs & Outputs

### Inputs

This is a trigger node and does not accept upstream input.

### Outputs

| Output    | Type     | Description                                    |
| --------- | -------- | ---------------------------------------------- |
| `success` | `array`  | Array of newly discovered, parsed Gmail messages |
| `error`   | `object` | Error payload: `{ error, reason }`             |

### Output Example

Each message is parsed into the **same shape the [Gmail](/docs/gmail) node's
`get` operation returns** — the trigger runs the same parser — so a downstream
node can treat both sources identically. Attachment bodies are fetched and filled
into `contentBase64` automatically; under the metadata-scope fallback
`gmail.reducedFormat` is `true` and attachment content is not fetched.

```jsonc
[
  {
    "subject": "…",
    "from": { "name": "…", "email": "…", "raw": "…" },
    "recipients": {
      "to": [{ "name": "…", "email": "…", "raw": "…" }],
      "cc": [],
      "bcc": [],
      "replyTo": []
    },
    "message": { "text": "…", "html": "…", "preview": "…" },
    "attachments": [
      {
        "fileName": "invoice.pdf",
        "mimeType": "application/pdf",
        "sizeBytes": 12345,
        "encoding": "base64",
        "contentBase64": "JVBERi0xLjQK…",
        "isInline": false
      }
    ],
    "gmail": {
      "messageId": "18f3f3abc123",
      "threadId": "18f3f3abc000",
      "labels": ["INBOX"],
      "date": "…",
      "internalDate": "…",
      "rfc822MessageId": "…",
      "reducedFormat": false
    }
  }
]
```

> **Note:** Some emails, such as automatic notifications, have only an HTML version. For these emails, `message.text` can contain HTML.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->

## Examples

### Trigger on new inbox emails

```json
{
  "clientId": "YOUR_CLIENT_ID",
  "clientSecret": "YOUR_CLIENT_SECRET",
  "refreshToken": "YOUR_REFRESH_TOKEN",
  "labelIds": ["INBOX"],
  "intervalMs": 15000
}
```

### Trigger unread support emails only

```json
{
  "clientId": "YOUR_CLIENT_ID",
  "clientSecret": "YOUR_CLIENT_SECRET",
  "refreshToken": "YOUR_REFRESH_TOKEN",
  "q": "to:support@example.com is:unread",
  "intervalMs": 30000
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->

## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Start when a Gmail message arrives
```

1. Open the **Gmail - New Message Trigger** node, fill in `clientId`, `clientSecret` and `refreshToken`, and save.
2. Start the workflow and wait about 30 seconds, so the first check is done.
3. Send an email with the subject `fusion-test` to this Gmail address.
4. The **Log** shows the new email after the next check.

Stop the workflow when you do not need it, because it keeps checking the mailbox.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->

## Troubleshooting

### Common Issues

#### Trigger stops with `invalid_grant`

The refresh token is not valid, was revoked, or has expired. In **Testing** mode it lasts 7 days. Create a new one and update the node.

#### `q` parameter rejected with metadata scope

OAuth scopes do not allow Gmail query filtering in metadata mode. Use broader scopes or remove `q`.

#### No messages emitted on start

Expected behavior: initial poll is warmup and does not emit existing emails.

#### My downstream node can't find `id` or `snippet` on the message

The trigger emits the **parsed** message shape, the same one the Gmail node's
`get` returns — the Gmail message ID is at `gmail.messageId`, and the preview is
at `message.preview`. Earlier versions of this page documented a flat
`{ id, threadId, snippet, body }` shape, which the node never actually emitted.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Gmail](/docs/gmail) – Act on the messages this trigger emits

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.1 | 2026-12-28 | Tested on Fusion. Added an example workflow and the steps to get the login values. Corrected the category |
| 1.1.0 | 2026-07-16 | Adds `redirectUri`, which the trigger accepted but never exposed — an OAuth client requiring a specific redirect URI could not be used. Every field now has a label, description, and placeholder. **Docs fix:** the documented output shape was wrong; the trigger emits the parsed message, not `{ id, threadId, snippet, body }`, and the output is `success`, not `output`. No config changes are required. |
| 1.0.0 | 2026-03-11 | Initial release |

<!-- /SECTION: changelog -->
