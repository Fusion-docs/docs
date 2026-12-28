---
node_id: "stripe-create-payment-link"
title: "Stripe Create Payment Link"
description: "Create a Stripe Checkout payment page for an amount, and get its URL to send to the customer."
category: "integrations"
subcategory: "payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - stripe
  - payments
  - checkout
  - payment-link
related_nodes:
  - stripe-webhook-trigger
  - stripe-charges
---

<!-- SECTION: overview -->
# Stripe Create Payment Link

> **Category:** Integrations · Payments &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **Stripe Checkout Session**: a payment page hosted by Stripe for one amount, with your product name, and get its **URL** to send to the customer (email, chat, invoice…). When the customer pays, Stripe sends them to your success page; use the **Stripe Webhook Trigger** to react to the payment.

> Despite the name, the node creates a **Checkout Session** (`POST /v1/checkout/sessions`), not a Stripe *Payment Link* object. A Checkout Session URL is single-use and **expires after 24 hours**.

### Use Cases

- **Invoices:** Send a pay link with each invoice from a CRM or a sheet.
- **Chatbots:** Generate a payment page when a customer confirms an order in chat.
- **Deposits:** Ask for a deposit when a booking is made.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `secretKey` | `string` | Yes | — | Stripe secret key (`sk_test_…` or `sk_live_…`), from **Developers → API keys**. Use a restricted key with **Checkout Sessions: Write** if possible. |
| `amount` | `number` | Yes | — | Price in the main unit of the currency, e.g. `19.99`. The node multiplies it by 100 (cents). |
| `currency` | `string` | Yes | `usd` | ISO code, e.g. `usd`, `eur`, `mad`. |
| `description` | `string` | No | `Payment` | Product name shown on the payment page. |
| `customerEmail` | `string` | No | — | Email pre-filled on the page. |
| `mode` | `enum` | No | `payment` | `payment` (one-time). `subscription` and `setup` do not work (see Troubleshooting). |
| `successUrl` | `url` | No | `<baseUrl>/success?session_id={CHECKOUT_SESSION_ID}` | Page shown after payment. |
| `cancelUrl` | `url` | No | `<baseUrl>/cancel` | Page shown if the customer goes back. |
| `baseUrl` | `url` | No | `http://localhost:3000` | Used only to build the two URLs above when they are empty. |
| `metadata` | `object` | No | — | Key/value text saved on the session, e.g. `{ "orderId": "A-1024" }`. Read it back in the webhook. |

Fixed in the code: one line item, quantity `1`, card payments only (`payment_method_types: ["card"]`).

> **Amounts:** Stripe expects the smallest unit of the currency. The node always multiplies by 100, which is right for `usd`, `eur`, `mad`… but **wrong for zero-decimal currencies** such as `jpy` or `krw` (¥1,000 becomes ¥100,000). Stripe also has a minimum amount per currency (about 0.50 USD).

> Always set `successUrl` and `cancelUrl` (or `baseUrl`): the default `http://localhost:3000` only works on your own computer.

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
| `success` | `object` | Session details (below). |
| `error` | `Error` | `Stripe payment link creation failed: <Stripe message>`. |

#### Output format

```json
{
  "sessionId": "cs_test_a1B2c3D4e5F6g7H8i9J0",
  "url": "https://checkout.stripe.com/c/pay/cs_test_a1B2c3D4e5F6g7H8i9J0#fid...",
  "paymentLink": "https://checkout.stripe.com/c/pay/cs_test_a1B2c3D4e5F6g7H8i9J0#fid...",
  "checkoutUrl": "https://checkout.stripe.com/c/pay/cs_test_a1B2c3D4e5F6g7H8i9J0#fid...",
  "session": {
    "id": "cs_test_a1B2c3D4e5F6g7H8i9J0",
    "status": "open",
    "paymentStatus": "unpaid",
    "customerEmail": "client@example.com",
    "metadata": {
      "orderId": "A-1024"
    }
  }
}
```

`url`, `paymentLink` and `checkoutUrl` hold the same link. `session.status` is `open` until the customer pays (`complete`) or the session expires (`expired`).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Stripe payment page
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Stripe Create Payment Link Node:** Creates a 49.90 EUR payment page.
3. **Log Node:** Displays the result.

### Example Configurations

#### One-time payment

```json
{
  "secretKey": "{{ secrets.STRIPE_SECRET_KEY }}",
  "amount": 49.9,
  "currency": "eur",
  "description": "Order A-1024",
  "customerEmail": "client@example.com",
  "mode": "payment",
  "successUrl": "https://shop.example.com/thanks",
  "cancelUrl": "https://shop.example.com/cart",
  "metadata": {
    "orderId": "A-1024"
  }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the secret key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Test with a `sk_test_…` key and the card `4242 4242 4242 4242` before using a live key.
- Prefer a **restricted key** that can only create Checkout Sessions.
- Do not trust the success page alone to confirm a payment: use the **Stripe Webhook Trigger** (`checkout.session.completed`).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `mode: subscription` fails
- **Cause:** Stripe requires a **recurring** price in subscription mode, but the node always sends a one-time `price_data` (no `recurring` interval).
- **Solution:** Not possible with this node. Create the session with the HTTP Request node and `price_data.recurring.interval` (e.g. `month`), or use a Price ID.

#### `mode: setup` fails
- **Cause:** Setup mode (save a card without paying) does not take `line_items`, and the node always sends one.
- **Solution:** Not possible with this node. Use the HTTP Request node with `mode=setup` and `currency`.

#### `Stripe payment link creation failed: Invalid API Key provided`
- **Cause:** Wrong or revoked key, or a publishable key (`pk_…`).
- **Solution:** Use a secret key (`sk_…`) or a restricted key (`rk_…`).

#### `Amount must convert to at least … cents`
- **Cause:** Amount below Stripe's minimum for the currency.
- **Solution:** Raise the amount.

#### The customer is charged 100× too much in JPY / KRW
- **Cause:** Zero-decimal currency multiplied by 100.
- **Solution:** Divide the amount by 100 before the node, or use the HTTP Request node.

#### The link no longer works
- **Cause:** Checkout Sessions expire after 24 hours, and a paid session cannot be reused.
- **Solution:** Create a new session for each payment.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
