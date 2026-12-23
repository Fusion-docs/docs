---
node_id: "copernicus-ems"
title: "Copernicus EMS"
description: "Get the floods, fires, earthquakes and other disasters mapped by the European service Copernicus."
category: "Web Search & Information"
subcategory: "Emergency Management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - disaster
  - flood
  - earthquake
  - emergency
  - copernicus
related_nodes:
  - usgs-earthquakes
  - if-else
  - function
  - http-request
---

<!-- SECTION: header -->
# Copernicus EMS

> **Category:** Web Search & Information | **Subcategory:** Emergency Management | **Type:** Action Node

Get the emergencies followed by [Copernicus EMS](https://mapping.emergency.copernicus.eu), everywhere in the world. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

After a disaster, a country can ask Copernicus for maps made from satellite images. Each request is called an activation. The node returns the list of activations, the latest first, with the place, the date and a link to the maps.

### Key Features

- **Ten kinds of events:** Floods, wildfires, storms, earthquakes and more
- **Open or closed:** Follow what is happening now, or study the past
- **Link to the maps:** Each activation has its page

### Use Cases

- Receive an alert for a new disaster
- Make a report about the floods of the year
- Show the current emergencies on a screen

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Copernicus EMS** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Copernicus EMS** node and type `flood` in **Category**.
3. Type `closed` in **Status** and `2` in **Limit**, then save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `activations` has the last two floods.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Category | `category` | `string` | ❌ No | All | The kind of event, from the table below. Leave it empty for all |
| Status | `status` | `string` | ❌ No | `open` | `open`, `closed` or `all` |
| Limit | `limit` | `number` | ❌ No | `100` | The maximum number of activations, from 1 to 1000 |
| Offset | `offset` | `number` | ❌ No | `0` | How many activations to skip, to read the next page |

### Categories

| Category | Event |
|----------|-------|
| `wildfire` | Forest fire |
| `flood` | Flood |
| `storm` | Storm or cyclone |
| `earthquake` | Earthquake |
| `mass-movement` | Landslide |
| `volcanic-activity` | Volcano |
| `humanitarian-crisis` | Humanitarian crisis |
| `industrial-accident` | Industrial accident |
| `environmental-degradation` | Damage to nature |
| `other` | Another event |

### Status

| Status | You get |
|--------|---------|
| `open` | The activations in progress. The list is often short, and can be empty |
| `closed` | The finished activations |
| `all` | Both |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The activations |
| `error` | `Error` | A value is not known, or the service did not answer |

### Output Structure

```json
{
  "success": true,
  "query": { "category": "flood", "status": "closed", "limit": 1, "offset": 0 },
  "count": 352,
  "next": "https://mapping.emergency.copernicus.eu/activations/api/activations/?…",
  "previous": null,
  "activations": [
    {
      "id": "EMSR940",
      "title": "Flood in Maldives",
      "category": { "slug": "flood", "name": "Flood" },
      "status": "closed",
      "activation_date": "2026-12-12T12:58:00",
      "last_update": "2026-12-16T17:43:38.990278",
      "countries": [{ "short_name": "Maldives" }],
      "phase": "response",
      "location": "POINT (73.22560241262677 2.283552857445973)",
      "description": "On the 10 December 2026, a flood is reported to have affected Maldives…",
      "areas": 8,
      "products": 9,
      "url": "https://mapping.emergency.copernicus.eu/activations/EMSR940/"
    }
  ],
  "total_activations": 1
}
```

| Field | Description |
|-------|-------------|
| `count` | How many activations match, on all the pages |
| `next`, `previous` | The address of the next and the previous page, or `null` |
| `total_activations` | The number of activations in this result |
| `id` | The code of the activation |
| `title`, `description` | What happened. The description is cut after about 300 characters |
| `activation_date`, `last_update` | When the activation started, and its last change |
| `countries` | The countries concerned |
| `phase` | `response` during the emergency, `recovery` after it, or `preparedness` before a risk |
| `location` | The center of the area: longitude, then latitude |
| `areas`, `products` | The number of areas studied and of maps made |
| `url` | The page with the maps |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: What Is Happening Now

Leave **Category** empty and keep `open` in **Status**. If `total_activations` is `0`, there is no activation in progress.

---

### Example: Last Five Earthquakes

```json
{
  "category": "earthquake",
  "status": "all",
  "limit": 5
}
```

---

### Example: Prepare a Short List

Add a **Function** node after **Copernicus EMS**:

```javascript
return input.activations.map((item) => ({
  title: item.title,
  countries: item.countries.map((country) => country.short_name).join(", "),
  url: item.url,
}));
```

Result, for the activation above:

```json
[
  {
    "title": "Flood in Maldives",
    "countries": "Maldives",
    "url": "https://mapping.emergency.copernicus.eu/activations/EMSR940/"
  }
]
```

---

### Example: Read the Next Page

With `100` in **Limit**, type `100` in **Offset** for the second page, `200` for the third one. There are no more pages when `next` is `null`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the last two floods
```

Start the workflow, then click the **Manual Trigger**. The floods appear in the **Log** node, in `activations`.

### Common Patterns

- **Disaster alert:** a trigger every hour → Copernicus EMS (`open`) → If-Else (`total_activations` above 0) → send a message
- **Yearly report:** Copernicus EMS (`all`) → Function → save in a sheet

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `activations` is empty

**Cause:** There is no open activation of this kind now.

**Solution:** Choose `all` in **Status**.

#### I do not see a disaster from the news

**Cause:** Copernicus makes maps only when a country asks for them.

**Solution:** Use another source, such as **USGS Earthquakes** for earthquakes.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Copernicus EMS query failed: Unknown category "rain"` | **Category** is not in the table | Type a category from the table |
| `Copernicus EMS query failed: Unknown status "opened"` | **Status** is not correct | Type `open`, `closed` or `all` |
| `Copernicus EMS query failed: Copernicus EMS API error: 503` | The service is not available. The number can be different | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [USGS Earthquakes](/docs/usgs-earthquakes) - Get the latest earthquakes
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
