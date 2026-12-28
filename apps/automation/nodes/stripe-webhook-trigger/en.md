---
node_id: "stripe-webhook-trigger"
title: "Stripe Webhook Trigger"
description: "Start a workflow when Stripe sends an event (payment succeeded, checkout completed, subscription updated…), after checking its signature."
category: "integrations"
subcategory: "payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - stripe
  - payments
  - webhook
  - trigger
  - events
related_nodes:
  - stripe-create-payment-link
  - stripe-charges
---

<!-- SECTION: overview -->
# Stripe Webhook Trigger

> **Category:** Integrations · Payments &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow each time **Stripe** sends an event to your Fusion server: `checkout.session.completed`, `payment_intent.succeeded`, `charge.refunded`, `customer.subscription.updated`… The node checks the **Stripe signature** of each request with your webhook signing secret, so fake requests are rejected.

### Use Cases

- **Order fulfilment:** Mark an order as paid and send the receipt when `checkout.session.completed` arrives.
- **Refunds:** Update the CRM when `charge.refunded` arrives.
- **Subscriptions:** Give or remove access when a subscription is created or cancelled.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `secretKey` | `string` | Yes | — | Stripe secret key (`sk_test_…` / `sk_live_…`). |
| `webhookSecret` | `string` | Yes | — | Signing secret of the endpoint (`whsec_…`), shown in Stripe after you add the endpoint. |
| `path` | `string` | Yes | `stripe-webhook` | Last part of the webhook address. |
| `baseUrl` | `url` | Yes | — | Public address of the Fusion server. |

### Webhook address

```
<baseUrl>/webhook-<node ID>/<path>
```

The full address is written in the server logs when the workflow starts (`Stripe webhook listening at: [POST] …`).

### Set up in Stripe

1. Start the workflow and copy the webhook address.
2. In Stripe: **Developers → Webhooks → Add endpoint** (or **Workbench → Webhooks**), paste the address.
3. Choose the events to send (e.g. `checkout.session.completed`).
4. Copy the **Signing secret** (`whsec_…`) into `webhookSecret`.

Test mode and live mode have different endpoints and different signing secrets.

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
| `success` | `object` | One event per request (below). |

The node answers Stripe `200 {"received": true}` when the signature is valid, and `400` otherwise (`No stripe-signature header` or `Webhook Error: <message>`). Invalid requests do not start the workflow.

#### Output format (`checkout.session.completed`, shortened)

```json
{
  "type": "checkout.session.completed",
  "id": "evt_1QxYz2AbCdEfGhIj",
  "data": {
    "object": {
      "id": "cs_test_a1B2c3D4e5F6g7H8i9J0",
      "object": "checkout.session",
      "amount_total": 4990,
      "currency": "eur",
      "customer_email": "client@example.com",
      "payment_status": "paid",
      "status": "complete",
      "metadata": {
        "orderId": "A-1024"
      }
    }
  },
  "object": {
    "id": "cs_test_a1B2c3D4e5F6g7H8i9J0",
    "object": "checkout.session",
    "amount_total": 4990,
    "currency": "eur",
    "payment_status": "paid",
    "metadata": {
      "orderId": "A-1024"
    }
  },
  "created": 1798380000,
  "livemode": false,
  "pendingWebhooks": 1,
  "request": {
    "id": null,
    "idempotency_key": null
  }
}
```

| Field | Description |
|-------|-------------|
| `type` | Event type. Filter on it with an If-Else or Switch node. |
| `id` | Event ID. Stripe can send the same event more than once: use it to skip duplicates. |
| `object` | Same as `data.object`: the Stripe object (session, payment intent, charge…). Amounts are in cents. |
| `livemode` | `false` for test events. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow on Stripe events
```

### How it flows

1. **Stripe Webhook Trigger:** Starts the workflow each time Stripe sends a valid event.
2. **Log Node:** Displays the event.

### Example Configurations

#### Trigger settings

```json
{
  "secretKey": "{{ secrets.STRIPE_SECRET_KEY }}",
  "webhookSecret": "{{ secrets.STRIPE_WEBHOOK_SECRET }}",
  "path": "stripe-webhook",
  "baseUrl": "https://fusion.example.com"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the secret key and the signing secret in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- The signature check is what makes the webhook safe: never share `whsec_…`.
- Handle each event once (check `id`), because Stripe retries until it gets a `200`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Webhook Error: No signatures found matching the expected signature for payload`
- **Cause 1:** Wrong `webhookSecret` (from another endpoint, or test vs live).
- **Solution:** Copy the signing secret of this exact endpoint.
- **Cause 2:** The request body was already parsed as JSON by the server before reaching the node. The node then rebuilds it with `JSON.stringify`, which changes the spacing of Stripe's body, so the signature can never match. This depends on the Fusion server setup and is **to confirm** on the platform: if it happens with the right secret, the node cannot work on that server.

#### `No stripe-signature header`
- **Cause:** The request did not come from Stripe (e.g. a manual test with curl).
- **Solution:** Use **Send test webhook** in Stripe, or the Stripe CLI: `stripe trigger checkout.session.completed`.

#### Stripe shows the endpoint as failing (timeouts, 404)
- **Cause:** `baseUrl` is not reachable from the internet, or the workflow is stopped (the route only exists while the workflow runs).
- **Solution:** Use the public address of the server and keep the workflow running.

#### The same event runs twice
- **Cause:** Stripe retries when it does not get a `200` quickly.
- **Solution:** Skip events whose `id` you already processed.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
