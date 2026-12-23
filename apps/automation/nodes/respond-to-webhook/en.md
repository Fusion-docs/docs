---
node_id: "respond-to-webhook"
title: "Respond to Webhook"
description: "Sends the reply to a request waiting on a Webhook Trigger."
category: "Triggers & Ingress"
subcategory: "Webhooks & API Ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - webhook
  - http
  - response
  - status-code
related_nodes:
  - http-request
  - cmi-webhook-trigger
---

<!-- SECTION: header -->
# Respond to Webhook

> **Category:** Triggers & Ingress | **Subcategory:** Webhooks & API Ingress | **Type:** Action Node

Sends the reply to a request waiting on a Webhook Trigger.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: the request context from Webhook Trigger. The caller receives the configured status and body.

### Use Cases

- Return a response after the workflow has finished the part the caller needs.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| HTTP status | `number` | Set for this example | `200` | Return a successful response to the caller. |
| Response body | `object` | Set for this example | `{"message":"Request received"}` | JSON to send in the response. |

Set the paired Webhook Trigger to GET and deferred response before trying the example.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | Request context | Pass the event from a Webhook Trigger set to deferred response. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| HTTP response | Status and body | Sends the configured response to the caller. |
| `success` / `error` | Event | Workflow outputs for success or failure. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Send a JSON webhook reply

The caller gets HTTP 200 and this JSON body:

```json
{
  "message": "Request received"
}
```

<!-- /SECTION: examples -->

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

- [HTTP Request](/docs/http-request) - Send an HTTP request to an endpoint.
- [CMI Webhook Trigger](/docs/cmi-webhook-trigger) - See another HTTP-triggered workflow.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
