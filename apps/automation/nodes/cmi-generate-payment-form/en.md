---
node_id: "cmi-generate-payment-form"
title: "CMI Generate Payment Form"
description: "Create the signed form that sends a buyer to the CMI payment page, to pay by card in Morocco."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - cmi
  - payment
  - card
  - morocco
  - checkout
related_nodes:
  - cmi-webhook-trigger
  - function
  - http-request
---

<!-- SECTION: header -->
# CMI Generate Payment Form

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Prepare a card payment with [CMI](https://www.cmi.co.ma), the Moroccan payment center. The buyer types the card on the page of CMI, never in Fusion.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

CMI does not use a simple payment link. The browser of the buyer must send a form, signed with your secret store key. The node creates this form and signs it.

1. The node returns a small HTML page.
2. Your site shows this page to the buyer, and it opens the CMI payment page by itself.
3. After the payment, the buyer comes back to your site.
4. CMI sends the result to your callback address. Receive it with the **CMI Webhook Trigger** node.

### Key Features

- **Ready page:** The HTML opens the payment page without any other code
- **Signature included:** The form is signed the way CMI asks
- **Test and real payments:** Change one address to go live
- **Three languages:** Arabic, French or English

### Use Cases

- Add a card payment to an online shop
- Send a customer to the payment of an invoice
- Take a deposit for a booking

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **CMI Generate Payment Form** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **CMI Generate Payment Form** node and fill in the fields. To see the form without an account, type any text in **Storekey** and **Clientid**.
3. Save, start the workflow, then click the **Manual Trigger**.
4. In the **Log** node, `htmlForm` is the page for the buyer.

### What You Need from CMI

A merchant contract with CMI, usually made through your bank. CMI then gives you:

| Value | Field |
|-------|-------|
| The merchant ID | **Clientid** |
| The access to the back office, where you choose the store key | **Storekey** |
| The address for real payments | **API Base URL** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Storekey | `storekey` | `string` | ✅ Yes | — | The store key from the CMI back office. It signs the form and is never shown in it |
| Clientid | `clientid` | `string` | ✅ Yes | — | The merchant ID given by CMI |
| Oid | `oid` | `string` | ✅ Yes | — | Your order number. Use a new one for each payment |
| Ok URL | `okUrl` | `string` | ✅ Yes | — | The page of your site shown after a successful payment |
| Fail URL | `failUrl` | `string` | ✅ Yes | — | The page of your site shown when the payment fails |
| Callback URL | `callbackURL` | `string` | ✅ Yes | — | The address that receives the result: the one of your **CMI Webhook Trigger** |
| Email | `email` | `string` | ✅ Yes | — | The email of the buyer |
| Bill To Name | `BillToName` | `string` | ✅ Yes | — | The name of the buyer |
| Amount | `amount` | `string` | ✅ Yes | — | The amount, with a point before the cents: `150.00` |
| Currency | `currency` | `string` | ❌ No | `504` | The number of the currency. `504` is the Moroccan dirham |
| Lang | `lang` | `string` | ❌ No | `fr` | The language of the payment page: `ar`, `fr` or `en` |
| Storetype | `storetype` | `string` | ❌ No | `3D_PAY_HOSTING` | The kind of payment page. Keep the default unless CMI gives you another value |
| Tran Type | `TranType` | `string` | ❌ No | `PreAuth` | `PreAuth` keeps the money on hold until you confirm. `Auth` takes it immediately |
| Hash Algorithm | `hashAlgorithm` | `string` | ❌ No | `SHA512` | The kind of signature: `SHA512`, `SHA256` or `SHA1`. CMI uses `SHA512` |
| API Base URL | `apiBaseUrl` | `string` | ❌ No | `https://testpayment.cmi.co.ma` | The server of CMI. The default is for tests. For real payments, type `https://payment.cmi.co.ma` |

All the addresses must start with `http://` or `https://`.

### PreAuth or Auth

| Tran Type | What happens |
|-----------|--------------|
| `PreAuth` | The money is reserved on the card. It is taken when you confirm, in the CMI back office or with **Capture** in the **CMI Webhook Trigger** |
| `Auth` | The money is taken during the payment |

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
| `success` | `object` | The page for the buyer and the values of the form |
| `error` | `Error` | A field is not correct |

### Output Structure

```json
{
  "paymentUrl": "https://testpayment.cmi.co.ma/fim/est3Dgate",
  "htmlForm": "<html>…</html>",
  "formUrl": "https://testpayment.cmi.co.ma/fim/est3Dgate",
  "parameters": {
    "clientid": "600001234",
    "oid": "ORDER-1001",
    "amount": "150.00",
    "currency": "504",
    "hashAlgorithm": "ver3",
    "HASH": "…"
  },
  "hash": "…",
  "orderId": "ORDER-1001"
}
```

| Field | Description |
|-------|-------------|
| `htmlForm` | The complete page to show to the buyer |
| `paymentUrl`, `formUrl` | The address where the form is sent. Opening it alone, without the form, does not start a payment |
| `parameters` | All the values of the form, to build your own page. `ver3` is the name that CMI gives to the `SHA512` signature |
| `hash` | The signature |
| `orderId` | Your order number |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Open the Payment Page from a Link

The buyer opens an address of your workflow and arrives on the CMI page.

1. Add a **Webhook Trigger** node. Type `/checkout` in **Path**, choose `get` in **Method** and `deferred` in **Respond Type**.
2. Connect it to **CMI Generate Payment Form** and fill in the fields.
3. Connect the `success` output to a **Respond to Webhook** node:
   - in **Response Headers**, add `Content-Type` with the value `text/html`
   - in **Response Body**, click **Expression**, open **CMI Generate Payment Form**, then `success`, and choose `htmlForm`
4. Save and start the workflow. Copy the **Webhook URL** from the **Webhook Trigger** and open it in a browser.

---

### Example: Use an Order from the Previous Step

The previous step returns this order:

```json
{ "number": "ORDER-1001", "total": 150, "name": "Sara Alami", "email": "sara@example.com" }
```

1. Add a **Function** node to write the amount with two decimals:

```javascript
return { ...input, total: input.total.toFixed(2) };
```

2. In **CMI Generate Payment Form**, click **Expression** next to **Oid**, open **Function**, then `success`, and choose `number`.
3. Do the same for **Amount** with `total`, **Bill To Name** with `name` and **Email** with `email`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a CMI payment form
```

Start the workflow, then click the **Manual Trigger**. The page appears in the **Log** node, in `htmlForm`. The values in this example are not a real account.

### Common Patterns

- **Checkout:** Webhook Trigger → CMI Generate Payment Form → Respond to Webhook
- **Result of the payment:** CMI Webhook Trigger → If-Else (paid) → update the order

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### CMI shows an error about the signature or the hash

**Cause:** **Storekey** is not the one of the CMI back office, or **Hash Algorithm** is different.

**Solution:** Copy the store key again, without spaces, and keep `SHA512`.

#### CMI does not know the merchant

**Cause:** The account is for tests and the address is for real payments, or the opposite.

**Solution:** Use the **Clientid** and the **API Base URL** of the same environment.

#### The payment is accepted but the money does not arrive

**Cause:** **Tran Type** is `PreAuth`, so the money is only reserved.

**Solution:** Confirm the payment in the CMI back office, turn on **Capture** in **CMI Webhook Trigger**, or use `Auth`.

#### CMI refuses the order number

**Cause:** The same number was already used.

**Solution:** Give a new **Oid** for each payment.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `storekey: String is required` | **Storekey** is empty. The same message exists for the other required fields | Fill in the field |
| `okUrl: Invalid format` | The address is not complete. The same message exists for the other addresses | Type a full address, such as `https://example.com/ok` |
| `amount: Invalid string` | The value chosen with **Expression** is a number | Change it to a text with `toFixed(2)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [CMI Webhook Trigger](/docs/cmi-webhook-trigger) - Receive the result of the payment
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
