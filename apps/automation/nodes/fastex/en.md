---
node_id: "fastex"
title: "Fastex Node"
description: "Create a delivery or track a package with the Fastex delivery API (api.fastex.fr). The API host does not currently resolve."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - fastex
  - delivery
  - shipping
  - tracking
  - logistics
related_nodes:
  - inventory-logistics
  - http-request
---

<!-- SECTION: overview -->
# Fastex Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **delivery** (pickup address, delivery address, weight, dimensions) or **track** a package by its tracking ID with the Fastex delivery API (`https://api.fastex.fr/v1`).

> **⚠️ Warning (December 2026):** The domain `api.fastex.fr` (and `fastex.fr`) does not exist in DNS, and no public Fastex delivery API documentation could be found. Every run currently fails with `Fastex API error: fetch failed`. This page describes what the node sends, so it can be checked against the real API once the provider and its URL are confirmed.

### Use Cases

- **E-commerce:** Create a delivery when an order is paid.
- **Customer service:** Return the delivery status when a customer asks about an order.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fastex API key, sent as `Authorization: Bearer <apiKey>`. |

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | — | Yes | `Track Delivery` (default) or `Create Delivery`. |
| `trackingId` | `string` | Track Delivery | Yes | Tracking ID of the delivery. |
| `pickupAddress` | `string` | Create Delivery | Yes | Where to pick up the package. |
| `deliveryAddress` | `string` | Create Delivery | Yes | Where to deliver it. |
| `packageWeight` | `number` | Create Delivery | No | Weight in kg. |
| `packageLength` | `number` | Create Delivery | No | Length in cm. |
| `packageWidth` | `number` | Create Delivery | No | Width in cm. |
| `packageHeight` | `number` | Create Delivery | No | Height in cm. |

### Requests sent

| Operation | Request | Body |
|-----------|---------|------|
| Create Delivery | `POST https://api.fastex.fr/v1/deliveries` | `{"pickup_address", "delivery_address", "package_weight", "package_dimensions": {"length", "width", "height"}}` (optional fields only when set) |
| Track Delivery | `GET https://api.fastex.fr/v1/deliveries/{trackingId}` | — |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success: true, operation, data, statusCode }`. `data` is the API answer, unchanged. |
| `error` | `Error` | `Fastex API error: <message>`. |

#### Output format (Track Delivery)

```json
{
  "success": true,
  "operation": "Track Delivery",
  "data": {
    "...": "Fastex API response"
  },
  "statusCode": 200
}
```

The content of `data` is not documented (no public API reference).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a Fastex delivery
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Fastex Node Node:** Tracks a package by its tracking ID.
3. **Log Node:** Displays the result.

### Example Configurations

#### Track a delivery

```json
{
  "apiKey": "{{ secrets.FASTEX_API_KEY }}",
  "operation": "Track Delivery",
  "trackingId": "{{ input.trackingId }}"
}
```

#### Create a delivery

```json
{
  "apiKey": "{{ secrets.FASTEX_API_KEY }}",
  "operation": "Create Delivery",
  "pickupAddress": "12 Rue de la Paix, 75002 Paris",
  "deliveryAddress": "5 Avenue Hassan II, Casablanca",
  "packageWeight": 2.5,
  "packageLength": 30,
  "packageWidth": 20,
  "packageHeight": 15
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Addresses are personal data: only send what the delivery needs.
- Do not use the node with real keys until the API host is confirmed, so keys are not sent to an unknown server.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fastex API error: fetch failed`
- **Cause:** The host `api.fastex.fr` does not resolve (the domain does not exist).
- **Solution:** No fix in the node. Check with the Fastex provider which API URL to use, then call it with the HTTP Request node.

#### `Fastex API key is required...`
- **Cause:** `apiKey` is empty.
- **Solution:** Set it, e.g. `{{ secrets.FASTEX_API_KEY }}`.

#### `Tracking ID is required for Track Delivery operation`
- **Solution:** Fill `trackingId`.

#### `Pickup address is required...` / `Delivery address is required...`
- **Solution:** Fill both addresses for `Create Delivery`.

#### `Fastex API error: HTTP error! status: 401`
- **Cause:** Invalid API key (if the API becomes reachable).
- **Solution:** Check the key.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
