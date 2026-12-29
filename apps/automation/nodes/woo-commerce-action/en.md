---
node_id: "woo-commerce-action"
title: "WooCommerce"
description: "Create, read, update and delete products, orders and customers in WooCommerce."
category: "Business & Commerce"
subcategory: "E-Commerce"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - woocommerce
  - wordpress
  - e-commerce
  - products
  - orders
  - customers
related_nodes:
  - shopify
  - stripe
  - split-out
---

<!-- SECTION: header -->
# WooCommerce

> **Category:** Business & Commerce | **Subcategory:** E-Commerce | **Type:** Action Node

Create, read, update and delete the products, orders and customers of your WooCommerce store.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **WooCommerce** node connects a workflow to your WordPress store. It works with three resources: **products**, **orders** and **customers**.

### Use Cases

- Add new products from a spreadsheet to your store
- Create an order when a customer calls you
- Send the list of new orders to your team

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `siteUrl` | `string` | ✅ Yes | — | Address of your store, e.g. `https://your-store.example.com` |
| `consumerKey` | `string` | ✅ Yes | — | REST API key of your store. It starts with `ck_` |
| `consumerSecret` | `string` | ✅ Yes | — | Secret of the same key. It starts with `cs_` |

> ⚠️ Keep the key and the secret private. Remove them before you export or share the workflow.

### How to Get the Keys

1. In WordPress, open **Settings → Permalinks**. Choose any option except **Plain**, and save.
2. Open **WooCommerce → Settings → Advanced → REST API**, and click **Add key**.
3. Write a description, choose your user, and set the permissions to **Read/Write**.
4. Click **Generate API key**. Copy the key and the secret now: the secret is shown only once.

[WooCommerce explains these steps here](https://woocommerce.com/document/woocommerce-rest-api/).

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `resource` | `enum` | ✅ Yes | `Product` | `Product`, `Order` or `Customer` |
| `productOperation` | `enum` | For products | `Get All Products` | `Create Product`, `Get Product`, `Get All Products`, `Update Product` or `Delete Product` |
| `orderOperation` | `enum` | For orders | `Get All Orders` | `Create Order`, `Get Order`, `Get All Orders`, `Update Order` or `Delete Order` |
| `customerOperation` | `enum` | For customers | `Get All Customers` | `Create Customer`, `Get Customer`, `Get All Customers`, `Update Customer` or `Delete Customer` |
| `data` | `object` | ✅ Yes | — | The fields, inside `product`, `order` or `customer`. See below |

> ⚠️ When you change the operation, check the fields again. Some values stay from the last operation, and others are emptied.

### Product Fields

| Field | Used in | Description |
|---|---|---|
| `productId` | Get, Update, Delete | ID of the product |
| `name`, `description`, `short_description` | Create, Update | Name and texts of the product |
| `regular_price`, `sale_price` | Create, Update | Prices, written as text, e.g. `12.50` |
| `sku` | Create, Update, Get All | Your own reference for the product |
| `type` | Create, Update, Get All | `simple`, `grouped`, `external` or `variable` |
| `status` | Create, Update, Get All | `draft`, `pending`, `private` or `publish`. Use `any` only with `Get All Products` |
| `manage_stock`, `stock_quantity`, `stock_status` | Create, Update | Follow the stock, the number of items, and `instock`, `outofstock` or `onbackorder` |
| `categories`, `tags`, `images`, `attributes` | Create, Update | Lists. Categories and tags are found by their ID |
| `min_price`, `max_price`, `on_sale` | Get All | Filters for the list |
| `force` | Delete | Off: the product goes to the trash. On: it is deleted forever |

> ⚠️ `Update Product` also sends the values chosen in the lists, like `status` and `stock_status`. Check them before you save, or the update can change them.

### Order Fields

| Field | Used in | Description |
|---|---|---|
| `orderId` | Get, Update, Delete | ID of the order |
| `line_items` | Create, Update | The products. Each one has a `product_id` and a `quantity` |
| `status` | Create, Update, Get All | Status, e.g. `pending`, `processing` or `completed` |
| `customer_id` | Create, Update | ID of the customer, or `0` for a guest |
| `customer_note` | Create, Update | Note from the customer |
| `payment_method`, `payment_method_title`, `set_paid` | Create, Update | How the order is paid, and if it is already paid |
| `billing`, `shipping` | Create, Update | Addresses |
| `shipping_lines`, `fee_lines`, `coupon_lines` | Create, Update | Shipping costs, fees and coupons |
| `customer`, `product` | Get All | Only the orders of this customer, or with this product |
| `force` | Delete | Off: the order goes to the trash. On: it is deleted forever |

> ⚠️ `Update Order` **adds** the products in `line_items` to the order. To change only the note or the status, leave `line_items` empty.

### Customer Fields

| Field | Used in | Description |
|---|---|---|
| `customerId` | Get, Update, Delete | ID of the customer |
| `email` | Create, Update, Get All | Email of the customer |
| `first_name`, `last_name` | Create, Update | Name of the customer |
| `username`, `password` | Create, Update | Login of the customer. If you leave them empty, the store can create them |
| `billing`, `shipping` | Create, Update | Addresses |
| `role` | Get All | Only the users with this role, e.g. `customer` |
| `force` | Delete | Must be on. Customers have no trash |

### List Fields

These fields work with the three `Get All` operations.

| Field | Default | Description |
|---|---|---|
| `page` | `1` | Page to read |
| `per_page` | `10` | Results per page |
| `search` | — | Text to look for |
| `include`, `exclude` | — | Read only these IDs, or leave them out |
| `offset` | — | Number of results to skip |
| `order` | `desc` (`asc` for customers) | `asc` or `desc` |
| `orderby` | `date` (`name` for customers) | Field used to sort the list |
| `context` | `view` | `view`, or `edit` to see more fields |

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
| `success` | `object` | The answer from your store |
| `error` | `Error` | The store refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `Get All ...` | `products`, `orders` or `customers`: the list. `pagination`: `page`, `per_page`, `total`, `total_pages` and `has_next_page` |
| Create, Get, Update | The product, the order or the customer |
| Delete | `success`, `force`, the ID, and the deleted item in `response` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The key and the secret are left out of these examples, and the outputs are shortened.

### Example: Add a Product

```json
{
  "siteUrl": "https://your-store.example.com",
  "resource": "Product",
  "productOperation": "Create Product",
  "data": {
    "product": {
      "name": "Blue Mug",
      "type": "simple",
      "status": "publish",
      "regular_price": "12.50",
      "sku": "MUG-BLUE"
    }
  }
}
```

**Output:**

```json
{
  "id": 13,
  "name": "Blue Mug",
  "type": "simple",
  "status": "publish",
  "sku": "MUG-BLUE",
  "price": "12.50",
  "stock_status": "instock"
}
```

### Example: Create an Order

```json
{
  "siteUrl": "https://your-store.example.com",
  "resource": "Order",
  "orderOperation": "Create Order",
  "data": {
    "order": {
      "status": "pending",
      "customer_note": "Phone order",
      "line_items": [
        {
          "product_id": 13,
          "quantity": 2
        }
      ]
    }
  }
}
```

**Output:**

```json
{
  "id": 14,
  "status": "pending",
  "currency": "USD",
  "total": "25.00",
  "customer_note": "Phone order",
  "line_items": [
    {
      "id": 1,
      "name": "Blue Mug",
      "product_id": 13,
      "quantity": 2,
      "total": "25.00"
    }
  ]
}
```

### Example: List Products

```json
{
  "siteUrl": "https://your-store.example.com",
  "resource": "Product",
  "productOperation": "Get All Products",
  "data": {
    "product": {
      "status": "any",
      "page": 1,
      "per_page": 10
    }
  }
}
```

**Output:**

```json
{
  "products": [
    {
      "id": 13,
      "name": "Blue Mug",
      "status": "publish",
      "price": "12.50"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total": 1,
    "total_pages": 1,
    "has_next_page": false
  }
}
```

### Example: Delete a Customer

```json
{
  "siteUrl": "https://your-store.example.com",
  "resource": "Customer",
  "customerOperation": "Delete Customer",
  "data": {
    "customer": {
      "customerId": "2",
      "force": true
    }
  }
}
```

**Output:**

```json
{
  "success": true,
  "customerId": "2",
  "force": true,
  "response": {
    "id": 2,
    "email": "customer@example.com",
    "first_name": "Sara"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List products from WooCommerce
```

1. Open the **WooCommerce** node. Fill in `siteUrl`, `consumerKey` and `consumerSecret`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows up to 10 products of your store.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Invalid parameter(s): status`

**Cause:** You create or update a product with the status `any`. The form can choose it by itself.

**Solution:** Choose `draft`, `pending`, `private` or `publish`.

#### `Customers do not support trashing`

**Cause:** You delete a customer with `force` off.

**Solution:** Turn on `force`. The customer is then deleted forever.

#### The order has the same product twice

**Cause:** `Update Order` adds the products of `line_items` again.

**Solution:** Leave `line_items` empty when you change only the note or the status.

#### Some products are missing from the list

**Cause:** The form can choose the type `simple`, so it leaves out the other types. The node also reads one page only.

**Solution:** Check `type`. If `has_next_page` is `true`, read the next `page`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Shopify](/docs/shopify) - Products and orders of a Shopify store
- [Stripe](/docs/stripe) - Online payments
- [Split Out](/docs/split-out) - Handle the products or orders one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
