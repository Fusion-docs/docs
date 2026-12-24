---
node_id: "ipify"
title: "IPify"
description: "Get the public IPv4 address of the Fusion server with the free IPify service."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ip
  - network
  - ipify
related_nodes:
  - ip-api
  - ip-info
  - ip2-location
---

<!-- SECTION: overview -->
# IPify

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get the **public IP address** used by the **Fusion server** to reach the internet, with the free **IPify** service. No account or key is needed.

> The node returns the IP of the **server that runs the workflow**, not the IP of a user or a visitor.

### Use Cases

- **Allow-lists:** Find the IP to add to a firewall or a third-party API allow-list.
- **Monitoring:** Check every day that the outgoing IP has not changed, and send an alert if it did.
- **Geolocation:** Pass the server IP to **IP-API**, **IPinfo** or **IP2Location**.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `format` | `string` | No | `json` | Answer format asked to IPify: `json` or `text`. The node output is the same in both cases. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. The input data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `ip` (the public IPv4 address) and `format`. |
| `error` | `Error` | `IPify lookup failed: <reason>`, e.g. `IPify API error: 503` or `fetch failed`. |

### Output Example

```json
{
  "success": true,
  "ip": "203.0.113.24",
  "format": "json"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the server public IP
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **IPify Node:** Gets the public IP.
3. **Log Node:** Displays it.

To locate this IP, add an **IP-API** node after IPify with `ip` set to `{{ input.ip }}`.

### Example Configuration

```json
{
  "format": "json"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends no data and needs no credentials.
- The server's public IP is infrastructure information: avoid sharing it in public channels.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `IPify lookup failed: fetch failed`
- **Cause:** The Fusion server cannot reach `api.ipify.org`.
- **Solution:** Check the network or proxy settings of the server.

#### The IP is not the one expected
- **Cause:** The server goes out through a proxy, a NAT gateway or a load balancer; IPify shows the address seen from the internet.
- **Solution:** Use this address for allow-lists; it is the one other services see.

#### `ip` looks like `callback(...)`
- **Cause:** `format` was set to `jsonp`.
- **Solution:** Use `json` or `text`.

#### No IPv6 address
- **Cause:** `api.ipify.org` returns IPv4 only.
- **Solution:** Use an HTTP Request node on `https://api64.ipify.org?format=json` to get IPv6 when available.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
