---
node_id: "scientific-seismic-access"
title: "Seismic Access"
description: "Search the content of your Seismic tenant through the Seismic API, with your own access token."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - seismic
  - sales-enablement
  - content
  - api
related_nodes:
  - scientific-patsnap-access
  - scientific-klue-access
  - http-request
  - function
---

<!-- SECTION: header -->
# Seismic Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search the documents, decks and links of [Seismic](https://seismic.com), the sales enablement platform, through the official Seismic API and the access of **your own Seismic account**.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node does not give access to Seismic: it calls the API of your Seismic tenant with your token, and sees only the content that your Seismic user can see.

It sends your search words to the API, finds the list of results in the answer, and returns each result in a common shape (`id`, `title`, `abstract`, `url`…) with the original item next to it. The address, the method, the body and the authentication can all be changed, so the node can also call other Seismic search endpoints.

### Key Features

- **Content search:** The words go to the search of Seismic, in the body or in the URL
- **Adaptable request:** Address, path, method (`GET` or `POST`), JSON body with `{{query}}` and `{{limit}}`
- **Five auth modes:** Bearer token, key in a header, key in the URL, custom header, or none
- **Common result shape:** **ResultsPath** points to the list in the answer
- **Retries:** The node waits and tries again on `429` and temporary errors

### Use Cases

- Find the latest pricing deck before a meeting, and send its link to the sales team
- Add the Seismic documents of a product to a weekly report
- Check which content matches the words of a customer request

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Seismic Access** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **Seismic Access** node, and fill in the fields of the **Content Search** example below, with your token in **AccessToken**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the content found.

### Get an Access Token

All the Seismic API endpoints need a Bearer token, from the sign-in service `https://auth.seismic.com`.

1. Ask the Seismic administrator of your company for an application in the [Seismic developer portal](https://developer.seismic.com), with its client ID and client secret, and access to the search API.
2. Get a token with one of the sign-in flows of Seismic, such as **client credentials** for a workflow without a user. The steps are in the **Authentication** part of the developer portal.
3. Save the token in the Fusion **Secrets**, and use it in **AccessToken**.

The token expires: create a new one when Seismic answers `401`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Query | `query` | `string` | ✅ Yes, or from the input | — | The words to search for |
| Limit | `limit` | `number` | ❌ No | `10` | The number of results, 100 at most |
| ApiBaseUrl | `apiBaseUrl` | `string` | ✅ Yes | — | The base address of the API: `https://api.seismic.com/search` |
| EndpointPath | `endpointPath` | `string` | ❌ No | — | The path to call: `/v1/content/query` |
| Method | `method` | `string` | ✅ Yes | `GET` | `GET` or `POST`. The Seismic search uses `POST` |
| Auth Type | `authType` | `string` | ✅ Yes | `bearer` | How to send the key: see below. Seismic uses `bearer` |
| AccessToken | `accessToken` | `string` | For `bearer` | — | Your Seismic access token |
| ApiKey | `apiKey` | `string` | For the key modes | — | A key, for `apiKeyHeader`, `apiKeyQuery` or `customHeader` |
| Auth Header Name | `authHeaderName` | `string` | ❌ No | `Authorization` | The header of the key, for `apiKeyHeader` and `customHeader` |
| Auth Query Name | `authQueryName` | `string` | ❌ No | `api_key` | The URL parameter of the key, for `apiKeyQuery` |
| Query Param Name | `queryParamName` | `string` | ❌ No | `q` | With `GET`: the URL parameter of the search words |
| Limit Param Name | `limitParamName` | `string` | ❌ No | `limit` | With `GET`: the URL parameter of the limit |
| AdditionalParamsJson | `additionalParamsJson` | `string` | ❌ No | — | More parameters, as a JSON object: `{"lang":"en"}` |
| BodyJson | `bodyJson` | `string` | ❌ No | — | With `POST`: the JSON body. `{{query}}` and `{{limit}}` are replaced |
| ResultsPath | `resultsPath` | `string` | ❌ No | — | The path of the list in the answer: `documents` |
| RetryAttempts | `retryAttempts` | `number` | ❌ No | `4` | The number of tries on `408`, `425`, `429`, `500`, `502`, `503` and `504`, from 1 to 8 |
| RetryBaseDelayMs | `retryBaseDelayMs` | `number` | ❌ No | `3000` | The first wait before trying again, in milliseconds. It doubles at each try |
| RetryMaxDelayMs | `retryMaxDelayMs` | `number` | ❌ No | `30000` | The longest wait between two tries, in milliseconds |

When **Query** is empty, the node reads `query` or `title` of the input.

**`GET`:** the search words, the limit and the extra parameters go in the URL.
**`POST`:** the body is **BodyJson**. Without it, the body is `{ "query": ..., "limit": ..., ...extra parameters }`.

In **BodyJson**, `{{query}}` is replaced as it is: put it inside quotes, `"{{query}}"`, and avoid the `"` character in the search words.

| Auth Type | What is sent |
|-----------|--------------|
| `bearer` | `Authorization: Bearer <AccessToken>` |
| `apiKeyHeader` | `<Auth Header Name>: <ApiKey>` |
| `apiKeyQuery` | `?<Auth Query Name>=<ApiKey>` in the URL |
| `customHeader` | `<Auth Header Name>: <AccessToken or ApiKey>`, without `Bearer` |
| `none` | Nothing |

### Seismic Content Search

The [Content Search](https://developer.seismic.com) endpoint searches all the content that your user can see.

| Field | Value |
|-------|-------|
| ApiBaseUrl | `https://api.seismic.com/search` |
| EndpointPath | `/v1/content/query` |
| Method | `POST` |
| Auth Type | `bearer` |
| BodyJson | `{"term":"{{query}}","options":{"pageSize":{{limit}}}}` |
| ResultsPath | `documents` |

The body can also have `filter`, `sort`, and in `options` the `returnFields` and `searchFields`: see the Content Search page of the developer portal. A page has 100 results at most.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It can give the search: see above |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The results, and the full answer of the API |
| `error` | `Error` | A field is missing, a JSON field is wrong, or the API refused the request |

### Output Structure

With the Content Search:

```json
{
  "success": true,
  "provider": "seismic",
  "query": "pricing deck",
  "count": 1,
  "results": [
    {
      "id": "1aeff234-7d95-4d28-88bf-df999819e15d",
      "title": "Pricing Deck 2027",
      "abstract": "",
      "authors": [],
      "year": null,
      "publishedDate": null,
      "url": null,
      "source": null,
      "raw": {
        "repository": "library",
        "name": "Pricing Deck 2027",
        "id": "1aeff234-7d95-4d28-88bf-df999819e15d",
        "type": "file",
        "format": "PPTX",
        "applicationUrls": [{ "name": "DocCenter Universal Link", "url": "https://yourcompany.seismic.com/Link/Content/DCNPLvGpV9KE2Iv9" }]
      }
    }
  ],
  "rawResponse": { "totalCount": 5182, "documents": ["..."], "continuationToken": "==" },
  "note": "Response shape depends on the final user's provider API and plan. Use resultsPath/additional parameters to adapt the request. This node does not scrape websites or grant provider access."
}
```

| Field | Description |
|-------|-------------|
| `results` | The items of the list found with **ResultsPath** |
| `title` | The `title` or the `name` of the item |
| `raw` | The original item, with all the fields of Seismic, such as `format` and `applicationUrls` |
| `rawResponse` | The full answer of the API, such as `totalCount` and `continuationToken` |

The link of a Seismic document is in `raw.applicationUrls`, not in `url`. When there are more results, `rawResponse.continuationToken` gives the next page: see the Content Search page of the developer portal.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search the Content

The fields of [Seismic Content Search](#seismic-content-search), with:

| Field | Value |
|-------|-------|
| Query | `pricing deck` |
| Limit | `10` |
| AccessToken | Your token, from the **Secrets** |

---

### Example: Return Only Some Fields

| Field | Value |
|-------|-------|
| BodyJson | `{"term":"{{query}}","options":{"pageSize":{{limit}},"returnFields":["name","format","applicationUrls","modifiedDate"]}}` |

`returnFields` keeps the answer small. The list of the fields is in the Content Search page of the developer portal.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Seismic content
```

Type your Seismic access token, then start the workflow and click the **Manual Trigger**. The node searches "pricing deck" in your Seismic content. The **Function** node keeps the name, the format and the link of each document, and the **Log** node shows them.

### Common Patterns

- **Before a meeting:** Schedule Trigger → Seismic Access → Function → Slack
- **Several sources:** Seismic Access + Klue Access → Function (one list)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `count` is `0` or `1` while Seismic found content

**Cause:** **ResultsPath** does not point to the list.

**Solution:** Look at `rawResponse`, then set **ResultsPath** to the path of the list, such as `documents`.

#### The search breaks with some words

**Cause:** A `"` in the search words breaks the JSON of **BodyJson**.

**Solution:** Remove the quotes from the search words.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Search query is required.` | **Query** and the input are empty | Fill in **Query** |
| `apiBaseUrl is required.` | **ApiBaseUrl** is empty | Type `https://api.seismic.com/search` |
| `accessToken is required when authType is bearer.` | **AccessToken** is empty | Fill in your token |
| `apiKey is required` | A key mode without **ApiKey** | Fill in **ApiKey**, or choose `bearer` |
| `Invalid additionalParamsJson`, `Invalid bodyJson` | The text is not a JSON object | Check the JSON, and the quotes around `{{query}}` |
| `401` | The token is wrong or expired | Create a new token |
| `403` | Your user or application cannot use the search API | Ask your Seismic administrator for the access |
| `400` | Seismic refused the body, for example a page size above 100 | Check the body against the developer portal |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Patsnap Access](/docs/scientific-patsnap-access) - Search patents with your Patsnap key
- [Klue Access](/docs/scientific-klue-access) - Search competitive intelligence with your Klue access
- [HTTP Request](/docs/http-request) - Call the other endpoints of the Seismic API
- [Function](/docs/function) - Keep only the values that you need

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
