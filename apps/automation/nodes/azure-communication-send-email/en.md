---
node_id: "azure-communication-send-email"
title: "ACS Send Email"
description: "Send an email with Azure Communication Services."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - email
  - communication
related_nodes:
  - smtp
  - azure-communication-send-sms
  - function
---

<!-- SECTION: header -->
# ACS Send Email

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Send an email with [Azure Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/overview) (ACS).

> **This service is ending.** Microsoft closes ACS Email on [September 30, 2028](https://learn.microsoft.com/en-us/azure/communication-services/acs-retirement-and-breaking-changes-guide), and it is limited for new customers since October 23, 2026. For a new workflow, use the [SMTP](/docs/smtp) node.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one email to one or more people, with a text, an HTML version and files. It waits until Azure accepts the email, then returns its ID.

### Use Cases

- Send an invoice or a confirmation to a customer
- Tell your team that a workflow has failed
- Send a report every morning

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **ACS Send Email** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **ACS Send Email** node. In **Authentication Type**, choose `connectionString`, and fill in **Connection String**.
3. Fill in **Sender**, **Subject** and **Plain Text**. In **To**, add one person and type the **Email**.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the ID of the email.

### Get Your Connection String

1. In the [Azure portal](https://portal.azure.com), open your **Communication Services** resource.
2. Open **Settings**, then **Keys**.
3. Copy the **Connection string**. It starts with `endpoint=https://`.

The connection string gives access to the whole resource. Keep it secret.

### Get Your Sender Address

The sender must belong to a domain that is connected to your resource. The domain is ready in an **Email Communication Services** resource, and its sender addresses are under **MailFrom addresses**. A domain given by Azure looks like `DoNotReply@xxxxxxxx.azurecomm.net`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Authentication Type | `authType` | `string` | ✅ Yes | — | `connectionString` or `userToken`. Choose `connectionString` in most cases |
| Connection String | `connectionString` | `string` | With `connectionString` | — | The connection string of the resource |
| Endpoint | `endpoint` | `string` | With `userToken` | — | The address of the resource: `https://myresource.communication.azure.com` |
| User Token | `userToken` | `string` | With `userToken` | — | A Microsoft Entra ID access token for `https://communication.azure.com`. The token of a chat user does not work here |
| Sender | `sender` | `string` | ✅ Yes | — | The address that sends the email |
| To | `to` | `array` | ✅ Yes | — | The people who receive the email: see below |
| CC | `cc` | `array` | ❌ No | — | The people in copy |
| BCC | `bcc` | `array` | ❌ No | — | The people in hidden copy |
| Subject | `subject` | `string` | ✅ Yes | — | The subject of the email |
| Plain Text | `plainText` | `string` | This one, **HTML**, or both | — | The text of the email |
| HTML | `html` | `string` | This one, **Plain Text**, or both | — | The email with colors, links and images |
| Attachments | `attachments` | `array` | ❌ No | — | The files to send: see below |

**Each person in To, CC and BCC:**

| Field in the form | Name | Type | Required | Description |
|-------------------|------|------|----------|-------------|
| Email | `email` | `string` | ✅ Yes | The email address |
| Name | `name` | `string` | ❌ No | The name shown next to the address |

**Each file in Attachments:**

| Field in the form | Name | Type | Required | Description |
|-------------------|------|------|----------|-------------|
| Name | `name` | `string` | ✅ Yes | The name of the file: `invoice.pdf` |
| Content Base64 | `contentBase64` | `string` | ✅ Yes | The file as Base64 text |
| Content Type | `contentType` | `string` | ✅ Yes | The type of the file: `application/pdf`, `image/png`, `text/plain` |

### Limits

| Limit | Value |
|-------|-------|
| People in one email | 50 |
| Size of one email, with its files | 10 MB |
| Emails with your own domain | 30 per minute and 100 per hour. Azure can raise it |
| Emails with a domain given by Azure | 5 per minute and 10 per hour |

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
| `success` | `object` | The ID of the email and the answer of Azure |
| `error` | `Error` | A field is missing, or Azure refused the email |

### Output Structure

```json
{
  "messageId": "a5c0e7f2-1111-4b6d-9c8e-2f3a4b5c6d7e",
  "raw": {
    "id": "a5c0e7f2-1111-4b6d-9c8e-2f3a4b5c6d7e",
    "status": "Succeeded"
  }
}
```

| Field | Description |
|-------|-------------|
| `messageId` | The ID of the email. Keep it to find the email in Azure |
| `raw.status` | `Succeeded` means that Azure sent the email. It does not mean that the person received it |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send a Simple Email

| Field | Value |
|-------|-------|
| Authentication Type | `connectionString` |
| Connection String | Your connection string |
| Sender | `DoNotReply@yourdomain.com` |
| To | **Email**: `sara@example.com`, **Name**: `Sara` |
| Subject | `Your order is ready` |
| Plain Text | `Hello Sara, your order is ready.` |

---

### Example: Attach a Text File

A file must be written in Base64. Prepare it in a **Function** node before the **ACS Send Email** node:

```javascript
const text = "Order 1001: 2 books";

return { file: Buffer.from(text).toString("base64") };
```

In **Attachments**, add a file:

| Field | Value |
|-------|-------|
| Name | `order.txt` |
| Content Base64 | **Expression** → **Function** → `success` → `file` |
| Content Type | `text/plain` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an email with Azure
```

Type your connection string, your sender address and your own email address. Start the workflow and click the **Manual Trigger**. The **Log** node shows the ID of the email.

### Common Patterns

- **Order confirmation:** Webhook Trigger → Function → ACS Send Email
- **Daily report:** Schedule Trigger → HTTP Request → Function → ACS Send Email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The status is `Succeeded`, but the email is not in the inbox

**Cause:** The email is in the spam folder, or the mail server of the person refused it.

**Solution:** Check the spam folder. Use your own domain rather than the domain given by Azure.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `connectionString is required` | **Connection String** is empty | Fill it in |
| `endpoint and userToken are required` | **Endpoint** or **User Token** is empty | Fill in both, or choose `connectionString` |
| `Failed to send email: Denied by the resource provider` | The connection string or the token is wrong | Copy the connection string again |
| `contentType cannot be null or undefined` | An attachment has no **Content Type** | Fill it in, for example `application/pdf` |
| `Failed to send email` with `domain` | The domain of **Sender** is not connected to the resource | Connect the domain in the Azure portal |
| `Failed to send email` with another text | Azure refused the email, for example because you reached the limit of emails | Read the end of the message |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SMTP: Send Email](/docs/smtp) - Send an email with your own mail server
- [ACS Send SMS](/docs/azure-communication-send-sms) - Send an SMS with Azure
- [Function](/docs/function) - Prepare the text of the email

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
