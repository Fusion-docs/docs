---
node_id: "ssl-labs"
title: "SSL Labs"
description: "Check the SSL/TLS configuration of a public server with SSL Labs and get its grade (A+, A, B, C...)."
category: "Security & Networking"
subcategory: "Network Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - security
  - networking
  - ssl
  - tls
  - https
  - certificate
  - ssl-labs
related_nodes:
  - if-else
  - delay
  - shodan-lookup
  - http-request
---

<!-- SECTION: header -->
# SSL Labs

> **Category:** Security & Networking | **Subcategory:** Network Tools | **Type:** Action Node

Test how well a public HTTPS server is configured, using [Qualys SSL Labs](https://www.ssllabs.com/ssltest/). The node returns the status of the test and, once it is finished, a grade such as `A+` for each server behind the domain. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An SSL Labs test runs on SSL Labs' side and usually takes **a minute or more**. The node **does not wait for it**: each run asks SSL Labs once and returns the current status straight away.

Getting a grade therefore usually takes at least two runs, with `startNew` set to `off`:

1. **The first run** starts a test if there isn't one yet. The first answer is normally `status: "DNS"`, with no grade.
2. **Later runs** follow the same test, until `status` is `READY`. The grade is in `endpoints[].grade`.

> ⚠️ `startNew` is `on` by default. If you leave it on while checking for the result, each run asks for a new test instead of following the current one.

### Test Status

| `status` | Meaning | What to do |
|----------|---------|------------|
| `DNS` | The test has started and the domain is being resolved | Ask again later |
| `IN_PROGRESS` | The server is being tested; see `endpoints[].progress` | Ask again later |
| `READY` | The test is finished | Read `endpoints[].grade` |
| `ERROR` | The test could not be done | Read `statusMessage` |

### Key Features

- **Overall grade** for each server (IP address) behind a domain
- **Full details** of certificates, protocols and cipher suites
- **No API key** or account
- **Private by default:** results are not shown on the public SSL Labs boards unless you set `publish` to `on`

### Use Cases

- Check a site's grade after changing its certificate or web server
- Run a scheduled check on your own domains and alert when a grade drops
- Add a TLS check to a security review

> Only test servers you own or are allowed to assess, and follow the [SSL Labs terms of use](https://www.ssllabs.com/about/terms.html).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Domain to test, e.g. `www.ssllabs.com` |
| `publish` | `string` | ❌ No | `off` | `on` shows the result on the public SSL Labs boards |
| `startNew` | `string` | ❌ No | `on` | `on` always asks for a new test. `off` follows the current test or returns its result, and starts a test if there is none |
| `fromCache` | `string` | ❌ No | `off` | `on` uses a cached result when there is one. Don't combine it with `startNew: on` |
| `maxAge` | `number` | ❌ No | `24` | Maximum age of a cached result, in hours |
| `all` | `string` | ❌ No | `on` | `on` returns full details. `done` returns them only once the test is finished |
| `ignoreMismatch` | `string` | ❌ No | `off` | `on` continues even if the certificate does not match the host |

These options are free-text fields, so type the values exactly as shown.

> ⚠️ Don't set `all` to `off`. SSL Labs rejects it and the node fails with `SSL Labs API error: 441`.

### Which Settings to Use

| Goal | `startNew` | `all` |
|------|------------|-------|
| Get a grade, starting a test if needed | `off` | `done` |
| Force a new test, e.g. after changing the server | `on` for one run, then `off` | `done` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Set the domain in `host` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | SSL Labs answered. **This includes tests that are not finished and tests that failed** |
| `error` | `Error` | The request to SSL Labs was rejected |

> ⚠️ `success: true` only means that SSL Labs answered. Always check `status` before using the result.

### Output Structure

A finished test (`details` shortened):

```json
{
  "success": true,
  "host": "www.ssllabs.com",
  "port": 443,
  "protocol": "http",
  "isPublic": false,
  "status": "READY",
  "startTime": 1798042326294,
  "testTime": 1798042374988,
  "engineVersion": "2.4.3",
  "criteriaVersion": "2009q",
  "endpoints": [
    {
      "ipAddress": "69.67.183.100",
      "statusMessage": "Ready",
      "grade": "A+",
      "gradeTrustIgnored": "A+",
      "hasWarnings": false,
      "isExceptional": true,
      "progress": 100,
      "duration": 48343,
      "delegation": 2,
      "details": {}
    }
  ],
  "total_endpoints": 1
}
```

| Field | Description |
|-------|-------------|
| `status` | `DNS`, `IN_PROGRESS`, `READY` or `ERROR` |
| `statusMessage` | Explains the status, for example why a test failed |
| `startTime`, `testTime` | When the test started and finished, in milliseconds |
| `endpoints` | One entry per server. Empty until the test reaches the servers |
| `endpoints[].grade` | Grade of that server. Only present when its test is finished |
| `endpoints[].gradeTrustIgnored` | Grade if certificate trust problems are ignored |
| `endpoints[].progress` | Progress of that server's test, in percent |
| `endpoints[].duration` | How long that server's test took, in milliseconds |
| `endpoints[].details` | Certificates, protocols, cipher suites and more. This part is large |
| `total_endpoints` | Number of servers in `endpoints` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Start a New Test

```json
{
  "host": "www.ssllabs.com",
  "startNew": "on"
}
```

**Output:**

```json
{
  "success": true,
  "host": "www.ssllabs.com",
  "port": 443,
  "protocol": "http",
  "isPublic": false,
  "status": "DNS",
  "statusMessage": "Resolving domain names",
  "startTime": 1798042326294,
  "engineVersion": "2.4.3",
  "criteriaVersion": "2009q",
  "endpoints": [],
  "total_endpoints": 0
}
```

---

### Example: Get the Result

Run this a minute or so later, and again if `status` is not `READY` yet:

```json
{
  "host": "www.ssllabs.com",
  "startNew": "off",
  "all": "done"
}
```

The output is the finished test shown in [Output Structure](#output-structure).

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check a website's SSL grade
```

The example is ready to run: it tests `www.ssllabs.com` with `startNew` set to `off`. Change `host` to test your own domain, then:

1. Start the workflow and fire the **Manual Trigger**.
2. If the **Log** shows `DNS` or `IN_PROGRESS`, wait a minute and fire the trigger again.
3. When it shows `status: "READY"`, read the grade in `endpoints`.

### Common Patterns

- **One-pass check:** SSL Labs (`startNew: off`) → Delay → SSL Labs (`startNew: off`) → If-Else (`status` is `READY`)
- **Grade alert:** Schedule Trigger → SSL Labs → If-Else (grade is below `A`) → send a notification

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### There is no grade in the output

**Cause:** The test is not finished. `status` is `DNS` or `IN_PROGRESS`.

**Solution:** Set `startNew` to `off` and run the node again after a minute.

#### The test never finishes

**Cause:** `startNew` is still `on`, so every run asks for a new test.

**Solution:** Use `on` only for the first run, then `off`.

#### `SSL Labs analysis failed: SSL Labs API error: 441`

**Cause:** An option has a value SSL Labs does not accept, such as `all: off`.

**Solution:** Set `all` to `on` or `done`.

#### `status: "ERROR"` with `Hostname blacklisted`

**Cause:** SSL Labs refuses to test this domain. `example.com` is one of them.

**Solution:** Test another domain.

#### `status: "ERROR"` with `Unable to resolve domain name`

**Cause:** The domain does not exist or has a typing mistake.

**Solution:** Check `host`. The server must be reachable from the internet.

#### Too many requests, or the service is overloaded

**Cause:** SSL Labs limits how many tests you can start and how often you can ask.

**Solution:** Test one domain at a time and wait longer between runs.

### Error Reference

| Message | Output | Solution |
|---------|--------|----------|
| `SSL Labs API error: 441` | `error` | Set `all` to `on` or `done` |
| `Hostname blacklisted` | `success` | Test another domain |
| `Unable to resolve domain name` | `success` | Check `host` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Continue only when `status` is `READY`
- [Delay](/docs/delay) - Wait before asking for the result
- [Shodan IP Lookup](/docs/shodan-lookup) - See open ports and services of a server
- [HTTP Request](/docs/http-request) - Call other APIs
- [SSL Labs API documentation](https://github.com/ssllabs/ssllabs-scan/blob/master/ssllabs-api-docs-v3.md) - Meaning of the options and result fields

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
