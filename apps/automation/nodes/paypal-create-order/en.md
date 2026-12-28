---
node_id: "paypal-create-order"
title: "PayPal Create Order"
description: "Creates a PayPal order without collecting payment."
category: "integrations"
subcategory: "payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
---

<!-- SECTION: overview -->
# PayPal Create Order

> **Category:** Integrations | **Type:** Action Node

Creates an order and returns its ID and approval link. Creating the order does not approve it or collect payment.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Description |
| --- | --- |
| Client ID and Client Secret | Use the credentials from your own PayPal REST app under **Apps & Credentials** in the PayPal Developer Dashboard. Store them in Fusion Secrets and reference them in these fields. Sandbox and live apps have separate credentials. |
| Amount and Currency | Order total and three-letter currency code, such as `1.00` and `USD`. |
| Environment and Base URL | Select Sandbox for testing or Live for real orders. Set the base URL for the same environment; for Sandbox, use `https://api-m.sandbox.paypal.com`. |
| Return URL and Cancel URL | Where PayPal sends the buyer after approval or cancellation. Enter valid HTTPS URLs for both. |
| Description, Custom ID, Invoice ID | Optional order description and references for matching the order to another system. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts order creation with the values in the node settings. |
| Success | Returns `orderId`, `status`, and `approvalUrl`, along with PayPal's order details. |
| Error | Receives an error if PayPal rejects the request. Invalid settings may also stop Fusion before the request is sent. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: Create an unpaid PayPal sandbox order
```

The example needs a PayPal Sandbox REST app that can create Orders v2 orders. After import, enter an amount of `1.00` in `USD`, select **Sandbox**, and enter the Sandbox base URL. Store the client ID and client secret in Fusion Secrets and reference them in the node. No live PayPal credentials are needed.

Once starts the workflow, PayPal creates a sandbox order for $1.00 USD, and Log shows the order ID, `CREATED` status, and a sandbox approval link. The example uses `https://example.com/return` and `https://example.com/cancel` as placeholders. It leaves one unpaid test order in PayPal Sandbox; it does not follow the approval link or capture payment.
<!-- /SECTION: workflow-example -->
