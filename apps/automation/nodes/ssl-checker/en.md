---
node_id: "ssl-checker"
title: "SSL Certificate Checker"
description: "Check the SSL certificate of a website: is it valid, who issued it and how many days are left."
category: "Security & Networking"
subcategory: "Network Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ssl
  - tls
  - certificate
  - https
  - monitoring
related_nodes:
  - if-else
  - http-request
  - date-compare
  - function
---

<!-- SECTION: header -->
# SSL Certificate Checker

> **Category:** Security & Networking | **Subcategory:** Network Tools | **Type:** Action Node

Check the certificate that protects a website. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A site that starts with `https` has a certificate with an end date. When the certificate expires, browsers show a warning and visitors leave. The node connects to the site, reads the certificate and tells you:

- whether browsers accept it
- how many days are left
- what the problem is, if there is one

### Key Features

- **Real check:** The dates, the issuer and the name of the domain are all checked
- **Days left:** A number ready for an alert
- **Clear problem:** An expired, unknown or wrong certificate has its own code

### Use Cases

- Receive an alert before a certificate expires
- Check several sites every morning
- Verify a new certificate after its installation

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **SSL Certificate Checker** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **SSL Certificate Checker** node, type `example.com` in **Hostname** and save.
3. Start the workflow, then click the **Manual Trigger**.
4. In the **Log** node, `valid` is `true` and `daysRemaining` is the number of days left.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Hostname | `hostname` | `string` | ✅ Yes | `example.com` | The domain to check. A full address such as `https://example.com/page` works too |
| Port | `port` | `number` | ❌ No | `443` | The port of the HTTPS server, from 1 to 65535 |

`www.example.com` and `example.com` can have different certificates. Check the one your visitors use.

### Problem Codes

When `valid` is `false`, `problem` gives the reason. The most common codes:

| Code | Meaning |
|------|---------|
| `CERT_HAS_EXPIRED` | The end date has passed |
| `DEPTH_ZERO_SELF_SIGNED_CERT` | The site made its own certificate. Browsers do not trust it |
| `SELF_SIGNED_CERT_IN_CHAIN` | The issuer is not known by browsers |
| `UNABLE_TO_VERIFY_LEAF_SIGNATURE` | The site does not send the intermediate certificate |
| `ERR_TLS_CERT_ALTNAME_INVALID` | The certificate is for another domain |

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
| `success` | `object` | The certificate, or the reason why it could not be read |
| `error` | `Error` | A field is not correct |

### Output Structure

```json
{
  "success": true,
  "hostname": "example.com",
  "subject": { "CN": "example.com" },
  "issuer": { "C": "US", "O": "SSL Corporation", "CN": "Cloudflare TLS Issuing ECC CA 3" },
  "validFrom": "2026-11-24T23:48:34.000Z",
  "validTo": "2027-02-22T23:53:08.000Z",
  "validFromFormatted": "11/24/2026",
  "validToFormatted": "2/22/2027",
  "daysRemaining": 61,
  "expired": false,
  "valid": true,
  "problem": null,
  "serialNumber": "77288510DF7E2B1D5B1EBC349A11DB61",
  "fingerprint": "E8:B1:B1:E1:D3:30:E2:AC:F9:A4:4D:C2:36:E5:16:6D:9C:52:04:28",
  "subjectAltNames": "DNS:example.com, DNS:*.example.com"
}
```

| Field | Description |
|-------|-------------|
| `success` | `true` when the certificate was read, even if it is not valid |
| `valid` | `true` when browsers accept the certificate |
| `problem` | The code of the problem, or `null` |
| `expired` | `true` when the end date has passed |
| `daysRemaining` | The days left. Negative when it is expired |
| `validFrom`, `validTo` | The start and the end, in UTC |
| `validFromFormatted`, `validToFormatted` | The same dates as month/day/year |
| `subject`, `issuer` | Who the certificate is for, and who made it |
| `subjectAltNames` | All the domains it protects |
| `serialNumber`, `fingerprint` | The identity of the certificate |

If the site cannot be reached, the result also leaves by `success`, with the reason:

```json
{
  "success": false,
  "error": "getaddrinfo ENOTFOUND no-such-host.example"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Alert 15 Days Before the End

1. Check your domain with **SSL Certificate Checker**.
2. Add an **If-Else** node after it, with this **Condition**:

```javascript
!input.valid || input.daysRemaining < 15
```

3. Connect its `true` output to the node that sends your message.

The message is also sent when the certificate has a problem or the site cannot be reached.

---

### Example: See a Certificate That Is Not Valid

The site badssl.com has certificates made for tests. Type `expired.badssl.com` in **Hostname**.

In the result, `valid` is `false`, `expired` is `true`, `problem` is `CERT_HAS_EXPIRED` and `daysRemaining` is negative.

With `self-signed.badssl.com`, `expired` is `false` but `valid` is also `false`, because the site made its own certificate.

---

### Example: Use a Domain from the Previous Step

The previous step returns this object:

```json
{ "site": "https://example.com/page" }
```

1. In **SSL Certificate Checker**, click **Expression** next to **Hostname**.
2. Under `outputs`, open the previous step, then `success`, and choose `site`.

`hostname` is `example.com` in the result.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check the certificate of a website
```

Start the workflow, then click the **Manual Trigger**. The certificate appears in the **Log** node.

### Common Patterns

- **Daily check:** a trigger every morning → SSL Certificate Checker → If-Else (problem, or less than 15 days) → send a message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `success` is `false` and `error` contains `ENOTFOUND`

**Cause:** The domain does not exist or is misspelled.

**Solution:** Check **Hostname**.

#### `success` is `false` with another error

**Cause:** The server does not use HTTPS on this port, or refuses the connection.

**Solution:** Check **Port**. It is `443` for most sites.

#### `error` is `The server did not answer within 10 seconds`

**Cause:** The port is closed or a firewall blocks the connection.

**Solution:** Check **Port**, and check that the server of Fusion can reach the site.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `hostname: String is required` | **Hostname** is empty | Type a domain |
| `port: Number must be greater than or equal to 1` | **Port** is `0` or negative | Type a number from 1 to 65535 |
| `port: Number must be less than or equal to 65535` | **Port** is too large | Type a number from 1 to 65535 |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Continue only when a condition is true
- [HTTP Request](/docs/http-request) - Call another service
- [Date Compare](/docs/date-compare) - Compare the end date with another date
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
