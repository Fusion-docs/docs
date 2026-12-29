---
node_id: "stripe-charges"
title: "Stripe Charges"
description: "List, retrieve, create, or refund Stripe charges with the Stripe action."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
---

<!-- SECTION: header -->
# Stripe Charges

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

List, retrieve, create, or refund Stripe charges with the Stripe action.

<!-- /SECTION: header -->

<!-- SECTION: configuration -->
## Configuration

| Setting | Description |
| --- | --- |
| Secret Key | Select a Stripe API key saved in Fusion Secrets. For the example, save a sandbox key with read access to charges as `STRIPE_TEST`. |
| List Charges | Set the result limit and optionally provide a Payment Intent ID (`pi_…`). |
| Retrieve Charge | Enter the Stripe charge ID (`ch_…`). |
| Create Charge | Provide the amount in the smallest currency unit, the currency, and a Stripe payment source. |
| Create Refund | Identify the payment to refund and enter an amount if issuing a partial refund. |

<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the operation with the configured settings. |
| Success | Returns the charge list, charge record, or refund record for the selected operation. |
| Error | Reports invalid settings or a request failure. |

<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: List a Stripe sandbox charge
```

1. In Stripe, select **List Charges** and choose the `STRIPE_TEST` secret.
2. Set **Limit** to `1`. Use a sandbox that already has a test charge. Leave **Payment Intent ID** blank.
3. Start the workflow. Log shows a sandbox charge with its amount and currency. No payment is created or refunded.

<!-- /SECTION: workflow-example -->
