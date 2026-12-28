---
node_id: "stat-dns"
title: "StatDNS"
description: "Look up the DNS records of a domain with the StatDNS API. The service is closed, use DNS Lookup instead."
category: "Security & Networking"
subcategory: "Network Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - dns
  - statdns
  - domain
  - records
  - networking
related_nodes:
  - dns-lookup
  - dns-to-ip
  - whois
---

<!-- SECTION: header -->
# StatDNS

> **Category:** Security & Networking | **Subcategory:** Network Tools | **Type:** Action Node

Look up the DNS records of a domain with the StatDNS API.

> ⚠️ **This node does not work.** StatDNS [closed its public API](https://www.statdns.com/api/) on December 28, 2015. Use the [DNS Lookup](/docs/dns-lookup) node instead. The settings below are listed for reference, and no successful result could be tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

DNS records link a domain name to its servers. For example, an `A` record gives the IP address of a website, and an `MX` record gives its mail server.

The **StatDNS** node asks the StatDNS API for the records of one domain. This API no longer exists.

### Use Cases

The [DNS Lookup](/docs/dns-lookup) node does these tasks without an outside API:

- Find the IP address of a domain
- Find the mail servers of a domain
- Read the text records of a domain

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No account or API key is needed.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `domain` | `string` | ✅ Yes | — | Domain to look up, e.g. `example.com` |
| `type` | `string` | ❌ No | `a` | Type of record, e.g. `a` or `mx` |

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
| `error` | `Error` | The service cannot be reached |

The content of the `success` output could not be checked, because the service does not answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Look Up an A Record

```json
{
  "domain": "example.com",
  "type": "a"
}
```

**Current result**, on the `error` output:

```json
{
  "name": "Error",
  "message": "StatDNS lookup failed: fetch failed"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up DNS records with StatDNS
```

This workflow shows the settings. It ends in `error` because the service is closed.

To get a real result, replace the **StatDNS** node with the [DNS Lookup](/docs/dns-lookup) node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `StatDNS lookup failed: fetch failed`

**Cause:** The node cannot reach the StatDNS API, because it is closed.

**Solution:** There is no setting to change the address. Use the [DNS Lookup](/docs/dns-lookup) node instead.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [DNS Lookup](/docs/dns-lookup) - Look up the DNS records of a domain
- [DNS to IP](/docs/dns-to-ip) - Find the IP address of a domain
- [WHOIS Lookup](/docs/whois) - Find who registered a domain

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
