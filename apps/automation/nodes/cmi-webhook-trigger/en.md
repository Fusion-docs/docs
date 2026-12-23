---
node_id: "cmi-webhook-trigger"
title: "CMI Webhook Trigger"
description: "Start a workflow when CMI sends the result of a card payment, and check that the message is authentic."
category: "Triggers & Ingress"
subcategory: "App & SaaS Webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - cmi
  - payment
  - webhook
  - callback
  - morocco
related_nodes:
  - cmi-generate-payment-form
  - if-else
  - function
---

<!-- SECTION: header -->
# CMI Webhook Trigger

> **Category:** Triggers & Ingress | **Subcategory:** App & SaaS Webhooks | **Type:** Trigger Node

Receive the result of a payment made with [CMI](https://www.cmi.co.ma), the Moroccan payment center.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

After each payment, CMI calls an address of your choice with the result. The node opens this address, checks the signature of the message with your store key, answers CMI and starts the workflow.

Trust this message, and not the page where the buyer comes back: the buyer can close the browser before the end, or open that page without paying.

### Key Features

- **Signature check:** `isValid` tells you if the message really comes from CMI
- **Automatic answer:** CMI receives the answer it waits for
- **Automatic capture:** Take the money of a `PreAuth` payment immediately, if you want

### Use Cases

- Mark an order as paid
- Send a receipt to the buyer
- Warn the team when a payment fails

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **CMI Webhook Trigger** and a **Log** node to the canvas, and connect the `success` output to **Log**.
2. Open the **CMI Webhook Trigger** node, fill in **Storekey** and **Base URL**, then save.
3. Prepare the address of the node, as explained below.
4. Paste this address in **Callback URL** of the **CMI Generate Payment Form** node.
5. Start the workflow. It must be running when the buyer pays.

### Address of the Node

The address has three parts:

```text
<Base URL>/webhook-<Node ID>/cmi-webhook
```

| Part | Where to find it |
|------|------------------|
| Base URL | The public address of the webhooks of your Fusion. On Fusion Cloud, it is `https://api.fusion-ai.com/orch/webhook`. On your own server, it is the address of the Fusion API followed by `/webhook` |
| Node ID | Open the node. The ID is shown at the top of the window, with a button to copy it |
| Path | The value of the **Path** field |

CMI must be able to open this address from the internet. An address with `localhost` works only for your own tests.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Storekey | `storekey` | `string` | ✅ Yes | — | The store key from the CMI back office, the same as in **CMI Generate Payment Form** |
| Path | `path` | `string` | ✅ Yes | `cmi-webhook` | The end of the address |
| Base URL | `baseUrl` | `string` | ✅ Yes | — | The start of the address |
| Hash Algorithm | `hashAlgorithm` | `string` | ❌ No | `SHA512` | `SHA512`, `SHA256` or `SHA1`. Use the same value as in **CMI Generate Payment Form** |
| Capture | `capture` | `boolean` | ❌ No | Off | On: a successful `PreAuth` payment is taken immediately. Off: the money stays on hold until you confirm it in the CMI back office |

### Answer Sent to CMI

| Situation | Answer |
|-----------|--------|
| Successful payment, **Capture** is on | `ACTION=POSTAUTH` |
| Successful payment, **Capture** is off | `APPROVED` |
| Refused payment | `APPROVED`: the message is well received |
| Wrong signature | `FAILURE` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input. It starts the workflow each time CMI calls its address.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The message from CMI and the result of the check |
| `error` | `Error` | The workflow could not use the message |

### Output Structure

```json
{
  "clientid": "600001234",
  "oid": "ORDER-1001",
  "amount": "150.00",
  "currency": "504",
  "Response": "Approved",
  "ProcReturnCode": "00",
  "TransId": "26357ABC",
  "receivedHash": "…",
  "calculatedHash": "…",
  "isValid": true,
  "status": "00"
}
```

All the values sent by CMI are in the result. The list can change with the payment. These are the most useful:

| Field | Description |
|-------|-------------|
| `isValid` | `true` when the signature is correct. **Do not use the message when it is `false`** |
| `status` | The code of the result, `00` for a successful payment |
| `oid` | Your order number |
| `amount`, `currency` | What was paid |
| `Response` | The result as a word, such as `Approved` or `Declined` |
| `TransId` | The number of the payment at CMI |
| `receivedHash`, `calculatedHash` | The signature sent by CMI, and the one calculated by the node |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Continue Only When the Order Is Paid

1. Add an **If-Else** node after **CMI Webhook Trigger**, with this **Condition**:

```javascript
input.isValid && input.status === "00"
```

2. Connect its `true` output to the step that marks the order as paid, with `oid` as the order number.
3. Connect its `false` output to the step that warns you.

---

### Example: Check the Amount

Before you deliver, compare the amount with the one of your order. Add a **Function** node after the step that reads the order:

```javascript
const payment = outputs["CMI Webhook Trigger"].success;
return { oid: payment.oid, correct: Number(payment.amount) === input.total };
```

Here, `input.total` is the amount saved in your order.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive the result of a CMI payment
```

Fill in your own **Storekey** and **Base URL**, then start the workflow. Each message appears in the **Log** node.

### Common Patterns

- **Order paid:** CMI Webhook Trigger → If-Else (paid) → update the order → send the receipt
- **Complete payment:** CMI Generate Payment Form creates the payment, and CMI Webhook Trigger receives the result

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Nothing happens after a payment

**Cause:** The workflow is stopped, or the address is not correct.

**Solution:** Start the workflow, then compare **Callback URL** with the address of the node, part by part.

#### `isValid` is `false`

**Cause:** **Storekey** or **Hash Algorithm** is different from the CMI back office, or the message does not come from CMI.

**Solution:** Copy the store key again. If it is correct, ignore the message.

#### The address answers `No webhook registered for this path`

**Cause:** The workflow is not running, or the ID or the path is wrong.

**Solution:** Start the workflow and copy the **Node ID** again.

#### The same order arrives two times

**Cause:** CMI can send a message again.

**Solution:** Before you deliver, check that the order is not already paid.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `storekey: String is required` | **Storekey** is empty | Paste the store key |
| `baseUrl: String is required` | **Base URL** is empty | Type the address, as explained in **Address of the Node** |
| `baseUrl: Invalid format` | **Base URL** is not complete | Type a full address that starts with `https://` |
| `Webhook capability not available` | This Fusion server cannot receive webhooks | Ask the administrator of the server |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [CMI Generate Payment Form](/docs/cmi-generate-payment-form) - Create the payment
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
