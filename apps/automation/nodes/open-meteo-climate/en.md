---
node_id: "open-meteo-climate"
title: "Open-Meteo Climate"
description: "Get daily climate projections for a place, up to 2050."
category: "Web Search & Information"
subcategory: "Environment"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - climate
  - weather
  - forecast
  - environment
  - open-data
related_nodes:
  - openweathermap
  - global-solar-atlas
  - function
---

<!-- SECTION: header -->
# Open-Meteo Climate

> **Category:** Web Search & Information | **Subcategory:** Environment | **Type:** Action Node

Get daily climate projections for a place, up to 2050, from the [Open-Meteo Climate API](https://open-meteo.com/en/docs/climate-api).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node returns daily values calculated by climate models. No API key is required.

These are long-term projections, not a weather forecast. Use them to study trends, not to know the weather of a given day.

### Use Cases

- Compare future temperatures with those of today
- Study climate risks for a site
- Create charts for a report

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `latitude` | `number` | Yes | — | Latitude of the place |
| `longitude` | `number` | Yes | — | Longitude of the place |
| `models` | `string` | No | `CMCC_CM2_VHR4` | Climate models, separated by commas |
| `daily` | `string` | No | `temperature_2m_max` | Daily values, separated by commas |
| `start_date` | `string` | No | — | First day, as `YYYY-MM-DD` |
| `end_date` | `string` | No | — | Last day, as `YYYY-MM-DD` |

Without dates, the node returns 7 days starting today.

Common daily values are `temperature_2m_max`, `temperature_2m_min` and `precipitation_sum`. The full lists of values and models are in the [Open-Meteo documentation](https://open-meteo.com/en/docs/climate-api).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Values are read from the parameters |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The projections |
| `error` | `Error` | A value was rejected, or the request failed |

### Main Fields

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `location` | `object` | The coordinates you sent |
| `latitude`, `longitude` | `number` | Centre of the model cell that was used |
| `elevation` | `number` | Elevation in metres |
| `daily_units` | `object` | Unit of each value |
| `daily.time` | `array` | The days |
| `daily.<value>` | `array` | One number per day, in the same order as `daily.time` |

```json
{
  "success": true,
  "location": { "latitude": 33.57, "longitude": -7.59 },
  "latitude": 33.5,
  "longitude": -7.599991,
  "elevation": 48,
  "daily_units": { "time": "iso8601", "temperature_2m_max": "°C" },
  "daily": {
    "time": ["2050-01-01", "2050-01-02", "2050-01-03"],
    "temperature_2m_max": [17.5, 17.7, 17.8]
  }
}
```

### With Several Models

The model name is added to each field, for example `temperature_2m_max_CMCC_CM2_VHR4` and `temperature_2m_max_MRI_AGCM3_2_S`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Three Days in 2050

```json
{
  "latitude": 33.57,
  "longitude": -7.59,
  "start_date": "2050-01-01",
  "end_date": "2050-01-03"
}
```

### Compare Two Models

```json
{
  "latitude": 33.57,
  "longitude": -7.59,
  "models": "CMCC_CM2_VHR4,MRI_AGCM3_2_S",
  "daily": "temperature_2m_max,precipitation_sum",
  "start_date": "2050-01-01",
  "end_date": "2050-12-31"
}
```

### Calculate the Average

Add a **Function** node after this one:

```javascript
const values = input.daily.temperature_2m_max;
return { average: values.reduce((a, b) => a + b, 0) / values.length };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get climate projections with Open-Meteo Climate
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Open-Meteo Climate request failed: Open-Meteo Climate API error: 400`

A value is not accepted. Check the spelling of `daily` and `models`, and the format of the dates.

#### The coordinates are slightly different

The result is for the nearest cell of the climate model, not for the exact point.

#### A field is missing with several models

The field name includes the model name. See *With Several Models*.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OpenWeatherMap](/docs/openweathermap) - Get the current weather
- [Global Solar Atlas](/docs/global-solar-atlas) - Get solar data for a place
- [Function](/docs/function) - Calculate averages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
