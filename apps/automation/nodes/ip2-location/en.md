---
node_id: "ip2-location"
title: "IP2Location"
description: "Get the country, region, city, coordinates, time zone and network (ASN) of an IP address with the IP2Location.io API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ip
  - geolocation
  - ip2location
  - network
related_nodes:
  - ip-api
  - ip-info
  - ipify
---

<!-- SECTION: overview -->
# IP2Location

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Find **where an IP address is** with **IP2Location.io**: country, region, city, postal code, coordinates, time zone and network (ASN). Paid plans add more details, such as the ISP, the connection type, the mobile carrier or the district.

### Use Cases

- **Personalisation:** Choose the language, currency or time zone of a visitor.
- **Security:** Add the country and network of an IP to login alerts or fraud checks.
- **Analytics:** Group sign-ups or orders by country or city.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | IP2Location.io API key, sent as the `key` query parameter. |

Create a free account at **ip2location.io**; the key is shown in the dashboard.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ip` | `string` | Yes | IPv4 or IPv6 address to look up, e.g. `8.8.8.8`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. To use an IP from a previous node, set `ip` with an expression, e.g. `{{ input.ip }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Location and network fields (see below). |
| `error` | `Error` | `IP2Location lookup failed: <reason>`, e.g. `IP2Location API key is required` or `IP2Location API error: 401`. |

Fields returned on **every plan**:

| Field | Description |
|-------|-------------|
| `ip` | IP that was looked up. |
| `country_code` / `country_name` | Country (ISO 3166). |
| `region_name` / `city_name` | Region and city. |
| `latitude` / `longitude` | Approximate coordinates. |
| `zip_code` | Postal code. |
| `time_zone` | UTC offset, e.g. `-07:00`. |
| `asn` / `as` | AS number and network name. |

Fields filled only on **paid plans**: `isp`, `domain`, `net_speed`, `idd_code`, `area_code`, `weather_station_code`, `weather_station_name`, `mcc`, `mnc`, `mobile_brand`, `elevation`, `usage_type`, `address_type`, `category`, `district`, and the `country`, `region`, `city` and `time_zone_info` objects. On the free plan they are missing or empty.

### Output Example

Lookup of `8.8.8.8` with a free key:

```json
{
  "success": true,
  "ip": "8.8.8.8",
  "country_code": "US",
  "country_name": "United States of America",
  "region_name": "California",
  "city_name": "Mountain View",
  "latitude": 37.405992,
  "longitude": -122.078515,
  "zip_code": "94043",
  "time_zone": "-07:00",
  "asn": "15169",
  "as": "Google LLC",
  "country": {},
  "region": {},
  "city": {}
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Locate an IP address
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **IP2Location Node:** Looks up the IP.
3. **Log Node:** Displays the location.

### Example Configurations

#### A fixed IP

```json
{
  "ip": "8.8.8.8",
  "apiKey": "{{ secrets.IP2LOCATION_API_KEY }}"
}
```

#### The IP sent by the previous node

```json
{
  "ip": "{{ input.ip }}",
  "apiKey": "{{ secrets.IP2LOCATION_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key is sent in the request URL: do not log the URLs.
- An IP address can be personal data: only look up IPs you are allowed to process, and follow your privacy rules (e.g. GDPR).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `IP2Location API key is required`
- **Cause:** `apiKey` is empty.
- **Solution:** Set your IP2Location.io key.

#### `IP2Location API error: 401`
- **Cause:** Wrong or inactive key.
- **Solution:** Copy the key again from the ip2location.io dashboard.

#### `IP2Location API error: 400`
- **Cause:** `ip` is not a valid IP address.
- **Solution:** Check the value, e.g. `8.8.8.8`.

#### `IP2Location API error: 429` / quota errors
- **Cause:** The monthly quota of your plan is used up.
- **Solution:** Wait for the next month or upgrade the plan.

#### `isp`, `district` and other fields are missing
- **Cause:** These fields need a paid plan.
- **Solution:** Upgrade the plan, or use only the fields listed for every plan.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: IP lookup, fields by plan, example workflow |

<!-- /SECTION: changelog -->
