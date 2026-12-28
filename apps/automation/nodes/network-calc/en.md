---
node_id: "network-calc"
title: "NetworkCalc"
description: "Calculate a subnet (network address, broadcast, mask, host range) from an IP address and a CIDR prefix with the NetworkCalc API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - networkcalc
  - subnet
  - cidr
  - ip
  - network
related_nodes:
  - network-calc-security
  - ip-api
---

<!-- SECTION: overview -->
# NetworkCalc

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Calculate a **subnet** from an IP address and a **CIDR prefix** (e.g. `192.168.1.1` and `24`) with the free **NetworkCalc** API (`GET https://networkcalc.com/api/ip/<ip>/<cidr>`): network and broadcast address, subnet and wildcard masks, first and last usable host, number of usable hosts.

> **⚠️ Does not work in the current version of the node:** the API returns its results inside an `address` object with different field names (`network_address`, `broadcast_address`, `first_assignable_host`…), but the node reads fields at the top level with other names (`network`, `broadcast`, `first_host`…). They never exist, so the output only contains `success`, `ip` and `cidr` (verified on the live API). This page documents the API so the node can be fixed.

### Use Cases

- **Network planning:** Get the host range of a new subnet.
- **Inventory checks:** Find the network and broadcast address of each device IP.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `ip` | `string` | Yes | — | IPv4 address, e.g. `192.168.1.10`. |
| `cidr` | `number` | No | `24` | Prefix length, `0`–`32` (a number, not `192.168.1.0/24`). `0` is replaced by `24`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Result (below). |
| `error` | `Error` | `NetworkCalc calculation failed: NetworkCalc API error: <status>`. |

#### Current node output (tested)

```json
{
  "success": true,
  "ip": "192.168.1.1",
  "cidr": 24
}
```

The node also lists `address`, `network`, `broadcast`, `first_host`, `last_host`, `total_hosts`, `usable_hosts`, `subnet_mask`, `wildcard_mask`, `binary_network`, `binary_subnet_mask`, `ip_class` and `ip_type`, but none of them is in the API answer, so they are always missing.

#### What the API returns (`192.168.1.1/24`, tested)

```json
{
  "status": "OK",
  "meta": {
    "permalink": "https://networkcalc.com/subnet-calculator/192.168.1.1/24",
    "next_address": "https://networkcalc.com/api/ip/192.168.1.2/24"
  },
  "address": {
    "cidr_notation": "192.168.1.1/24",
    "subnet_bits": 24,
    "subnet_mask": "255.255.255.0",
    "wildcard_mask": "0.0.0.255",
    "network_address": "192.168.1.0",
    "broadcast_address": "192.168.1.255",
    "assignable_hosts": 254,
    "first_assignable_host": "192.168.1.1",
    "last_assignable_host": "192.168.1.254"
  }
}
```

Until the node is fixed, call this URL with the HTTP Request node to get these values.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Calculate a subnet
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NetworkCalc Node:** Calculates the subnet of an IP address.
3. **Log Node:** Displays the result.

### Example Configurations

#### Subnet of an address

```json
{
  "ip": "192.168.1.1",
  "cidr": 24
}
```

#### Working call with the HTTP Request node

```json
{
  "method": "GET",
  "url": "https://networkcalc.com/api/ip/192.168.1.1/24"
}
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The API is public.
- The IP address is sent to NetworkCalc: avoid sending internal addressing plans you consider sensitive.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The output only has `success`, `ip` and `cidr`
- **Cause:** The node reads field names that the API does not return (see Overview).
- **Solution:** Use the HTTP Request node on `https://networkcalc.com/api/ip/<ip>/<cidr>` and read `address.*`.

#### `NetworkCalc API error: 400`
- **Cause:** Invalid IP or prefix (the API answers `INVALID_ADDRESS`), e.g. `999.1.1.1` or `cidr: 40`.
- **Solution:** Use a valid IPv4 address and a prefix from 0 to 32.

#### `IP address is required (e.g., 192.168.1.1)`
- **Solution:** Fill `ip`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
