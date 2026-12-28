---
node_id: "tracktry"
title: "Tracktry"
description: "Track parcels from many carriers with Tracktry."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - tracktry
  - parcel
  - tracking
  - carriers
  - delivery
related_nodes:
  - track123
  - shipsy
  - schedule-trigger
---

<!-- SECTION: header -->
# Tracktry

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow parcels from more than 1,000 carriers.

> ⚠️ **The Tracktry API is paid.** The [free plan](https://www.tracktry.com/pricing) does not include it. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Tracktry** node adds parcels to your Tracktry account and reads their status. It can also find the carrier of a tracking number.

### Use Cases

- Add a parcel after each order
- Check your parcels every day
- Find the carrier of a tracking number

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

1. Create an account on [tracktry.com](https://www.tracktry.com) with a plan that includes the API.
2. Copy the API key from your account.
3. Put the key in the `apiKey` field of the node.
4. Change `baseUrl` to `https://api.tracktry.com/v1`.

> ⚠️ The default `baseUrl` starts with `http://`, which sends your key without encryption. Use the `https://` address.
>
> Keep your key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your Tracktry account |
| `operation` | `select` | ✅ Yes | `Get Tracking` | What to do, see below |
| `baseUrl` | `string` | ❌ No | `http://api.tracktry.com/v1` | Address of the API. Use `https://api.tracktry.com/v1` |

### Operations

| Operation | What it does | Main fields |
|-----------|--------------|-------------|
| `List Carriers` | Lists the carriers and their codes | — |
| `Detect Carrier` | Finds the carrier of a number | `trackingNumberDetect` |
| `Create Tracking` | Adds a parcel | `trackingNumber`, `carrierCode` |
| `Create Multiple Trackings` | Adds several parcels | `trackings` |
| `Get Tracking` | Reads a parcel | `trackingNumber`, `carrierCode` |
| `List Trackings` | Lists your parcels | `page`, `limit` |
| `Realtime Tracking` | Asks for the status now | `trackingNumber`, `carrierCode` |
| `Update Tracking` | Changes the details of a parcel | `trackingNumber`, `carrierCode` |
| `Modify Courier Code` | Changes the carrier of a parcel | `trackingNumber`, `carrierCode`, `updateCarrierCode` |
| `Delete Tracking` | Deletes a parcel | `trackingNumber`, `carrierCode` |
| `Delete Multiple Trackings` | Deletes several parcels | `deleteTrackings` |
| `Get User Info` | Reads your account | — |
| `Get Status Number` | Counts the parcels by status | — |

### Parcel Details

These fields are optional. They are used to add a parcel, and some of them also work with `Update Tracking` and `Realtime Tracking`.

| Field | Type | Operations | Description |
|-------|------|------------|-------------|
| `title` | `string` | Create, Update | Your own title, e.g. a product name |
| `customerName` | `string` | Create, Update | Name of the customer |
| `customerEmail` | `string` | Create, Update | Email of the customer, used for notifications |
| `orderId` | `string` | Create, Update | Your order number |
| `logisticsChannel` | `string` | Create, Update | Name of the delivery channel, for you |
| `orderCreateTime` | `string` | Create | Order date |
| `destinationCode` | `string` | Create, Realtime | Code of the destination country |
| `trackingShipDate` | `string` | Create, Realtime | Shipping date |
| `trackingPostalCode` | `string` | Create, Realtime | Postal code of the destination |
| `specialNumberDestination` | `string` | Realtime | Destination country, needed by some carriers |
| `order` | `string` | Realtime | Sort order |

### Filters

| Field | Type | Operations | Description |
|-------|------|------------|-------------|
| `page`, `limit` | `number` | List Trackings | Page number, and results per page |
| `lang` | `string` | List Trackings, Get Tracking | Language of the events, e.g. `en` |
| `createdAtMin`, `createdAtMax` | `number` | List Trackings | Date the parcel was added |
| `updateTimeMin`, `updateTimeMax` | `number` | List Trackings | Date of the last update |
| `orderCreatedTimeMin`, `orderCreatedTimeMax` | `number` | List Trackings | Order date |
| `createdAtMinStatus`, `createdAtMaxStatus` | `number` | Get Status Number | Date the parcel was added |
| `orderCreatedTimeMinStatus`, `orderCreatedTimeMaxStatus` | `number` | Get Status Number | Order date |

These dates are numbers, not text.

### Lists of Parcels

In `trackings` and `deleteTrackings`, each item needs `tracking_number` and `carrier_code`. The items of `trackings` also accept the details above, written with underscores, e.g. `customer_name`.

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

### Example: Read a Parcel

```json
{
  "operation": "Get Tracking",
  "trackingNumber": "TEST123456",
  "carrierCode": "dhl",
  "lang": "en"
}
```

### Example: Add Two Parcels

```json
{
  "operation": "Create Multiple Trackings",
  "trackings": [
    {
      "tracking_number": "TEST123456",
      "carrier_code": "dhl"
    },
    {
      "tracking_number": "TEST654321",
      "carrier_code": "ups"
    }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a parcel with Tracktry
```

1. Open the **Tracktry** node and put your key in `apiKey`.
2. Fill in `trackingNumber` and `carrierCode`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Invalid API key`

**Cause:** Tracktry refuses the key. Its answer has the code `4001`.

**Solution:** Copy the key again from your Tracktry account, and check that your plan includes the API.

#### A parcel is not added or changed

**Cause:** The default `http://` address redirects to `https://`, which can stop requests that send data.

**Solution:** Change `baseUrl` to `https://api.tracktry.com/v1`.

#### The carrier code is not accepted

**Cause:** `carrierCode` is not a Tracktry code.

**Solution:** Use `List Carriers` or `Detect Carrier` to find the right code.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Track123](/docs/track123) - Track parcels with another service
- [Shipsy](/docs/shipsy) - Track a shipment by its reference number with Shipsy
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
