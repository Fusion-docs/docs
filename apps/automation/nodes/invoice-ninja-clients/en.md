---
node_id: "invoice-ninja-clients"
title: "Invoice Ninja Clients"
description: "Create, find, update and delete the clients of your Invoice Ninja account."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - client
  - customer
  - crm
related_nodes:
  - invoice-ninja-invoices
  - invoice-ninja-quotes
  - invoice-ninja-payments
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Clients

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Manage the clients of [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A client is the person or company that receives your invoices. Create the client first: the other Invoice Ninja nodes need its ID.

### Key Features

- **Create and update:** Save the name and the main contact
- **Find:** Read one client or a page of the list
- **Safe update:** The fields you leave empty and the other contacts are kept

### Use Cases

- Create a client when a form is sent
- Update an email address from another tool
- Export the list of clients

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Clients** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Clients** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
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
| `listClients` or `getAllClients` | Read the clients, page by page. The two do the same | **Limit**, **Page** |
| `getClient` | Read one client | **Client ID** |
| `createClient` | Create a client | **Client Name**, and the contact if you want |
| `updateClient` | Change the name or the main contact | **Client ID**, and the fields to change |
| `deleteClient` | Delete a client | **Client ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listClients` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Client ID | `clientId` | `string` | For get, update and delete | — | The ID of the client |
| Client Name | `clientName` | `string` | For create | — | The name of the person or company |
| Contact Email | `contactEmail` | `string` | ❌ No | — | The email that receives the invoices and quotes |
| Contact First Name | `contactFirstName` | `string` | ❌ No | — | The first name of the contact |
| Contact Last Name | `contactLastName` | `string` | ❌ No | — | The last name of the contact |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of clients in one page |
| Page | `page` | `number` | ❌ No | `1` | For the lists. The page to read |

### Delete a Client

`deleteClient` moves the client to the deleted records. It can be restored in Invoice Ninja.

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

**One client** (create, get or update):

```json
{
  "data": {
    "id": "VolejRejNm",
    "name": "Atlas Media",
    "number": "0012",
    "balance": 0,
    "paid_to_date": 0,
    "contacts": [
      { "id": "JX7ax9byv4", "first_name": "Sara", "last_name": "Alami", "email": "sara@example.com", "is_primary": true }
    ]
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID to give to the other nodes |
| `data.balance` | What the client still has to pay |
| `data.paid_to_date` | What the client has already paid |
| `data.contacts` | The people of this client |

**A list:** `data` is a list of clients, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted client is in `data`.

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

### Example: Create a Client

| Field | Value |
|-------|-------|
| Operation | `createClient` |
| Client Name | `Atlas Media` |
| Contact Email | `sara@example.com` |
| Contact First Name | `Sara` |
| Contact Last Name | `Alami` |

The ID of the new client is in `data.id`.

---

### Example: Create a Client, Then an Invoice

1. Add an **Invoice Ninja - Invoices** node after this node.
2. Choose `createInvoice`.
3. Click **Expression** next to **Client ID**, open **Invoice Ninja - Clients**, then `success`, then `data`, and choose `id`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a client in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The new client appears in the **Log** node. Type your own **Host** and **API Token** first.

### Common Patterns

- **New customer:** Webhook Trigger → Invoice Ninja - Clients (create) → send a welcome email
- **Bill a new customer:** Invoice Ninja - Clients (create) → Invoice Ninja - Invoices (create)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The client is created without a contact

**Cause:** The three contact fields are empty.

**Solution:** Fill in at least **Contact Email**: Invoice Ninja needs it to send documents.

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
| `Validation Error: 'clientId' is required.` | **Client ID** is empty | Give the ID of the client |
| `Invoice Ninja API Error: 404 …` | No client has this ID | Check the ID. The number of a document is not its ID |
| `clientName is required for createClient` | **Client Name** is empty | Type the name of the client |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Invoice Ninja Invoices](/docs/invoice-ninja-invoices) - Create and send the invoices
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
