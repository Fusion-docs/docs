---
node_id: "square"
title: "Square"
description: "Manage the customers, orders, payments and refunds of a Square account, with a free Sandbox for tests."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - square
  - payments
  - customers
  - orders
  - refunds
related_nodes:
  - stripe
  - paypal
  - schedule-trigger
  - split-out
---

<!-- SECTION: header -->
# Square

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Manage the customers, orders, payments and refunds of a Square account. You need a free Square developer account. Its **Sandbox** lets you test everything with fake money.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[Square](https://squareup.com) lets a business take payments. The **Square** node reads and manages the data of your Square account from a workflow.

### Use Cases

- Add a customer to Square when they fill in a form
- Create an order and take its payment
- Refund a payment when an order is cancelled
- Send a daily list of payments

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an Access Token

1. Create a free account at [squareup.com/signup?v=developers](https://squareup.com/signup?v=developers).
2. Open the [Developer Console](https://developer.squareup.com/apps) and click your application.
3. Click **Credentials**, and choose **Sandbox** at the top.
4. Copy the **Sandbox Access token** into `accessToken`, and turn `sandbox` on.

| Token | `sandbox` | Money |
|---|---|---|
| Sandbox | On | Fake |
| Production | Off | Real |

> ⚠️ **`sandbox` is off by default.** With a production token, `createPayment` and `createRefund` move real money. Test in the Sandbox first.

> ⚠️ Remove the token before you export or share the workflow.

### Operations

| `operation` | What it does | Also needs |
|---|---|---|
| `listLocations` (default) | Lists your shops | — |
| `listCustomers` | Lists the customers | — |
| `createCustomer` | Adds a customer | `requestBody` |
| `getCustomer` | Reads one customer | `customerId` |
| `updateCustomer` | Changes a customer | `customerId`, `requestBody` |
| `deleteCustomer` | Deletes a customer | `customerId` |
| `searchCustomers` | Finds a customer by email address | `query` |
| `createOrder` | Creates an order | `requestBody` |
| `getOrder` | Reads one order | `orderId` |
| `listOrders` | Lists the orders of a location | `locationId` (optional) |
| `createPayment` | Takes a payment | `requestBody` |
| `getPayment` | Reads one payment | `paymentId` |
| `listPayments` | Lists the payments | — |
| `createRefund` | Refunds a payment | `requestBody` |
| `getRefund` | Reads one refund | `refundId` |
| `listRefunds` | Lists the refunds | — |
| `listCatalog` | Lists the products | — |
| `getCatalogObject` | Reads one product | `objectId` |
| `searchCatalog` | Finds products by a word of their name | `query` |

> ⚠️ `deleteCustomer` cannot be undone in the node.

> **Note:** The node cannot create products. Add them in your Square dashboard, under **Items**.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `select` | ✅ Yes | `listLocations` | What to do. See the table above |
| `accessToken` | `string` | ✅ Yes | — | Square access token |
| `sandbox` | `boolean` | ✅ Yes | `false` | Turn on to use the Sandbox |
| `customerId`, `orderId`, `paymentId`, `refundId`, `objectId` | `string` | See above | — | ID of the item. The list and create operations return it as `id` |
| `locationId` | `string` | ❌ No | — | For `listOrders`. If it is empty, the node finds the location itself |
| `requestBody` | `string` | See above | — | The data to send, written as JSON. See [Examples](#examples) |
| `query` | `string` | See above | — | For `searchCustomers`: the email address to find. For `searchCatalog`: a word of the product name |
| `limit` | `number` | ❌ No | — | Number of results |
| `cursor` | `string` | ❌ No | — | For the next page of results: the `cursor` of the last answer |

### Rules for `requestBody`

- Amounts are in the smallest unit of the currency. For US dollars, `100` means $1.00.
- `idempotency_key` is a text you choose. Use a different one for each new order, payment or refund. If the same request is sent twice with the same key, Square does it only once.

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
| `success` | `object` | The answer from Square |
| `error` | `Error` | The token is not valid, or Square refused the request |

### Output Structure

| Operation | Output |
|---|---|
| `listLocations` | `locations` |
| `listCustomers`, `searchCustomers` | `customers` |
| `createCustomer`, `getCustomer`, `updateCustomer` | `customer` |
| `deleteCustomer` | `{}`. This means the customer was deleted |
| `listOrders` | `orders` |
| `createOrder`, `getOrder` | `order` |
| `listPayments` | `payments` |
| `createPayment`, `getPayment` | `payment` |
| `listRefunds` | `refunds` |
| `createRefund`, `getRefund` | `refund` |
| `listCatalog` | `objects` |
| `getCatalogObject` | `object` |
| `searchCatalog` | `items`, `cursor` |

> **Note:** When a list or a search has no results, the output is `{}` (`{"cursor": ""}` for `searchCatalog`). The field (for example `customers`) is not there at all.

> **Note:** Square also saves each refund as an order. In `listOrders`, these orders have a `returns` field, and their total in `net_amounts` is negative. Leave them out if you count your sales.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples use the Sandbox. The token is left out. `requestBody` is shown as you type it in the field.

### Example: Find Your Location ID

You need it to create an order.

```json
{
  "operation": "listLocations",
  "sandbox": true
}
```

**Output** (some fields are left out):

```json
{
  "locations": [
    {
      "id": "L2HMWMX9BBPE4",
      "name": "Default Test Account",
      "status": "ACTIVE",
      "country": "US",
      "currency": "USD"
    }
  ]
}
```

### Example: Add a Customer

Set `operation` to `createCustomer`, and `requestBody` to:

```json
{
  "given_name": "Fusion",
  "family_name": "Test",
  "email_address": "fusion.test@example.com"
}
```

**Output** (some fields are left out):

```json
{
  "customer": {
    "id": "3JBF7J3P9KMXRWS1MWHZSJ73MM",
    "given_name": "Fusion",
    "family_name": "Test",
    "email_address": "fusion.test@example.com",
    "version": 0
  }
}
```

To find this customer later, use `searchCustomers` with `fusion.test@example.com` in `query`.

### Example: Create an Order

Set `operation` to `createOrder`, and `requestBody` to:

```json
{
  "idempotency_key": "fusion-test-order-1",
  "order": {
    "location_id": "L2HMWMX9BBPE4",
    "line_items": [
      {
        "name": "Fusion Test item",
        "quantity": "1",
        "base_price_money": {
          "amount": 100,
          "currency": "USD"
        }
      }
    ]
  }
}
```

The output contains `order.id`. The `state` of the order is `OPEN` until it is paid.

### Example: Take a Payment

Set `operation` to `createPayment`, and `requestBody` to:

```json
{
  "idempotency_key": "fusion-test-pay-1",
  "source_id": "cnon:card-nonce-ok",
  "amount_money": {
    "amount": 100,
    "currency": "USD"
  },
  "order_id": "fsJsUKcfU4uxQbcxqNGYSF6U5b4F",
  "location_id": "L2HMWMX9BBPE4"
}
```

`cnon:card-nonce-ok` is the test card of Square. It works only in the Sandbox.

**Output** (some fields are left out):

```json
{
  "payment": {
    "id": "kDDtY04n7o3LGJcWyiogsyMU68GZY",
    "status": "COMPLETED",
    "amount_money": {
      "amount": 100,
      "currency": "USD"
    },
    "source_type": "CARD",
    "order_id": "fsJsUKcfU4uxQbcxqNGYSF6U5b4F",
    "receipt_number": "kDDt"
  }
}
```

The `state` of the order is now `COMPLETED`.

### Example: Refund a Payment

Set `operation` to `createRefund`, and `requestBody` to:

```json
{
  "idempotency_key": "fusion-test-refund-1",
  "payment_id": "kDDtY04n7o3LGJcWyiogsyMU68GZY",
  "amount_money": {
    "amount": 100,
    "currency": "USD"
  },
  "reason": "Fusion test"
}
```

**Output** (some fields are left out):

```json
{
  "refund": {
    "id": "kDDtY04n7o3LGJcWyiogsyMU68GZY_2HR8klifLGshkeacNaVFuIT2F23KoakpOpKJSsgy7lV",
    "status": "PENDING",
    "amount_money": {
      "amount": 100,
      "currency": "USD"
    },
    "payment_id": "kDDtY04n7o3LGJcWyiogsyMU68GZY",
    "reason": "Fusion test"
  }
}
```

A new refund is `PENDING`. Run `getRefund` a little later: its `status` becomes `COMPLETED`.

### Example: Find a Product

```json
{
  "operation": "searchCatalog",
  "sandbox": true,
  "query": "Test"
}
```

**Output** (some fields are left out):

```json
{
  "items": [
    {
      "type": "ITEM",
      "id": "PPODADTJYDVN3YSTEKQOPU6H",
      "item_data": {
        "name": "Test Item",
        "variations": [
          {
            "type": "ITEM_VARIATION",
            "id": "YFZRTW7BPO6XFZY5ANR5MRVU",
            "item_variation_data": {
              "name": "Regular",
              "price_money": {
                "amount": 1000,
                "currency": "USD"
              }
            }
          }
        ]
      }
    }
  ],
  "cursor": ""
}
```

The price is in `variations`. Use the `id` of the product in `objectId` to read it with `getCatalogObject`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Square locations
```

1. Open the **Square** node and paste your Sandbox token into `accessToken`.
2. Check that `sandbox` is on, and save.
3. Start the workflow and fire the **Manual Trigger**.
4. The **Log** shows your test location. Its `id` is your location ID.

### Common Patterns

- **Send the payments of the day:** Schedule Trigger → Square (`listPayments`) → Gmail
- **Handle the customers one by one:** Square (`listCustomers`) → Split Out (`customers`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The token is refused

**Cause:** The token and `sandbox` do not match. A Sandbox token works only with `sandbox` on, and a production token only with `sandbox` off.

**Solution:** Check `sandbox`, then copy the token again from the **Credentials** page.

#### `searchCustomers` returns `{}`

**Cause:** No customer has this email address, or `query` is not an email address. A name or a JSON filter finds nothing.

**Solution:** Write the email address in `query`. To find a customer by name, use `listCustomers` and filter the results.

#### A list returns `{}`

**Cause:** There is nothing in the list yet. A new Sandbox account has only a location.

**Solution:** Create an item first, then run the list again.

#### The refund stays `PENDING`

**Cause:** The output shows the refund at the moment it was created.

**Solution:** Run `getRefund` with the `id` of the refund.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Stripe](/docs/stripe) - Take payments with Stripe
- [PayPal](/docs/paypal) - Take payments with PayPal
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
