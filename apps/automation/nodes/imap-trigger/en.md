---
node_id: "imap-trigger"
title: "IMAP Trigger"
description: "Triggers when a new unread email is detected in a mailbox."
category: "triggers-ingress"
subcategory: "app-saas-webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["imap-trigger"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# IMAP Trigger

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Triggers when a new unread email is detected in a mailbox.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a private test inbox. Set host, port, TLS, user credentials, mailbox and a poll interval. Start the trigger before sending one synthetic message to the inbox.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `host` | text | Yes | — | IMAP server hostname. |
| `port` | number | Yes | `993` | IMAP port. |
| `tls` | boolean | Yes | `true` | Enable TLS/SSL. |
| `user` | text | Yes | — | Email username. |
| `password` | text | Yes | — | Email password or app password. |
| `mailbox` | text | Yes | `"INBOX"` | Mailbox/folder to watch. |
| `pollInterval` | number | Yes | `60` | How often to check for new emails, in seconds. |
| `markAsProcessed` | boolean | Yes | `true` | Mark triggered emails as read so they do not trigger again. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: React to a new sample email
```

Use a private test inbox. Set host, port, TLS, user credentials, mailbox and a poll interval. Start the trigger before sending one synthetic message to the inbox.

Log shows the new unread message event.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
