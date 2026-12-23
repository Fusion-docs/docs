---
node_id: "http-bin"
title: "HttpBin"
description: "Call the httpbin.org testing service with a GET request and get back what it saw: query parameters, headers, origin IP, user agent, a UUID or a delayed answer."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - httpbin
  - testing
  - http
  - debugging
  - echo
related_nodes:
  - http-request
  - http-stat
  - json-placeholder
---

<!-- SECTION: overview -->
# HttpBin

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send a **GET** request to **httpbin.org**, a free HTTP testing service that answers with a JSON description of the request it received. No account or API key is needed.

### Use Cases

- **Workflow testing:** Get a predictable JSON answer to try a workflow before plugging a real API.
- **Expression checks:** Send values built with expressions as query parameters and see exactly what was sent.
- **Network checks:** See the public IP the Fusion engine uses (`ip`), e.g. to add it to an allow list.
- **Timeout tests:** Make a request that answers after a few seconds (`delay/3`).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No authentication is needed.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `endpoint` | `string` | No | httpbin path, without the leading `/`. Default: `get`. See the list below. |
| `queryParams` | `string` | No | Query parameters, as a query string (`a=1&b=2`) or as a JSON object (`{"a": 1, "b": "two"}`). |

The request is `GET https://httpbin.org/<endpoint>?<queryParams>`.

### Endpoints

Use one of these endpoints; they answer a GET request with JSON:

| `endpoint` | Returns |
|------------|---------|
| `get` | The query parameters (`args`), the headers and the origin IP of the request. |
| `anything` | Everything about the request: method, `args`, headers, origin, URL. `anything/<any path>` works too. |
| `ip` | The public IP address of the Fusion engine (`origin`). |
| `headers` | The headers httpbin received. |
| `user-agent` | The `User-Agent` of the request. |
| `uuid` | A random UUID v4. |
| `json` | A fixed sample JSON document. |
| `cookies` | The cookies sent (an empty object from the node). |
| `gzip` / `deflate` | The request description, sent compressed (decompressed for you). |
| `delay/<n>` | The `get` answer after `n` seconds (up to 10), e.g. `delay/3`. |
| `response-headers` | A JSON object of the query parameters, also sent back as response headers, e.g. with `queryParams` `X-Test=1`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values in `queryParams` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `endpoint`, `url` (the full URL called), `data` (the httpbin answer) and a `note`. |
| `error` | `Error` | `HttpBin lookup failed: HttpBin API error: <status>` when httpbin answers with an error (e.g. a path that does not exist). |

### Output Examples

#### `get` with `queryParams` `name=fusion&count=3`

```json
{
  "success": true,
  "endpoint": "get",
  "url": "https://httpbin.org/get?name=fusion&count=3",
  "data": {
    "args": {
      "count": "3",
      "name": "fusion"
    },
    "headers": {
      "Accept": "*/*",
      "Content-Type": "application/json",
      "Host": "httpbin.org",
      "User-Agent": "node",
      "X-Amzn-Trace-Id": "Root=1-6769a1b2-3c4d5e6f7a8b9c0d1e2f3a4b"
    },
    "origin": "203.0.113.24",
    "url": "https://httpbin.org/get?name=fusion&count=3"
  },
  "note": "Common endpoints: get, post, put, delete, headers, ip, user-agent, etc."
}
```

#### `ip`

```json
{
  "success": true,
  "endpoint": "ip",
  "url": "https://httpbin.org/ip",
  "data": {
    "origin": "203.0.113.24"
  },
  "note": "Common endpoints: get, post, put, delete, headers, ip, user-agent, etc."
}
```

#### `uuid`

```json
{
  "success": true,
  "endpoint": "uuid",
  "url": "https://httpbin.org/uuid",
  "data": {
    "uuid": "3f1c9a6e-8b2d-4e7f-9a10-2b3c4d5e6f70"
  },
  "note": "Common endpoints: get, post, put, delete, headers, ip, user-agent, etc."
}
```

> The `note` field is a fixed text added by the node. Use `data` for the answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Call httpbin
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HttpBin Node:** Calls httpbin.org.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Echo query parameters

```json
{
  "endpoint": "get",
  "queryParams": "name=fusion&count=3"
}
```

#### Echo values from the previous node (JSON form)

```json
{
  "endpoint": "anything",
  "queryParams": "{\"orderId\": \"{{ input.orderId }}\", \"status\": \"{{ input.status }}\"}"
}
```

#### Find the engine's public IP

```json
{
  "endpoint": "ip"
}
```

#### Wait 5 seconds before answering

```json
{
  "endpoint": "delay/5"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- httpbin.org is a **public** service: everything you send (query parameters) is sent to a third party. Never put tokens, passwords or personal data in `queryParams`.
- Use it for tests only, not in production workflows.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HttpBin lookup failed: HttpBin API error: 404`
- **Cause:** The `endpoint` does not exist, or starts with `/`.
- **Solution:** Use a name from the **Endpoints** table, without the leading `/`.

#### `HttpBin lookup failed: HttpBin API error: 502` / `503`
- **Cause:** httpbin.org is overloaded or down (it happens on the public instance).
- **Solution:** Retry a bit later.

#### `delay/<n>` takes only 10 seconds
- **Cause:** httpbin limits the delay to 10 seconds.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: GET endpoints, query parameters, output |

<!-- /SECTION: changelog -->
