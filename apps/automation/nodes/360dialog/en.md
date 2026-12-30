---
node_id: "360dialog"
title: "360dialog"
description: "Send WhatsApp Business messages through 360dialog: text, media, buttons, lists and templates, mark as read, download media and check the number."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - 360dialog
  - whatsapp
  - whatsapp-business
  - messaging
  - templates
related_nodes:
  - whatsapp
  - avisaapi
  - twilio
---

<!-- SECTION: overview -->
# 360dialog

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send **WhatsApp Business** messages through **360dialog**, an official WhatsApp Business Solution Provider: text with link previews, media by URL, reply buttons, lists and approved templates. Mark inbound messages as read, download the files customers send you, and check the health of your number. A free **sandbox** lets you test sending to your own phone. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Customer service:** Answer customers on WhatsApp with text, buttons or a menu list.
- **Notifications:** Send order, delivery or appointment updates with approved templates (also outside the 24-hour window).
- **Documents:** Send an invoice PDF or a picture by URL.
- **Inbound files:** Download a photo or document a customer sent and pass it to OCR or storage.
- **Monitoring:** Check that the number can still send messages.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `message` | `sendText`, `sendMedia`, `sendButtons`, `sendList`, `sendTemplate`, `markAsRead` |
| `template` | `getAll` |
| `media` | `download` |
| `account` | `healthStatus` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `environment` | `enum` | No | `production` (default, `waba-v2.360dialog.io`) or `sandbox` (`waba-sandbox.360dialog.io`). |
| `apiKey` | `string` | Yes | 360dialog API key, sent as the `D360-API-KEY` header. Production: 360dialog Hub → WhatsApp Accounts → API Keys. Sandbox: send `START` on WhatsApp to +55 11 4673-3492 and the reply contains the key. |

The sandbox only sends to the number that requested the key (about 25 messages), and has no health status, template list or mark as read.

### Messages

| Parameter | Type | Operation | Description |
|-----------|------|-----------|-------------|
| `to` | `string` | all sends | Phone number in international format, e.g. `212600000000` (`+`, spaces, dashes removed), or a business-scoped user ID like `BR.13491208655302741918` (required). |
| `body` | `string` | sendText, sendButtons, sendList | Message text (required). |
| `previewUrl` | `boolean` | sendText | Show a preview of the first link. |
| `mediaType` | `enum` | sendMedia | `image` (default), `video`, `audio`, `document` or `sticker`. |
| `link` | `string` | sendMedia | Public HTTPS URL of the file (required). |
| `caption` | `string` | sendMedia | Caption (image, video, document). |
| `filename` | `string` | sendMedia | File name of a document. |
| `header` / `footer` | `string` | sendButtons, sendList | Header and footer text (max 60 characters). |
| `buttons` | `string` | sendButtons | Up to 3 buttons, comma-separated: `Yes, No` or with IDs `yes=Yes, no=No` (titles max 20 characters). |
| `listButton` | `string` | sendList | Label of the button that opens the list (max 20 characters). |
| `rows` | `string` | sendList | Up to 10 rows: `Pizza, Pasta`, or JSON `[{"section": "Food", "id": "pizza", "title": "Pizza", "description": "12 EUR"}]`. |
| `templateName` | `string` | sendTemplate | Approved template name (required). |
| `language` | `string` | sendTemplate | Language code, default `en`. |
| `bodyParams` | `string` | sendTemplate | Body variables in order, comma-separated (`Yassine, #1042`), or named in JSON (`{"name": "Yassine"}`). |
| `componentsJson` | `string` | sendTemplate | Full `components` array (header, buttons…), used instead of `bodyParams`. |
| `messageId` | `string` | markAsRead | ID of the inbound message (`wamid...`). |
| `typingIndicator` | `boolean` | markAsRead | Also show "typing…" (max 25 seconds). |

### Other

| Parameter | Type | Operation | Description |
|-----------|------|-----------|-------------|
| `mediaId` | `string` | media → download | ID of an inbound file (digits). Files can be downloaded for 30 days. |
| `limit` | `number` | template → getAll | Maximum number of templates (default 100). |

Button, list and text limits are checked before sending, so you get a clear error instead of WhatsApp error 131009.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` for lists. |
| `error` | `Error` | Missing or invalid field, or the 360dialog error with a hint (e.g. 131047: 24-hour window closed, send a template). |

Sends return `data.messageId` (`wamid...`), `data.waId` and the full answer. `media → download` returns `{ mediaId, mimeType, fileName, size, sha256, base64 }`.

#### Message → sendText

```json
{
  "success": true,
  "resource": "message",
  "operation": "sendText",
  "data": {
    "messageId": "wamid.HBgMMjEyNjY5MDMyNTAwFQIAERgS...",
    "waId": "212600000000",
    "messaging_product": "whatsapp",
    "contacts": [
      {
        "input": "212600000000",
        "wa_id": "212600000000"
      }
    ],
    "messages": [
      {
        "id": "wamid.HBgMMjEyNjY5MDMyNTAwFQIAERgS..."
      }
    ]
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Reply on WhatsApp with 360dialog
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **360dialog Node:** Sends the WhatsApp message.
3. **Log Node:** Displays the result.

### Example Configurations

#### Reply with text

```json
{
  "environment": "production",
  "apiKey": "{{ secrets.D360_API_KEY }}",
  "resource": "message",
  "messageOperation": "sendText",
  "to": "{{ input.from }}",
  "body": "Thanks {{ input.name }}, we got your message."
}
```

#### Ask with buttons

```json
{
  "environment": "production",
  "apiKey": "{{ secrets.D360_API_KEY }}",
  "resource": "message",
  "messageOperation": "sendButtons",
  "to": "{{ input.from }}",
  "body": "Confirm your order #1042?",
  "buttons": "yes=Confirm, no=Cancel"
}
```

#### Menu list

```json
{
  "environment": "production",
  "apiKey": "{{ secrets.D360_API_KEY }}",
  "resource": "message",
  "messageOperation": "sendList",
  "to": "{{ input.from }}",
  "body": "What do you need?",
  "listButton": "Menu",
  "rows": "Track order, Talk to an agent, Opening hours"
}
```

#### Order update template

```json
{
  "environment": "production",
  "apiKey": "{{ secrets.D360_API_KEY }}",
  "resource": "message",
  "messageOperation": "sendTemplate",
  "to": "{{ input.phone }}",
  "templateName": "order_update",
  "language": "fr",
  "bodyParams": "{{ input.name }}, {{ input.orderId }}"
}
```

#### Download an inbound photo

```json
{
  "environment": "production",
  "apiKey": "{{ secrets.D360_API_KEY }}",
  "resource": "media",
  "mediaOperation": "download",
  "mediaId": "{{ input.imageId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Anyone with the key can send messages from your business number and read inbound media.
- Only message customers who opted in; WhatsApp rates your number on blocks and reports.
- Inbound media and message texts are personal data: keep only what you need.
- A leaked sandbox key can be replaced by sending `NEW KEY` to the sandbox number.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `360dialog error (401)`
- **Cause:** Wrong key, or a sandbox key used in production (or the reverse).
- **Solution:** Check the key and `environment`.

#### `... [131047] ... send a template instead`
- **Cause:** The customer has not written to you in the last 24 hours.
- **Solution:** Use `sendTemplate` with an approved template.

#### `... [132001] ... not approved`
- **Cause:** The template does not exist in this language, or is not approved yet.
- **Solution:** Check the name and `language` with `template → getAll`.

#### `(404)` / `(403)` in the sandbox
- **Cause:** The sandbox has no health status, template list or mark as read, and only sends to your own number.
- **Solution:** Use a production number for these operations.

#### `Button title ... is too long` / `at most 3 reply buttons`
- **Cause:** WhatsApp limits (3 buttons, 20 characters per title, 10 list rows).
- **Solution:** Shorten the titles, or use a list message.

#### Media download fails
- **Cause:** The file is older than 30 days, or the media ID is wrong.
- **Solution:** Download inbound media soon after it arrives.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
