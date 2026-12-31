---
node_id: "bitsnap"
title: "Bitsnap"
description: "Manage the products, payment links, orders and coupons of a Bitsnap shop, and read its sales."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - bitsnap
  - ecommerce
  - payments
  - coupons
  - orders
related_nodes:
  - stripe
  - gumroad
  - hotmart
---

<!-- SECTION: overview -->
# Bitsnap

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage a **Bitsnap** shop (digital products, courses, tickets) from your workflows: create and update products, send **payment links**, read the orders, manage the coupons and their codes, and follow the sales. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Sell from a chat:** Create a payment link and send it to the customer on WhatsApp or by email.
- **Catalogue:** Create or update the products from a spreadsheet.
- **Campaigns:** Create a coupon and one code per influencer, with a limit of uses.
- **Reports:** Send the orders and the revenue of the last 30 days to the team.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `product` | `getAll` (default), `get`, `create`, `update` |
| `order` | `getAll`, `get` |
| `checkout` | `createLink`, `settleTestPayment` |
| `coupon` | `getAll`, `create`, `update`, `delete` |
| `couponCode` | `create`, `update`, `delete` |
| `salesSummary` | `get` |
| `account` | `get` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Bitsnap API key, from **Settings → Developers**. `bs_test_...` for the test environment, `bs_live_...` for real sales. |

When you create the key, turn on the **scopes** you need and, to create or change something, the **write switch**:

| Operations | Scope |
|------------|-------|
| product: read / write | `products:read` / `products:write` |
| order | `orders:read`, and `customers:pii` to see and search the buyers |
| checkout | `checkout:create` |
| coupon and couponCode: read / write | `coupons:read` / `coupons:write` |
| salesSummary | `stats:read` |

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `product`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `productOperation`, `checkoutOperation`. |

### Product

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `productId` | get, update | Yes | Product, from `getAll`. |
| `name` | create, update | To create | Name shown to the buyers. |
| `price` | create, update | To create | Decimal amount, e.g. `19.99`. `0`: free. |
| `currency` | create, update | To change the price | Three letters, e.g. `EUR`. A new product uses `PLN` when empty. |
| `productStatus` | create, update | No | `published`, `unpublished` or `draft`. `default`: draft for a new product, unchanged for an update. |
| `availableQuantity` | create, update | No | Units that can be sold. `0`: sold out. Empty: not tracked. |
| `images` | create, update | No | https addresses separated by commas. An update replaces all the images. |
| `variantsJson` | create, update | No | List of variants with `name`, `price` and, if needed, `availableQuantity`. An update replaces **all** the variants: keep the `id` of the ones to keep. |
| `search`, `includeDrafts`, `limit` | getAll | No | Text in the name, products not on sale, and number of results. |

> Bitsnap has no API to delete a product. Set `productStatus` to `unpublished` to stop selling it.

### Order

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `orderId` | get | Yes | Order, from `getAll` or from checkout → `createLink`. |
| `orderStatuses` | getAll | No | `created`, `unpaid`, `paid`, `in_progress`, `sent`, `completed`, `canceled`, `returned`, `issue`, separated by commas. |
| `productIds`, `search` | getAll | No | Products of the order, and name or email of the buyer. |
| `from`, `to`, `limit` | getAll | No | Creation dates (UTC, `to` is not included), and number of results. |

> `getAll` gives a short version of the orders: ID, status, buyer, date and total. Read the items and the payment with `get`.

### Checkout

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `items` | createLink | Yes | Product or variant IDs, separated by commas. Add `:number` for a quantity, e.g. `ID1, ID2:3`. The products must be published. |
| `customerEmail` | createLink | No | Fills in the payment form. |
| `successUrl`, `cancelUrl` | createLink | No | https pages shown after the payment, or when the buyer cancels. |
| `clientReferenceId` | createLink | No | Your own ID, saved with the order. |
| `orderId`, `outcome` | settleTestPayment | `orderId` | Ends the payment of a **test** order: `paid` (default) or `failed`. |

### Coupon and Code

A coupon holds the discount. The buyers type one of its **codes**.

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `couponId` | coupon update, delete; couponCode create | Yes | Coupon, from `getAll`. |
| `name`, `percentOff` | coupon create, update | To create | Internal name, and discount (`20` means 20%). The key has a maximum, 30% by default. |
| `includesDelivery` | coupon create, update | No | `yes`, `no`, or `default`. |
| `productIds` | coupon create, update | No | Only for these products. `none` removes the list in an update. |
| `couponCodeId` | couponCode update, delete | Yes | ID of the code, from coupon → `getAll`. |
| `code` | couponCode create, update | To create | 2 to 64 letters, digits, `-` and `_`. |
| `maxRedemptions`, `minimumOrderAmount` | couponCode create, update | No | Limit of uses, and minimum order, e.g. `49.90`. `0`: no limit. |
| `expiresAt` | create, update | No | Date, e.g. `2027-01-31`. `none` removes it in an update. |

> In an update, the fields left empty keep their current value. `delete` on a coupon also removes its codes.

### Sales and Common Options

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `from`, `to`, `productIds` | salesSummary get | No | Period (last 30 days when empty) and products. |
| `limit` | lists | No | Empty: 50. `0`: all the results. |
| `idempotencyKey` | operations that write | No | The same key within 24 hours gives the first result instead of writing twice. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, count?, data }`. Amounts are in decimals, with the original value (in hundredths) in `amountMinor`. |
| `error` | `Error` | Missing field, or the Bitsnap error, e.g. `Bitsnap error (403): ...`. |

#### product → create (shortened)

```json
{
  "success": true,
  "resource": "product",
  "operation": "create",
  "data": {
    "id": "prodv2_ABC",
    "name": "Ebook",
    "status": "PRODUCT_STATUS_DRAFT",
    "price": {
      "amount": 19.99,
      "currency": "PLN",
      "amountMinor": 1999
    },
    "variants": [],
    "revision": 0
  }
}
```

#### checkout → createLink

```json
{
  "success": true,
  "resource": "checkout",
  "operation": "createLink",
  "data": {
    "url": "https://...",
    "orderId": "c_01EXAMPLE",
    "environment": "ENVIRONMENT_TEST"
  }
}
```

#### coupon → create

```json
{
  "success": true,
  "resource": "coupon",
  "operation": "create",
  "data": {
    "id": "C1"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Bitsnap products
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Bitsnap Node:** Lists the products of the shop.
3. **Log Node:** Displays the result.

### Example Configurations

#### Create a payment link

```json
{
  "apiKey": "{{ secrets.BITSNAP_API_KEY }}",
  "resource": "checkout",
  "checkoutOperation": "createLink",
  "items": "prodv2_ABC:2",
  "customerEmail": "john.smith@example.com",
  "successUrl": "https://example.com/thanks"
}
```

#### Create a product

```json
{
  "apiKey": "{{ secrets.BITSNAP_API_KEY }}",
  "resource": "product",
  "productOperation": "create",
  "name": "Ebook",
  "price": 19.99,
  "currency": "PLN",
  "productStatus": "published"
}
```

#### Create a code for a coupon

```json
{
  "apiKey": "{{ secrets.BITSNAP_API_KEY }}",
  "resource": "couponCode",
  "couponCodeOperation": "create",
  "couponId": "C1",
  "code": "WELCOME10",
  "maxRedemptions": 100
}
```

#### List the paid orders

```json
{
  "apiKey": "{{ secrets.BITSNAP_API_KEY }}",
  "resource": "order",
  "orderOperation": "getAll",
  "orderStatuses": "paid",
  "from": "2026-12-01"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Build your workflow with a `bs_test_` key first. **Products and coupons are shared** by the test and live environments: only the orders are separate.
- Give the key only the scopes it needs. Without `customers:pii`, the data of the buyers is masked.
- A key can write **50 times a day** by default. The payment links do not count.
- The orders hold personal data: do not log or forward more than needed.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Writes are disabled for this API key`
- **Cause:** The write switch of the key is off.
- **Solution:** Turn it on in **Settings → Developers**.

#### `Turn on the ... scope of this API key`
- **Cause:** The key does not have the right for this operation.
- **Solution:** Add the scope to the key, or create a new one.

#### `Bitsnap error (401)`
- **Cause:** Wrong, expired or deleted API key.
- **Solution:** Create a new key in **Settings → Developers**.

#### The payment link is refused
- **Cause:** The product is not published or is sold out, or the payments of the shop are not set up.
- **Solution:** Set `productStatus` to `published`, check the stock, then the payment settings in Bitsnap.

#### `Use a bs_test_ key`
- **Cause:** `settleTestPayment` only exists in the test environment.
- **Solution:** Use a test key, and an order created with this key.

#### The order is still `ORDER_STATUS_CREATED` after `settleTestPayment`
- **Cause:** Bitsnap updates the order a moment later.
- **Solution:** Wait a few seconds, then read the order again with order → `get`.

#### The daily limit of writes is reached
- **Cause:** The key has used its 50 writes.
- **Solution:** Wait until 00:00 UTC, or raise the limit of the key in Bitsnap.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
