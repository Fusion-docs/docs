---
node_id: "unleashed-action"
title: "Unleashed Software"
description: "Read products, orders, stock and warehouses in Unleashed, and create sales orders."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - unleashed
  - inventory
  - stock
  - sales-orders
  - warehouses
related_nodes:
  - odoo
  - quickbooks
  - http-request
---

<!-- SECTION: header -->
# Unleashed Software

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Read products, customers, orders, stock and warehouses in Unleashed, and create sales orders.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Unleashed Software** node connects a workflow to Unleashed, a tool to manage stock and orders.

> ⚠️ **Unleashed is a paid service.** This page describes the settings of the node, but the node was not tested with a real account.

Fusion also has an **Unleashed** node. Use this one to create sales orders, or to read purchase orders, stock and warehouses. Use the other one to create or update products.

### Use Cases

- Check the stock every morning and send it to your team
- Create a sales order when a customer buys in your shop
- List the purchase orders for a report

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
| `operation` | `enum` | ✅ Yes | `listProducts` | What to do. See the list below |

| Operation | What it does | Fields used |
|---|---|---|
| `listProducts` | List the products | `pageNumber`, `limit` |
| `getProduct` | Read one product | `productCode` |
| `listCustomers` | List the customers | `pageNumber`, `limit` |
| `getCustomer` | Read one customer | `customerCode` |
| `listSalesOrders` | List the sales orders | `pageNumber`, `limit` |
| `getSalesOrder` | Read one sales order | `orderNumber` |
| `createSalesOrder` | Add a sales order | `payload` |
| `listPurchaseOrders` | List the purchase orders | `pageNumber`, `limit` |
| `getStockOnHand` | List the stock of the products | `pageNumber`, `limit` |
| `listWarehouses` | List the warehouses | — |

### Fields

A GUID is the long ID that Unleashed gives to each product, order or customer.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `productCode` | `string` | For `getProduct` | — | Product code or GUID |
| `customerCode` | `string` | For `getCustomer` | — | Customer code or GUID |
| `orderNumber` | `string` | For `getSalesOrder` | — | Order number or GUID |
| `payload` | `string` | For `createSalesOrder` | — | The sales order, as JSON text. When it is empty, the node uses the data of its input |
| `pageNumber` | `number` | ❌ No | `1` | Page to read. The first page is 1 |
| `limit` | `number` | ❌ No | `200` | Results per page, from 1 to 1000 |

### What a Sales Order Needs

Unleashed asks for these fields in `payload`. The full list is in the [Unleashed documentation](https://apidocs.unleashedsoftware.com/SalesOrders).

| Field | What to write |
|---|---|
| `Customer` | The customer, with its `CustomerCode` or `Guid` |
| `Warehouse` | The warehouse, with its `WarehouseCode` or `Guid` |
| `OrderStatus` | Status of the order, e.g. `Parked` |
| `ExchangeRate` | Exchange rate. `1` for your own currency |
| `Tax` and `TaxRate` | The tax and its rate |
| `SalesOrderLines` | One line or more, with the product, the quantity and the price |
| `SubTotal` | Sum of the lines, without tax |
| `TaxTotal` | Sum of the taxes |
| `Total` | `SubTotal` plus `TaxTotal` |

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

### Example: Check the Stock

```json
{
  "operation": "getStockOnHand",
  "pageNumber": 1,
  "limit": 50
}
```

### Example: Read a Sales Order

```json
{
  "operation": "getSalesOrder",
  "orderNumber": "SO-00000123"
}
```

### Example: Read a Customer

```json
{
  "operation": "getCustomer",
  "customerCode": "ACME"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Unleashed warehouses
```

1. Open the **Unleashed Software** node. Fill in `apiId` and `apiKey`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from Unleashed. The example only reads the warehouses, it changes nothing.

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

#### The sales order is not created

**Cause:** The JSON text is wrong, a field is missing, or the totals are not correct.

**Solution:** Check that `payload` is valid JSON and has all the fields of the list above. `Total` must be `SubTotal` plus `TaxTotal`.

#### A product, a customer or an order is not found

**Cause:** The code is wrong.

**Solution:** Copy the code from Unleashed, or use the GUID.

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
