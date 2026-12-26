---
node_id: "now-payments"
title: "NOWPayments"
description: "Accept cryptocurrency payments with NOWPayments: create a payment, follow its status, list your payments, and get prices and minimum amounts."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - nowpayments
  - crypto
  - payments
  - bitcoin
related_nodes:
  - function
  - webhook
  - gmail
  - google-sheets-values
---

<!-- SECTION: header -->
# NOWPayments

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Accept payments in cryptocurrency with [NOWPayments](https://nowpayments.io). The money goes straight to your own wallet.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give a price in a normal currency, such as 49 USD, and the coin that the customer pays with, such as `btc`. NOWPayments returns an address and the exact amount of coins to send. When the customer pays, the status of the payment changes until it is `finished`.

Each run does one operation, chosen in **Operation**.

### Key Features

- **Payments:** Create a payment, read its status, and list your payments
- **Prices:** Get the amount of coins for a price, and the smallest amount accepted
- **Currencies:** List the coins that your account accepts
- **Notifications:** NOWPayments can call your workflow each time the status of a payment changes

### Use Cases

- Create a crypto payment when a customer orders on your site, and send them the address
- Mark an order as paid when its payment is `finished`
- Show the price of a product in bitcoin

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **NOWPayments** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **NOWPayments** node. Fill in **ApiKey**, and keep the operation `getStatus`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `{ "message": "OK" }`.

### Get Your API Key

1. Create an account on [nowpayments.io](https://nowpayments.io), and add the wallet that receives your payments.
2. In the dashboard, open the settings of your store and generate an API key. It takes one click.
3. Copy the key, and save it in the Fusion **Secrets**.

`getPaymentsList` also needs the **email** and the **password** of your NOWPayments dashboard. Save them in the **Secrets** too.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `getStatus` | What to do: see the table below |
| ApiKey | `apiKey` | `string` | ✅ Yes | — | Your NOWPayments API key |
| PriceAmount | `priceAmount` | `number` | For `createPayment` | — | The price, in **PriceCurrency**: `49.90` |
| PriceCurrency | `priceCurrency` | `string` | For `createPayment` | — | The currency of the price: `usd`, `eur` |
| PayCurrency | `payCurrency` | `string` | For `createPayment` | — | The coin that the customer pays with: `btc`, `eth`, `usdttrc20` |
| OrderId | `orderId` | `string` | ❌ No | — | Your order number, to find the payment later |
| OrderDescription | `orderDescription` | `string` | ❌ No | — | What the customer buys |
| IpnCallbackUrl | `ipnCallbackUrl` | `string` | ❌ No | — | The address that NOWPayments calls when the status changes: see below |
| Amount | `amount` | `string` | For `getEstimatedPrice` | — | The amount to convert: `100` |
| CurrencyFrom | `currencyFrom` | `string` | For `getEstimatedPrice` | — | The currency of **Amount**: `usd` |
| CurrencyTo | `currencyTo` | `string` | For `getEstimatedPrice` | — | The coin to get: `btc` |
| CurrencyFromMin | `currencyFromMin` | `string` | For `getMinimumPaymentAmount` | — | The coin that the customer pays with: `btc` |
| CurrencyToMin | `currencyToMin` | `string` | ❌ No | — | The coin that you receive. Empty: the coin of your payment settings |
| PaymentId | `paymentId` | `string` | For `getPaymentStatus` | — | The `payment_id` of `createPayment` |
| Email | `email` | `string` | For `getPaymentsList` | — | The email of your NOWPayments dashboard |
| Password | `password` | `string` | For `getPaymentsList` | — | The password of your NOWPayments dashboard |
| Limit | `limit` | `number` | ❌ No | `10` | With `getPaymentsList`: the number of payments per page, from 1 to 500 |
| Page | `page` | `number` | ❌ No | `0` | With `getPaymentsList`: the page, from `0` |

The currency codes are written in small letters. A code that is not in the list of `getCurrencies` is refused.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `getStatus` | Check that the NOWPayments API works | — |
| `getCurrencies` | List the coins that your account accepts | — |
| `getMinimumPaymentAmount` | Get the smallest amount of a coin that NOWPayments accepts | **CurrencyFromMin** |
| `getEstimatedPrice` | Convert an amount into a coin, without fees | **Amount**, **CurrencyFrom**, **CurrencyTo** |
| `createPayment` | Create a payment, and get the address to pay to | **PriceAmount**, **PriceCurrency**, **PayCurrency** |
| `getPaymentStatus` | Read a payment and its status | **PaymentId** |
| `getPaymentsList` | List the payments of your account | **Email**, **Password** |

The fields of an operation can also come from the previous step: when **ApiKey**, **PriceAmount**, **PriceCurrency**, **PayCurrency** or **PaymentId** is empty, the node reads `apiKey`, `priceAmount`, `priceCurrency`, `payCurrency` or `paymentId` of the input.

### Receive the Status Changes (IPN)

NOWPayments can call an address each time the status of a payment changes:

1. Add a **Webhook** trigger to a workflow, and copy its address.
2. Put this address in **IpnCallbackUrl** when you create the payment.
3. In the dashboard, open the **Payment Settings** tab, and generate an **IPN secret key**. NOWPayments shows it only once: save it in the **Secrets**.

Each call has the same fields as `getPaymentStatus`, and the header `x-nowpayments-sig`. To check that a call comes from NOWPayments, sort the fields of the body by name, turn them into JSON text, sign the text with HMAC SHA-512 and your IPN secret key, and compare the result with `x-nowpayments-sig`. NOWPayments sends no call after a payment has expired, and it cannot call `localhost`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Empty fields can be read from it: see above |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of NOWPayments |
| `error` | `Error` | A field is missing, the key is wrong, or NOWPayments refused the request |

### Output Structure

**`getEstimatedPrice`:**

```json
{
  "currency_from": "usd",
  "amount_from": 3999.5,
  "currency_to": "btc",
  "estimated_amount": 0.17061637
}
```

**`getMinimumPaymentAmount`:**

```json
{ "currency_from": "eth", "currency_to": "trx", "min_amount": 0.0078999 }
```

**`getCurrencies`:** `{ "currencies": ["btc", "eth", "usdttrc20", "ltc", "..."] }`

**`createPayment`:**

```json
{
  "payment_id": "5745459419",
  "payment_status": "waiting",
  "pay_address": "3EZ2uTdVDAMFXTfc6uLDDKR6o8qKBZXVkj",
  "price_amount": 3999.5,
  "price_currency": "usd",
  "pay_amount": 0.17070286,
  "pay_currency": "btc",
  "order_id": "RGDBP-21314",
  "order_description": "Apple Macbook Pro 2019 x 1",
  "ipn_callback_url": "https://nowpayments.io",
  "created_at": "2020-12-22T15:00:22.742Z",
  "updated_at": "2020-12-22T15:00:22.742Z",
  "purchase_id": "5837122679",
  "payin_extra_id": null,
  "network": "btc",
  "expiration_estimate_date": "2020-12-23T15:00:22.742Z"
}
```

Send `pay_amount` of `pay_currency` to `pay_address`. Some coins, such as `xrp` and `xlm`, also need the memo in `payin_extra_id`: show it to the customer too.

**`getPaymentStatus`:**

```json
{
  "payment_id": 5524759814,
  "payment_status": "finished",
  "pay_address": "TNDFkiSmBQorNFacb3735q8MnT29sn8BLn",
  "price_amount": 5,
  "price_currency": "usd",
  "pay_amount": 165.652609,
  "actually_paid": 180,
  "pay_currency": "trx",
  "order_id": "RGDBP-21314",
  "outcome_amount": 178.9005,
  "outcome_currency": "trx",
  "created_at": "2020-12-16T14:30:43.306Z",
  "updated_at": "2020-12-16T14:40:46.523Z"
}
```

| `payment_status` | Meaning |
|------------------|---------|
| `waiting` | Waiting for the customer to send the coins. The first status |
| `confirming` | The coins are seen on the blockchain |
| `confirmed` | The blockchain confirmed the transfer |
| `sending` | NOWPayments sends the coins to your wallet |
| `partially_paid` | The customer sent less than the amount |
| `finished` | The coins are in your wallet: the payment is done |
| `failed` | The payment failed |
| `refunded` | The coins were sent back to the customer |
| `expired` | The customer did not pay within 7 days |

`outcome_amount` is what you receive, in `outcome_currency`.

**`getPaymentsList`:** the payments are in `data`, with the same fields as `getPaymentStatus`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Payment of 49.90 USD in Bitcoin

| Field | Value |
|-------|-------|
| Operation | `createPayment` |
| ApiKey | Your key, from the **Secrets** |
| PriceAmount | `49.90` |
| PriceCurrency | `usd` |
| PayCurrency | `btc` |
| OrderId | `ORDER-1042` |
| OrderDescription | `Annual plan` |
| IpnCallbackUrl | The address of your **Webhook** trigger |

Show `pay_address` and `pay_amount` to the customer.

---

### Example: Check a Payment

| Field | Value |
|-------|-------|
| Operation | `getPaymentStatus` |
| ApiKey | Your key |
| PaymentId | **Expression** → the `payment_id` of the payment |

Use the same API key as `createPayment`.

---

### Example: The Smallest Payment in Ethereum

| Field | Value |
|-------|-------|
| Operation | `getMinimumPaymentAmount` |
| ApiKey | Your key |
| CurrencyFromMin | `eth` |

A payment below `min_amount` is refused.

---

### Example: The Last 50 Payments

| Field | Value |
|-------|-------|
| Operation | `getPaymentsList` |
| ApiKey | Your key |
| Email | Your dashboard email, from the **Secrets** |
| Password | Your dashboard password, from the **Secrets** |
| Limit | `50` |
| Page | `0` |

For the next 50, set **Page** to `1`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Price of 100 USD in bitcoin with NOWPayments
```

Type your API key, then start the workflow and click the **Manual Trigger**. NOWPayments converts 100 USD into bitcoin, the **Function** node writes one line such as `100 USD = 0.0011 BTC`, and the **Log** node shows it.

### Common Patterns

- **Pay an order:** Webhook (new order) → NOWPayments (`createPayment`) → Gmail with the address and the amount
- **Mark as paid:** Webhook (IPN) → If-Else on `payment_status` = `finished` → Google Sheets Values

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `getPaymentStatus` does not find a payment

**Cause:** The payment was created with another API key.

**Solution:** Read it with the key that created it.

#### The customer paid, but the status stays `waiting`

**Cause:** The blockchain has not confirmed the transfer yet. Some coins take several minutes.

**Solution:** Wait, or use **IpnCallbackUrl** to be called when the status changes.

#### The status is `partially_paid`

**Cause:** The customer sent less than `pay_amount`, often because of the fees of their wallet.

**Solution:** Compare `actually_paid` with `pay_amount`, and ask the customer to send the rest.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `apiKey is required for NOWPayments API operations` | **ApiKey** is empty | Fill it in |
| `is required for createPayment operation` | **PriceAmount**, **PriceCurrency** or **PayCurrency** is empty | Fill in the field named in the message |
| `is required for getEstimatedPrice operation` | **Amount**, **CurrencyFrom** or **CurrencyTo** is empty | Fill in the field named in the message |
| `paymentId is required for getPaymentStatus operation` | **PaymentId** is empty | Use the `payment_id` of `createPayment` |
| `Authentication failed` | The API key is wrong or deleted | Copy the key again from the dashboard |
| `Rate limit exceeded (429)` | Too many requests in a short time | Wait a moment, and check the status less often |

All the messages start with `NOWPayments` and the name of the operation, such as `NOWPayments createPayment failed:`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Webhook](/docs/webhook) - Receive the status changes of the payments
- [Function](/docs/function) - Prepare the values of a payment
- [Gmail](/docs/gmail) - Send the address and the amount to the customer
- [Google Sheets Values](/docs/google-sheets-values) - Keep a list of the payments

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
