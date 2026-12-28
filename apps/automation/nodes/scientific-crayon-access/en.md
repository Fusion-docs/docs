---
node_id: "scientific-crayon-access"
title: "Crayon Access"
description: "Read competitive insights from the Crayon API with your own account."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - crayon
  - competitive-intelligence
  - insights
  - monitoring
  - api
related_nodes:
  - scientific-google-patents-access
  - split-out
---

<!-- SECTION: header -->
# Crayon Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Read competitive insights from the Crayon API with your own account.

> ⚠️ **This node was not tested.** Crayon needs a commercial account with API access, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Crayon Access** node reads the data of your Crayon account, such as competitive insights and competitor records, with an HTTP request.

### Use Cases

- Follow what competitors announce
- Send new insights to your team

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

An administrator of your Crayon account creates the key. A read-only key is enough. See [getting started](https://developers.crayon.co/guides/getting-started): the key is sent in the `X-API-KEY` header.

### Request

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiBaseUrl` | `string` | ✅ Yes | — | Address of the Crayon API |
| `endpointPath` | `string` | ❌ No | — | Path of the request |
| `method` | `enum` | ❌ No | `GET` | `GET` or `POST` |
| `query` | `string` | ❌ No | — | Words to search for |
| `limit` | `number` | ❌ No | `10` | Number of results asked for |
| `queryParamName` | `string` | ❌ No | `q` | Name of the search parameter |
| `limitParamName` | `string` | ❌ No | `limit` | Name of the limit parameter |
| `additionalParamsJson` | `string` | ❌ No | — | Other parameters, as JSON |
| `bodyJson` | `string` | ❌ No | — | Body of a `POST`, as JSON |
| `resultsPath` | `string` | ❌ No | — | Place of the results in the answer |

### Authentication

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `authType` | `enum` | ❌ No | `bearer` | How to send the credential, see below |
| `accessToken` | `string` | ❌ No | — | Access token |
| `apiKey` | `string` | ❌ No | — | API key |
| `authHeaderName` | `string` | ❌ No | `Authorization` | Name of the header |
| `authQueryName` | `string` | ❌ No | `api_key` | Name of the address parameter |

| authType | What it does |
|---|---|
| `none` | Sends no credential |
| `bearer` | Sends a bearer token |
| `apiKeyHeader` | Sends the key in a header |
| `apiKeyQuery` | Sends the key in the address |
| `customHeader` | Sends it in a header with your own name |

> ⚠️ Keep your credentials private, and send them only to addresses given by your provider.

### Retries

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `retryAttempts` | `number` | ❌ No | `4` | Number of attempts |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First waiting time between attempts, in milliseconds |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest waiting time, in milliseconds |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer of the API |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it. The [API schema](https://developers.crayon.co/openapi.json) describes a list of `insights`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search Insights

```json
{
  "apiBaseUrl": "https://app.crayon.co/papi/v1",
  "endpointPath": "/insights/",
  "method": "GET",
  "authType": "apiKeyHeader",
  "authHeaderName": "X-API-KEY",
  "query": "pricing",
  "queryParamName": "query",
  "limit": 10,
  "limitParamName": "limit"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Crayon insights
```

1. Open the node and put your key in `apiKey`.
2. Save, start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is refused

**Cause:** The key or token is wrong, or your account has no API access.

**Solution:** Check the credential and ask your provider about your access.

#### Error `429`

**Cause:** Crayon [limits the number of requests](https://developers.crayon.co/guides/rate-limits).

**Solution:** Wait for the time given in `Retry-After`.

#### The results are empty or not where you expect

**Cause:** `resultsPath` or a parameter name does not match the API.

**Solution:** Leave `resultsPath` empty, read the full answer in the **Log** node, then set it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Patents Access](/docs/scientific-google-patents-access) - Search patents
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
