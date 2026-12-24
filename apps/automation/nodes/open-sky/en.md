---
node_id: "open-sky"
title: "OpenSky Network"
description: "Get the position, altitude and speed of the aircraft flying over an area."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aircraft
  - flights
  - aviation
  - tracking
  - open-data
related_nodes:
  - geospatial-utils
  - amtraker
  - function
---

<!-- SECTION: header -->
# OpenSky Network

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Get the live position, altitude and speed of the aircraft over an area, from the [OpenSky Network](https://opensky-network.org/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the four edges of an area, and the node returns the aircraft seen inside it. No API key is required.

### Use Cases

- Show the aircraft near an airport
- Count the flights over a region
- Send an alert when an aircraft enters an area

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `lamin` | `number` | No | `0` | South edge (minimum latitude) |
| `lomin` | `number` | No | `0` | West edge (minimum longitude) |
| `lamax` | `number` | No | `0` | North edge (maximum latitude) |
| `lomax` | `number` | No | `0` | East edge (maximum longitude) |

> When all four values are `0`, the node returns the aircraft of the **whole world**, which is several thousand entries. Set an area to keep the result small.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Values are read from the parameters |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The aircraft in the area |
| `error` | `Error` | The request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `time` | `number` | Time of the data, in Unix seconds |
| `states` | `array` | One object per aircraft |
| `total_states` | `number` | Number of aircraft |

### Aircraft Fields

| Field | Type | Description |
|-------|------|-------------|
| `icao24` | `string` | Unique address of the aircraft |
| `callsign` | `string` | Flight callsign. It can end with spaces |
| `origin_country` | `string` | Country of registration |
| `longitude`, `latitude` | `number` | Position |
| `baro_altitude`, `geo_altitude` | `number` | Altitude in metres |
| `on_ground` | `boolean` | `true` when the aircraft is on the ground |
| `velocity` | `number` | Ground speed in metres per second |
| `true_track` | `number` | Direction in degrees, from north |
| `vertical_rate` | `number` | Climb rate in metres per second. Negative when descending |
| `squawk` | `string` | Transponder code |
| `time_position`, `last_contact` | `number` | Last position and last message, in Unix seconds |

Some fields can be `null` when the aircraft does not send them.

```json
{
  "success": true,
  "time": 1798030078,
  "states": [
    {
      "icao24": "4acb59",
      "callsign": "SAS20W  ",
      "origin_country": "Sweden",
      "longitude": 6.9223,
      "latitude": 46.28,
      "baro_altitude": 10942.32,
      "on_ground": false,
      "velocity": 198.99,
      "true_track": 314.48,
      "vertical_rate": 4.88
    }
  ],
  "total_states": 1
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Aircraft over Switzerland

```json
{
  "lamin": 45.8,
  "lomin": 5.9,
  "lamax": 47.8,
  "lomax": 10.5
}
```

### Keep Only the Aircraft in Flight

Add a **Function** node after this one:

```javascript
return input.states
  .filter(aircraft => !aircraft.on_ground)
  .map(aircraft => ({
    flight: (aircraft.callsign || "").trim(),
    country: aircraft.origin_country,
    speedKmh: Math.round(aircraft.velocity * 3.6)
  }));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track aircraft over an area with OpenSky Network
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `states` is empty

No aircraft was seen in the area. Check that `lamin` is smaller than `lamax` and `lomin` smaller than `lomax`, or use a larger area. Coverage is also limited in some regions.

#### The result is very large

All four edges are `0`. Set an area.

#### Requests start to fail

OpenSky limits anonymous use. Wait, and call the node less often.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Geospatial Utils](/docs/geospatial-utils) - Work with positions
- [Amtraker](/docs/amtraker) - Track trains in the United States
- [Function](/docs/function) - Filter the aircraft

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
