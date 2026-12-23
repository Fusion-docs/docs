---
node_id: "ingv-seismic"
title: "INGV Seismic (Mediterranean)"
description: "Get recent earthquakes in Italy and the Mediterranean from INGV (Istituto Nazionale di Geofisica e Vulcanologia), filtered by date, magnitude and area."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - earthquakes
  - seismic
  - ingv
  - italy
  - mediterranean
related_nodes:
  - http-request
---

<!-- SECTION: overview -->
# INGV Seismic (Mediterranean)

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get **earthquakes** recorded by **INGV**, the Italian national institute of geophysics and volcanology, for **Italy and the Mediterranean**. Filter by date, minimum magnitude and distance from a point. The data is public: no account or key is needed.

### Use Cases

- **Alerts:** Check every few minutes for new earthquakes above a magnitude near a site and send a notification.
- **Reports:** List the earthquakes of the last week or month in a region.
- **Risk dashboards:** Feed a map or a table with event time, place, magnitude and depth.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None. The INGV FDSN event service is public.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `starttime` | `string` | No | — | Start date (UTC), e.g. `2026-12-01` or `2026-12-01T08:00:00`. |
| `endtime` | `string` | No | — | End date (UTC). |
| `minmagnitude` | `number` | No | `2` | Smallest magnitude. |
| `lat` | `number` | No | `0` | Latitude of the center point. |
| `lon` | `number` | No | `0` | Longitude of the center point. |
| `maxradius` | `number` | No | `10` | Search radius around the point, **in degrees** (1° ≈ 111 km). |
| `limit` | `number` | No | `100` | Maximum number of events, between 1 and 1000. |

- The area filter (`lat`, `lon`, `maxradius`) is applied only when **both** `lat` and `lon` are set (not `0`).
- Without dates, INGV returns the most recent events.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.lat }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `query` (the filters used), `events` (the earthquakes) and `total_events`. |
| `error` | `Error` | `INGV Seismic query failed: INGV Seismic API error: <status>` when INGV refuses the request. |

Each item of `events` is a GeoJSON feature:

| Field | Description |
|-------|-------------|
| `properties.eventId` | INGV event ID. |
| `properties.time` | Origin time (UTC). |
| `properties.mag` / `properties.magType` | Magnitude and its type (`ML`, `Mw`, …). |
| `properties.place` | Region name. |
| `properties.type` | Event type, e.g. `earthquake`. |
| `geometry.coordinates` | `[longitude, latitude, depth in km]`. |

### Output Example

```json
{
  "success": true,
  "query": {
    "starttime": "2026-12-01",
    "endtime": "",
    "minmagnitude": 2,
    "lat": 38.1,
    "lon": 15.6,
    "maxradius": 2,
    "limit": 100
  },
  "events": [
    {
      "type": "Feature",
      "properties": {
        "eventId": 48395702,
        "originId": 148987811,
        "time": "2026-12-23T15:20:29.270000",
        "author": "rei#REI",
        "magType": "ML",
        "mag": 3,
        "magAuthor": "--",
        "type": "earthquake",
        "place": "Costa Ionica Catanzarese (Catanzaro)",
        "version": 100,
        "geojson_creationTime": "2026-12-23T16:59:00"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          16.663666,
          38.430832,
          34.9
        ]
      }
    }
  ],
  "total_events": 1
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get recent earthquakes
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **INGV Seismic Node:** Gets the earthquakes.
3. **Log Node:** Displays the events.

### Example Configurations

#### Earthquakes of magnitude 3+ since a date

```json
{
  "starttime": "2026-12-01",
  "minmagnitude": 3,
  "limit": 50
}
```

#### Earthquakes within about 100 km of Catania

```json
{
  "starttime": "2026-12-16",
  "minmagnitude": 2,
  "lat": 37.5,
  "lon": 15.09,
  "maxradius": 1,
  "limit": 100
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends no personal data and needs no credentials.
- INGV data is provided for information: do not use it as the only source for public safety alerts. Cite INGV when you publish it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `INGV Seismic query failed: INGV Seismic API error: 400`
- **Cause:** A parameter has a wrong format, e.g. a date that is not `YYYY-MM-DD` or `YYYY-MM-DDThh:mm:ss`.
- **Solution:** Check `starttime` and `endtime`.

#### `events` is empty or the node fails when no earthquake matches
- **Cause:** INGV answers with no content when nothing matches the filters.
- **Solution:** Lower `minmagnitude`, widen `maxradius` or the dates.

#### The area filter is ignored
- **Cause:** `lat` or `lon` is `0`.
- **Solution:** Set both values.

#### `INGV Seismic query failed: fetch failed`
- **Cause:** The Fusion server cannot reach `webservices.ingv.it`.
- **Solution:** Check the network or proxy settings of the server.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: date, magnitude and area filters, event fields |

<!-- /SECTION: changelog -->
