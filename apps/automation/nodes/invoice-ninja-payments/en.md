---
node_id: "invoice-ninja-payments"
title: "Invoice Ninja Payments"
description: "Record, find and delete the payments of your invoices in Invoice Ninja."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - payment
  - accounting
  - finance
related_nodes:
  - invoice-ninja-clients
  - invoice-ninja-invoices
  - invoice-ninja-quotes
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Payments

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Record the money received for the invoices of [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node records a payment that you already received, by cash or bank transfer for example. It does not charge a card. The balance and the status of the invoice are updated.

### Key Features

- **Record:** Link a payment to an invoice
- **Partial payments:** Record a part of the amount, and the rest later
- **Follow:** List the payments of a client or of an invoice

### Use Cases

- Mark an invoice as paid after a bank transfer
- Record the payments of another tool
- List what a client has paid

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Payments** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Payments** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
3. Choose an **Operation** and fill in its fields.
4. Save, start the workflow, then click the **Manual Trigger**.

### Get Your API Token

1. Sign in to Invoice Ninja.
2. Open **Settings**, then **Account Management**, then **API Tokens** (in some versions, it is under **Integrations**).
3. Create a token, give it a name and copy it.

The token gives full access to your account. Keep it secret.

### Find an ID

Invoice Ninja gives each record a short ID, such as `VolejRejNm`. It is not the number printed on a document. You can find it:

- in `data.id`, in the result of the operation that created the record
- in the result of the list operation of the matching node
- in the address of the browser, when the record is open in Invoice Ninja

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listPayments` or `getAllPayments` | Read the payments, page by page. The two do the same | **Client ID**, **Invoice ID**, **Limit**, **Page** |
| `getPayment` | Read one payment | **Payment ID** |
| `createPayment` | Record a payment | **Invoice ID**, **Client ID**, **Amount** |
| `deletePayment` | Delete a payment. The invoice has to be paid again | **Payment ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listPayments` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Payment ID | `paymentId` | `string` | For get and delete | — | The ID of the payment |
| Invoice ID | `invoiceId` | `string` | For create | — | The ID of the paid invoice. In the lists, keep only the payments of this invoice |
| Client ID | `clientId` | `string` | For create | — | The ID of the client of the invoice. In the lists, keep only the payments of this client |
| Amount | `amount` | `string` | For create | — | The amount received, such as `100` or `100.50`. It cannot be more than the balance of the invoice |
| Payment Date | `paymentDate` | `string` | ❌ No | today | The day of the payment, such as `2026-12-20` |
| Type ID | `typeId` | `string` | ❌ No | — | How the client paid: see below |
| Transaction Reference | `transactionReference` | `string` | ❌ No | — | The reference of the transfer or of the receipt |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of payments in one page |
| Page | `page` | `number` | ❌ No | `1` | For the lists. The page to read |

### Type ID

| Type ID | Type | Type ID | Type |
|---------|------|---------|------|
| `1` | Bank transfer | `7` | American Express |
| `2` | Cash | `12` | Other credit card |
| `3` | Debit | `13` | PayPal |
| `4` | ACH | `15` | Check |
| `5` | Visa | `29` | SEPA |
| `6` | Mastercard | `31` | Crypto |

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
| `success` | `object` | The answer of Invoice Ninja |
| `error` | `Error` | A field is not correct, or Invoice Ninja refused the request |

### Output Structure

**One payment** (create, get or update):

```json
{
  "data": {
    "id": "kzPdy7aQro",
    "number": "0013",
    "client_id": "VolejRejNm",
    "amount": 300,
    "applied": 300,
    "refunded": 0,
    "date": "2026-12-20",
    "type_id": "1",
    "transaction_reference": "TR-1",
    "paymentables": [{ "invoice_id": "QK9b6nbEvY", "amount": 300 }]
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID of the payment |
| `data.amount` | The amount received |
| `data.applied` | The part used to pay invoices |
| `data.paymentables` | The invoices paid, with the amount of each one |

**A list:** `data` is a list of payments, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted payment is in `data`.

```json
{
  "success": true,
  "message": "Resource successfully deleted",
  "data": { "id": "VolejRejNm" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Record a Bank Transfer

| Field | Value |
|-------|-------|
| Operation | `createPayment` |
| Invoice ID | `QK9b6nbEvY` |
| Client ID | `VolejRejNm` |
| Amount | `300` |
| Payment Date | `2026-12-20` |
| Type ID | `1` |
| Transaction Reference | `TR-1` |

The invoice has a total of `300`. Its balance becomes `0` and its status becomes paid.

---

### Example: Pay the Balance of an Invoice

1. Add an **Invoice Ninja - Invoices** node with `getInvoice`.
2. Add a **Function** node. **Amount** needs a text:

```javascript
return {
  invoice: input.data.id,
  client: input.data.client_id,
  amount: String(input.data.balance),
};
```

3. In **Invoice Ninja - Payments**, choose `createPayment`. With **Expression**, choose `invoice`, `client` and `amount` of the **Function** node for **Invoice ID**, **Client ID** and **Amount**.

The invoice must already be sent: the balance of a draft is `0`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Record a payment in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The payment appears in the **Log** node. Type your own **Host**, **API Token**, **Invoice ID** and **Client ID** first.

### Common Patterns

- **Bank transfer:** Webhook Trigger → Invoice Ninja - Payments (create) → send a receipt
- **Monthly report:** Schedule → Invoice Ninja - Payments (list) → Function (add the amounts)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The invoice is not fully paid

**Cause:** The amount is less than the balance.

**Solution:** Record a second payment with the rest.

#### Duplicate request

**Cause:** The same request was sent twice in the same second, for example by a loop.

**Solution:** Send the requests one after the other, with a **Delay** node of one or two seconds between them.

#### Only a part of the list is returned

**Cause:** The result has one page of 25 records.

**Solution:** Raise **Limit**, or read the next pages with **Page** until `current_page` is equal to `total_pages`.

#### The connection fails

**Cause:** **Host** is wrong, or the server cannot be reached from Fusion.

**Solution:** Open the address in a browser. A server on your own computer or private network must be reachable by Fusion, with `https`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `host is required` | **Host** is empty | Type the address of your Invoice Ninja |
| `apiToken is required` | **API Token** is empty | Paste your token |
| `Credentials require HTTPS to avoid sending API tokens over plaintext connections.` | **Host** starts with `http://` | Use an address with `https://` |
| `Invoice Ninja API Error: 403 …` | The token is wrong or was deleted | Create a new token |
| `Invalid secret` | Your server needs a secret | Fill in **API Secret** |
| `Validation Error: 'paymentId' is required.` | **Payment ID** is empty | Give the ID of the payment |
| `Invoice Ninja API Error: 404 …` | No payment has this ID | Check the ID. The number of a document is not its ID |
| `invoiceId is required for createPayment` | **Invoice ID** is empty | Give the ID of the invoice |
| `clientId is required for createPayment` | **Client ID** is empty | Give the ID of the client |
| `amount is required for createPayment` | **Amount** is empty | Type the amount received |
| `Validation Error: 'amount' must contain digits only, with an optional decimal part (e.g. 75 or 75.50).` | **Amount** has letters, spaces or a currency | Type only the number |
| `Validation Error: 'paymentDate' must use the YYYY-MM-DD format.` | The date is written another way | Write it like `2026-12-20` |
| `Amount cannot be greater than invoice balance` | The amount is more than what is still to pay | Check `balance` with `getInvoice` |
| `amount: Invalid string` | The value chosen with **Expression** is a number | Change it to a text with `String(…)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Invoice Ninja Clients](/docs/invoice-ninja-clients) - Create and find the customers
- [Invoice Ninja Invoices](/docs/invoice-ninja-invoices) - Create and send the invoices
- [Invoice Ninja Quotes](/docs/invoice-ninja-quotes) - Send a price before the invoice
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
