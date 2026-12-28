---
node_id: "scientific-geoscienceworld-access"
title: "GeoScienceWorld Access"
description: "Send requests to a GeoScienceWorld API with your own access."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - geoscienceworld
  - geoscience
  - literature
  - research
  - api
related_nodes:
  - scientific-google-patents-access
  - split-out
---

<!-- SECTION: header -->
# GeoScienceWorld Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Send requests to a GeoScienceWorld API with your own access.

> ⚠️ **This node was not tested.** We found no public search API for GeoScienceWorld and had no API access. The settings below come from the node form, and no result from Fusion is shown. The address in the example is a placeholder.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **GeoScienceWorld Access** node sends an HTTP request to an API that GeoScienceWorld gave you. You choose the address and the request.

### Use Cases

- Read publication metadata, if your agreement includes an API
- Search earth science literature

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get Access

Ask GeoScienceWorld for programmatic access. A [subscription](https://pubs.geoscienceworld.org/pages/subscribe) to the website does not mean that you have API access.

### Request

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiBaseUrl` | `string` | ✅ Yes | — | Address of the GeoScienceWorld API |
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

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search Records

`https://api.example.com/search` is **not** a GeoScienceWorld address. Replace it with the one you were given.

```json
{
  "apiBaseUrl": "https://api.example.com",
  "endpointPath": "/search",
  "method": "GET",
  "query": "sedimentary basins",
  "limit": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search geoscience literature
```

1. Get the address, path and login method from GeoScienceWorld.
2. Replace `apiBaseUrl` and `endpointPath`.
3. Open the node and enter your credential in `apiKey` or `accessToken`.
4. Save, start the workflow and fire the **Manual Trigger**.
5. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is refused

**Cause:** The key or token is wrong, or your account has no API access.

**Solution:** Check the credential and ask your provider about your access.

#### The example address does not answer

**Cause:** It is a placeholder.

**Solution:** Use the address given by GeoScienceWorld.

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
