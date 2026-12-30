---
node_id: "paypal-capture-payment"
title: "PayPal Capture Payment"
description: "Captures a PayPal order payment after approval"
category: "business-commerce"
subcategory: "payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: ["paypal-capture-payment"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# PayPal Capture Payment

> **Category:** Business & Commerce | **Type:** Action Node

Captures a PayPal order payment after approval.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a PayPal Sandbox app. Bind the client ID and secret with Fusion Secrets, select Sandbox, then supply the ID of an approved test order that hasn’t been captured.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `clientId` | text | Yes | — | Sets clientId. |
| `clientSecret` | text | Yes | — | Connection credential. Bind securely through Fusion Secrets. |
| `orderId` | text | Yes | — | Sets orderId. |
| `environment` | choice | Yes | `"sandbox"` | Choices: `sandbox`, `production`. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Capture an already-approved PayPal Sandbox order
```

Use a PayPal Sandbox app. Bind the client ID and secret with Fusion Secrets, select Sandbox, then supply the ID of an approved test order that hasn’t been captured.

Log shows the capture response. The PayPal order includes the capture status and capture ID.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
