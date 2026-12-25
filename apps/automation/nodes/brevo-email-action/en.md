---
node_id: "brevo-email-action"
title: "Brevo Email"
description: "Send an email with Brevo, from your own text or from a template."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - brevo
  - email
  - send
  - template
related_nodes:
  - brevo-sender-action
  - brevo-contact-action
  - gmail
  - function
---

<!-- SECTION: header -->
# Brevo Email

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Send an email with [Brevo](https://www.brevo.com), such as an order confirmation.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends an email to one or more people. You write the text in the node, or you use a template that you prepared in Brevo.

### Key Features

- **Text or template:** Write the email here, or fill in the variables of a template
- **Several people:** To, copy and hidden copy
- **Attachments:** Add files from a link or from the previous step
- **Later:** Choose the date and time of the sending

### Use Cases

- Confirm an order or a registration
- Send an invoice
- Warn your team when a workflow finds a problem

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Brevo Email** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Brevo Email** node. Type your **API Key** and choose the operation `Get Account`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your account and the number of emails that you can still send.

### Get Your API Key

1. Sign in to Brevo and open [SMTP & API](https://app.brevo.com/settings/keys/api).
2. In the **API keys** tab, click **Generate a new API key** and give it a name.
3. Copy the key immediately. Brevo shows it only once.

If Brevo blocks unknown addresses, add the IP address of your Fusion server in [Authorized IPs](https://app.brevo.com/security/authorised_ips).

The address that sends the email must be a verified sender. Add it in Brevo, in **Senders, Domains & Dedicated IPs**, or with the [Brevo Sender](/docs/brevo-sender-action) node.

### Operations

| Operation | What it does |
|-----------|--------------|
| `Send Transactional Email` | Send an email |
| `Get Account` | Read your Brevo account. Use it to test your key |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Brevo API key |
| Partner Key | `partnerKey` | `string` | ❌ No | — | Only for the partners of Brevo |
| Operation | `operation` | `string` | ✅ Yes | `Send Transactional Email` | What to do: see the table above |
| Sender Email | `senderEmail` | `string` | To send | — | The address that sends the email. It must be verified in Brevo |
| Sender Name | `senderName` | `string` | ❌ No | — | The name shown to the reader |
| To | `to` | `string` | To send | — | The people who receive the email: see below |
| CC | `cc` | `string` | ❌ No | — | The people in copy |
| BCC | `bcc` | `string` | ❌ No | — | The people in hidden copy |
| Reply-To Email | `replyToEmail` | `string` | ❌ No | — | The address that receives the answers |
| Reply-To Name | `replyToName` | `string` | ❌ No | — | The name of this address |
| Mode | `mode` | `string` | ✅ Yes | `content` | `content`: your own text. `template`: a template of Brevo |
| Subject | `subject` | `string` | For `content` | — | The subject of the email |
| HTML Content | `htmlContent` | `string` | One of the two, for `content` | — | The email in HTML |
| Text Content | `textContent` | `string` | One of the two, for `content` | — | The email in plain text |
| Template ID | `templateId` | `number` | For `template` | — | The number of the template |
| Template Params (JSON) | `templateParamsJson` | `string` | ❌ No | — | The variables of the template: `{"NAME": "Sara"}` |
| Headers (JSON) | `headersJson` | `string` | ❌ No | — | Technical headers of the email, in JSON |
| Tags | `tags` | `string` | ❌ No | — | Words to find the email in the statistics, such as `order,invoice` |
| Attachments (JSON) | `attachmentsJson` | `string` | ❌ No | — | The files: see below |
| Scheduled At | `scheduledAt` | `string` | ❌ No | — | When to send it, such as `2027-01-15T09:00:00.000Z`. Empty: now |
| Batch ID | `batchId` | `string` | ❌ No | — | The same ID on several scheduled emails, to cancel them together in Brevo |
| Debug | `debug` | `boolean` | ❌ No | `false` | Write more details in the server logs |

### Write the Addresses

**To**, **CC** and **BCC** accept two formats:

| Format | Example |
|--------|---------|
| Addresses separated by commas | `sara@example.com, omar@example.com` |
| JSON, to add the names | `[{"email": "sara@example.com", "name": "Sara"}]` |

### Attachments

Give a link, or the content of the file in base64 with its name:

```json
[
  { "url": "https://example.com/invoice.pdf", "name": "invoice.pdf" },
  { "content": "SGVsbG8=", "name": "hello.txt" }
]
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Brevo |
| `error` | `Error` | A field is missing, or Brevo refused the email |

### Output Structure

**`Send Transactional Email`:** Brevo accepted the email. The delivery comes after, and you can follow it in the logs of Brevo.

```json
{ "messageId": "<202701151000.12345678901@smtp-relay.mailin.fr>" }
```

**`Get Account`:** your account, with more fields than here. `credits` is the number of emails that you can still send.

```json
{
  "email": "you@example.com",
  "companyName": "My Company",
  "plan": [{ "type": "free", "credits": 300, "creditsType": "sendLimit" }]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send an Email

| Field | Value |
|-------|-------|
| Operation | `Send Transactional Email` |
| Sender Email | Your verified address |
| Sender Name | `My Shop` |
| To | `sara@example.com` |
| Mode | `content` |
| Subject | `Your order` |
| HTML Content | `<p>Hello Sara, your order is ready.</p>` |

---

### Example: Use a Template

In Brevo, create a template with the text `Hello {{ params.NAME }}` and activate it. Then:

| Field | Value |
|-------|-------|
| Mode | `template` |
| Template ID | The number of the template |
| Template Params (JSON) | `{"NAME": "Sara"}` |

---

### Example: Test Without Sending

In **Headers (JSON)**, type:

```json
{ "X-Sib-Sandbox": "drop" }
```

Brevo checks the email and answers as usual, but nobody receives it. Leave **Scheduled At** empty during this test. Remove the header to send real emails.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Prepare the text and send an email
```

Start the workflow, then click the **Manual Trigger**. The `messageId` appears in the **Log** node. Type your own API key and your verified address first. The example has the test header: remove it to receive the email.

### Common Patterns

- **Order confirmation:** Webhook Trigger → Function (prepare the text) → Brevo Email
- **New customer:** Webhook Trigger → Brevo Contact → Brevo Email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node succeeds, but the email does not arrive

**Cause:** The sender is not verified, the email is in the spam folder, or the test header is still there.

**Solution:** Check **Sender Email** in Brevo, remove `X-Sib-Sandbox` from **Headers (JSON)**, and open the logs of the transactional emails in Brevo.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `senderEmail is required` | **Sender Email** is empty | Type your verified address |
| `At least one recipient is required in 'to'` | **To** is empty | Type an address |
| `subject is required when mode is 'content'` | **Subject** is empty | Type the subject |
| `htmlContent or textContent is required when mode is 'content'` | The email has no text | Fill in one of the two |
| `templateId is required when mode is 'template'` | **Template ID** is empty | Type the number of the template |
| `to looks like JSON but does not parse: …` | **To** starts with `[` but is not correct JSON | Write the addresses separated by commas |
| `templateParamsJson is not valid JSON: …` | The variables are not correct JSON | Write them like `{"NAME": "Sara"}` |
| `attachmentsJson[0] needs either "url", or both "content" (base64) and "name"` | The file is not complete | Add the link, or the content and the name |
| `HTTP 400 [invalid_parameter]: valid sender email required` | **Sender Email** is not written correctly | Type your verified address |
| `HTTP 400 [invalid_parameter]: email is not valid in to` | An address is not written correctly | Correct the address |
| `HTTP 400 [invalid_parameter]: Scheduled date should not be less than current date` | **Scheduled At** is in the past | Choose a later date |
| `HTTP 401 [unauthorized]: Key not found` | **API Key** is wrong or was deleted | Copy the key again, or create a new one |
| `HTTP 401 [unauthorized]: We have detected you are using an unrecognised IP address …` | Brevo blocks the address of your server | Add this address in [Authorized IPs](https://app.brevo.com/security/authorised_ips) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Brevo Sender](/docs/brevo-sender-action) - Manage the addresses that send the emails
- [Brevo Contact](/docs/brevo-contact-action) - Manage the people who receive them
- [Gmail](/docs/gmail) - Send an email with Gmail
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
