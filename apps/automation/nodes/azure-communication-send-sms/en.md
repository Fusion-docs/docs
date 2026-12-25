---
node_id: "azure-communication-send-sms"
title: "ACS Send SMS"
description: "Send an SMS with Azure Communication Services."
category: "Communication & Messaging"
subcategory: "SMS"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - sms
  - message
related_nodes:
  - infobip-sms
  - vonage
  - azure-communication-send-email
  - function
---

<!-- SECTION: header -->
# ACS Send SMS

> **Category:** Communication & Messaging | **Subcategory:** SMS | **Type:** Action Node

Send an SMS with [Azure Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/overview) (ACS).

> **This service is ending.** Microsoft closes ACS SMS on [September 30, 2028](https://learn.microsoft.com/en-us/azure/communication-services/acs-retirement-and-breaking-changes-guide), and it is limited for new customers since October 23, 2026. A new customer cannot get a phone number any more. For a new workflow, use [Infobip](/docs/infobip-sms) or [Vonage](/docs/vonage).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one SMS to one phone number. You need a phone number that you already have in Azure.

### Use Cases

- Tell a customer that the order is on its way
- Send a code or a reminder
- Warn your team when a machine stops

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **ACS Send SMS** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **ACS Send SMS** node. Fill in **Connection String**, **From**, **To** and **Message**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the answer of Azure.

### Get Your Connection String

1. In the [Azure portal](https://portal.azure.com), open your **Communication Services** resource.
2. Open **Settings**, then **Keys**.
3. Copy the **Connection string**. It starts with `endpoint=https://`.

The connection string gives access to the whole resource. Keep it secret.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Connection String | `connectionString` | `string` | ✅ Yes | — | The connection string of the resource |
| From | `from` | `string` | ✅ Yes | — | Your phone number in Azure, with `+` and the country code: `+18005551234`. It is under **Phone numbers** in your resource |
| To | `to` | `string` | ✅ Yes | — | The number that receives the SMS: `+212612345678`. One number only |
| Message | `message` | `string` | ✅ Yes | — | The text of the SMS |
| Enable Delivery Report | `enableDeliveryReport` | `boolean` | ❌ No | `false` | On: Azure sends a report through Event Grid when the SMS arrives |
| Tag | `tag` | `string` | ❌ No | — | A word of your choice. Azure writes it in the delivery report |

### Phone Numbers

Spaces, dots, dashes and brackets are removed, and `00` at the start becomes `+`. The countries that you can send to depend on your number: see [the numbers of Azure](https://learn.microsoft.com/en-us/azure/communication-services/concepts/numbers/sub-eligibility-number-capability).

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
| `success` | `object` | The answer of Azure |
| `error` | `Error` | A field is missing, a number is wrong, or Azure refused the request |

### Output Structure

```json
{
  "success": true,
  "raw": [
    {
      "to": "+212612345678",
      "messageId": "Outgoing_20261225101500_noam",
      "httpStatusCode": 202,
      "successful": true
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `raw[0].successful` | `true` when Azure accepted the SMS for this number. Read this field to know the result |
| `raw[0].errorMessage` | Why Azure refused the SMS |
| `raw[0].messageId` | The ID of the SMS |
| `success` | Azure answered the request. It does not say that the SMS was accepted |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send an SMS

| Field | Value |
|-------|-------|
| Connection String | Your connection string |
| From | `+18005551234` |
| To | `+212612345678` |
| Message | `Your order 1001 is on its way.` |

---

### Example: Stop the Workflow when the SMS Is Refused

Add a **Function** node after the **ACS Send SMS** node:

```javascript
const sms = input.raw[0];

if (!sms.successful) {
  throw new Error(sms.errorMessage || "The SMS was refused");
}

return sms;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an SMS with Azure
```

Type your connection string and the two phone numbers. Start the workflow and click the **Manual Trigger**. The **Function** node checks the result, and the **Log** node shows it.

### Common Patterns

- **Delivery message:** Webhook Trigger → ACS Send SMS → Function → Log
- **Reminder:** Schedule Trigger → HTTP Request → ACS Send SMS

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Only one person receives the SMS

**Cause:** **To** accepts one number. In a list with commas, only the first one is used.

**Solution:** Use one **ACS Send SMS** node per number, or repeat the node for each item of a list.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `is not in E.164 format` | The number does not start with `+` | Add `+` and the country code |
| `is not a valid E.164 phone number` | The number contains letters, or its length is wrong | Type `+` and 6 to 15 digits |
| `Unauthorized. Check ACS connection string` | The connection string is wrong | Copy it again from the Azure portal |
| `Failed to send SMS` | Azure refused the request | Read the end of the message. Check that **From** is a number of this resource |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Infobip SMS/Email](/docs/infobip-sms) - Send an SMS with Infobip
- [Vonage](/docs/vonage) - Send an SMS with Vonage
- [ACS Send Email](/docs/azure-communication-send-email) - Send an email with Azure
- [Function](/docs/function) - Prepare the text of the SMS

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
