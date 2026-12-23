---
node_id: "open-street-map"
title: "OpenStreetMap (Overpass)"
description: "Get places and map data from OpenStreetMap with an Overpass QL query."
category: "Web Search & Information"
subcategory: "Maps & Geospatial"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - openstreetmap
  - overpass
  - maps
  - geospatial
  - open-data
related_nodes:
  - open-topo-data
  - geojson
  - tom-tom
---

<!-- SECTION: header -->
# OpenStreetMap (Overpass)

> **Category:** Web Search & Information | **Subcategory:** Maps & Geospatial | **Type:** Action Node

Get places and map data from [OpenStreetMap](https://www.openstreetmap.org/), using the Overpass query language.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends your query to an Overpass API server and returns the matching map data. No API key is required.

### Use Cases

- Find the cafes, pharmacies or schools of an area
- Get the roads or buildings of a district
- Add nearby places to an address

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `string` | Yes | — | Query written in Overpass QL |

### Write a Query

```text
[out:json];
node[amenity=cafe](33.58,-7.63,33.60,-7.61);
out 10;
```

| Part | Meaning |
|------|---------|
| `[out:json]` | Return the result as JSON |
| `node` | Search for points. Use `way` for roads and buildings |
| `[amenity=cafe]` | Keep the elements with this tag |
| `(33.58,-7.63,33.60,-7.61)` | Area, as south, west, north, east |
| `out 10` | Return up to 10 elements |

Test your query on [Overpass Turbo](https://overpass-turbo.eu/) before using it in a workflow. Tags are listed on the [OpenStreetMap wiki](https://wiki.openstreetmap.org/wiki/Map_features).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Map data returned by Overpass |
| `error` | `Error` | The request failed |

With `[out:json]`, Overpass places the results in a list named `elements`. Each point has an `id`, a latitude (`lat`), a longitude (`lon`) and its `tags`, such as the name. Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Cafes in an Area

```json
{
  "data": "[out:json];node[amenity=cafe](33.58,-7.63,33.60,-7.61);out 10;"
}
```

### Pharmacies Around a Point

This query searches within 1000 metres:

```json
{
  "data": "[out:json];node[amenity=pharmacy](around:1000,33.5731,-7.5898);out;"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Query OpenStreetMap with Overpass
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `OpenStreetMap query failed: OpenStreetMap Overpass API error: <status>`

The Overpass server refused the request. Test the query on Overpass Turbo, then try again.

#### No result is returned

Check the order of the area (south, west, north, east) and the spelling of the tag.

#### The query is slow

Use a smaller area, a more precise tag and a limit such as `out 10`. Public servers limit heavy use.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OpenTopoData](/docs/open-topo-data) - Get the elevation of the places found
- [GeoJSON Tools](/docs/geojson) - Work with geographic data
- [Overpass API documentation](https://wiki.openstreetmap.org/wiki/Overpass_API) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
