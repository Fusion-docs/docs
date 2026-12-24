---
node_id: "open-aq"
title: "OpenAQ"
description: "Get air quality measurements by city, country or station from OpenAQ."
category: "Web Search & Information"
subcategory: "Environment"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - air-quality
  - pollution
  - environment
  - health
  - open-data
related_nodes:
  - purple-air
  - openweathermap
  - function
---

<!-- SECTION: header -->
# OpenAQ

> **Category:** Web Search & Information | **Subcategory:** Environment | **Type:** Action Node

Get air quality measurements from [OpenAQ](https://openaq.org/), a public database of monitoring stations.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Choose a pollutant and a place, and the node looks up the matching measurements.

### Use Cases

- Follow the air quality of a city
- Compare several places
- Send an alert when pollution is high

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `parameter` | `string` | No | `pm25` | Pollutant to read |
| `country` | `string` | No | — | Two-letter country code, e.g. `MA` |
| `city` | `string` | No | — | City name |
| `location` | `string` | No | — | ID of a station |
| `limit` | `number` | No | `10` | Maximum number of results |

Use `location` for one station, or `country` and `city` for a wider search.

### Common Pollutants

| Value | Meaning |
|-------|---------|
| `pm25` | Fine particles, up to 2.5 micrometres |
| `pm10` | Particles, up to 10 micrometres |
| `no2` | Nitrogen dioxide |
| `o3` | Ozone |
| `so2` | Sulphur dioxide |
| `co` | Carbon monoxide |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Values are read from the parameters |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The measurements |
| `error` | `Error` | The request failed |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Fine Particles in Morocco

```json
{
  "parameter": "pm25",
  "country": "MA",
  "limit": 10
}
```

### Nitrogen Dioxide in a City

```json
{
  "parameter": "no2",
  "country": "FR",
  "city": "Paris",
  "limit": 5
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read air quality measurements with OpenAQ
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `OpenAQ lookup failed: OpenAQ API error: <status>`

OpenAQ refused the request. Check the values, then try again later.

#### No measurement is returned

There may be no station for this place or pollutant. Try a wider search or another pollutant.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [PurpleAir](/docs/purple-air) - Get data from other air sensors
- [OpenWeatherMap](/docs/openweathermap) - Get the weather of the same place
- [Function](/docs/function) - Compare values and create an alert

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
