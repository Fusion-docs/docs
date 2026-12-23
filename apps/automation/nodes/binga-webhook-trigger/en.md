---
node_id: "binga-webhook-trigger"
title: "Binga Webhook Trigger"
description: "Start a workflow when Binga.ma sends news about a cash payment, and check that the message is authentic."
category: "Triggers & Ingress"
subcategory: "App & SaaS Webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - binga
  - payment
  - cash
  - webhook
  - morocco
related_nodes:
  - binga-create-payment-request
  - cmi-webhook-trigger
  - if-else
  - function
---

<!-- SECTION: header -->
# Binga Webhook Trigger

> **Category:** Triggers & Ingress | **Subcategory:** App & SaaS Webhooks | **Type:** Trigger Node

Receive the messages of [Binga](https://www.binga.ma), the Moroccan service to pay online orders in cash.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

With Binga, the buyer receives a code, then pays in cash at an agency. The payment can arrive hours or days after the order, so your workflow must wait for a message.

The node opens four addresses, one for each kind of message. It checks the message with your private key and starts the workflow.

### Key Features

- **Four events:** Order booked, order paid, and the return of the buyer to your site
- **Authenticity check:** `isValid` tells you if the message was signed with your private key
- **Automatic answer:** Binga receives the answer it waits for
- **One result format:** `type` tells you which address was called

### Use Cases

- Mark an order as paid when the buyer has paid in cash
- Send the payment code to the buyer after the booking
- Follow the orders that were not created

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Binga Webhook Trigger** and a **Log** node to the canvas, and connect the `success` output to **Log**.
2. Open the **Binga Webhook Trigger** node, fill in **Private Key** and **Base URL**, then save.
3. Prepare the addresses of the node, as explained below, and type them in the **Binga Create Payment Request** node.
4. Start the workflow. It must be running to receive the messages.

### What You Need from Binga

A merchant account. Binga gives you a store ID and a private key. The private key goes in **Private Key**.

### Address of the Node

The node has one address for each event. The address has three parts:

```text
<Base URL>/webhook-<Node ID>/binga-webhook/<event>
```

| Part | Where to find it |
|------|------------------|
| Base URL | The public address of the webhooks of your Fusion. On Fusion Cloud, it is `https://api.fusion-ai.com/orch/webhook`. On your own server, it is the address of the Fusion API followed by `/webhook` |
| Node ID | Open the node. The ID is shown at the top of the window, with a button to copy it |
| Path | The value of the **Path** field |

| Event | Method | Field of **Binga Create Payment Request** | When it is called |
|-------|--------|-------------------------------|-------------------|
| `book` | `POST` | Book URL | The order is booked and the buyer has a code |
| `pay` | `POST` | Pay URL | The buyer has paid |
| `success` | `GET` | Success URL | The order is created and the browser of the buyer comes back. The order is not paid yet |
| `failure` | `GET` | Failure URL | The order could not be created and the browser of the buyer comes back |

For example, the address for a paid order ends with `/binga-webhook/pay`.

For `success` and `failure`, the buyer sees a page with the text `OK`. To show a page of your own site, use the address of that page in **Success URL** and **Failure URL**, and use only `book` and `pay` here.

Binga must be able to open the addresses from the internet. An address with `localhost` works only for your own tests.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Private Key | `privateKey` | `string` | ✅ Yes | — | The private key given by Binga |
| Path | `path` | `string` | ✅ Yes | `binga-webhook` | The middle of the address, before the event |
| Base URL | `baseUrl` | `string` | ✅ Yes | — | The start of the address |

### Answer Sent to Binga

| Situation | Answer |
|-----------|--------|
| `book` or `pay`, correct signature | `100;` followed by the date: the message is accepted |
| `book` or `pay`, wrong signature | `000;` followed by the date: the message is refused |
| `success` or `failure` | `OK`, shown in the browser of the buyer |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input. It starts the workflow each time Binga calls one of its addresses.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The message from Binga and the result of the check |
| `error` | `Error` | The workflow could not use the message |

### Output Structure

```json
{
  "amount": "150.00",
  "storeId": "400",
  "externalId": "ORDER-1001",
  "buyerEmail": "sara@example.com",
  "code": "123456",
  "orderCheckSum": "3661068d558af8508a37501d90d4930b",
  "receivedChecksum": "3661068d558af8508a37501d90d4930b",
  "calculatedChecksum": "3661068d558af8508a37501d90d4930b",
  "isValid": true,
  "status": "PAID",
  "type": "pay"
}
```

All the values sent by Binga are in the result. The node adds the last five:

| Field | Description |
|-------|-------------|
| `type` | The event: `book`, `pay`, `success` or `failure` |
| `isValid` | `true` when the message was signed with your private key. **Do not use the message when it is `false`** |
| `status` | `PENDING` for a booked order and `PAID` for a paid order, or the status sent by Binga. For the return of the buyer, `success` or `failure` |
| `receivedChecksum`, `calculatedChecksum` | The signature sent by Binga, and the one calculated by the node |
| `externalId` | Your order number |

The `success` and `failure` messages are not signed, so they have no `isValid`, `receivedChecksum` or `calculatedChecksum`. Never use them as a proof of payment.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Continue Only When the Order Is Paid

1. Add an **If-Else** node after **Binga Webhook Trigger**, with this **Condition**:

```javascript
input.type === "pay" && input.isValid
```

2. Connect its `true` output to the step that marks the order as paid, with `externalId` as the order number.

---

### Example: Prepare a Message for Each Event

Add a **Function** node after **Binga Webhook Trigger**:

```javascript
const messages = {
  book: "is booked",
  pay: "is paid",
  success: "came back to the site",
  failure: "was not created",
};
return { text: `Order ${input.externalId} ${messages[input.type]}` };
```

Result, for the message above:

```json
{ "text": "Order ORDER-1001 is paid" }
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive the messages of Binga
```

Fill in your own **Private Key** and **Base URL**, then start the workflow. Each message appears in the **Log** node.

### Common Patterns

- **Order paid:** Binga Webhook Trigger → If-Else (`pay` and valid) → update the order → send the receipt
- **Booked order:** Binga Webhook Trigger → If-Else (`book` and valid) → send the instructions to the buyer

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Nothing happens after a payment

**Cause:** The workflow is stopped, or the address is not correct.

**Solution:** Start the workflow, then compare **Pay URL** with the address of the node, part by part.

#### `isValid` is `false`

**Cause:** **Private Key** is not correct, or the message does not come from Binga.

**Solution:** Copy the private key again. If it is correct, ignore the message.

#### The address answers `No webhook registered for this path`

**Cause:** The workflow is not running, the event is missing at the end, or the method is wrong.

**Solution:** Start the workflow, and check that the address ends with `/book`, `/pay`, `/success` or `/failure`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `privateKey: String is required` | **Private Key** is empty | Paste the private key |
| `baseUrl: String is required` | **Base URL** is empty | Type the address, as explained in **Address of the Node** |
| `baseUrl: Invalid format` | **Base URL** is not complete | Type a full address that starts with `https://` |
| `Webhook capability not available` | This Fusion server cannot receive webhooks | Ask the administrator of the server |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Binga Create Payment Request](/docs/binga-create-payment-request) - Create the order
- [CMI Webhook Trigger](/docs/cmi-webhook-trigger) - Receive the result of a card payment
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
