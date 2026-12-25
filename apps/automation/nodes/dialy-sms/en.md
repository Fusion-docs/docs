---
node_id: "dialy-sms"
title: "Dialy SMS"
description: "Send an SMS with your Dialy account."
category: "Communication & Messaging"
subcategory: "SMS"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - dialy
  - sms
  - morocco
  - message
related_nodes:
  - pender-sms
  - infobip-sms
  - if-else
  - function
---

<!-- SECTION: header -->
# Dialy SMS

> **Category:** Communication & Messaging | **Subcategory:** SMS | **Type:** Action Node

Send an SMS with Dialy, an SMS service for companies in Morocco.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends one SMS to one phone number, with the sender name of your company. You need a contract with Dialy.

### Use Cases

- Tell a customer that the order is ready
- Remind a patient of an appointment
- Warn your team when a workflow fails

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Ask Dialy for these values:

- Your user name and your password
- The sender name that Dialy approved for your company
- The full address for sending an SMS
- The codes of the operators

1. Drag a **Manual Trigger**, a **Dialy SMS** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Dialy SMS** node. Fill in **User**, **Password**, **Base URL**, **Phone**, **From** and **Text**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the result.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| User | `user` | `string` | ✅ Yes | — | Your Dialy user name |
| Password | `password` | `string` | ✅ Yes | — | Your Dialy password |
| Base URL | `baseUrl` | `string` | ✅ Yes | `https://api.sms.dialy.net` | The full address for sending, given by Dialy |
| Phone | `phone` | `string` | ✅ Yes | — | The number that receives the SMS: `0612345678`. One number only |
| From | `from` | `string` | ✅ Yes | — | The sender name approved by Dialy |
| Text | `text` | `string` | ✅ Yes | — | The text of the SMS |
| Operator | `operator` | `string` | ❌ No | `IAM` | The operator of the number. `IAM` is Maroc Telecom. Ask Dialy for the other codes |
| Preference | `preference` | `string` | ❌ No | `Normal` | The priority: `Normal`, `High` or `Low` |
| Interval | `interval` | `number` | ❌ No | `5` | A setting of Dialy. Keep `5`, unless Dialy gives you another value |
| Dlr URL | `dlrUrl` | `string` | ❌ No | — | Your own address, where Dialy sends the delivery report |

The node keeps only the digits of **Phone**: `+212 612-345678` becomes `212612345678`.

When Dialy is busy or does not answer, the node tries again, up to 4 times in total.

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
| `success` | `object` | The result of the SMS. Read `success` to know if it was accepted |
| `error` | `Error` | The node could not start, for example because a field is empty |

### Output Structure

**The SMS is accepted:**

```json
{
  "success": true,
  "messageId": "123456",
  "status": "sent",
  "from": "MyCompany",
  "phone": "0612345678",
  "text": "Your order is ready.",
  "response": { "id": "123456" }
}
```

**The SMS is refused:**

```json
{
  "success": false,
  "error": "Dialy SMS API error: HTTP 401: Unauthorized",
  "phone": "0612345678",
  "from": "MyCompany",
  "text": "Your order is ready."
}
```

| Field | Description |
|-------|-------------|
| `success` | `true` when Dialy accepted the SMS |
| `messageId` | The ID of the SMS, or `null` when Dialy does not give one |
| `response` | The full answer of Dialy |
| `error` | Why the SMS was not sent |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send an SMS

| Field | Value |
|-------|-------|
| User | Your user name |
| Password | Your password |
| Base URL | The address given by Dialy |
| Phone | `0612345678` |
| From | `MyCompany` |
| Text | `Your order 1001 is ready.` |

---

### Example: Stop the Workflow when the SMS Is Refused

Add a **Function** node after the **Dialy SMS** node:

```javascript
if (!input.success) {
  throw new Error(input.error);
}

return input;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an SMS with Dialy
```

Type the values of your Dialy account and your own phone number. Start the workflow and click the **Manual Trigger**. The **Function** node checks the result, and the **Log** node shows it.

### Common Patterns

- **Order ready:** Webhook Trigger → Dialy SMS → Function → Log
- **Reminder:** Schedule Trigger → HTTP Request → Dialy SMS

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

These messages are in the `error` field of the result:

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `HTTP 404` | **Base URL** is not the full address for sending | Ask Dialy for the full address |
| `HTTP 401`, `HTTP 403` | The user name or the password is wrong | Check both with Dialy |
| `HTTP 429` | Too many SMS in a short time | Wait, then try again |
| `fetch failed` | The address is wrong, or the server does not answer | Check **Base URL** |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Pender SMS](/docs/pender-sms) - Send an SMS with Pender
- [Infobip SMS/Email](/docs/infobip-sms) - Send an SMS with Infobip
- [If-Else](/docs/if-else) - Continue only when the SMS is accepted
- [Function](/docs/function) - Prepare the text of the SMS

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
