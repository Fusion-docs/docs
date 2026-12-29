---
node_id: "unleashed"
title: "Unleashed"
description: "Manage the products of Unleashed, and read its sales orders and customers."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - unleashed
  - inventory
  - products
  - orders
  - customers
related_nodes:
  - odoo
  - quickbooks
  - http-request
---

<!-- SECTION: header -->
# Unleashed

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Read, create and update products in Unleashed, and read its sales orders and customers.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Unleashed** node connects a workflow to Unleashed, a tool to manage stock and orders.

> ⚠️ **Unleashed is a paid service.** This page describes the settings of the node, but the node was not tested with a real account.

Fusion also has an **Unleashed Software** node. Use this one to create or update products. Use the other one to create sales orders, or to read purchase orders, stock and warehouses.

### Use Cases

- Add a new product from a form or a spreadsheet
- Send the sales orders of the day to another tool
- Find a customer with its code

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiId` | `string` | ✅ Yes | — | API ID of your Unleashed account |
| `apiKey` | `string` | ✅ Yes | — | API key of your Unleashed account |

> ⚠️ Keep the API ID and the API key private. Remove them before you export or share the workflow.

### How to Get the API ID and Key

1. Sign in to [Unleashed](https://www.unleashedsoftware.com) as the owner of the account. Other users cannot see the API ID and key.
2. Open **Unleashed API Access** in the integration settings.
3. Copy the API ID and paste it in `apiId`.
4. Copy the API key and paste it in `apiKey`.

Unleashed has a free trial, and [trial accounts can use the API](https://apidocs.unleashedsoftware.com/).

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `getProducts` | What to do. See the list below |

| Operation | What it does | Fields used |
|---|---|---|
| `getProducts` | List the products | `startDate`, `endDate`, `pageNumber`, `limit` |
| `getProduct` | Read one product | `productCode` |
| `createProduct` | Add a product | `payload` |
| `updateProduct` | Change a product | `productGuid`, `payload` |
| `getOrders` | List the sales orders | `startDate`, `endDate`, `pageNumber`, `limit` |
| `getOrder` | Read one sales order | `orderId` |
| `getCustomers` | List the customers | `pageNumber`, `limit` |
| `getCustomer` | Read one customer | `customerCode` |

### Fields

A GUID is the long ID that Unleashed gives to each product, order or customer.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `productCode` | `string` | For `getProduct` | — | Product code or GUID |
| `productGuid` | `string` | For `updateProduct` | — | GUID of the product to change |
| `orderId` | `string` | For `getOrder` | — | Order number or GUID |
| `customerCode` | `string` | For `getCustomer` | — | Customer code or GUID |
| `payload` | `string` | For create and update | — | The product, as JSON text. When it is empty, the node uses the data of its input |
| `startDate` | `string` | ❌ No | — | Start of the period, e.g. `2026-12-01` |
| `endDate` | `string` | ❌ No | — | End of the period, e.g. `2026-12-31` |
| `pageNumber` | `number` | ❌ No | `1` | Page to read. The first page is 1 |
| `limit` | `number` | ❌ No | `200` | Results per page, from 1 to 1000 |

The names of the product fields are in the [Unleashed documentation](https://apidocs.unleashedsoftware.com/Products).

> ⚠️ **`updateProduct` can erase data.** Unleashed clears the fields that you leave blank. Read the product first with `getProduct`, change what you need, and send all its fields back.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Unleashed |
| `error` | `Error` | Unleashed refused the request, or a setting is wrong |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The API ID and key are left out.

### Example: Sales Orders of a Month

```json
{
  "operation": "getOrders",
  "startDate": "2026-12-01",
  "endDate": "2026-12-31",
  "pageNumber": 1,
  "limit": 50
}
```

### Example: Read a Product

```json
{
  "operation": "getProduct",
  "productCode": "CHAIR-01"
}
```

### Example: Create a Product

```json
{
  "operation": "createProduct",
  "payload": "{\"ProductCode\": \"CHAIR-01\", \"ProductDescription\": \"Wooden chair\"}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List products from Unleashed
```

1. Open the **Unleashed** node. Fill in `apiId` and `apiKey`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from Unleashed. The example reads 10 products, it changes nothing.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Unleashed refuses the login

**Cause:** The API ID or the API key is wrong, or they are swapped.

**Solution:** Copy both again from **Unleashed API Access**.

#### You cannot find the API ID and key

**Cause:** You are not the owner of the Unleashed account.

**Solution:** Ask the owner to give them to you.

#### The list is not complete

**Cause:** The node reads one page at a time.

**Solution:** Read the next page with `pageNumber`, or raise `limit`.

#### The list is slow

**Cause:** The page is too big.

**Solution:** Use a smaller `limit`.

#### Fields are empty after `updateProduct`

**Cause:** Unleashed clears the fields that you do not send.

**Solution:** Read the product first, and send all its fields back.

#### The product is not created

**Cause:** The JSON text is wrong, or a field is missing.

**Solution:** Check that `payload` is valid JSON, and that it has a `ProductCode` and a `ProductDescription`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Odoo](/docs/odoo) - Manage products, customers and orders in Odoo
- [QuickBooks](/docs/quickbooks) - Customers and invoices in QuickBooks
- [HTTP Request](/docs/http-request) - Call any other API

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
