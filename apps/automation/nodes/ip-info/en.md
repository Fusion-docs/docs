---
node_id: "ip-info"
title: "IPinfo"
description: "Get the city, region, country, coordinates, time zone, hostname and network of an IP address with the IPinfo API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ip
  - geolocation
  - ipinfo
  - network
related_nodes:
  - ip-api
  - ip2-location
  - ipify
---

<!-- SECTION: overview -->
# IPinfo

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Find **where an IP address is** with **IPinfo**: city, region, country, coordinates, postal code and time zone, plus the **hostname** and the **network** (AS number and organisation). Leave the IP empty to look up the Fusion server's own IP.

### Use Cases

- **Security:** Add the location and network of an IP to a login alert or a log.
- **Personalisation:** Choose the language, currency or time zone of a visitor.
- **Network checks:** Find which company owns an IP (e.g. a cloud provider).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | Yes | IPinfo access token, sent as the `token` query parameter. |

Get the token in the **ipinfo.io dashboard** after creating a free account.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `ip` | `string` | No | — | IPv4 or IPv6 address to look up. Leave empty to get the **Fusion server's own** public IP. |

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
| `success` | `object` | Location and network fields (see below). A field the API does not return is `null`. |
| `error` | `Error` | `IPinfo lookup failed: <reason>`, e.g. `IPinfo API error: 403`. |

| Field | Description |
|-------|-------------|
| `ip` | IP that was looked up. |
| `hostname` | Reverse DNS name, if any. |
| `city` / `region` / `country` | City, region and 2-letter country code. |
| `location` | Coordinates as `"latitude,longitude"`. |
| `organization` | AS number and network owner, e.g. `AS15169 Google LLC`. |
| `postal` | Postal code. |
| `timezone` | Time zone, e.g. `Europe/Paris`. |
| `note` | Fixed help text. |

### Output Example

Lookup of `8.8.8.8`:

```json
{
  "success": true,
  "ip": "8.8.8.8",
  "hostname": "dns.google",
  "city": "Mountain View",
  "region": "California",
  "country": "US",
  "location": "38.0088,-122.1175",
  "organization": "AS15169 Google LLC",
  "postal": "94043",
  "timezone": "America/Los_Angeles",
  "note": "Leave IP empty to get info for your own IP address"
}
```

The location is approximate (often the provider's city), not the exact position of a person. To use the coordinates, split `location` on the comma.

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
2. **IPinfo Node:** Looks up the IP.
3. **Log Node:** Displays the location.

### Example Configurations

#### A fixed IP

```json
{
  "ip": "8.8.8.8",
  "token": "{{ secrets.IPINFO_TOKEN }}"
}
```

#### The Fusion server's own IP

```json
{
  "token": "{{ secrets.IPINFO_TOKEN }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token is sent in the request URL: do not log the URLs.
- An IP address can be personal data: only look up IPs you are allowed to process, and follow your privacy rules (e.g. GDPR).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `API token is required`
- **Cause:** `token` is empty.
- **Solution:** Set your IPinfo token.

#### `IPinfo API error: 403`
- **Cause:** Wrong or inactive token.
- **Solution:** Copy the token again from the ipinfo.io dashboard.

#### `IPinfo API error: 429`
- **Cause:** The request quota of the account is reached.
- **Solution:** Wait, or check the limits of your plan.

#### `city`, `region` or `location` is `null`
- **Cause:** The IP is private or reserved (e.g. `192.168.x.x`), or IPinfo has no data for it.
- **Solution:** Use a public IP.

#### The result is the server's location, not the visitor's
- **Cause:** `ip` is empty, so the Fusion server's own IP was used.
- **Solution:** Pass the visitor's IP in `ip`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: IP lookup, output fields, example workflow |

<!-- /SECTION: changelog -->
