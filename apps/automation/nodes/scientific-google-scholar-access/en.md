---
node_id: "scientific-google-scholar-access"
title: "Google Scholar Access"
description: "Search Google Scholar results through an authorized Google Scholar-compatible API that you provide."
category: "research"
subcategory: "academic-search"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-scholar
  - scholarly
  - api
  - research
related_nodes:
  - scientific-lens
  - google-scholar
  - scientific-web-of-science
---

<!-- SECTION: header -->
# Google Scholar Access

> **Category:** Research | **Type:** Action Node

Search Google Scholar results through a **Google Scholar-compatible API** that you have access to, such as a third-party search API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Google Scholar has **no official public API**, and this node does **not** scrape Google Scholar. You give it the address and the key of an API you are allowed to use, for example a paid search API that offers a Google Scholar engine.

The node sends the search words and a limit to the API, reads the result list, and returns each result in a common shape (`id`, `title`, `abstract`, `authors`, `year`, `url`…) with the full response next to it.

### Key Features

- **Any authorized endpoint:** base address, path and method (`GET` or `POST`) are yours to set
- **Five auth modes:** Bearer token, key in a header, key in the URL, custom header, or none
- **Adaptable request:** names of the search and limit parameters, extra parameters, custom JSON body
- **Common result shape:** `resultsPath` points to the list in the response
- **Retries:** waits and retries on `429` and temporary errors

### Use Cases

- Find articles on a topic through your search API provider
- Feed a literature review with Google Scholar results
- Compare Google Scholar results with Lens or Web of Science

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Search

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | ❌ No* | — | Words to search for. *If empty, `query` or `title` of the input is used. |
| `limit` | `number` | ❌ No | `10` | Maximum number of results (1 to 100) |

### Request

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiBaseUrl` | `string` | ✅ Yes | — | Base address of the API, from your provider account |
| `endpointPath` | `string` | ❌ No | `""` | Path to call, e.g. `/v1/search` |
| `method` | `enum` | ❌ No | `GET` | `GET` or `POST` |
| `queryParamName` | `string` | ❌ No | `q` | Name of the URL parameter for the search words (`GET`) |
| `limitParamName` | `string` | ❌ No | `limit` | Name of the URL parameter for the limit (`GET`) |
| `additionalParamsJson` | `string` | ❌ No | — | JSON object of extra parameters, e.g. `{"lang":"en"}` |
| `bodyJson` | `string` | ❌ No | — | JSON body for `POST`. `{{query}}` and `{{limit}}` are replaced. |
| `resultsPath` | `string` | ❌ No | — | Dot path to the result list in the response, e.g. `data.items` |

**`GET`:** the search words, the limit and the extra parameters go in the URL.
**`POST`:** the body is `bodyJson` if set; otherwise `{ "query", "limit", ...extra parameters }`.

> In `bodyJson`, `{{query}}` is replaced as is: a search with a `"` breaks the JSON. Put the placeholder inside quotes, e.g. `{"q":"{{query}}"}`, and avoid quotes in the search words.

### Authentication

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `authType` | `enum` | `bearer` | `bearer`, `apiKeyHeader`, `apiKeyQuery`, `customHeader` or `none` |
| `accessToken` | `string` | — | Token, for `bearer` (and `customHeader`) |
| `apiKey` | `string` | — | API key, for `apiKeyHeader`, `apiKeyQuery` (and `customHeader`) |
| `authHeaderName` | `string` | `Authorization` | Header name, for `apiKeyHeader` and `customHeader` |
| `authQueryName` | `string` | `api_key` | URL parameter name, for `apiKeyQuery` |

| `authType` | What is sent |
|------------|--------------|
| `bearer` | `Authorization: Bearer <accessToken>` |
| `apiKeyHeader` | `<authHeaderName>: <apiKey>`. Change `authHeaderName` (e.g. `X-API-Key`): by default the key goes in `Authorization`. |
| `apiKeyQuery` | `?<authQueryName>=<apiKey>` in the URL |
| `customHeader` | `<authHeaderName>: <accessToken or apiKey>`, without prefix |
| `none` | Nothing |

### Retries

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `retryAttempts` | `number` | `4` | Total attempts for `408`, `425`, `429`, `500`, `502`, `503`, `504` (1 to 8) |
| `retryBaseDelayMs` | `number` | `3000` | First wait before a retry, in ms (doubled each time) |
| `retryMaxDelayMs` | `number` | `30000` | Longest wait between retries, in ms |

### Access

Use the API of a provider that offers Google Scholar results and that you have a contract with. Copy its base address and your API key from your account with that provider. Store the key in Fusion's **Secrets** vault.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. If `query` is empty, the node reads `input.query` or `input.title` (or the input itself, if it is text). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `provider` (`google-scholar`), `query`, `count`, `results`, `rawResponse` and `note` |
| `error` | `object` | Emitted when a required value is missing, a JSON field is invalid, or the API call fails |

Each item of `results` has `id`, `title`, `abstract`, `authors`, `year`, `publishedDate`, `url`, `source` and `raw` (the original item). Fields the API does not return are empty or `null`.

### Output Example

```json
{
  "success": true,
  "provider": "google-scholar",
  "query": "large language models in medicine",
  "count": 1,
  "results": [
    {
      "id": null,
      "title": "…",
      "abstract": "…",
      "authors": [],
      "year": null,
      "publishedDate": null,
      "url": "https://…",
      "source": null,
      "raw": { "…": "original item" }
    }
  ],
  "rawResponse": { "…": "full API response" },
  "note": "Response shape depends on the final user's provider API and plan. …"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: SerpApi Google Scholar engine

Example with SerpApi, a search API that offers a `google_scholar` engine (key sent as `api_key` in the URL, results in `organic_results`):

```json
{
  "apiBaseUrl": "https://serpapi.com",
  "endpointPath": "/search.json",
  "method": "GET",
  "authType": "apiKeyQuery",
  "apiKey": "{{ secrets.SERPAPI_KEY }}",
  "authQueryName": "api_key",
  "queryParamName": "q",
  "limitParamName": "num",
  "additionalParamsJson": "{\"engine\":\"google_scholar\"}",
  "resultsPath": "organic_results",
  "query": "large language models in medicine",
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
title: Search Google Scholar through an API
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Google Scholar Access** sends `large language models in medicine` to the SerpApi Google Scholar engine.
3. **Log** shows the results.

Set your key, then run the workflow.

### Common Patterns

- **Google Scholar Access → Article Deduplicate**: merge with Lens or Web of Science results
- **Schedule → Google Scholar Access → Email**: send new articles on a topic every week

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Search query is required.`

**Cause:** `query` and the input text are empty.

**Solution:** Fill `query`, or send `{ "query": "…" }` from the previous node.

#### `apiBaseUrl is required. …`

**Cause:** `apiBaseUrl` is empty.

**Solution:** Copy the base address from your provider account.

#### `accessToken is required when authType is bearer.` (or `apiKey is required …`)

**Cause:** The key for the chosen `authType` is empty.

**Solution:** Fill `accessToken` for `bearer`, `apiKey` for `apiKeyHeader` and `apiKeyQuery`.

#### `Invalid additionalParamsJson: …` / `Invalid bodyJson: …`

**Cause:** The text is not a JSON object, or a `"` in the search broke `bodyJson`.

**Solution:** Check the JSON with a validator.

#### `401` / `403`

**Cause:** Wrong key, wrong `authType`, or a plan without API access. With `apiKeyHeader`, the key went in `Authorization` because `authHeaderName` was not changed.

**Solution:** Check the auth settings against the provider's API documentation.

#### `count` is `0` or `1` while the API returned results

**Cause:** `resultsPath` does not point to the list.

**Solution:** Look at `rawResponse`, then set `resultsPath` to the path of the list.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lens Scholarly / Patent](/docs/scientific-lens) - Search scholarly works and patents on Lens.org
- [Google Scholar](/docs/google-scholar) - Google Scholar search
- [Web of Science Search](/docs/scientific-web-of-science) - Search Web of Science

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
