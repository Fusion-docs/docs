---
node_id: "ip-api"
title: "IP-API"
description: "Get the country, region, city, coordinates, time zone and network provider of an IP address or domain with the free ip-api.com service."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ip
  - geolocation
  - network
  - timezone
related_nodes:
  - ip-info
  - ipify
  - ip2-location
---

<!-- SECTION: overview -->
# IP-API

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Find **where an IP address is**: country, region, city, postal code, coordinates and time zone, plus the **internet provider** (ISP, organisation, AS number). The node uses the free **ip-api.com** service: no account or key is needed. Domain names (e.g. `google.com`) also work.

### Use Cases

- **Personalisation:** Choose the language, currency or time zone of a visitor.
- **Security:** Add the country and provider of an IP to a login alert or a log.
- **Analytics:** Group requests or sign-ups by country or city.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `ip` | `string` | No | — | IPv4, IPv6 address or domain to look up. Leave empty to get the **Fusion server's own** public IP. |

If `ip` is empty and the node receives a **plain text** value on its input (e.g. `"8.8.8.8"`), that value is used.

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
| `success` | `object` | Location and network information (see below). |
| `error` | `Error` | `IP-API request failed: IP-API error: <message>`, e.g. `invalid query` or `private range`. |

| Field | Description |
|-------|-------------|
| `query` | IP that was looked up. |
| `country` / `countryCode` | Country name and 2-letter code. |
| `region` / `regionName` | Region code and name. |
| `city` / `zip` | City and postal code. |
| `lat` / `lon` | Approximate coordinates. |
| `timezone` | Time zone, e.g. `Europe/Paris`. |
| `isp` / `org` / `as` | Internet provider, organisation and AS number. |

### Output Example

Lookup of `8.8.8.8`:

```json
{
  "success": true,
  "query": "8.8.8.8",
  "status": "success",
  "country": "United States",
  "countryCode": "US",
  "region": "VA",
  "regionName": "Virginia",
  "city": "Ashburn",
  "zip": "20149",
  "lat": 39.03,
  "lon": -77.5,
  "timezone": "America/New_York",
  "isp": "Google LLC",
  "org": "Google Public DNS",
  "as": "AS15169 Google LLC"
}
```

The location is approximate (often the provider's city), not the exact position of a person.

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
2. **IP-API Node:** Looks up the IP.
3. **Log Node:** Displays the location.

### Example Configurations

#### A fixed IP

```json
{
  "ip": "8.8.8.8"
}
```

#### The IP sent by the previous node

```json
{
  "ip": "{{ input.ip }}"
}
```

#### The Fusion server's own IP

```json
{}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The free ip-api.com endpoint works over **HTTP only** (no encryption) and is meant for **non-commercial use**. For production or commercial use, use the ip-api Pro service or another IP node (IPinfo, IP2Location).
- An IP address can be personal data: only look up IPs you are allowed to process, and follow your privacy rules (e.g. GDPR).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `IP-API error: invalid query`
- **Cause:** `ip` is not a valid IP address or domain.
- **Solution:** Check the value, e.g. `8.8.8.8`.

#### `IP-API error: private range` / `reserved range`
- **Cause:** The IP is a local address (e.g. `192.168.x.x`, `10.x.x.x`, `127.0.0.1`).
- **Solution:** Use a public IP.

#### `IP-API error: 429`
- **Cause:** More than 45 requests per minute from the Fusion server.
- **Solution:** Slow down the workflow, or use a paid service for large volumes.

#### The result is the server's location, not the visitor's
- **Cause:** `ip` is empty, so the Fusion server's own IP was used.
- **Solution:** Pass the visitor's IP in `ip`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: IP and domain lookup, output fields, usage limits |

<!-- /SECTION: changelog -->
