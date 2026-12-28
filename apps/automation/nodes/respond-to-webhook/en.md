---
node_id: "respond-to-webhook"
title: "Respond to Webhook"
description: "Sends the reply to a request waiting on a Webhook Trigger."
category: "Triggers & Ingress"
subcategory: "Webhooks & API Ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - webhook
  - http
  - response
  - status-code
related_nodes:
  - http-request
  - webhook
---
<!-- SECTION: header -->
# Respond to Webhook
> **Category:** Triggers & Ingress | **Subcategory:** Webhooks & API Ingress | **Type:** Action Node
Sends the reply to a request waiting on a Webhook Trigger.
<!-- /SECTION: header -->
---
<!-- SECTION: overview -->
## Overview
**Respond to Webhook** uses the request passed to it by Webhook Trigger. It sends the configured HTTP status, response body, and any configured response headers back to the caller.
### Use Cases
- A workflow can reply to a request after it finishes processing it.
<!-- /SECTION: overview -->
---
<!-- SECTION: configuration -->
## Configuration
### Parameters
| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| Response Code | `number` | Set for this example | `200` | HTTP status sent to the caller. |
| Response body | `object` | Set for this example | `{"message":"Request received"}` | JSON to send in the response. |
| Response headers | `object` | Optional | Not set | Additional HTTP headers to send to the caller. |
In this example, Webhook Trigger accepts GET requests and uses deferred response. That means the caller waits for Respond to Webhook to send the reply.
<!-- /SECTION: configuration -->
---
<!-- SECTION: inputs-outputs -->
## Inputs & Outputs
### Inputs
| Input | Type | Description |
| --- | --- | --- |
| `input` | Request context | Event from a Webhook Trigger set to deferred response. |
### Outputs
| Output | Type | Description |
| --- | --- | --- |
| HTTP response | Status, headers, and body | Sends the configured response to the caller. |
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
Webhook Trigger’s **Success** output passes the request to Respond to Webhook. No external account or API key is required for this synthetic draft.

1. In Webhook Trigger set **Method** to **GET**, use no authentication for the test draft, and choose the response mode that waits for Respond to Webhook. Set a short test path, such as `/respond-test`.
2. In Respond to Webhook set **Response Code** to `200` and **Response body** to `{"message":"Request received"}`. Leave the response headers blank.
3. Start the unpublished draft and send a GET request to its test URL. The caller receives HTTP 200 and the JSON body. Stop the draft after the check.
<!-- /SECTION: workflow-example -->
---
<!-- SECTION: troubleshooting -->
## Troubleshooting
The configured response body is sent when Webhook Trigger defers the reply and passes the request to Respond to Webhook.
<!-- /SECTION: troubleshooting -->
---
<!-- SECTION: related -->
## Related
- [HTTP Request](/docs/http-request) - Sends an HTTP request to an endpoint.
- [Webhook Trigger](/docs/webhook) - Starts a workflow from an HTTP request.
<!-- /SECTION: related -->
---
<!-- SECTION: changelog -->
## Changelog
| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |
<!-- /SECTION: changelog -->
