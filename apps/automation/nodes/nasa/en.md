---
node_id: "nasa"
title: "NASA"
description: "Get the NASA Astronomy Picture of the Day and data on near-Earth asteroids."
category: "Web Search & Information"
subcategory: "Scientific Search"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - nasa
  - space
  - astronomy
  - asteroids
  - science
related_nodes:
  - cern-opendata
---

<!-- SECTION: header -->
# NASA

> **Category:** Web Search & Information | **Type:** Action Node

Get data from the [NASA Open APIs](https://api.nasa.gov/): the Astronomy Picture of the Day and near-Earth asteroids.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **NASA** node calls the public NASA APIs with your API key. Choose an `operation`:

- `getAPOD`: Astronomy Picture of the Day (APOD), with its title and explanation.
- `getAsteroidData`: details of one asteroid from the NeoWs service.
- `getAsteroidsFeed`: asteroids that pass close to Earth between two dates.

### Key Features

- **Picture of the Day** for today or any past date
- **Asteroid details:** size, orbit, close approaches
- **Asteroid feed** over up to 7 days
- **Free API key**

### Use Cases

- Post the picture of the day in Slack or Teams every morning
- Alert when a potentially hazardous asteroid is close
- Feed a space-themed newsletter

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | NASA API key |
| `operation` | `enum` | ✅ Yes | `getAPOD` | `getAPOD`, `getAsteroidData` or `getAsteroidsFeed` |
| `apodParams.date` | `string` | ❌ No | today | `getAPOD`: date as `YYYY-MM-DD` |
| `apodParams.hd` | `boolean` | ❌ No | — | `getAPOD`: also return the HD image link |
| `asteroidId` | `string` | ✅ Yes* | — | `getAsteroidData`: NeoWs ID of the asteroid, e.g. `3542519` |
| `asteroidFeedParams.start_date` | `string` | ❌ No | today | `getAsteroidsFeed`: first day, `YYYY-MM-DD` |
| `asteroidFeedParams.end_date` | `string` | ❌ No | 7 days after start | `getAsteroidsFeed`: last day, at most 7 days after the start |

\* Only for `getAsteroidData`.

### Get Your API Key

1. Go to [api.nasa.gov](https://api.nasa.gov/).
2. Fill in the **Generate API Key** form.
3. The key arrives by email.

`DEMO_KEY` works for tests, with a low hourly limit.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Response of the NASA API |
| `error` | `object` | Emitted when the request fails |

### Output Example (`getAPOD`)

```json
{
  "date": "2026-12-24",
  "title": "The Christmas Tree Cluster",
  "explanation": "This colorful cosmic portrait…",
  "media_type": "image",
  "url": "https://apod.nasa.gov/apod/image/2612/ChristmasTree_1024.jpg",
  "hdurl": "https://apod.nasa.gov/apod/image/2612/ChristmasTree.jpg",
  "service_version": "v1"
}
```

`getAsteroidsFeed` returns `element_count` and `near_earth_objects`, grouped by date.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Picture of a Given Day

```json
{
  "apiKey": "",
  "operation": "getAPOD",
  "apodParams": { "date": "2026-07-04", "hd": true }
}
```

### Example: One Asteroid

```json
{
  "apiKey": "",
  "operation": "getAsteroidData",
  "asteroidId": "3542519"
}
```

### Example: Asteroids of the Week

```json
{
  "apiKey": "",
  "operation": "getAsteroidsFeed",
  "asteroidFeedParams": { "start_date": "2026-12-21", "end_date": "2026-12-27" }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: NASA asteroids of the week
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **NASA** gets the asteroids passing close to Earth between the two dates.
3. **Log** shows the count and the list by date.

Set your NASA API key, then run the workflow.

### Common Patterns

- **Cron Trigger → NASA (getAPOD) → Slack**: picture of the day every morning
- **NASA (getAsteroidsFeed) → Filter**: keep `is_potentially_hazardous_asteroid` items

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `NASA API error (403)`

**Cause:** Missing or wrong API key.

**Solution:** Check `apiKey`, or test with `DEMO_KEY`.

#### `NASA API error (429)`

**Cause:** Too many requests for this key (`DEMO_KEY` has a low limit).

**Solution:** Use your own key and wait before retrying.

#### `NASA API error (400)` on the feed

**Cause:** More than 7 days between `start_date` and `end_date`, or a wrong date format.

**Solution:** Use `YYYY-MM-DD` and at most 7 days.

#### `Asteroid ID is required`

**Cause:** `asteroidId` is empty with `getAsteroidData`.

**Solution:** Take an `id` from `getAsteroidsFeed`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [CERN Open Data](/docs/cern-opendata) - Search CERN scientific datasets

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
