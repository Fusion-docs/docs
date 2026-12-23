---
node_id: "http-stat"
title: "HttpStat"
description: "Get a chosen HTTP status code (200, 404, 500, 503...) from the httpstat.us testing service, with an optional delay, to test how a workflow handles responses."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - httpstat
  - testing
  - http
  - status-codes
  - debugging
related_nodes:
  - http-bin
  - http-request
  - if-else
---

<!-- SECTION: overview -->
# HttpStat

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Call **httpstat.us**, a free testing service that answers with the **HTTP status code you ask for**, optionally after a delay. The node always succeeds and returns the status, the body and the headers it got, so the workflow can react to them. No account or API key is needed.

### Use Cases

- **Error handling tests:** Get a `500` or `503` on purpose and check that the next nodes (e.g. an **If-Else** on `actual_status`) take the right branch.
- **Retry logic:** Simulate a `429 Too Many Requests` or a `503` before testing a retry loop.
- **Timeout tests:** Make the answer arrive after a few seconds with `sleep`.
- **Demos:** Show how a workflow branches on success and failure without a real API.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No authentication is needed.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `code` | `number` | Yes | HTTP status code to get back, e.g. `200`, `201`, `400`, `401`, `404`, `429`, `500`, `503`. |
| `sleep` | `number` | No | Delay before the answer, in **milliseconds**. Default `0`. The hosted httpstat.us stops at about **230 seconds**. |

The request is `GET https://httpstat.us/<code>?sleep=<sleep>`.

### Supported codes

httpstat.us answers with any 2xx, 4xx or 5xx code, including common non-standard ones such as `419`, `420`, `444`, `499`, `520`–`527` (Cloudflare) and `530`. Any other three-digit code in these ranges also works.

> The node does not treat 4xx or 5xx as errors: they come out on the `success` output with `actual_status`, so you decide what to do with them.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use an upstream value in `code` through an expression. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The status, body and headers returned by httpstat.us (see below), for any status code. |
| `error` | `Error` | `HTTP status code is required (e.g., 200, 404, 500)` when `code` is empty, or `HttpStat request failed: <reason>` when httpstat.us cannot be reached. |

### Result fields

| Field | Description |
|-------|-------------|
| `success` | Always `true` when httpstat.us answered. |
| `requested_code` | The `code` you asked for. |
| `actual_status` | The HTTP status received. |
| `status_text` | The reason phrase, e.g. `Not Found`. |
| `response_body` | The body, as text: `<code> <description>`, e.g. `404 Not Found`. |
| `headers` | The response headers. |

### Output Example

`code`: `503`

```json
{
  "success": true,
  "requested_code": 503,
  "actual_status": 503,
  "status_text": "Service Unavailable",
  "response_body": "503 Service Unavailable",
  "headers": {
    "content-length": "23",
    "content-type": "text/plain",
    "date": "Wed, 23 Dec 2026 15:40:12 GMT",
    "server": "Kestrel"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a test HTTP status
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HttpStat Node:** Asks httpstat.us for the status code.
3. **Log Node:** Displays the status, body and headers.

In a real test, connect the result to an **If-Else** node on `actual_status` (e.g. `>= 500`) to check the error branch of your workflow.

### Example Configurations

#### Simulate a server error

```json
{
  "code": 500
}
```

#### Simulate rate limiting

```json
{
  "code": 429
}
```

#### Slow answer (5 seconds)

```json
{
  "code": 200,
  "sleep": 5000
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- httpstat.us is a public test service: use it for tests only, not in production workflows.
- The node sends no data except the status code and the delay.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HTTP status code is required (e.g., 200, 404, 500)`
- **Cause:** `code` is empty or not a number.
- **Solution:** Set a number, e.g. `404`.

#### `HttpStat request failed: fetch failed`
- **Cause:** httpstat.us is down or unreachable from the engine (the public instance is sometimes unstable).
- **Solution:** Retry a bit later.

#### The answer never comes with a long `sleep`
- **Cause:** The hosted httpstat.us stops requests after about 230 seconds, and the workflow may time out before.
- **Solution:** Keep `sleep` well under 230000 ms.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: status codes, delay, result fields |

<!-- /SECTION: changelog -->
