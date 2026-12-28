---
node_id: "whatsapp"
title: "WhatsApp"
description: "Send WhatsApp messages (text, template, media, location, contacts) with the Meta WhatsApp Cloud API."
category: "communication"
subcategory: "messaging"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - whatsapp
  - meta
  - messaging
  - notifications
related_nodes:
  - whatsapp-trigger
  - whatsapp-webhook
---

<!-- SECTION: header -->
# WhatsApp

> **Category:** Communication | **Type:** Action Node

Send WhatsApp messages from a workflow with the [Meta WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **WhatsApp** node sends one message to one phone number, from your WhatsApp Business phone number. It calls `POST https://graph.facebook.com/<apiVersion>/<phoneNumberId>/messages`.

### Key Features

- **Nine message types:** `text`, `template`, `image`, `document`, `audio`, `video`, `sticker`, `location`, `contacts`
- **Media by link or ID:** a public URL, or the ID of a media uploaded to Meta
- **Values from the input:** each parameter can also come from the incoming data (see below)

### Use Cases

- Send an order confirmation or a delivery update
- Send an approved template message to start a conversation
- Reply to a message received by [WhatsApp Trigger](/docs/whatsapp-trigger)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | ✅ Yes | — | Meta access token (System User token or temporary token) |
| `phoneNumberId` | `string` | ✅ Yes | — | **Phone number ID** of the sender (not the phone number itself) |
| `apiVersion` | `string` | ❌ No | `v22.0` | Graph API version |
| `to` | `string` | ✅ Yes | — | Recipient phone number with country code, digits only, e.g. `212600000000` |
| `type` | `enum` | ❌ No | `text` | Message type (see the list above) |
| `text` | `object` | For `text` | — | `{ "body": "…", "preview_url": false }` |
| `template` | `object` | For `template` | — | `{ "name", "language": { "code" }, "components" }` |
| `image` / `document` / `audio` / `video` / `sticker` | `object` | For that type | — | `{ "link": "https://…" }` or `{ "id": "<media id>" }`, plus `caption` |
| `location` | `object` | For `location` | — | `{ "latitude", "longitude", "name", "address" }` (numbers for the coordinates) |
| `contacts` | `array` | For `contacts` | — | Contact cards, in the Meta format (`name`, `phones`, `emails`…) |

### Values from the Input

If the incoming data has a field with the same name (`accessToken`, `phoneNumberId`, `to`, `type`, `text`, `template`, `image`…), **it replaces the parameter**.

> Be careful when the input comes from [WhatsApp Trigger](/docs/whatsapp-trigger): its output has `type` and `text` fields, so the node would send back the type of the received message. Add a node in between that builds only the fields you want.

### Meta Setup

1. In [Meta for Developers](https://developers.facebook.com), create an app with the **WhatsApp** product.
2. In **WhatsApp → API Setup**, copy the **Phone number ID**.
3. Create a permanent token: **Business Settings → System Users → Generate token**, with the `whatsapp_business_messaging` permission.

Free-form messages (`text`, media…) can be sent only within 24 hours after the user's last message. Outside this window, use an approved `template`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Starts the node. Its fields replace the parameters with the same name. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Result of the send: `success`, `messageId`, `response`, `to`, `type`. **Also used when Meta refuses the message**, with `success: false` and `error`. |
| `error` | `Error` | Emitted only when a required value is missing or a message field is invalid, before the call to Meta |

> An error from Meta (wrong token, number not allowed, template not approved…) does **not** go to `error`: it comes out on `success` with `"success": false`. Check `success` after the node, for example with an If node.

### Output Example

```json
{
  "success": true,
  "messageId": "wamid.HBgMMjEyNjAwMDAwMDAwFQIAERgSQ0Y5RjQ5RjA2RkE1QkUwQjk3AA==",
  "response": {
    "messaging_product": "whatsapp",
    "contacts": [{ "input": "212600000000", "wa_id": "212600000000" }],
    "messages": [{ "id": "wamid.HBgMMjEyNjAwMDAwMDAwFQIAERgSQ0Y5RjQ5RjA2RkE1QkUwQjk3AA==" }]
  },
  "to": "212600000000",
  "type": "text"
}
```

### Output When Meta Refuses

```json
{
  "success": false,
  "error": "WhatsApp API error: Invalid OAuth access token - Cannot parse access token",
  "to": "212600000000",
  "type": "text"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Text Message

```json
{
  "accessToken": "{{ secrets.WHATSAPP_TOKEN }}",
  "phoneNumberId": "123456789012345",
  "to": "212600000000",
  "type": "text",
  "text": { "body": "Your order #1042 has been shipped." }
}
```

### Example 2: Template Message

```json
{
  "accessToken": "{{ secrets.WHATSAPP_TOKEN }}",
  "phoneNumberId": "123456789012345",
  "to": "212600000000",
  "type": "template",
  "template": {
    "name": "hello_world",
    "language": { "code": "en_US" }
  }
}
```

### Example 3: Document by Link

```json
{
  "accessToken": "{{ secrets.WHATSAPP_TOKEN }}",
  "phoneNumberId": "123456789012345",
  "to": "212600000000",
  "type": "document",
  "document": { "link": "https://example.com/invoice-1042.pdf", "caption": "Invoice #1042" }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a WhatsApp message
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **WhatsApp** sends the `hello_world` template to the recipient.
3. **Log** shows the result. Check `success` and `messageId`.

Set the token, the phone number ID and the recipient, then run the workflow.

### Common Patterns

- **WhatsApp Trigger → Function → WhatsApp**: reply to an incoming message
- **Database → WhatsApp**: send a reminder to each customer
- **WhatsApp → If (`success`)**: handle messages refused by Meta

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `accessToken is required to send WhatsApp messages` / `phoneNumberId is required …` / `to (recipient phone number) is required`

**Cause:** The value is empty in the parameters and in the input.

**Solution:** Fill it.

#### `text message requires text.body` (or `image requires link or id`, `location requires latitude and longitude numbers`…)

**Cause:** The field of the chosen `type` is missing or incomplete.

**Solution:** Fill the field that matches `type`. Coordinates must be numbers, not text.

#### `success: false` with `WhatsApp API error: …`

**Cause:** Meta refused the message. Common reasons: expired token, wrong phone number ID, recipient not in the test list (test numbers), 24-hour window closed, template not approved.

**Solution:** Read the message in `error`, then fix the setting in Meta.

#### The node sent another type than expected

**Cause:** The input has a `type` field (e.g. from WhatsApp Trigger), which replaces the parameter.

**Solution:** Remove that field before the node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [WhatsApp Trigger](/docs/whatsapp-trigger) - Start a workflow on each incoming message
- [WhatsApp Webhook](/docs/whatsapp-webhook) - Receive every WhatsApp webhook event

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
