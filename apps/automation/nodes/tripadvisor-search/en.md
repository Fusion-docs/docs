---
node_id: "tripadvisor-search"
title: "Tripadvisor Search"
description: "Search for hotels, restaurants and attractions on Tripadvisor."
category: "Web Search & Information"
subcategory: "Travel"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - tripadvisor
  - travel
  - hotels
  - restaurants
  - attractions
related_nodes:
  - split-out
  - schedule-trigger
---

<!-- SECTION: header -->
# Tripadvisor Search

> **Category:** Web Search & Information | **Subcategory:** Travel | **Type:** Action Node

Search for hotels, restaurants and attractions on Tripadvisor.

> ⚠️ **The Tripadvisor API needs a bank card.** The first 5,000 calls of each month are free, and [the calls after that are billed](https://tripadvisor-content-api.readme.io/reference/faq). This page describes the settings of the node, but the node was not tested with a real account.

> ⚠️ **Tripadvisor has marked this API as [deprecated](https://tripadvisor-content-api.readme.io/reference/overview).** It is no longer updated, and Tripadvisor asks developers to move to its new API, called Terra.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Tripadvisor Search** node looks for places by name with the Tripadvisor Content API. You can search in one category, or near a point on the map.

### Use Cases

- Find the Tripadvisor ID of a hotel or a restaurant
- List the attractions near a hotel
- Check that the name and address of a place are correct

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

1. Sign in at [tripadvisor.com/developers](https://www.tripadvisor.com/developers).
2. Choose a maximum daily budget. It limits the number of calls per day.
3. Enter your billing details to start the subscription.
4. Copy the key into `apiKey`. The key is shown only when the subscription is active.

> ⚠️ Keep your key private. Remove it before you export or share the workflow, because calls made with it can be billed to you.

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | ✅ Yes | — | API key from your Tripadvisor account |
| `query` | `string` | ✅ Yes | — | Name of the place to search for |
| `category` | `select` | ❌ No | — | `hotels`, `attractions` or `restaurants` |
| `latLong` | `string` | ❌ No | — | Search near this point: latitude and longitude, e.g. `33.6084,-7.6325` |
| `phoneNumber` | `string` | ❌ No | — | Phone number of the place, without the `+` at the beginning |
| `limit` | `number` | ❌ No | `10` | Maximum number of results |

> **Note:** The node does not mark `apiKey` and `query` as required, but Tripadvisor needs both.

Tripadvisor returns [10 places at most](https://tripadvisor-content-api.readme.io/reference/searchforlocations), so a higher `limit` does not give more results.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The places found |
| `error` | `Error` | A setting is not valid, or Tripadvisor refused the request |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

The [Tripadvisor documentation](https://tripadvisor-content-api.readme.io/reference/searchforlocations) gives these fields for each place:

| Field | Description |
|---|---|
| `location_id` | ID of the place on Tripadvisor |
| `name` | Name of the place |
| `address_obj` | Address: `street1`, `street2`, `city`, `state`, `country`, `postalcode`, `address_string` |
| `distance` | Distance in miles from the point in `latLong` |
| `bearing` | Direction from the point in `latLong` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The key is left out of these examples.

### Example: Find an Attraction

```json
{
  "query": "Hassan II Mosque",
  "category": "attractions",
  "limit": 5
}
```

### Example: Find Restaurants Near a Point

```json
{
  "query": "pizza",
  "category": "restaurants",
  "latLong": "33.6084,-7.6325",
  "limit": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Tripadvisor attractions
```

1. Open the **Tripadvisor Search** node and put your key in `apiKey`.
2. Write the name of a place in `query`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Tripadvisor refuses the key

**Cause:** The key is not valid, or the subscription is not active.

**Solution:** Check the subscription in your Tripadvisor developer account, then copy the key again.

#### Error `429`

**Cause:** You reached the daily limit set by your budget. It starts again at midnight UTC.

**Solution:** Wait until the next day, or raise the daily budget in your account.

#### The place is not found

**Cause:** `query` is not close to the name of the place, or `category` is wrong.

**Solution:** Use the name shown on Tripadvisor, and leave `category` empty.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Split Out](/docs/split-out) - Handle the places one by one
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
