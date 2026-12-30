---
node_id: "hotmart"
title: "Hotmart"
description: "Read Hotmart sales, commissions, subscriptions, products, coupons, members-area students and event participants, and manage subscriptions, coupons and refunds."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - hotmart
  - sales
  - subscriptions
  - courses
  - digital-products
related_nodes:
  - gumroad
  - stripe
  - paddle
  - chargebee
---

<!-- SECTION: overview -->
# Hotmart

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Connect to **Hotmart**, the platform for selling digital products (courses, e-books, memberships, events): read sales, commissions and buyers, follow and manage subscriptions, list products, create and delete coupons, read members-area students and progress, and read event participants. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Sales reporting:** Read the sales of a period (with status, product, payment type) and send them to a sheet, a warehouse or a dashboard.
- **Buyer onboarding:** Find the buyers of a product and add them to a CRM, a mailing list or a community.
- **Subscription follow-up:** List late or cancelled subscriptions and alert the team, or cancel / reactivate a subscription from another tool.
- **Promotions:** Create a time-limited discount coupon for a campaign, and delete it afterwards.
- **Members area:** Check the progress of students and trigger reminders for those who have not started.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `sale` | `history`, `summary`, `participants` (buyers, affiliates…), `commissions`, `priceDetails`, `refund` |
| `subscription` | `getAll`, `summary`, `purchases`, `transactions`, `cancel`, `reactivate`, `changeDueDay` |
| `product` | `getAll` |
| `coupon` | `getAll`, `create`, `delete` |
| `club` (members area) | `students`, `modules`, `pages`, `progress` |
| `event` | `info`, `participants` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clientId` | `string` | Yes | Credential client_id. |
| `clientSecret` | `string` | Yes | Credential client_secret. |
| `environment` | `enum` | No | `production` (default) or `sandbox` (Hotmart's test environment, with sandbox credentials). |

Create the credential in Hotmart: **app.hotmart.com → Tools → Credentials → create a credential**, then copy the Client ID and Client Secret (the Basic value is not needed). The node gets and renews the access token itself.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | `sale` (default), `subscription`, `product`, `coupon`, `club` or `event`. |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `subscriptionOperation`. |

### Filters

| Parameter | Type | Used by | Description |
|-----------|------|---------|-------------|
| `productId` | `string` | sales, subscriptions, products, coupons, club pages | Hotmart product ID. |
| `transaction` | `string` | sales, subscriptions | Transaction code, e.g. `HP17715690036014`. |
| `startDate`, `endDate` | `string` | sales, subscription transactions | `2026-12-01`, `2026-12-01T00:00:00Z` or a timestamp in ms. Sent in ms, as Hotmart expects. |
| `status` | `string` | sales, subscriptions, products | Comma-separated. Sales: `APPROVED`, `COMPLETE`, `CANCELED`, `REFUNDED`, `CHARGEBACK`, `WAITING_PAYMENT`, `EXPIRED`… Subscriptions: `ACTIVE`, `INACTIVE`, `DELAYED`, `CANCELLED_BY_CUSTOMER`, `CANCELLED_BY_SELLER`, `CANCELLED_BY_ADMIN`, `STARTED`, `OVERDUE`. |
| `buyerEmail` | `string` | sale history, participants | Email of the buyer. |
| `paymentType` | `string` | sale history, summary, price details | E.g. `CREDIT_CARD`, `BILLET`, `PIX`, `PAYPAL`. |
| `offerCode` | `string` | sale history, summary | Offer code. |
| `commissionAs` | `enum` | sale history, participants, commissions | `any` (default), `PRODUCER`, `COPRODUCER`, `AFFILIATE`. |
| `subscriberCode` | `string` | subscriptions | Subscriber code. Required for purchases, cancel, reactivate and changeDueDay. |
| `subscriberEmail`, `planId` | `string` | subscription getAll | Subscriber email, plan ID. |
| `moreFilters` | `string` | lists | Any other query parameter of the endpoint, as JSON, e.g. `{"sales_source": "camp1"}`. Values of keys ending in `_date` are converted to ms. |
| `returnAll` | `boolean` | lists | Read every page instead of stopping at `limit`. |
| `limit` | `number` | lists | Maximum number of results (default `50`). |

### Actions

| Parameter | Type | Operation | Description |
|-----------|------|-----------|-------------|
| `confirm` | `boolean` | sale → refund | Must be on: a refund cannot be undone. |
| `sendMail` | `boolean` | subscription → cancel | Email the subscriber about the cancellation. |
| `charge` | `boolean` | subscription → reactivate | Charge the subscriber now (default on). |
| `dueDay` | `number` | subscription → changeDueDay | New day of the month for the charge, 1 to 31. |

### Coupons

| Parameter | Type | Description |
|-----------|------|-------------|
| `couponCode` | `string` | Code buyers type at checkout. Filter for getAll, required for create. |
| `discount` | `number` | Create: discount in %, 1 to 99. |
| `couponStart`, `couponEnd` | `string` | Create: validity dates (ISO or ms). Empty: from now, no end. |
| `offerIds` | `string` | Create: only for these offers, comma-separated. |
| `couponId` | `string` | Delete: ID of the coupon (from getAll). |

### Members area and events

| Parameter | Type | Description |
|-----------|------|-------------|
| `subdomain` | `string` | Subdomain of the members area, e.g. `mycourse` for mycourse.club.hotmart.com. Required for club operations. |
| `studentEmail` | `string` | Club students: only this student. |
| `moduleId` | `string` | Club pages: ID of the module. |
| `userId` | `string` | Club progress: user_id of the student. |
| `eventId` | `string` | Event info and participants. |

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
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` (and `total` when Hotmart gives it) for lists. |
| `error` | `Error` | Missing field, bad date, or the Hotmart error (e.g. `Hotmart authentication failed (401)`). |

#### Coupon → create

```json
{
  "success": true,
  "resource": "coupon",
  "operation": "create",
  "data": {
    "created": true,
    "code": "BLACKFRIDAY",
    "discount": 0.1,
    "id": 4555912,
    "couponCode": "BLACKFRIDAY",
    "status": "valid",
    "active": true
  }
}
```

#### Sale → history (shortened)

```json
{
  "success": true,
  "resource": "sale",
  "operation": "history",
  "count": 1,
  "total": 1,
  "data": [
    {
      "product": {
        "id": 9500219,
        "name": "My course"
      },
      "buyer": {
        "name": "Ana Souza",
        "email": "ana@example.com"
      },
      "purchase": {
        "transaction": "HP17715690036014",
        "status": "APPROVED",
        "approved_date": 1798540805135,
        "price": {
          "value": 97,
          "currency_code": "BRL"
        },
        "payment": {
          "type": "PIX"
        }
      }
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Approved Hotmart sales
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Hotmart Node:** Reads the approved sales of a period from Hotmart.
3. **Log Node:** Displays the result.

### Example Configurations

#### Approved sales of December

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "sale",
  "saleOperation": "history",
  "startDate": "2026-12-01",
  "endDate": "2026-12-31T23:59:59Z",
  "status": "APPROVED,COMPLETE",
  "returnAll": true
}
```

#### Sales total of a product

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "sale",
  "saleOperation": "summary",
  "productId": "9500219",
  "startDate": "2026-01-01"
}
```

#### Late subscriptions

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "subscription",
  "subscriptionOperation": "getAll",
  "status": "DELAYED,OVERDUE",
  "returnAll": true
}
```

#### Cancel a subscription

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "subscription",
  "subscriptionOperation": "cancel",
  "subscriberCode": "ABC123XY",
  "sendMail": true
}
```

#### Create a 20% coupon

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "coupon",
  "couponOperation": "create",
  "productId": "9500219",
  "couponCode": "BLACKFRIDAY",
  "discount": 20,
  "couponEnd": "2026-12-01T23:59:59Z"
}
```

#### Students of the members area

```json
{
  "clientId": "<your Hotmart client_id>",
  "clientSecret": "<your Hotmart client_secret>",
  "environment": "production",
  "resource": "club",
  "clubOperation": "students",
  "subdomain": "mycourse",
  "returnAll": true
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the Client ID and Client Secret in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- A credential gives access to all the sales and buyers of the account. Delete it in Hotmart (**Tools → Credentials**) if it leaks, and create a new one.
- Refunds and cancellations cannot be undone. The refund operation only runs when `confirm` is on.
- Buyer data (names, emails, documents) is personal data: only send it to tools that need it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Hotmart authentication failed (401)`
- **Cause:** Wrong Client ID or Client Secret, or a credential that was deleted.
- **Solution:** Copy both values again from **Tools → Credentials**. Sandbox credentials only work with `environment: sandbox`.

#### `Hotmart API error (403)`
- **Cause:** The account has no access to this data (e.g. members area of another producer, events you do not own).
- **Solution:** Use the credential of the producer account that owns the product, club or event.

#### Empty lists
- **Cause:** No data matches, or the dates are outside the period of your sales.
- **Solution:** Remove filters to check, and give dates in ISO (`2026-12-01`). Without dates, Hotmart may only return recent sales.

#### `discount must be between 1 and 99 (%)`
- **Cause:** The coupon discount is given as a percentage.
- **Solution:** Use e.g. `20` for 20 %.

#### `Turn on Confirm Refund to refund this sale`
- **Cause:** Safety check before an irreversible refund.
- **Solution:** Turn on `confirm` if the refund is intended.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
