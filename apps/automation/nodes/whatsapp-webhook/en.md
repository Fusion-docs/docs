---
node_id: "whatsapp-webhook"
title: "WhatsApp Webhook"
description: "Start a workflow with every webhook event of your WhatsApp Business number (messages, statuses…) from the Meta WhatsApp Cloud API."
category: "triggers"
subcategory: "webhooks"
version: "1.1.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - whatsapp
  - meta
  - trigger
  - webhook
related_nodes:
  - whatsapp-trigger
  - whatsapp
---

<!-- SECTION: header -->
# WhatsApp Webhook

> **Category:** Triggers | **Type:** Trigger Node

Receive every webhook event of your WhatsApp Business number from the [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api), and start a workflow with the full payload.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **WhatsApp Webhook** node opens a webhook address that Meta calls. It answers Meta's verification request, then passes **each webhook body as is** to the workflow: incoming messages, delivery and read statuses, and the other fields you subscribe to.

It differs from [WhatsApp Trigger](/docs/whatsapp-trigger), which keeps only incoming messages and extracts their fields.

### Key Features

- **Webhook verification:** answers Meta's `hub.challenge` check
- **All events:** messages, `statuses` (sent, delivered, read, failed), and other subscribed fields
- **Raw payload:** the body sent by Meta, unchanged

### Use Cases

- Track whether your messages were delivered and read
- Log every WhatsApp event for audit
- Handle events that WhatsApp Trigger ignores

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `whatsappToken` | `string` | ✅ Yes* | **Verify token**: a secret text you choose, and type again in Meta as **Verify token** |

*Marked optional in the form, but **required in practice**: if it is empty, Meta's verification always fails with `403 Forbidden`, and Meta cannot be connected.

`whatsappToken` is not your Meta access token: it is only compared with the `hub.verify_token` sent by Meta.

### Address of the Node

```text
<Base URL>/whatsapp-webhook-<Node ID>
```

| Part | Where to find it |
|------|------------------|
| Base URL | The public address of the webhooks of your Fusion. On Fusion Cloud, it is `https://api.fusion-ai.com/orch/webhook` |
| Node ID | Open the node. The ID is shown at the top of the window, with a button to copy it |

The address is also written in the workflow logs when it starts: `WhatsApp Webhook registered at: …`.

### Meta Setup

1. **Start the workflow** first: the address exists only while the workflow runs.
2. In [Meta for Developers](https://developers.facebook.com), open your app → **WhatsApp → Configuration → Webhook → Edit**.
3. **Callback URL:** the address of the node. **Verify token:** the value of `whatsappToken`. Click **Verify and save**.
4. In **Webhook fields**, subscribe to the fields you need, e.g. **messages** (it also carries the statuses).

### Answers Sent to Meta

| Request | Answer |
|---------|--------|
| `GET` with `hub.mode=subscribe` and the right token | `200` with the challenge |
| `GET` with a wrong token | `403 Forbidden` |
| `GET` without `hub.mode` or `hub.verify_token` | `400 Bad Request` |
| `POST` with `object`, `entry` and `entry[0].changes` | `200` and the workflow starts |
| `POST` with another body | `400`, the workflow does not start |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None. This is a trigger node: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The webhook body sent by Meta, unchanged |
| `error` | `object` | `{ "error": "…" }` when the body cannot be processed |

### Output Example (delivery status)

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "102290129340398",
      "changes": [
        {
          "field": "messages",
          "value": {
            "messaging_product": "whatsapp",
            "metadata": { "display_phone_number": "15550001111", "phone_number_id": "123456789012345" },
            "statuses": [
              {
                "id": "wamid.HBgMMjEyNjAwMDAwMDAwFQIAERgSQ0Y5RjQ5",
                "status": "delivered",
                "timestamp": "1798365660",
                "recipient_id": "212600000000"
              }
            ]
          }
        }
      ]
    }
  ]
}
```

An incoming message has `value.messages` instead of `value.statuses`. Read the data with expressions such as `{{ input.entry[0].changes[0].value.statuses[0].status }}`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive WhatsApp webhook events
```

### How It Flows

1. **WhatsApp Webhook** receives an event from Meta.
2. **Log** shows the full payload.

Set the verify token, start the workflow, then configure the webhook in Meta.

### Common Patterns

- **WhatsApp Webhook → If (`statuses`) → Database**: store delivery and read statuses
- **WhatsApp Webhook → Log**: inspect the events while you build a workflow

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node does **not** check Meta's signature (`X-Hub-Signature-256`). Anyone who knows the address can send fake events. Keep the address private.
- The answer to Meta repeats the whole body received. Do not expose the address to other callers.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Meta says "The callback URL or verify token couldn't be validated"

**Cause:** `whatsappToken` is empty or different from the token typed in Meta, or the workflow is not running.

**Solution:** Fill `whatsappToken`, start the workflow, and type the same token in Meta.

#### The workflow does not start

**Cause:** No webhook field is subscribed, or the app is in development mode and the sender is not a test number.

**Solution:** Subscribe to **messages** in **Webhook fields**, and check the test numbers.

#### `400` for my own test requests

**Cause:** The body does not have `object`, `entry` and `entry[0].changes`.

**Solution:** Send a body with the same shape as Meta's (see the example above).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [WhatsApp Trigger](/docs/whatsapp-trigger) - Start a workflow on each incoming message, with extracted fields
- [WhatsApp](/docs/whatsapp) - Send WhatsApp messages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-31 | Initial release |
| 1.1.0 | 2026-12-27 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
