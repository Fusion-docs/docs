---
node_id: "invoice-ninja-invoices"
title: "Invoice Ninja Invoices"
description: "Create, find, update, send and delete invoices in Invoice Ninja."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - invoice
  - billing
  - accounting
related_nodes:
  - invoice-ninja-clients
  - invoice-ninja-quotes
  - invoice-ninja-payments
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Invoices

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Manage the invoices of [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A new invoice is a draft. It becomes active when you send it by email or change its status, and the client then owes the amount.

### Key Features

- **Create:** Prepare an invoice with several lines
- **Send:** Email the invoice to the client
- **Follow:** List the invoices of a client or of a status
- **Change the status:** Mark an invoice as sent, paid or cancelled

### Use Cases

- Create an invoice for each new order
- Send the invoices at the end of the month
- List the invoices that are not paid

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Invoices** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Invoices** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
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
| `listInvoices` or `getAllInvoices` | Read the invoices, page by page. The two do the same | **Client ID**, **Status ID**, **Limit**, **Page** |
| `getInvoice` | Read one invoice | **Invoice ID** |
| `createInvoice` | Create a draft | **Client ID**, **Line Items**, **Due Date** |
| `updateInvoice` | Change the lines, the due date or the status | **Invoice ID**, and the fields to change |
| `sendInvoice` or `emailInvoice` | Send the invoice by email. The two do the same | **Invoice ID** |
| `deleteInvoice` | Delete an invoice | **Invoice ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listInvoices` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Invoice ID | `invoiceId` | `string` | For get, update, send and delete | — | The ID of the invoice |
| Client ID | `clientId` | `string` | For create | — | The ID of the client. In the lists, keep only the invoices of this client |
| Line Items | `lineItems` | `string` | ❌ No | — | The lines of the invoice, in JSON: see below. In an update, they replace all the old lines |
| Due Date | `dueDate` | `string` | ❌ No | — | The last day to pay, such as `2027-01-31` |
| Status ID | `statusId` | `string` | ❌ No | — | The status to set in an update, or to keep in the lists: see below |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of invoices in one page |
| Page | `page` | `number` | ❌ No | `1` | For the lists. The page to read |

### Line Items

**Line Items** is a list in JSON, with one object per line:

```json
[
  { "product_key": "Logo design", "notes": "Three proposals", "cost": 150, "quantity": 2 },
  { "product_key": "Hosting", "notes": "One year", "cost": 90, "quantity": 1 }
]
```

| Property | Description |
|----------|-------------|
| `product_key` | The name of the product or service |
| `notes` | The description |
| `cost` | The price of one unit |
| `quantity` | How many. `qty` is accepted too |
| `discount` | A discount on the line |
| `tax_name1`, `tax_rate1` | The name and the percentage of a tax, such as `"VAT"` and `20` |

### Status ID

| Status ID | Meaning | In a list | In an update |
|-----------|---------|-----------|--------------|
| `1` | Draft | ✅ Yes | ❌ No |
| `2` | Sent, not paid | ✅ Yes | ✅ Marks the invoice as sent, without an email |
| `3` | Partly paid | ✅ Yes | ❌ No: record the payment with **Invoice Ninja - Payments** |
| `4` | Paid | ✅ Yes | ✅ Records a payment of the whole balance |
| `5` | Cancelled | ✅ Yes | ✅ Only for an invoice already sent |

In a list, you can give several values: `2,3` returns all the invoices that still have something to pay.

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

**One invoice** (create, get or update):

```json
{
  "data": {
    "id": "qM7e5Ba2vp",
    "number": "0038",
    "client_id": "VolejRejNm",
    "status_id": "1",
    "amount": 300,
    "balance": 0,
    "date": "2026-12-23",
    "due_date": "2027-01-31",
    "line_items": [
      { "product_key": "Logo design", "cost": 150, "quantity": 2, "line_total": 300 }
    ],
    "invitations": [{ "link": "https://invoicing.co/client/invoice/WpdW3HAf…" }]
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID to give to the other operations |
| `data.number` | The number printed on the invoice |
| `data.status_id` | The status: see **Status ID** |
| `data.amount` | The total |
| `data.balance` | What is still to pay. It is `0` for a draft |
| `data.invitations[0].link` | The page where the client sees the invoice |

After `sendInvoice` or `emailInvoice`, `data` is a list with the invoice.

**A list:** `data` is a list of invoices, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted invoice is in `data`.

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

### Example: Create an Invoice

| Field | Value |
|-------|-------|
| Operation | `createInvoice` |
| Client ID | `VolejRejNm` |
| Line Items | `[{"product_key": "Logo design", "cost": 150, "quantity": 2}]` |
| Due Date | `2027-01-31` |

The result is a draft with an `amount` of `300`.

---

### Example: Send the Invoice

1. Add a second **Invoice Ninja - Invoices** node after the first one, and choose `sendInvoice`.
2. Click **Expression** next to **Invoice ID**, open the first node, then `success`, then `data`, and choose `id`.

The client receives the email, and the status becomes `2`.

---

### Example: Use the Items of an Order

The previous step returns this order:

```json
{
  "client": "VolejRejNm",
  "items": [
    { "name": "Logo design", "price": 150, "count": 2 },
    { "name": "Hosting", "price": 90, "count": 1 }
  ]
}
```

1. Add a **Function** node before **Invoice Ninja - Invoices**. The field needs a text, so the list is changed with `JSON.stringify`:

```javascript
const lines = input.items.map((item) => ({
  product_key: item.name,
  cost: item.price,
  quantity: item.count,
}));
return { client: input.client, lines: JSON.stringify(lines) };
```

2. In **Invoice Ninja - Invoices**, choose `createInvoice`. Click **Expression** next to **Client ID**, open **Function**, then `success`, and choose `client`.
3. Do the same for **Line Items** with `lines`.

The invoice has two lines and a total of `390`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create an invoice in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The new invoice appears in the **Log** node. Type your own **Host**, **API Token** and **Client ID** first.

### Common Patterns

- **Bill an order:** Webhook Trigger → Invoice Ninja - Invoices (create) → Invoice Ninja - Invoices (send)
- **Unpaid invoices:** Schedule → Invoice Ninja - Invoices (list, status `2,3`) → send a reminder

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The client does not receive the email

**Cause:** The contact has no email, or email is not set up in Invoice Ninja.

**Solution:** Add an email to the client, and check the email settings of Invoice Ninja.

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
| `Validation Error: 'invoiceId' is required.` | **Invoice ID** is empty | Give the ID of the invoice |
| `Invoice Ninja API Error: 404 …` | No invoice has this ID | Check the ID. The number of a document is not its ID |
| `clientId is required for createInvoice` | **Client ID** is empty | Give the ID of the client |
| `Validation Error: 'lineItems' must be valid JSON (an array of line item objects).` | **Line Items** is not correct JSON | Compare it with the example in **Line Items** above |
| `Validation Error: 'statusId' can be set to 2 (sent), 4 (paid) or 5 (cancelled).` | Another status was given in an update | Use one of these three values |
| `Invoice Ninja API Error: 429 Too Many Requests - Duplicate request` | The same request was sent twice in one second | Wait a second between the requests |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Invoice Ninja Clients](/docs/invoice-ninja-clients) - Create and find the customers
- [Invoice Ninja Quotes](/docs/invoice-ninja-quotes) - Send a price before the invoice
- [Invoice Ninja Payments](/docs/invoice-ninja-payments) - Record the money received
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
