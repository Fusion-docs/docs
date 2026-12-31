---
node_id: "paypal-webhook-trigger"
title: "PayPal Webhook Trigger"
description: "Triggers workflow on PayPal webhook events"
category: "triggers-ingress"
subcategory: "app-saas-webhooks"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: ["paypal-webhook-trigger"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# PayPal Webhook Trigger

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Triggers workflow on PayPal webhook events.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Register a callback in a PayPal Sandbox app for the event you want. Configure the matching webhook ID, public base URL and callback path. Use an unpublished test workflow and send a Sandbox event.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `webhookId` | text | Yes | — | Sets webhookId. |
| `path` | text | Yes | `"paypal-webhook"` | Sets path. |
| `baseUrl` | url | Yes | — | Address of the service to connect to. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Receive a sample PayPal Sandbox webhook
```

Register a callback in a PayPal Sandbox app for the event you want. Configure the matching webhook ID, public base URL and callback path. Use an unpublished test workflow and send a Sandbox event.

Log displays the incoming webhook event for the test app.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
