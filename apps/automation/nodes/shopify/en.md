---
node_id: "shopify"
title: "Shopify"
description: "Create, read, update and delete products and orders in Shopify."
category: "Business & Commerce"
subcategory: "E-Commerce"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - shopify
  - e-commerce
  - products
  - orders
  - store
related_nodes:
  - square
  - stripe
  - split-out
---

<!-- SECTION: header -->
# Shopify

> **Category:** Business & Commerce | **Subcategory:** E-Commerce | **Type:** Action Node

Create, read, update and delete the products and orders of your Shopify store.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Shopify** node connects a workflow to your online store. It works with two resources: **products** and **orders**.

### Use Cases

- Add new products from a spreadsheet to your store
- Send the orders of the day to your team
- Add a note or a tag to an order

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `shopDomain` | `string` | ✅ Yes | — | Address of your store, e.g. `your-store.myshopify.com` |
| `clientId` | `string` | ⚠️ See below | — | Client ID of your Shopify app |
| `clientSecret` | `string` | ⚠️ See below | — | Client secret of the same app |
| `accessToken` | `string` | ⚠️ See below | — | Admin API access token of your app |
| `apiVersion` | `string` | ✅ Yes | `2026-07` | Version of the Shopify API. See the [list of versions](https://shopify.dev/docs/api/usage/versioning) |

Fill in `clientId` and `clientSecret`, or fill in only `accessToken`. With the first two, the node creates a new token by itself. A token created this way works for 24 hours.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### How to Get the Login Values

1. Open the [Dev Dashboard](https://dev.shopify.com/dashboard/). To test safely, create a store under **Stores → Create store → Dev**.
2. Choose **Apps → Create app → Start from Dev Dashboard**, and give the app a name.
3. In **Scopes**, enter these values, then click **Release**:

   ```
   read_products,write_products,read_orders,write_orders
   ```

4. Click **Install app** and choose your store. The app and the store must belong to the same organization.
5. Open the app's **Settings**, and copy the **Client ID** and the **Client secret**.

**For orders, one more step is needed.** In the app's **Settings**, find **Access requests → Protected customer data** and click **Manage**. Choose a reason and save. Without this step, Shopify refuses to show the orders. [Shopify explains it here](https://shopify.dev/docs/apps/launch/protected-customer-data).

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `resource` | `enum` | ✅ Yes | `Product` | `Product` or `Order` |
| `productOperation` | `enum` | For products | `Get All Products` | `Create Product`, `Get Product`, `Get All Products`, `Update Product` or `Delete Product` |
| `orderOperation` | `enum` | For orders | `Get All Orders` | `Create Order`, `Get Order`, `Get All Orders`, `Update Order` or `Delete Order` |
| `product` | `object` | For products | — | Fields of the product. See below |
| `order` | `object` | For orders | — | Fields of the order. See below |

> ⚠️ When you change the operation, check the fields again. The node empties most of them.

### Product Fields

| Field | Used in | Description |
|---|---|---|
| `productId` | Get, Update, Delete | ID of the product |
| `title`, `bodyHtml`, `vendor` | Create, Update | Name, description in HTML, and brand |
| `productType`, `tags` | Create, Update | Category, and tags separated by commas |
| `status` | Create, Update | `active`, `draft` or `archived`. The form chooses `active` |
| `variants` | Create, Update | Versions of the product, each with its own `price` and `sku` |

> ⚠️ `Update Product` also sends the `status`. If your product is a draft, choose `draft`, or the update can publish it.

### Order Fields

| Field | Used in | Description |
|---|---|---|
| `orderId` | Get, Update, Delete | ID of the order |
| `lineItems` | Create | The items. Each one needs a `quantity`, and a `variantId` or a `title` with a `price` |
| `email` | Create, Update | Email of the customer |
| `note`, `tags` | Create, Update | A note, and tags separated by commas |
| `financialStatus` | Create | Payment status. The form chooses `pending` |
| `fulfillmentStatus` | Create | Shipping status: `fulfilled`, `partial` or `restocked`. The form chooses `fulfilled` |
| `inventoryBehavior` | Create | How to change the stock. The form chooses `bypass`: the stock does not change |
| `sendReceipt`, `sendFulfillmentReceipt` | Create | Send an email to the customer |
| `discountCodes` | Create | Discount. Shopify uses only the first one |
| `shippingAddress` | Create, Update | Where to send the order |
| `customer`, `billingAddress` | Create | The customer, and the address for the invoice |

> ⚠️ An order made with the form is marked as **fulfilled** (already sent), and the list has no value for "not sent yet". Check the order in Shopify if you still have to send it.

### Reading Fields

| Field | Default | Description |
|---|---|---|
| `fields` | — | Names of the fields to read, separated by commas. Without it, you get all of them |
| `limit` | `50` | Results per page, from 1 to 250 |
| `pageInfo` | — | Cursor of the next page, from `nextPageInfo` of the last answer |
| `returnAll` | `false` | Read all the pages at once |
| `maxPages` | `100` | Highest number of pages for `returnAll` |
| `status` | `any` | Only for orders: `open`, `closed`, `cancelled` or `any` |

With the `read_orders` scope, Shopify shows only the orders of the [last 60 days](https://shopify.dev/docs/api/usage/access-scopes).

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
| `success` | `object` | The answer from Shopify |
| `error` | `Error` | Shopify refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `Get All Products`, `Get All Orders` | `products` or `orders`: the list. `pagination`: `hasNextPage`, `nextPageInfo` and `pagesFetched` |
| Create, Get, Update | `product` or `order` |
| Delete | `success`, with the `productId` or the `orderId` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples, and some outputs are shortened.

### Example: List Products

```json
{
  "shopDomain": "your-store.myshopify.com",
  "apiVersion": "2026-07",
  "resource": "Product",
  "productOperation": "Get All Products",
  "product": {
    "fields": "id,title,status",
    "limit": 2
  }
}
```

**Output:**

```json
{
  "products": [
    {
      "id": 1234567890123,
      "title": "Gift Card",
      "status": "active"
    },
    {
      "id": 1234567890124,
      "title": "The Draft Snowboard",
      "status": "draft"
    }
  ],
  "pagination": {
    "hasNextPage": true,
    "nextPageInfo": "eyJsYXN0X2lkIjo...",
    "pagesFetched": 1
  }
}
```

### Example: Add a Product

```json
{
  "shopDomain": "your-store.myshopify.com",
  "apiVersion": "2026-07",
  "resource": "Product",
  "productOperation": "Create Product",
  "product": {
    "title": "Blue Mug",
    "bodyHtml": "<p>A blue mug</p>",
    "vendor": "Acme",
    "status": "active",
    "variants": [
      {
        "price": "12.50",
        "sku": "MUG-BLUE"
      }
    ]
  }
}
```

**Output:**

```json
{
  "product": {
    "id": 1234567890123,
    "title": "Blue Mug",
    "vendor": "Acme",
    "status": "active",
    "variants": [
      {
        "id": 1234567890128,
        "price": "12.50",
        "sku": "MUG-BLUE"
      }
    ]
  }
}
```

### Example: Create an Order

```json
{
  "shopDomain": "your-store.myshopify.com",
  "apiVersion": "2026-07",
  "resource": "Order",
  "orderOperation": "Create Order",
  "order": {
    "lineItems": [
      {
        "title": "Blue Mug",
        "price": "12.50",
        "quantity": 2
      }
    ],
    "financialStatus": "pending",
    "fulfillmentStatus": "fulfilled",
    "inventoryBehavior": "bypass",
    "note": "Phone order"
  }
}
```

**Output:**

```json
{
  "order": {
    "id": 2345678901234,
    "name": "#1001",
    "total_price": "25.00",
    "currency": "MAD",
    "financial_status": "pending",
    "fulfillment_status": "fulfilled",
    "note": "Phone order"
  }
}
```

### Example: Delete an Order

```json
{
  "shopDomain": "your-store.myshopify.com",
  "apiVersion": "2026-07",
  "resource": "Order",
  "orderOperation": "Delete Order",
  "order": {
    "orderId": "2345678901234"
  }
}
```

**Output:**

```json
{
  "success": true,
  "orderId": "2345678901234",
  "response": {}
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List products from Shopify
```

1. Open the **Shopify** node. Fill in `shopDomain`, `clientId` and `clientSecret`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows up to 10 products of your store.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `This app is not approved to access REST endpoints with protected customer data`

**Cause:** Your app does not have access to customer data, and orders need it.

**Solution:** In the app's **Settings**, open **Protected customer data** and choose a reason. See the configuration section above.

#### `HTTP 404 ... Not Found`

**Cause:** There is no product or order with this ID, or it was deleted.

**Solution:** Check the ID with `Get All Products` or `Get All Orders`.

#### New orders are already marked as sent

**Cause:** The form chooses `fulfilled` for `fulfillmentStatus`, and has no value for "not sent yet".

**Solution:** Open the order in Shopify and cancel its fulfillment there.

#### Some products are missing from the list

**Cause:** The node reads one page only.

**Solution:** Turn on `returnAll`, or send `nextPageInfo` in `pageInfo` to read the next page.

#### Older orders are missing

**Cause:** The `read_orders` scope covers only the last 60 days.

**Solution:** Ask for the `read_all_orders` scope too.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Square](/docs/square) - Payments, customers and orders with Square
- [Stripe](/docs/stripe) - Online payments
- [Split Out](/docs/split-out) - Handle the products or orders one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
