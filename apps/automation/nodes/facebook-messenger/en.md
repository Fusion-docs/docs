---
node_id: "facebook-messenger"
title: "Facebook Messenger"
description: "Reply to a Messenger conversation with a text message from a Facebook Page."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: [meta, facebook, messenger]
related_nodes: [instagram-for-business, facebook-graph]
---

<!-- SECTION: header -->
# Facebook Messenger

> **Category:** Communication & Messaging → Chat & Collaboration | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Send one reply to a person who messaged your Page. Use the sender ID from an incoming Messenger event for that same Page. This action sends messages only.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | What to enter |
| --- | --- |
| `accessToken` | Page access token with messaging permission. |
| `pageId` | Numeric ID of the sending Facebook Page. |
| `recipientId` | Page-scoped ID (PSID) of the person who contacted the Page. |
| `message` | Nonempty reply text. Use a fixed message or map text from an earlier step. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each run sends one text reply using the `RESPONSE` messaging type. The response includes `recipient_id` and `message_id`. If the reply fails, check that the token and recipient belong to the same Page.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Message your Page from a test account first. Configure the Page token, Page ID and the test sender’s PSID. Enter “Thanks for your message” and run once. Check the message ID in the log.

```fusion-workflow
src: example.workflow.json
title: Send a test Messenger reply
```
<!-- /SECTION: examples -->

<!-- SECTION: related -->
## Related

- [Instagram for Business](/docs/instagram-for-business)
- [Facebook Graph API](/docs/facebook-graph)
<!-- /SECTION: related -->
