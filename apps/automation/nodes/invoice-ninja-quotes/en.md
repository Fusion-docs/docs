---
node_id: "invoice-ninja-quotes"
title: "Invoice Ninja Quotes"
description: "Create, find, update, send and delete quotes in Invoice Ninja."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - quote
  - estimate
  - sales
related_nodes:
  - invoice-ninja-clients
  - invoice-ninja-invoices
  - invoice-ninja-payments
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Quotes

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Manage the quotes of [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A quote gives a price to a client before the work starts. A new quote is a draft, until you send it by email.

### Key Features

- **Create:** Prepare a quote with several lines
- **Send:** Email the quote to the client
- **Follow:** List the quotes of a client

### Use Cases

- Answer a price request from a form
- Send a quote after a meeting
- List the quotes of a client

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Quotes** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Quotes** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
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
| `listQuotes` or `getAllQuotes` | Read the quotes, page by page. The two do the same | **Client ID**, **Limit**, **Page** |
| `getQuote` | Read one quote | **Quote ID** |
| `createQuote` | Create a draft | **Client ID**, **Line Items**, **Due Date** |
| `updateQuote` | Change the lines or the date | **Quote ID**, and the fields to change |
| `sendQuote` or `emailQuote` | Send the quote by email. The two do the same | **Quote ID** |
| `deleteQuote` | Delete a quote | **Quote ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listQuotes` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Quote ID | `quoteId` | `string` | For get, update, send and delete | — | The ID of the quote |
| Client ID | `clientId` | `string` | For create | — | The ID of the client. In the lists, keep only the quotes of this client |
| Line Items | `lineItems` | `string` | ❌ No | — | The lines of the quote, in JSON: see below. In an update, they replace all the old lines |
| Due Date | `dueDate` | `string` | ❌ No | — | The quote is valid until this day, such as `2027-01-31` |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of quotes in one page |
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

**One quote** (create, get or update):

```json
{
  "data": {
    "id": "K4oeEva0By",
    "number": "0018",
    "client_id": "VolejRejNm",
    "status_id": "1",
    "amount": 300,
    "date": "2026-12-23",
    "due_date": "2027-01-31",
    "invoice_id": "",
    "line_items": [
      { "product_key": "Logo design", "cost": 150, "quantity": 2, "line_total": 300 }
    ]
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID to give to the other operations |
| `data.number` | The number printed on the quote |
| `data.status_id` | `1` draft, `2` sent, `3` approved by the client, `4` changed to an invoice |
| `data.amount` | The total |
| `data.invoice_id` | The invoice made from this quote, if there is one |

After `sendQuote` or `emailQuote`, `data` is a list with the quote.

**A list:** `data` is a list of quotes, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted quote is in `data`.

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

### Example: Create a Quote

| Field | Value |
|-------|-------|
| Operation | `createQuote` |
| Client ID | `VolejRejNm` |
| Line Items | `[{"product_key": "Logo design", "cost": 150, "quantity": 2}]` |
| Due Date | `2027-01-31` |

The result is a draft with an `amount` of `300`.

---

### Example: Send the Quote

1. Add a second **Invoice Ninja - Quotes** node after the first one, and choose `sendQuote`.
2. Click **Expression** next to **Quote ID**, open the first node, then `success`, then `data`, and choose `id`.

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

1. Add a **Function** node before **Invoice Ninja - Quotes**. The field needs a text, so the list is changed with `JSON.stringify`:

```javascript
const lines = input.items.map((item) => ({
  product_key: item.name,
  cost: item.price,
  quantity: item.count,
}));
return { client: input.client, lines: JSON.stringify(lines) };
```

2. In **Invoice Ninja - Quotes**, choose `createQuote`. Click **Expression** next to **Client ID**, open **Function**, then `success`, and choose `client`.
3. Do the same for **Line Items** with `lines`.

The quote has two lines and a total of `390`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a quote in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The new quote appears in the **Log** node. Type your own **Host**, **API Token** and **Client ID** first.

### Common Patterns

- **Price request:** Webhook Trigger → Invoice Ninja - Quotes (create) → Invoice Ninja - Quotes (send)
- **Follow-up:** Schedule → Invoice Ninja - Quotes (list) → keep the quotes with the status `2`

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The client does not receive the email

**Cause:** The contact has no email, or email is not set up in Invoice Ninja.

**Solution:** Add an email to the client, and check the email settings of Invoice Ninja.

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
| `Validation Error: 'quoteId' is required.` | **Quote ID** is empty | Give the ID of the quote |
| `Invoice Ninja API Error: 404 …` | No quote has this ID | Check the ID. The number of a document is not its ID |
| `clientId is required for createQuote` | **Client ID** is empty | Give the ID of the client |
| `Validation Error: 'lineItems' must be valid JSON (an array of line item objects).` | **Line Items** is not correct JSON | Compare it with the example in **Line Items** above |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Invoice Ninja Clients](/docs/invoice-ninja-clients) - Create and find the customers
- [Invoice Ninja Invoices](/docs/invoice-ninja-invoices) - Create and send the invoices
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
