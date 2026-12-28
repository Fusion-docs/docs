---
node_id: "scientific-contify-access"
title: "Contify Access"
description: "Read business news from the Contify API with your own account."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - contify
  - news
  - market-intelligence
  - monitoring
  - api
related_nodes:
  - scientific-google-patents-access
  - split-out
---

<!-- SECTION: header -->
# Contify Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Read business news from the Contify API with your own account.

> ⚠️ **This node was not tested.** The Contify News API needs a subscription, which we did not have. The settings below come from the node form, and no result from Fusion is shown. A [public profile of the API](https://apis.io/security/contify/contify-authentication/) says it needs two headers, `APPID` and `APPSECRET`, but the node can send only one credential.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Contify Access** node sends an HTTP request to the Contify API to read business news. You choose the address and the request.

### Use Cases

- Follow news about companies and industries
- Feed a report or an alert with news

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get Access

Subscribe to the [Contify News API](https://www.contify.com/news-api/) and use the reference of your account.

### Request

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiBaseUrl` | `string` | ✅ Yes | — | Address of the Contify API |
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

### Example: Read News Updates

The address and path below come from a public source and are **not verified**. Use the ones of your account.

```json
{
  "apiBaseUrl": "https://api.contify.com",
  "endpointPath": "/v4.1/updates",
  "method": "GET",
  "authType": "apiKeyHeader"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read Contify news updates
```

1. Check the address, path and headers in the reference of your account.
2. Open the node and enter your credential in `apiKey` or `accessToken`.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is refused

**Cause:** The key or token is wrong, or your account has no API access.

**Solution:** Check the credential and ask your provider about your access.

#### Both headers are required

**Cause:** The API may need `APPID` and `APPSECRET` together.

**Solution:** The node sends only one credential. Ask its developers for more headers.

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
