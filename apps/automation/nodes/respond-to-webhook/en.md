---
  node_id: "respond-to-webhook"
  title: "Respond to Webhook"
  description: "Sends the reply to a request waiting on a Webhook Trigger."
  category: "triggers-ingress"
  subcategory: "webhooks-api-ingress"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - respond-to-webhook
    - webhooks-api-ingress
  related_nodes:
    - webhook
---

<!-- SECTION: overview -->
# Respond to Webhook

> **Category:** Triggers & Ingress | **Type:** Action Node

Sends the reply to a request waiting on a Webhook Trigger.

### Use Cases

Return a response after the workflow has finished the part the caller needs.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Set the Webhook Trigger to **GET** and deferred response. In Respond to Webhook, configure HTTP status `200` and the JSON body `{"message":"Request received"}`.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: the request context from Webhook Trigger. The caller receives the configured status and body.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a JSON webhook reply
```

1. Connect Webhook Trigger’s **Success** output to Respond to Webhook and apply the settings above.
2. Start the listener, then open the test URL generated for your own workflow.
3. The request should return HTTP 200 and `{"message":"Request received"}`. Stop the test listener when done.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If the client does not receive your configured body, confirm the trigger is set to deferred response and the request reaches this node.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Webhook Trigger](/docs/webhook)
<!-- /SECTION: related -->
