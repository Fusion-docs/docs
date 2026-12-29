---
node_id: "ip-geolocation"
title: IP Geolocation
description: The IP Geolocation action retrieves approximate geographic information for an IP address using IPinfo.io or a local geoip-lite database.
category: Security & Networking
subcategory: Network Tools
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- ip-geolocation
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# IP Geolocation

> **Category:** Security & Networking | **Subcategory:** Network Tools
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The IP Geolocation action retrieves approximate geographic information for an IP address using IPinfo.io or a local geoip-lite database. It can provide country, region, city, time zone and geographic coordinates where available. The local provider does not require an API credential.

| Property | Value |
| --- | --- |
| Node ID | ip-geolocation |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| ip | String | Optional in UI | IP address to look up; supply an address for this example. |
| provider | Enum | ipinfo | ipinfo uses the external service; geoip-lite uses a local database. |
| apiKey | String | Optional | API credential for the external provider, when required. Leave empty for geoip-lite. |

Expression mode is available for the action parameters. The basic example uses geoip-lite and a public DNS address rather than an address associated with an individual.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the trigger event or upstream workflow data. |
| Success | Returns available geolocation details for the supplied IP address. |
| Error | Returns failure information if the action cannot complete. |
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: IP Geolocation example
```

Manual Trigger → IP Geolocation

Connect the trigger’s Success port to the IP Geolocation action’s Input port. Enter 8.8.8.8 as the IP address, select geoip-lite as the provider, leave the API key empty, start the workflow and inspect Success.

### Example configuration

```json
{
  "ip": "8.8.8.8",
  "provider": "geoip-lite"
}
```

### Observed success output

The following output was returned by the local provider for the public DNS address.

```json
{
  "ip": "8.8.8.8",
  "provider": "geoip-lite",
  "country": "US",
  "region": null,
  "city": null,
  "timezone": "America/Chicago",
  "latitude": 37.751,
  "longitude": -97.822,
  "metro": null,
  "range": [134742016, 134774783]
}
```

### Output fields

| Field | Description |
| --- | --- |
| ip / provider | Queried IP address and selected lookup provider. |
| country / region / city | Country code and finer geographic labels, when available. |
| timezone | Reported time zone identifier. |
| latitude / longitude | Approximate geographic coordinates. |
| metro | Metropolitan area code, when available. |
| range | Numeric endpoints of the matched IP address range. |

The reported country is US; region, city and metro are unavailable in this example. GeoIP results depend on the provider database and describe an approximate network location, not a precise physical address or the actual location of a person or individual DNS server.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
