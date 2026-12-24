---
node_id: "invoice-ninja-expenses"
title: "Invoice Ninja Expenses"
description: "Record, find, update and delete your expenses in Invoice Ninja."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - expense
  - accounting
  - finance
related_nodes:
  - invoice-ninja-clients
  - invoice-ninja-invoices
  - invoice-ninja-quotes
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Expenses

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Record what your company spends in [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An expense has an amount and a date. You can link it to a client, a category and a vendor, the company that you paid.

### Key Features

- **Record:** Save an expense with its date and notes
- **Sort:** Link it to a client, a category or a vendor
- **Find:** List the expenses with these three filters

### Use Cases

- Save an expense from a form
- Follow the costs of a client
- Export the expenses of a category

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Expenses** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Expenses** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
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
| `listExpenses` or `getAllExpenses` | Read the expenses, page by page. The two do the same | **Client ID**, **Category ID**, **Vendor ID**, **Limit**, **Page** |
| `getExpense` | Read one expense | **Expense ID** |
| `createExpense` | Record an expense | **Amount**, and the other fields if you want |
| `updateExpense` | Change an expense. The empty fields are not changed | **Expense ID**, and the fields to change |
| `deleteExpense` | Delete an expense | **Expense ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listExpenses` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Expense ID | `expenseId` | `string` | For get, update and delete | — | The ID of the expense |
| Amount | `amount` | `string` | For create | — | The amount spent, such as `75` or `75.50` |
| Client ID | `clientId` | `string` | ❌ No | — | The client of this expense. In the lists, keep only the expenses of this client |
| Category ID | `categoryId` | `string` | ❌ No | — | The category of the expense. In the lists, keep only this category. You can give several, separated by commas |
| Vendor ID | `vendorId` | `string` | ❌ No | — | The company you paid. In the lists, keep only this vendor |
| Expense Date | `expenseDate` | `string` | ❌ No | today | The day of the expense, such as `2026-12-20` |
| Public Notes | `publicNotes` | `string` | ❌ No | — | A description. The client can see it if the expense is added to an invoice |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of expenses in one page |
| Page | `page` | `number` | ❌ No | `1` | For the lists. The page to read |

### Categories and Vendors

Create the categories in **Settings**, then **Expense Categories**, and the vendors in **Vendors**. Open one in Invoice Ninja: its ID is in the address of the browser.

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

**One expense** (create, get or update):

```json
{
  "data": {
    "id": "oBDbDxbl2E",
    "number": "0015",
    "amount": 75.5,
    "date": "2026-12-20",
    "client_id": "VolejRejNm",
    "category_id": "Wpmbk5ezJn",
    "vendor_id": "Opnel5aKBz",
    "public_notes": "Taxi",
    "invoice_id": ""
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID to give to the other operations |
| `data.number` | The number of the expense |
| `data.amount` | The amount |
| `data.invoice_id` | The invoice that contains the expense, if there is one |

**A list:** `data` is a list of expenses, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted expense is in `data`.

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

### Example: Record a Taxi

| Field | Value |
|-------|-------|
| Operation | `createExpense` |
| Amount | `75.50` |
| Expense Date | `2026-12-20` |
| Public Notes | `Taxi` |

---

### Example: Total of the Expenses of a Client

1. In **Invoice Ninja - Expenses**, choose `listExpenses`, type the **Client ID** and `100` in **Limit**.
2. Add a **Function** node with this code:

```javascript
return { total: input.data.reduce((sum, expense) => sum + expense.amount, 0) };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Record an expense in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The expense appears in the **Log** node. Type your own **Host** and **API Token** first.

### Common Patterns

- **Expense form:** Webhook Trigger → Invoice Ninja - Expenses (create)
- **Costs of a client:** Invoice Ninja - Expenses (list) → Function (add the amounts)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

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
| `Validation Error: 'expenseId' is required.` | **Expense ID** is empty | Give the ID of the expense |
| `Invoice Ninja API Error: 404 …` | No expense has this ID | Check the ID. The number of a document is not its ID |
| `amount is required for createExpense` | **Amount** is empty | Type the amount |
| `Validation Error: 'amount' must contain digits only, with an optional decimal part (e.g. 75 or 75.50).` | **Amount** has letters, spaces or a currency | Type only the number |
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
