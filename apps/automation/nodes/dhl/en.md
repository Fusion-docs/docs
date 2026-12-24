---
node_id: "dhl"
title: "DHL"
description: "Follow a DHL parcel: its status, its position and its history."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - dhl
  - tracking
  - shipping
  - parcel
  - logistics
related_nodes:
  - if-else
  - delay
  - function
  - http-request
---

<!-- SECTION: header -->
# DHL

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Get the status of a parcel sent with [DHL](https://www.dhl.com), from its tracking number.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node asks the DHL tracking service where a parcel is. The result has the current status and all the steps since the departure.

### Key Features

- **Current status:** In transit, delivered or in trouble
- **Full history:** Each step with its date and place
- **All the DHL services:** Express, parcel, eCommerce, freight and others
- **Test without an account:** DHL gives a public key for tests

### Use Cases

- Tell a customer that the parcel has arrived
- Warn the team when a delivery fails
- Show the status of an order on a site

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **DHL** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **DHL** node. For a first test, type `demo-key` in **API Key** and `7777777770` in **Tracking Number**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows an example parcel.

`demo-key` is the public test key of DHL. It always returns an example, never a real parcel.

### Get Your API Key

1. Create a free account on [developer.dhl.com](https://developer.dhl.com).
2. Create an app and add the **Shipment Tracking - Unified** API to it.
3. Wait until DHL accepts the app, then copy its **API Key**.

A new key allows 250 requests a day, and one request every 5 seconds. You can ask DHL for more.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | The key of your DHL app, or `demo-key` for a test |
| API Secret | `apiSecret` | `string` | ❌ No | — | The secret of your DHL app. Tracking does not need it |
| Site ID | `siteId` | `string` | ❌ No | — | For an older DHL access, without an API key. Used with **Password** |
| Password | `password` | `string` | ❌ No | — | The password of the **Site ID** |
| Account Number | `accountNumber` | `string` | ❌ No | — | Your DHL customer number, added to the request. Tracking works without it |
| Base URL | `baseUrl` | `string` | ❌ No | `https://api-eu.dhl.com` | The address of the DHL service. Keep the default |
| Operation | `operation` | `string` | ✅ Yes | `Track Shipment` | The only operation |
| Tracking Number | `trackingNumber` | `string` | ✅ Yes | — | The number of the parcel |
| Shipment Reference | `shipmentReference` | `string` | ❌ No | — | Another number of the shipment, used when **Tracking Number** is empty |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of DHL |
| `error` | `Error` | The parcel is not found, the key is wrong, or DHL cannot be reached |

### Output Structure

```json
{
  "success": true,
  "operation": "Track Shipment",
  "data": {
    "shipments": [
      {
        "id": "00340434292135100186",
        "service": "ecommerce",
        "origin": { "address": { "countryCode": "US", "addressLocality": "HEBRON" } },
        "destination": { "address": { "countryCode": "US", "addressLocality": "HENDERSON" } },
        "status": {
          "timestamp": "2023-05-08T10:37:00",
          "statusCode": "delivered",
          "status": "DELIVERED",
          "description": "DELIVERED - PARCEL LOCKER"
        },
        "events": [
          { "timestamp": "2023-05-08T06:10:00", "statusCode": "transit", "status": "OUT FOR DELIVERY" }
        ]
      }
    ]
  },
  "statusCode": 200
}
```

| Field | Description |
|-------|-------------|
| `data.shipments` | The parcels found. There is usually one |
| `status.statusCode` | The status in one word: see below |
| `status.description` | The status in a sentence |
| `events` | All the steps, the newest first |
| `statusCode` | The code of the web request. It is not the status of the parcel |

| `status.statusCode` | Meaning |
|---------------------|---------|
| `pre-transit` | DHL knows the parcel but does not have it yet |
| `transit` | On the way |
| `delivered` | Delivered |
| `failure` | There is a problem with the delivery |
| `unknown` | DHL has no clear status |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Prepare a Short Message

1. Add a **Function** node after **DHL** with this code:

```javascript
const shipment = input.data.shipments[0];
return {
  number: shipment.id,
  status: shipment.status.statusCode,
  text: shipment.status.description,
};
```

Result:

```json
{
  "number": "00340434292135100186",
  "status": "delivered",
  "text": "DELIVERED - PARCEL LOCKER"
}
```

---

### Example: Do Something When the Parcel Is Delivered

1. Add the **Function** node of the first example.
2. Add an **If-Else** node that checks if `status` is equal to `delivered`.
3. Connect the `true` output to the step that writes to the customer.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a DHL parcel
```

Start the workflow, then click the **Manual Trigger**. The example parcel of DHL appears in the **Log** node.

### Common Patterns

- **Status of an order:** Webhook Trigger → DHL → Respond to Webhook
- **Delivery message:** DHL → Function → If-Else (delivered) → send an email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is always the same parcel

**Cause:** **API Key** is `demo-key`, which only returns an example.

**Solution:** Use the key of your own DHL app.

#### The key is refused just after its creation

**Cause:** DHL has not accepted the app yet.

**Solution:** Check the state of the app on developer.dhl.com.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `DHL API error: Either tracking number or shipment reference is required for Track Shipment operation` | **Tracking Number** and **Shipment Reference** are empty | Type the number of the parcel |
| `DHL API error: HTTP error! status: 401 …` | **API Key** is empty or wrong | Copy the key again from developer.dhl.com |
| `DHL API error: HTTP error! status: 404 …` | DHL does not know this number | Check the number. A new parcel can take a few hours to appear |
| `DHL API error: HTTP error! status: 429 …` | Too many requests | Wait, and use a **Delay** node of 5 seconds between two parcels |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Delay](/docs/delay) - Wait before the next step
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
