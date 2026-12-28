---
node_id: "whatsapp-trigger"
title: "WhatsApp Trigger"
description: "Start a workflow for each message received on your WhatsApp Business number (Meta WhatsApp Cloud API)."
category: "triggers"
subcategory: "webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - whatsapp
  - meta
  - trigger
  - webhook
related_nodes:
  - whatsapp
  - whatsapp-webhook
---

<!-- SECTION: header -->
# WhatsApp Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow each time a user sends a message to your WhatsApp Business number, through the [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api) webhooks.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **WhatsApp Trigger** node opens a webhook address that Meta calls for each event on your number. It answers Meta's verification request, keeps only **incoming messages**, and runs the workflow once per message with the main fields already extracted (`from`, `text`, `type`, `msgId`…).

Other events (delivery and read statuses, etc.) are ignored. To receive them, use [WhatsApp Webhook](/docs/whatsapp-webhook).

### Key Features

- **Webhook verification:** answers Meta's `hub.challenge` check
- **One run per message:** a webhook with several messages starts several runs
- **Ready-to-use fields:** sender, text, type, media, location, contacts

### Use Cases

- Build a WhatsApp chatbot or an AI assistant
- Create a support ticket from a customer message
- Save the messages received in a database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | ✅ Yes | **Verify token**: a secret text you choose, and type again in Meta as **Verify token** |

> Despite its name, `accessToken` is **not** your Meta access token: it is only compared with the `hub.verify_token` sent by Meta during verification. Choose a random text, e.g. `fusion-wa-7f3k9`.

### Address of the Node

```text
<Base URL>/whatsapp-trigger-<Node ID>
```

| Part | Where to find it |
|------|------------------|
| Base URL | The public address of the webhooks of your Fusion. On Fusion Cloud, it is `https://api.fusion-ai.com/orch/webhook` |
| Node ID | Open the node. The ID is shown at the top of the window, with a button to copy it |

The address is also written in the workflow logs when it starts: `WhatsApp Trigger webhook registered at: …`.

### Meta Setup

1. **Start the workflow** first: the address exists only while the workflow runs.
2. In [Meta for Developers](https://developers.facebook.com), open your app → **WhatsApp → Configuration → Webhook → Edit**.
3. **Callback URL:** the address of the node. **Verify token:** the value of `accessToken`. Click **Verify and save**.
4. In **Webhook fields**, subscribe to **messages**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None. This is a trigger node: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One incoming message (see below) |
| `error` | `object` | `{ "error": "…" }` when the webhook body cannot be read |

### Output Structure (`success`)

| Field | Type | Description |
|-------|------|-------------|
| `from` | `string` | Phone number of the sender, e.g. `212600000000` |
| `text` | `string` | Text of the message (only for `text` messages) |
| `msgId` | `string` | ID of the message (`wamid.…`) |
| `timestamp` | `string` | Unix time in seconds, as text |
| `type` | `string` | `text`, `image`, `document`, `audio`, `video`, `sticker`, `location`, `contacts`, `interactive`, `button`… |
| `contacts` | `array` | Profile of the sender (`profile.name`, `wa_id`) |
| `metadata` | `object` | Your number: `display_phone_number`, `phone_number_id` |
| `image` / `document` / `audio` / `video` / `sticker` | `object` | Media info (`id`, `mime_type`, `caption`…), for that type |
| `location` | `object` | `latitude`, `longitude`, `name`, `address` |
| `contacts_data` | `array` | Contact cards sent by the user |
| `raw` | `object` | The full message object from Meta |

### Output Example

```json
{
  "from": "212600000000",
  "text": "Hello, where is my order?",
  "msgId": "wamid.HBgMMjEyNjAwMDAwMDAwFQIAEhggQjU0RjQ0",
  "timestamp": "1798365600",
  "type": "text",
  "contacts": [{ "profile": { "name": "Sara" }, "wa_id": "212600000000" }],
  "metadata": { "display_phone_number": "15550001111", "phone_number_id": "123456789012345" },
  "raw": {
    "from": "212600000000",
    "id": "wamid.HBgMMjEyNjAwMDAwMDAwFQIAEhggQjU0RjQ0",
    "timestamp": "1798365600",
    "type": "text",
    "text": { "body": "Hello, where is my order?" }
  }
}
```

Media come as an `id`: download them with the Graph API (`GET /<media id>` with your Meta token) if you need the file.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive WhatsApp messages
```

### How It Flows

1. **WhatsApp Trigger** receives a message from Meta.
2. **Log** shows the message fields.

Set the verify token, start the workflow, then configure the webhook in Meta.

### Common Patterns

- **WhatsApp Trigger → AI Agent → WhatsApp**: answer messages automatically
- **WhatsApp Trigger → If (`type`)**: handle text and media differently
- **WhatsApp Trigger → Database**: keep a history of conversations

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node does **not** check Meta's signature (`X-Hub-Signature-256`). Anyone who knows the address can send fake messages. Keep the address private and do not trust the content for sensitive actions without other checks.
- Use a long random verify token.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Meta says "The callback URL or verify token couldn't be validated"

**Cause:** The workflow is not running, the address is wrong, or the verify token differs from `accessToken`.

**Solution:** Start the workflow, check the address in the logs, and type the same token in Meta.

#### The workflow does not start when a message arrives

**Cause:** The **messages** field is not subscribed, or the app is in development mode and the sender is not a test number.

**Solution:** Subscribe to **messages** in **Webhook fields**, and add the sender to the test numbers (or publish the app).

#### `text` is empty

**Cause:** The message is not a text (image, button…).

**Solution:** Read `type`, then the matching field, or `raw`.

#### Delivery or read statuses are not received

**Cause:** The node keeps only incoming messages.

**Solution:** Use [WhatsApp Webhook](/docs/whatsapp-webhook).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [WhatsApp](/docs/whatsapp) - Send WhatsApp messages
- [WhatsApp Webhook](/docs/whatsapp-webhook) - Receive every WhatsApp webhook event

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
