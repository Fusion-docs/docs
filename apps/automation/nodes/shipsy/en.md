---
node_id: "shipsy"
title: "Shipsy"
description: "Track a shipment by its reference number with Shipsy."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - shipsy
  - shipment
  - tracking
  - delivery
  - logistics
related_nodes:
  - track123
  - tracktry
  - schedule-trigger
---

<!-- SECTION: header -->
# Shipsy

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow a shipment managed in Shipsy.

> ⚠️ **Shipsy is only for its customers.** You get access by asking Shipsy for a demo. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Shipsy is a platform that companies use to manage their deliveries. The **Shipsy** node sends a reference number and returns the tracking information of the shipment.

### Use Cases

- Check a delivery every day
- Send the delivery status to a customer

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

1. Ask for access on [shipsy.io](https://shipsy.io), or ask your Shipsy contact if your company is already a customer.
2. Ask for your API key and for the address of your Shipsy server.
3. Put them in `apiKey` and `baseUrl`.

> ⚠️ Keep your key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `Track Consignment` | The only choice |
| `referenceNumber` | `string` | To fill in | — | Reference number of the shipment |
| `apiKey` | `string` | ❌ No | — | API key from your Shipsy account. The node does not require it, but Shipsy may |
| `baseUrl` | `string` | ❌ No | `https://projectxuaeapi.shipsy.io` | Address of your Shipsy server. Your company may have a different one |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Track a Shipment

```json
{
  "operation": "Track Consignment",
  "referenceNumber": "TEST123456"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a shipment with Shipsy
```

1. Open the **Shipsy** node and put your key in `apiKey`.
2. Put your reference number in `referenceNumber`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Shipsy refuses the key

**Cause:** The key is not valid, or it belongs to another Shipsy server.

**Solution:** Check `apiKey`, and check with Shipsy that `baseUrl` is the address of your server.

#### The shipment is not found

**Cause:** `referenceNumber` is wrong, or the shipment is in another Shipsy account.

**Solution:** Copy the reference number from your Shipsy account.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Track123](/docs/track123) - Track parcels with another service
- [Tracktry](/docs/tracktry) - Track parcels from many carriers with Tracktry
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
