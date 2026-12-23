---
node_id: "binga-create-payment-request"
title: "Binga Create Payment Request"
description: "Create a Binga.ma order that the buyer pays in cash at an agency, with a form or directly with the API."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - binga
  - payment
  - cash
  - morocco
  - checkout
related_nodes:
  - binga-webhook-trigger
  - cmi-generate-payment-form
  - if-else
  - function
---

<!-- SECTION: header -->
# Binga Create Payment Request

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Let a buyer pay an online order in cash with [Binga](https://www.binga.ma), the Moroccan payment service.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The buyer receives a payment code, goes to an agency, gives the code and pays in cash. The payment can arrive hours or days after the order.

The node signs the order with your private key, then works in one of two ways:

| Use API | What happens | When to use it |
|---------|--------------|----------------|
| Off | The node returns a page with a button. The buyer clicks it and continues on the page of Binga | The buyer is on your site |
| On | The node creates the order at Binga and returns the payment code | You send the code yourself, by email, SMS or WhatsApp |

In both cases, the **Binga Webhook Trigger** node tells you when the order is paid.

### Key Features

- **Two ways to pay:** A ready page, or the payment code directly in your workflow
- **Signature included:** The order is signed the way Binga asks
- **Test and real payments:** Change one address to go live
- **Expiration date:** 30 days, or the date you choose

### Use Cases

- Accept cash for an online shop
- Send a payment code by WhatsApp after an order by phone
- Collect the payment of an invoice from a customer without a bank card

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Binga Create Payment Request** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Binga Create Payment Request** node and fill in the fields. To see the page without an account, keep **Use API** off and type any text in **Store ID** and **Private Key**.
3. Save, start the workflow, then click the **Manual Trigger**.
4. In the **Log** node, `htmlForm` is the page for the buyer.

### What You Need from Binga

A merchant account. Binga gives you:

| Value | Field |
|-------|-------|
| The number of your store | **Store ID** |
| The private key | **Private Key** |
| The username and the password of the API, only when **Use API** is on | **Username**, **Password** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Store ID | `storeId` | `string` | ✅ Yes | — | The number of your store |
| Private Key | `privateKey` | `string` | ✅ Yes | — | The private key. It signs the order and is never sent |
| Amount | `amount` | `number` | ✅ Yes | — | The amount in dirhams, such as `150` or `99.5` |
| External ID | `externalId` | `string` | ✅ Yes | — | Your order number. Use a new one for each order |
| Buyer First Name | `buyerFirstName` | `string` | ✅ Yes | — | The first name of the buyer |
| Buyer Last Name | `buyerLastName` | `string` | ✅ Yes | — | The last name of the buyer |
| Buyer Email | `buyerEmail` | `string` | ✅ Yes | — | The email of the buyer |
| Buyer Address | `buyerAddress` | `string` | ❌ No | — | The address of the buyer. Binga asks for it, so fill it in for real orders |
| Buyer Phone | `buyerPhone` | `string` | ❌ No | — | The phone number of the buyer. Binga asks for it, so fill it in for real orders |
| Expiration Date | `expirationDate` | `string` | ❌ No | In 30 days | The end of the payment code, in this format: `2027-01-31T23:59:59GMT` |
| Success URL | `successUrl` | `string` | ✅ Yes | — | The page of your site shown when the order is created. The buyer has not paid yet |
| Failure URL | `failureUrl` | `string` | ✅ Yes | — | The page of your site shown when the order cannot be created |
| Book URL | `bookUrl` | `string` | ❌ No | — | The address that Binga calls when the order is booked |
| Pay URL | `payUrl` | `string` | ❌ No | — | The address that Binga calls when the buyer has paid |
| Username | `username` | `string` | ❌ No | `Binga.ma` | The username of the API. The default is for tests |
| Password | `password` | `string` | ❌ No | `Binga` | The password of the API. The default is for tests |
| API Version | `apiVersion` | `string` | ❌ No | `1.1` | The version of the Binga API. Keep the default |
| Base URL | `baseUrl` | `string` | ❌ No | `https://preprod.binga.ma` | The server of Binga. The default is for tests. For real payments, type `https://api.binga.ma` |
| Use API | `useApi` | `boolean` | ❌ No | Off | Off: return a page for the buyer. On: create the order and return the payment code |

All the addresses must start with `http://` or `https://`.

For **Book URL** and **Pay URL**, use the addresses of your **Binga Webhook Trigger** node. They end with `/book` and `/pay`.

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
| `success` | `object` | The page for the buyer, or the order created at Binga |
| `error` | `Error` | A field is not correct, or Binga refused the order |

### Output Structure

#### Use API Is Off

```json
{
  "paymentUrl": "https://preprod.binga.ma/bingaApi/order/prePay.action",
  "htmlForm": "<!DOCTYPE html>…</html>",
  "formUrl": "https://preprod.binga.ma/bingaApi/order/prePay.action",
  "parameters": {
    "externalId": "ORDER-1001",
    "expirationDate": "2027-01-22T10:00:00GMT",
    "amount": "150.00",
    "orderCheckSum": "…"
  },
  "checksum": "…",
  "orderId": "ORDER-1001"
}
```

| Field | Description |
|-------|-------------|
| `htmlForm` | The complete page to show to the buyer, with the button `Payer avec binga` |
| `paymentUrl`, `formUrl` | The address where the form is sent. Opening it alone, without the form, does not create an order |
| `parameters` | All the values of the form, to build your own page |
| `checksum` | The signature of the order |
| `orderId` | Your order number |

#### Use API Is On

```json
{
  "success": true,
  "code": "000045960693",
  "status": "PENDING",
  "orderId": "ORDER-1001",
  "order": {
    "code": "000045960693",
    "status": "PENDING",
    "externalId": "ORDER-1001",
    "expirationDate": "2027-01-22T10:00:00GMT"
  },
  "parameters": { "externalId": "ORDER-1001", "amount": "150.00" },
  "checksum": "…"
}
```

| Field | Description |
|-------|-------------|
| `code` | The payment code. The buyer gives it at the agency |
| `status` | `PENDING`: the order waits for the payment |
| `orderId` | Your order number |
| `order` | The complete order returned by Binga. It also has the fees, the total amount and the details of the store |
| `parameters`, `checksum` | The values sent to Binga, and their signature |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Open the Payment Page from a Link

The buyer opens an address of your workflow and sees the button to pay with Binga.

1. Add a **Webhook Trigger** node. Type `/checkout` in **Path**, choose `get` in **Method** and `deferred` in **Respond Type**.
2. Connect it to **Binga Create Payment Request**, fill in the fields and keep **Use API** off.
3. Connect the `success` output to a **Respond to Webhook** node:
   - in **Response Headers**, add `Content-Type` with the value `text/html`
   - in **Response Body**, click **Expression**, open **Binga Create Payment Request**, then `success`, and choose `htmlForm`
4. Save and start the workflow. Copy the **Webhook URL** from the **Webhook Trigger** and open it in a browser.

---

### Example: Send the Payment Code to the Buyer

1. In **Binga Create Payment Request**, turn on **Use API**.
2. Add a **Function** node after it to write the message:

```javascript
return { text: `Pay with the code ${input.code} before ${input.order.expirationDate}` };
```

3. Send `text` with the node of your choice, such as an email or a WhatsApp message.

---

### Example: Use an Order from the Previous Step

The previous step returns this order:

```json
{ "number": "ORDER-1001", "total": 150, "email": "sara@example.com" }
```

1. Next to **External ID**, click **Expression**, open the previous step, then `success`, and choose `number`.
2. Do the same for **Amount** with `total` and **Buyer Email** with `email`.

---

### Example: A Code That Expires in 3 Days

Add a **Function** node before **Binga Create Payment Request**:

```javascript
const date = new Date(Date.now() + 3 * 24 * 60 * 60 * 1000);
return { expiration: date.toISOString().slice(0, 19) + "GMT" };
```

In **Expiration Date**, click **Expression**, open **Function**, then `success`, and choose `expiration`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Binga payment page
```

Start the workflow, then click the **Manual Trigger**. The page appears in the **Log** node, in `htmlForm`. The values in this example are not a real account.

### Common Patterns

- **Checkout:** Webhook Trigger → Binga Create Payment Request → Respond to Webhook
- **Order by phone:** order → Binga Create Payment Request (**Use API** on) → Function → message to the buyer
- **Result of the payment:** Binga Webhook Trigger → If-Else (`pay` and valid) → update the order

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Binga refuses the signature

**Cause:** **Store ID** or **Private Key** is not correct, or belongs to the other server.

**Solution:** Copy them again, without spaces, and use the account and the **Base URL** of the same environment.

#### The workflow does not know that the buyer has paid

**Cause:** **Pay URL** is empty or not correct.

**Solution:** Type the address of your **Binga Webhook Trigger** that ends with `/pay`.

#### The order is on the success page but it is not paid

**Cause:** **Success URL** only means that the order is created.

**Solution:** Wait for the `pay` message in **Binga Webhook Trigger** before you deliver.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `storeId: String is required` | **Store ID** is empty. The same message exists for the other required fields | Fill in the field |
| `successUrl: Invalid format` | The address is not complete. The same message exists for **Failure URL** and **Base URL** | Type a full address, such as `https://example.com/ok` |
| `payUrl must start with http:// or https://` | The address is not complete. The same message exists for `bookUrl` | Type the full address, or leave the field empty |
| `Binga payment request creation failed: User is unauthorized.` | **Username** or **Password** is not correct | Copy the access to the API given by Binga |
| `Binga payment request creation failed: Internal server error.` | Binga could not read the order, for example because the store does not exist | Check **Store ID** and **Expiration Date** |
| `Binga payment request creation failed: fetch failed` | The server of Binga does not answer | Check **Base URL**, then try again |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Binga Webhook Trigger](/docs/binga-webhook-trigger) - Know when the buyer has paid
- [CMI Generate Payment Form](/docs/cmi-generate-payment-form) - Take a card payment instead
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
