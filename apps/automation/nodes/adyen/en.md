---
node_id: "adyen"
title: "Adyen"
description: "Capture, cancel and refund the card payments of Adyen."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - adyen
  - payment
  - card
  - refund
related_nodes:
  - http-request
  - function
  - stripe
  - paypal
---

<!-- SECTION: header -->
# Adyen

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Manage card payments with [Adyen](https://www.adyen.com), a payment service for companies.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: capture a payment, cancel it, refund it, and so on.

The node uses the [Classic Payments API](https://docs.adyen.com/online-payments/classic-integrations/modify-payments) of Adyen, for the companies that already have this integration. For a new project, Adyen recommends its [Checkout API](https://docs.adyen.com/api-explorer/Checkout/latest/overview): see the last example.

### How a Card Payment Works

1. **Authorise:** the bank of the customer reserves the money.
2. **Capture:** the money is taken. Many accounts do it automatically.
3. **Cancel** or **refund:** the payment is stopped before the capture, or paid back after it.

Adyen gives each payment a number, the `pspReference`. You need it to capture, cancel or refund the payment.

### Use Cases

- Refund a payment when an order is returned
- Capture a payment when the order is sent
- Cancel a payment when a product is not available

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Adyen** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Adyen** node. In **operation**, choose `refund`. Fill in **apiKey**, and keep **environment** on `test`.
3. In **requestBody**, write the request, as in the examples below.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the answer of Adyen.

### Get Your API Key

1. Sign in to the [Adyen test account](https://ca-test.adyen.com) of your company.
2. Open **Developers**, then **API credentials**, and choose the credential.
3. Under **Server settings**, open **API key** and click **Generate API key**.
4. Copy the key, then click **Save changes**. Adyen does not show the key again.

You also need the name of your **merchant account**, such as `YourCompanyECOM`. It is in the same Adyen account.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| operation | `operation` | `string` | ✅ Yes | `getPaymentMethods` | What to do: see the table below |
| apiKey | `apiKey` | `string` | ✅ Yes | — | Your API key |
| environment | `environment` | `string` | ❌ No | `test` | Keep `test`: no real money is used |
| requestBody | `requestBody` | `string` | ✅ Yes | — | The request, as a JSON text: see the tables below |
| apiVersion | `apiVersion` | `string` | ❌ No | `68` | The version of the Adyen API. Keep `68` |

### Operations

| Operation | What it does | Fields of the request |
|-----------|--------------|-----------------------|
| `capture` | Take the money of an authorised payment | `merchantAccount`, `originalReference`, `modificationAmount` |
| `cancel` | Cancel a payment that is not captured | `merchantAccount`, `originalReference` |
| `refund` | Pay back a captured payment, in full or in part | `merchantAccount`, `originalReference`, `modificationAmount` |
| `cancelOrRefund` | Cancel the payment, or refund it when it is captured already | `merchantAccount`, `originalReference` |
| `adjustAuthorisation` | Change the reserved amount | `merchantAccount`, `originalReference`, `modificationAmount` |
| `authorise` | Create a payment | `merchantAccount`, `reference`, `amount` and the payment details |
| `authorise3d` | Finish a payment after the first version of 3D Secure | `merchantAccount`, `md`, `paResponse` |
| `authorise3ds2` | Finish a payment after 3D Secure 2 | `merchantAccount`, `reference`, `amount`, `threeDS2Token` |

3D Secure is the page where the bank asks the customer to confirm the payment.

To read the payment methods, use the Checkout API: see the last example.

### Fields of the Request

| Field | Type | Description |
|-------|------|-------------|
| `merchantAccount` | `string` | The name of your merchant account |
| `originalReference` | `string` | The `pspReference` of the payment |
| `modificationAmount` | `object` | The amount to capture or refund, or the new reserved amount |
| `amount` | `object` | The amount of a new payment |
| `reference` | `string` | Your own reference, 80 characters at most. It helps you find the operation in Adyen |

An amount has two fields:

| Field | Type | Description |
|-------|------|-------------|
| `currency` | `string` | Three capital letters: `EUR`, `USD`, `MAD`. It must be the currency of the payment |
| `value` | `number` | The amount without a decimal point: `500` for 5.00 EUR |

### Card Numbers

Do not write card numbers in a workflow. They are sensitive data, and strict security rules apply to them. Let the payment page of your website create the payments, and use this node to capture, cancel and refund them.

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
| `success` | `object` | The answer of Adyen |
| `error` | `Error` | A field is missing, or Adyen refused the request |

### Output Structure

**`capture`, `cancel`, `refund`, `cancelOrRefund` and `adjustAuthorisation`:**

```json
{
  "pspReference": "861617892360059B",
  "response": "[refund-received]"
}
```

`[refund-received]` means that Adyen received the request. The refund itself is done later. Adyen sends the final result with a [webhook](https://docs.adyen.com/development-resources/webhooks), and shows it in your Adyen account.

**`authorise`, `authorise3d` and `authorise3ds2`:**

```json
{
  "pspReference": "861617892360059B",
  "resultCode": "Authorised",
  "authCode": "012345"
}
```

| Field | Description |
|-------|-------------|
| `pspReference` | The number of this operation. For a new payment, keep it: you need it in `originalReference` |
| `resultCode` | `Authorised` when the payment is accepted, `Refused` when it is not |
| `refusalReason` | Why the payment was refused |

A refused payment also goes to the `success` output. Check `resultCode` before you send the order.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Refund a Part of a Payment

| Field | Value |
|-------|-------|
| operation | `refund` |
| environment | `test` |
| requestBody | The text below |

```json
{
  "merchantAccount": "YourCompanyECOM",
  "originalReference": "PSP_REFERENCE_OF_THE_PAYMENT",
  "modificationAmount": { "currency": "EUR", "value": 500 },
  "reference": "refund-1001"
}
```

This refunds 5.00 EUR. You can refund a payment several times, up to the captured amount.

---

### Example: Cancel a Payment

| Field | Value |
|-------|-------|
| operation | `cancel` |
| environment | `test` |
| requestBody | The text below |

```json
{
  "merchantAccount": "YourCompanyECOM",
  "originalReference": "PSP_REFERENCE_OF_THE_PAYMENT",
  "reference": "cancel-1001"
}
```

Use `cancelOrRefund` when you do not know if the payment is captured.

---

### Example: Use the Payment of an Earlier Step

**requestBody** needs a text. Build it in a **Function** node before the **Adyen** node. Here, the earlier step returns `pspReference` and `amount`:

```javascript
const request = {
  merchantAccount: "YourCompanyECOM",
  originalReference: input.pspReference,
  modificationAmount: { currency: "EUR", value: input.amount },
};

return { body: JSON.stringify(request) };
```

In the **Adyen** node, next to **requestBody**, click **Expression**, open **Function**, then `success`, and choose `body`.

---

### Example: Get the Payment Methods with the Checkout API

Use an **HTTP Request** node with the same API key:

| Field | Value |
|-------|-------|
| URL | `https://checkout-test.adyen.com/v71/paymentMethods` |
| Method | `POST` |
| Headers | `X-API-Key`: your API key |
| Body Format | `json` |
| Body | The object below |

```json
{
  "merchantAccount": "YourCompanyECOM",
  "countryCode": "NL",
  "amount": { "currency": "EUR", "value": 1000 }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Refund a payment of Adyen
```

Type your own API key in the **Adyen** node. In the **Function** node, type your merchant account, the `pspReference` of a test payment and the amount. Start the workflow and click the **Manual Trigger**. The **Log** node shows the answer of Adyen.

### Common Patterns

- **Returned order:** Webhook Trigger → Function → Adyen (`refund`) → message to the customer
- **Order sent:** Webhook Trigger → Function → Adyen (`capture`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The refund is received, but the money is not back

**Cause:** `[refund-received]` is only the start of the refund. The bank can also need some days.

**Solution:** Open the payment in your Adyen account, or read the webhook of Adyen.

#### The amount is 100 times too small

**Cause:** `value` has no decimal point: `5` means 0.05 EUR.

**Solution:** Type `500` for 5.00 EUR.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `apiKey is required` | **apiKey** is empty | Fill it in |
| `requestBody is required` | **requestBody** is empty | Write the request |
| `Invalid JSON in requestBody` | The text is not a correct JSON | Check the quotes and the commas, or build the text with `JSON.stringify` in a **Function** node |
| `requestBody: Invalid string` | The value chosen with **Expression** is an object | Convert it with `JSON.stringify` in a **Function** node |
| `Authentication failed (401)` | The API key is wrong | Generate a new key |
| `Authentication failed (403)` | The key does not have this permission | In Adyen, check the **Permissions** of the credential |
| `Validation error (422)` | A value is wrong, such as the merchant account, the `originalReference` or the amount | Check each field of the request |
| `Rate limit exceeded (429)` | Too many requests in a short time | Wait, then try again |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Call the Checkout API of Adyen
- [Function](/docs/function) - Build the request with your own code
- [Stripe](/docs/stripe) - Manage payments with Stripe
- [PayPal](/docs/paypal) - Manage payments with PayPal

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
