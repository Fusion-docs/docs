---
node_id: "vessel-finder"
title: "VesselFinder"
description: "Track ships, port calls and sea distances with VesselFinder."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - vesselfinder
  - ships
  - ais
  - port-calls
  - maritime
related_nodes:
  - searates-vessel-tracking
  - searates-tracking
  - schedule-trigger
---

<!-- SECTION: header -->
# VesselFinder

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow ships, see arrivals in a port and calculate sea distances.

> ⚠️ **The VesselFinder API is paid.** It works with [credits or a subscription](https://api.vesselfinder.com/docs/faq.html), and a trial is only given on request. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

VesselFinder follows ships with their radio signal, called AIS. The **VesselFinder** node reads the position of a ship, the arrivals and departures of a port, and the distance between two points at sea.

A ship has two numbers: the **IMO** number, which never changes, and the **MMSI** number of its radio, which can change.

### Use Cases

- Follow the ship that carries your goods
- List the ships expected in a port
- Calculate the distance of a sea route

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

1. Ask for API access on [vesselfinder.com](https://api.vesselfinder.com/docs/).
2. Put the key in the `apiKey` field of the node.

> ⚠️ Keep your key private. Do not leave it in a workflow you share. Successful requests use your credits.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your VesselFinder account |
| `operation` | `select` | ✅ Yes | `PortCalls` | What to do, see below |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Vessels` | Reads the position of ships | `imo` or `mmsi` |
| `PortCalls` | Lists arrivals and departures | `port`, `imoPortCalls` or `mmsiPortCalls`, with dates |
| `ExpectedArrivals` | Lists the ships expected in a port | `portExpected` |
| `MasterData` | Reads the details of ships | `imoMaster` or `mmsiMaster` |
| `Distance` | Calculates a sea route between two points | `fromLat`, `fromLon`, `toLat`, `toLon` |
| `Status` | Reads the status of your account | — |

### Fields for `Vessels`

| Field | Type | Description |
|-------|------|-------------|
| `imo` | `array` | IMO numbers of the ships |
| `mmsi` | `array` | MMSI numbers of the ships |
| `datasets` | `array` | Extra data: `voyage` or `master` |

### Fields for `PortCalls`

| Field | Type | Description |
|-------|------|-------------|
| `port` | `string` | Port code (UN/LOCODE), e.g. `MACAS`. If you fill it in, VesselFinder ignores the ship numbers |
| `imoPortCalls` | `number` | IMO number of the ship |
| `mmsiPortCalls` | `number` | MMSI number of the ship |
| `fromdate`, `todate` | `string` | Start and end, in UTC, e.g. `2026-12-01 00:00:00` |
| `datasetsPortCalls` | `array` | Extra data: `ais` or `voyage` |

### Fields for `ExpectedArrivals` and `MasterData`

| Field | Type | Description |
|-------|------|-------------|
| `portExpected` | `string` | Port code (UN/LOCODE) |
| `datasetsExpected` | `array` | Extra data |
| `imoMaster`, `mmsiMaster` | `array` | IMO or MMSI numbers of the ships |

### Fields for `Distance`

| Field | Type | Description |
|-------|------|-------------|
| `fromLat`, `fromLon` | `number` | Latitude and longitude of the first point |
| `toLat`, `toLon` | `number` | Latitude and longitude of the second point |

> ⚠️ In the node, the help text of these fields talks about the edges of an area. VesselFinder uses them as [two points](https://api.vesselfinder.com/docs/distance.html).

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

### Example: Find a Ship

```json
{
  "operation": "Vessels",
  "imo": [
    9175717
  ]
}
```

### Example: Arrivals and Departures of a Port

```json
{
  "operation": "PortCalls",
  "port": "MACAS",
  "fromdate": "2026-12-01 00:00:00",
  "todate": "2026-12-02 00:00:00"
}
```

### Example: Sea Distance

```json
{
  "operation": "Distance",
  "fromLat": 43.256,
  "fromLon": 27.3711,
  "toLat": -34.223,
  "toLon": 128.345
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a ship with VesselFinder
```

1. Open the **VesselFinder** node and put your key in `apiKey`.
2. Put the IMO number of your ship in `imo`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `PortCalls` returns an error

**Cause:** The port or ship is missing, or the period is missing.

**Solution:** Fill in a port or a ship number, then fill in `fromdate` and `todate`.

#### The ship is not found

**Cause:** The number is wrong, or it is an MMSI number in the `imo` field.

**Solution:** An IMO number has 7 digits and an MMSI number has 9 digits.

#### VesselFinder refuses the key

**Cause:** The key is not valid, or your account has no more credits.

**Solution:** Check `apiKey`, then use `Status` to see your account.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Vessel Tracking](/docs/searates-vessel-tracking) - Search for a ship by name, IMO or MMSI number with SeaRates
- [SeaRates Container Tracking](/docs/searates-tracking) - Track a sea container, bill of lading or booking with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
