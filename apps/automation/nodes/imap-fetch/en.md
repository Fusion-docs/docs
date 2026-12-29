---
node_id: "imap-fetch"
title: "IMAP Fetch"
description: "Retrieve and parse emails from an IMAP mailbox."
category: "communication-messaging"
subcategory: "email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["imap-fetch"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# IMAP Fetch

> **Category:** Communication & Messaging | **Type:** Action Node

Retrieve and parse emails from an IMAP mailbox.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an isolated IMAP inbox containing a sample message. Set host, port, TLS, mailbox and scoped credentials. Select `UNSEEN`, set a small limit, and leave Mark as Read off if the messages should stay unread.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `host` | text | Yes | — | IMAP server hostname, for example imap.gmail.com. |
| `port` | number | Yes | `993` | IMAP port. Use 993 for SSL/TLS. |
| `tls` | boolean | Yes | `true` | Enable TLS/SSL. |
| `user` | text | Yes | — | Email username. |
| `password` | text | Yes | — | Email password or app password. |
| `mailbox` | text | Yes | `"INBOX"` | Mailbox/folder to search. |
| `criteria` | choice | Yes | `"UNSEEN"` | Which emails to fetch. Choices: `UNSEEN`, `ALL`, `SEEN`, `FLAGGED`. |
| `markAsRead` | boolean | Yes | `false` | Mark fetched emails as read on the server. |
| `limit` | number | Yes | `5` | Maximum number of emails to retrieve. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Fetch unread mail from an isolated inbox
```

Use an isolated IMAP inbox containing a sample message. Set host, port, TLS, mailbox and scoped credentials. Select `UNSEEN`, set a small limit, and leave Mark as Read off if the messages should stay unread.

Log shows parsed messages or an empty list when nothing matches.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
