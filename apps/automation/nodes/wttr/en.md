---
node_id: "wttr"
title: "Wttr.in Weather"
description: "Get current conditions and weather forecasts for a city using the public wttr.in service."
category: "Web Search & Information"
subcategory: "Environment"
version: "1.0.2"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - weather
  - forecast
  - wttr
  - climate
  - environment
  - city
  - public-api
related_nodes:
  - openweathermap
  - weather-search
  - global-solar-atlas
---

<!-- SECTION: header -->
# Wttr.in Weather

> **Category:** Web Search & Information | **Subcategory:** Environment | **Type:** Action Node

Get current weather conditions and forecast information for a city using the public wttr.in weather service.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Wttr.in Weather** node queries wttr.in for a city and returns machine-readable weather data. The service can provide current conditions, multi-day forecasts, location details, astronomy information, and hourly observations.

### Key Features

- **City Weather:** Look up weather using a city name such as `Casablanca`
- **Current Conditions:** Retrieve temperature, feels-like temperature, humidity, wind, visibility, and weather description when available
- **Forecast Data:** Return daily and hourly forecast information
- **JSON Response:** Get JSON that the next nodes can read directly
- **Dynamic City:** Take the city from another node with an expression
- **No Credentials Required:** The `wttr` node configuration contains no API key, access token, authorization header, or secret

### Use Cases

- Send weather-aware notifications
- Add local conditions to travel, logistics, or field-service workflows
- Trigger operational decisions based on forecast conditions
- Enrich dashboards and reports with current weather
- Combine weather information with environmental or solar-resource data

> Weather data is informational and may be delayed, incomplete, or unavailable. Do not use it as the sole basis for safety-critical decisions.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `city` | `string` | Yes | — | City to look up, for example `Casablanca` or `New York` |
| `format` | `string` | No | `j1` | Answer format. Use `j1` (with the hourly forecast) or `j2` (shorter, without it) |

`city` cannot be empty: the form does not save without it.

> ⚠️ **Only the JSON formats work.** Text formats of wttr.in, such as `3`, make the node fail, because it can only read JSON.

### Take the City from Another Node

1. Click **Expression** next to `city`.
2. Type the path to the value, for example `outputs.Pick City.success.city`, where `Pick City` is the label of the other node.

Do not type `{{ input.city }}`: this syntax is deprecated, and the node uses it as plain text. A `city` field in the input does not replace the configured `city`.

### API Behavior

The node calls the public wttr.in service:

```text
GET https://wttr.in/{city}?format={format}
```

No API key is needed.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Input

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the lookup. The content is not used unless an expression reads it. |

### Success Output

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the lookup worked |
| `city` | `string` | The city that was requested |
| `format` | `string` | The format that was used |
| `data` | `object` | The weather sent by wttr.in |

Example (shortened):

```json
{
  "success": true,
  "city": "Casablanca",
  "format": "j1",
  "data": {
    "current_condition": [
      {
        "temp_C": "18",
        "temp_F": "65",
        "FeelsLikeC": "17",
        "humidity": "64",
        "weatherDesc": [{ "value": "Partly Cloudy " }],
        "windspeedKmph": "6"
      }
    ],
    "nearest_area": [
      {
        "areaName": [{ "value": "Casablanca" }],
        "country": [{ "value": "Morocco" }]
      }
    ],
    "weather": [
      {
        "date": "2026-12-28",
        "avgtempC": "14"
      }
    ]
  }
}
```

The numbers are sent as text, for example `"18"`.

### Error Output

```json
{
  "name": "Error",
  "message": "Wttr.in request failed: Wttr.in API error: 500"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Basic City Lookup

```json
{
  "city": "Casablanca"
}
```

### City with Spaces

```json
{
  "city": "New York"
}
```

Spaces in the name are accepted.

### City from Another Node

A **Function** node named `Pick City` returns:

```json
{
  "city": "Rabat"
}
```

In the weather node, switch `city` to **Expression** and type:

```text
outputs.Pick City.success.city
```

### Extract Current Conditions

Use a Function node after the lookup to select a compact weather object:

```js
const current = input.data?.current_condition?.[0] || {};
return {
  temperatureC: Number(current.temp_C),
  feelsLikeC: Number(current.FeelsLikeC),
  humidity: Number(current.humidity),
  description: current.weatherDesc?.[0]?.value || null
};
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get weather data for a city
```

1. Open the **Wttr.in Weather** node and change `city`.
2. Save the workflow and start it.
3. Fire the **Manual Trigger**.

The **Log** node shows the weather. No key is needed.

### Common Patterns

- **Basic lookup:** Manual Trigger → Wttr.in Weather → Log
- **Weather alert:** Schedule → Wttr.in Weather → Function → Notification
- **Logistics planning:** Location record → Wttr.in Weather → Conditional branch
- **Environmental context:** Wttr.in Weather → Global Solar Atlas → Report

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### `Wttr.in API error: 500`

**Cause:** wttr.in does not know the city, or the service has a problem.

**Solution:** Check the spelling of the city. If it is correct, try again later.

### `Unexpected token ... is not valid JSON`

**Cause:** `format` is a text format, such as `3`.

**Solution:** Use `j1` or `j2`.

### `city: Invalid string`

**Cause:** The expression in `city` did not find a value.

**Solution:** Check the node label and the field name in the expression, and check that the other node ran before this one.

### The weather is for the wrong place

**Cause:** `{{ ... }}` was typed in `city`, so it was sent as plain text, or several places have the same name.

**Solution:** Use **Expression** mode to read a value from another node. For a common name, check `data.nearest_area` in the result.

### A calculation with the temperature is wrong

**Cause:** wttr.in sends numbers as text.

**Solution:** Convert them first, for example `Number(current.temp_C)`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OpenWeatherMap](/docs/openweathermap) — Retrieve weather data using OpenWeatherMap
- [Weather Search](/docs/weather-search) — Query weather from multiple providers
- [Global Solar Atlas](/docs/global-solar-atlas) — Retrieve solar and irradiation data

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.2 | 2026-12-28 | Tested on Fusion. Added the `format` parameter, corrected the output, the errors and how to use a city from another node |
| 1.0.1 | 2026-12-28 | Replaced the example with a clean one, removed a link to a page that does not exist |
| 1.0.0 | 2026-08-27 | Initial documentation |

<!-- /SECTION: changelog -->
