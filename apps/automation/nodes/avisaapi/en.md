---
node_id: "avisaapi"
title: "Avisa API"
description: "Send WhatsApp messages, media and link previews through Avisa API, check numbers, write to groups and check the connection."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - avisaapi
  - whatsapp
  - messaging
  - notifications
  - brazil
related_nodes:
  - whatsapp
  - twilio
---

<!-- SECTION: overview -->
# Avisa API

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send **WhatsApp** messages through **Avisa API**, a Brazilian WhatsApp notification platform: text, media by URL, Base64 images, documents and audio, and messages with a link preview. Check whether a number is on WhatsApp, list your groups and write to them, and check that your WhatsApp is connected. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Notifications:** Send order, appointment or payment reminders on WhatsApp.
- **Documents:** Send an invoice or a report (PDF) produced earlier in the workflow.
- **Team alerts:** Post a message to a WhatsApp group when something happens (new lead, failed job).
- **Data quality:** Check that a phone number is on WhatsApp before saving or messaging it.
- **Monitoring:** Check the instance status and alert when the phone is disconnected.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `message` | `sendText`, `sendMedia`, `sendImage`, `sendDocument`, `sendAudio`, `sendPreview` |
| `contact` | `checkNumber` |
| `group` | `getAll`, `sendText` |
| `instance` | `status`, `qr` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | No | Avisa API address. Default `https://www.avisaapi.com.br/api`. |
| `apiToken` | `string` | Yes | Token of your Avisa API instance, sent as `Authorization: Bearer`. |

Create an account on **avisaapi.com.br**, connect your WhatsApp (dashboard → **Gerar QR Code**, then scan it from WhatsApp → Settings → Linked devices) and copy the token of the instance. During the free trial, Avisa adds *"Mensagem enviada via avisaapi.com.br"* at the end of every message.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | `message` (default), `contact`, `group` or `instance`. |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `messageOperation`. |

### Messages

| Parameter | Type | Operation | Description |
|-----------|------|-----------|-------------|
| `number` | `string` | all, checkNumber | Recipient in international format with country code, e.g. `5511999999999` or `212600000000`. Spaces, `+`, brackets and dashes are removed. A WhatsApp ID (`...@s.whatsapp.net`) is kept as is. |
| `message` | `string` | sendText (required), sendMedia, sendImage, sendDocument, sendPreview | Text, or caption of the file. |
| `mediaType` | `enum` | sendMedia | `image` (default), `video`, `audio` or `document`. |
| `fileUrl` | `string` | sendMedia | Public URL of the file (required). Avisa downloads it: the server must allow it. |
| `fileName` | `string` | sendMedia, sendDocument | File name, e.g. `invoice.pdf`. Required for sendDocument; for sendMedia it is taken from the URL when empty. |
| `image` | `string` | sendImage, sendPreview | Image as Base64 (raw or `data:image/png;base64,...`). Required: the picture for sendImage, the thumbnail for sendPreview. |
| `document` | `string` | sendDocument | Document as Base64 (required). |
| `audio` | `string` | sendAudio | Audio as Base64, sent as a voice message (required). |
| `urlSite` | `string` | sendPreview | Link of the preview (required). Put the link in `message` too. |
| `title` / `description` | `string` | sendPreview | Title and description of the preview card. |

### Groups

| Parameter | Type | Operation | Description |
|-----------|------|-----------|-------------|
| `groupId` | `string` | sendText | Group ID from **group → getAll**; `@g.us` is added when missing (required). |
| `message` | `string` | sendText | Text to post (required). |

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
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` when `data` is a list. `data` is the Avisa answer. |
| `error` | `Error` | Missing field, or the Avisa error, e.g. `Avisa API error (422): Validation error (fileName: ...)`. |

`checkNumber` adds `isWhatsAppNumber` (`true` / `false`) to the answer; a number that is not on WhatsApp is not an error.

#### Message → sendText (shortened)

```json
{
  "success": true,
  "resource": "message",
  "operation": "sendText",
  "data": {
    "status": true,
    "message": "Message sent successfully",
    "data": {
      "number": "5511999999999@s.whatsapp.net",
      "message": "Your order #1042 has shipped.",
      "response": {
        "code": 200,
        "data": {
          "Details": "Sent"
        }
      }
    }
  }
}
```

#### Instance → status (shortened)

```json
{
  "success": true,
  "resource": "instance",
  "operation": "status",
  "data": {
    "status": true,
    "data": {
      "code": 200,
      "data": {
        "Connected": true,
        "LoggedIn": true,
        "Jid": "5511999999999:40@s.whatsapp.net"
      }
    }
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
title: Send a WhatsApp message
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Avisa API Node:** Sends the WhatsApp message.
3. **Log Node:** Displays the result.

### Example Configurations

#### Send a text

```json
{
  "apiToken": "{{ secrets.AVISA_TOKEN }}",
  "resource": "message",
  "messageOperation": "sendText",
  "number": "{{ input.phone }}",
  "message": "Hello {{ input.name }}, your order #{{ input.orderId }} has shipped."
}
```

#### Send an invoice PDF

```json
{
  "apiToken": "{{ secrets.AVISA_TOKEN }}",
  "resource": "message",
  "messageOperation": "sendDocument",
  "number": "{{ input.phone }}",
  "document": "{{ input.pdfBase64 }}",
  "fileName": "invoice-1042.pdf",
  "message": "Your invoice"
}
```

#### Send an image by URL

```json
{
  "apiToken": "{{ secrets.AVISA_TOKEN }}",
  "resource": "message",
  "messageOperation": "sendMedia",
  "number": "{{ input.phone }}",
  "mediaType": "image",
  "fileUrl": "https://example.com/promo.png",
  "message": "New offer!"
}
```

#### Check a number

```json
{
  "apiToken": "{{ secrets.AVISA_TOKEN }}",
  "resource": "contact",
  "contactOperation": "checkNumber",
  "number": "{{ input.phone }}"
}
```

#### Post to a group

```json
{
  "apiToken": "{{ secrets.AVISA_TOKEN }}",
  "resource": "group",
  "groupOperation": "sendText",
  "groupId": "120363012345678901",
  "message": "New lead: {{ input.name }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Anyone with the token can send messages from your WhatsApp number.
- Only message people who agreed to it: WhatsApp can ban numbers that send unwanted messages.
- Phone numbers and message texts are personal data: do not log more than needed.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Avisa API error (401)` / `(403)`
- **Cause:** Wrong or expired token.
- **Solution:** Copy the token again from the Avisa dashboard.

#### Messages fail, or `instance → status` shows `Connected: false`
- **Cause:** The WhatsApp phone is disconnected.
- **Solution:** In the dashboard click **Gerar QR Code** and scan it again (or use **instance → qr**).

#### `instance → qr` fails with `(500)`
- **Cause:** WhatsApp is already connected: Avisa gives a QR code only while it is not.
- **Solution:** Nothing to do; check **instance → status**.

#### `Validation error` on sendMedia
- **Cause:** A field is missing, usually the file name.
- **Solution:** Set `fileName`, or use a URL that ends with the file name.

#### `Failed to send media`
- **Cause:** Avisa could not download the file from `fileUrl` (private link, blocked server, redirect).
- **Solution:** Use a public direct link, or send the file as Base64 with sendImage / sendDocument.

#### `Failed to send preview message`
- **Cause:** No thumbnail was given.
- **Solution:** Set `image` (Base64).

#### `checkNumber` returns `isWhatsAppNumber: false` for a valid number
- **Cause:** Wrong format (missing country code), or the number connected to the instance itself.
- **Solution:** Use the full international number.

#### Messages end with "Mensagem enviada via avisaapi.com.br"
- **Cause:** Free trial.
- **Solution:** Subscribe to a plan to remove it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
