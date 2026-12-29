---
node_id: "fhir-subscription-trigger"
title: "FHIR Subscription (Webhook)"
description: "Receives and validates FHIR rest-hook subscription payloads."
category: "triggers-ingress"
subcategory: "healthcare-ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["fhir-subscription-trigger"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# FHIR Subscription (Webhook)

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Receives and validates FHIR rest-hook subscription payloads.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Configure the callback path and signature header, and bind the shared webhook secret in Fusion Secrets. Point an approved FHIR test sender at the callback and have it send a signed synthetic subscription notification.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `webhookSecret` | text | Yes | — | Shared secret used to sign the payload (HMAC). |
| `headerName` | text | Yes | `"X-Medplum-Signature"` | Header containing the signature (e.g. X-Medplum-Signature, X-Hub-Signature). |
| `port` | number | Yes | `3000` | Port to listen on for incoming webhooks. |
| `path` | text | Yes | `"/fhir-webhook"` | URL path to listen on. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Receive a signed synthetic FHIR notification
```

Configure the callback path and signature header, and bind the shared webhook secret in Fusion Secrets. Point an approved FHIR test sender at the callback and have it send a signed synthetic subscription notification.

Log shows the accepted notification payload. Use only synthetic data; do not include patient records.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
