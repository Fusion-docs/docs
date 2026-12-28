---
node_id: "network-calc-security"
title: "NetworkCalc: SSL/TLS Security"
description: "Read the SSL/TLS certificate of a website (issuer, validity dates, alternate names, fingerprint) with the free NetworkCalc API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - networkcalc
  - ssl
  - tls
  - certificate
  - security
related_nodes:
  - network-calc
  - http-stat
---

<!-- SECTION: overview -->
# NetworkCalc: SSL/TLS Security

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read the **SSL/TLS certificate** served by a host on a port (443 by default) with the free **NetworkCalc** API: who it is issued to and by, when it starts and **expires**, the domain names it covers, its serial number, fingerprint and PEM text.

No API key is needed.

### Use Cases

- **Expiry alerts:** Check your domains every day and send a message when `valid_to` is less than 30 days away.
- **Inventory:** List the issuer and expiry date of all your sites in a sheet.
- **Audits:** Check that a certificate covers all the expected names.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `hostname` | `string` | Yes | — | Host to check, without `https://`, e.g. `example.com`. |
| `port` | `number` | No | `443` | TLS port, 1–65535 (e.g. `8443`, `993` for IMAPS). |

Request sent: `GET https://networkcalc.com/api/security/certificate/<hostname>?port=<port>`.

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
| `success` | `object` | The NetworkCalc answer, unchanged (below). |
| `error` | `Error` | `NetworkCalc API Error (Status: <code>): <body>` or `API returned non-OK status: <status>`. |

#### Output format (`google.com`, tested, shortened)

```json
{
  "status": "OK",
  "meta": {
    "protocol": "https:",
    "hostname": "google.com",
    "port": 443
  },
  "certificate": {
    "protocol": "https:",
    "hostname": "google.com",
    "port": 443,
    "issued_to": "*.google.com",
    "issued_by": "WR2",
    "valid_from": "2026-11-30T08:34:09.000Z",
    "valid_to": "2027-02-22T08:34:08.000Z",
    "alternate_names": [
      "DNS:*.google.com",
      "DNS:*.admin.google.com",
      "..."
    ],
    "serial_number": "E2201C38C0FF99F510EDE27DD0585F03",
    "fingerprint": "BB:82:CF:38:9F:FF:7F:55:33:83:1F:DB:E3:1D:8F:46:43:DC:B3:56",
    "raw": "-----BEGIN CERTIFICATE-----\nMIIIgjCCB2qgAwIBAgIRAOIgHDjA/5n1...\n-----END CERTIFICATE-----"
  }
}
```

| Field | Description |
|-------|-------------|
| `certificate.issued_to` / `issued_by` | Common name of the certificate and of the issuing CA. |
| `certificate.valid_from` / `valid_to` | Validity period (ISO dates). |
| `certificate.alternate_names` | Names covered (`DNS:...`). |
| `certificate.fingerprint` | SHA-1 fingerprint. |
| `certificate.raw` | Certificate in PEM format. |

> **The node does not judge the certificate.** An expired or self-signed certificate is returned with `status: "OK"` (tested with `expired.badssl.com`). Compare `valid_to` with today's date yourself, e.g. in an If-Else node.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check an SSL certificate
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NetworkCalc: SSL/TLS Security Node:** Reads the certificate of a website.
3. **Log Node:** Displays the result.

### Example Configurations

#### Check a website

```json
{
  "hostname": "example.com",
  "port": 443
}
```

#### Host from the previous node

```json
{
  "hostname": "{{ input.domain }}",
  "port": 443
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The API is public.
- The host is contacted by NetworkCalc's servers, not by Fusion: hosts only reachable on your private network cannot be checked.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `NetworkCalc API Error (Status: 400): {"status":"HOST_NOT_RESOLVED",...}`
- **Cause:** The hostname does not exist in DNS, or contains `https://` or a path.
- **Solution:** Use only the host name, e.g. `example.com`.

#### Timeout or connection error
- **Cause:** Nothing listens on this port, or the host blocks outside connections.
- **Solution:** Check the port and that the site is public.

#### The certificate is expired but the node succeeds
- **Cause:** The node only reads the certificate.
- **Solution:** Test `certificate.valid_to` in the next node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
