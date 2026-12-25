---
node_id: "stripe-charges"
title: "Stripe Charges"
description: "Looks up charges for payments in Stripe."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
---

<!-- SECTION: header -->
# Stripe Charges

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Stripe's charge operations read charge records linked to Stripe payments. This example uses the List Charges operation in the Stripe node.
<!-- /SECTION: header -->

<!-- SECTION: configuration -->
## Configuration

| Setting | Value in this example |
| --- | --- |
| Operation | List Charges (`listCharges`) |
| Secret Key | A Stripe sandbox key with read access to charges, stored in Fusion Secrets as `STRIPE_TEST`. This example imports that secret. |
| Payment Intent ID | The `pi_…` ID of a completed payment in your Stripe sandbox. The file contains a placeholder for that ID. |
| Limit | 1 charge |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the lookup using the Payment Intent ID in the node settings. |
| Success | Returns a list of charges for the payment. |
| Error | Receives errors such as an invalid Stripe key or an inaccessible payment. |
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Integration

The example uses your Stripe sandbox key with read access to charges, saved in Fusion Secrets as `STRIPE_TEST`. The workflow imports that secret for Secret Key. The Payment Intent ID field uses the `pi_…` ID of one of your completed sandbox payments in place of the placeholder.

```fusion-workflow
src: example.workflow.json
title: List charges for a Stripe test payment
```

Once starts the workflow. Stripe looks up the charge for the completed test payment, and Log shows its amount, currency, and payment status. The example reads a charge; it does not create, capture, or refund a payment.
<!-- /SECTION: workflow-example -->
