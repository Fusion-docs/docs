---
node_id: "open-topo-data"
title: "OpenTopoData"
description: "Get the elevation of one or more points from their latitude and longitude."
category: "Web Search & Information"
subcategory: "Maps & Geospatial"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - elevation
  - altitude
  - geospatial
  - maps
  - open-data
related_nodes:
  - geojson
  - openweathermap
  - function
---

<!-- SECTION: header -->
# OpenTopoData

> **Category:** Web Search & Information | **Subcategory:** Maps & Geospatial | **Type:** Action Node

Get the elevation in metres of one or more points, using the public [OpenTopoData](https://www.opentopodata.org/) API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends coordinates to OpenTopoData and returns the elevation of each point. No API key is required.

### Use Cases

- Add the altitude to a list of addresses or sites
- Compare the elevation of several places
- Prepare data for a hiking or solar project

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `locations` | `string` | Yes | — | Points as `lat,lon`, separated by a vertical bar (`\|`) |
| `dataset` | `string` | No | `srtm30m` | Elevation dataset, e.g. `srtm30m` or `srtm90m` |

Write the latitude first, then the longitude. The full list of datasets is in the [OpenTopoData documentation](https://www.opentopodata.org/).

`locations` is always read from this field. To use coordinates from a previous node, bind them with an expression.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Elevation of each point |
| `error` | `Error` | The request was rejected or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `dataset` | `string` | Dataset that was used |
| `results` | `array` | One entry per point, in the order you sent them |
| `results[].location` | `object` | The point, as `lat` and `lng` |
| `results[].elevation` | `number` or `null` | Elevation in metres. `null` when the dataset has no value there |
| `total_results` | `number` | Number of points returned |

```json
{
  "success": true,
  "dataset": "srtm30m",
  "results": [
    {
      "location": { "lat": 33.5731, "lng": -7.5898 },
      "elevation": 47,
      "dataset": "srtm30m"
    },
    {
      "location": { "lat": 31.0597, "lng": -7.9156 },
      "elevation": 4125,
      "dataset": "srtm30m"
    }
  ],
  "total_results": 2
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### One Point

```json
{
  "locations": "33.5731,-7.5898"
}
```

### Several Points

```json
{
  "locations": "33.5731,-7.5898|31.0597,-7.9156",
  "dataset": "srtm30m"
}
```

### Use Coordinates from a Previous Node

```json
{
  "locations": "{{input.lat}},{{input.lon}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the elevation of a place with OpenTopoData
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `OpenTopoData request failed: OpenTopoData API error: 400`

The coordinates or the dataset name are not valid. Check that `locations` follows `lat,lon` and that the dataset exists.

#### `OpenTopoData request failed: OpenTopoData API error: 429`

Too many requests were sent in a short time. Send several points in one request instead of one request per point, or add a delay.

#### `elevation` is `null`

The dataset has no value for this point, which is common over the sea. Try another dataset.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [GeoJSON Tools](/docs/geojson) - Work with geographic data
- [OpenWeatherMap](/docs/openweathermap) - Get the weather for the same coordinates
- [Function](/docs/function) - Reshape the results

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
