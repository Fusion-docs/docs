---
node_id: "scientific-google-patents-access"
title: "Google Patents Access"
description: "Search Google Patents through an API service of your choice."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - patents
  - google-patents
  - searchapi
  - research
  - search
related_nodes:
  - scientific-lens
  - serp-api
  - split-out
---

<!-- SECTION: header -->
# Google Patents Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search Google Patents through an API service of your choice.

> **Note:** This node does not connect to Google directly. You need an account at a service that offers a Google Patents API. This page uses [SearchApi](https://www.searchapi.io/docs/google-patents), which gives 100 free searches without a bank card.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Patents Access** node sends your search to an API and returns a list of patents. You choose the address of the API, the way to send the key, and the place of the results in the answer.

### Use Cases

- Find the patents about a technology
- Follow the patents of a company
- Collect patents before you start a project

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

1. Create an account on [SearchApi](https://www.searchapi.io/users/sign_up).
2. Copy the API key from your account.
3. Put it in the `apiKey` field of the node, then use the settings of [this example](#examples).

> ⚠️ Keep your key private. Remove it before you export or share the workflow.

### Search

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | `string` | ❌ No | — | Words to search for |
| `limit` | `number` | ❌ No | `10` | Number of results to ask for. The API can return more, see the note below |

> **Note:** The node sends `limit` to the API and does not cut the list itself. SearchApi [accepts 10 to 100](https://www.searchapi.io/docs/google-patents). In our test, a `limit` of 3 still returned 10 patents.

### API

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiBaseUrl` | `string` | ✅ Yes | — | Address of the API, e.g. `https://www.searchapi.io` |
| `endpointPath` | `string` | ❌ No | — | Path of the search, e.g. `/api/v1/search` |
| `method` | `select` | ❌ No | — | `GET` or `POST` |
| `queryParamName` | `string` | ❌ No | `q` | Name of the parameter for the search words |
| `limitParamName` | `string` | ❌ No | `limit` | Name of the parameter for the number of results. Use `num` for SearchApi |
| `additionalParamsJson` | `string` | ❌ No | — | Other parameters, as JSON |
| `bodyJson` | `string` | ❌ No | — | Body of the request, as JSON. You can use `{{query}}` and `{{limit}}` in it |
| `resultsPath` | `string` | ❌ No | — | Place of the list in the answer, e.g. `organic_results`. Always fill it in, see [Troubleshooting](#troubleshooting) |

### Authentication

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `authType` | `select` | ✅ Yes | `bearer` | How to send the key, see below |
| `accessToken` | `string` | ❌ No | — | Token for `bearer` |
| `apiKey` | `string` | ❌ No | — | Key for the other types |
| `authHeaderName` | `string` | ❌ No | `Authorization` | Name of the header that holds the key |
| `authQueryName` | `string` | ❌ No | `api_key` | Name of the address parameter that holds the key |

| `authType` | What it does |
|---|---|
| `none` | Sends no key |
| `bearer` | Sends `accessToken` in a header |
| `apiKeyHeader` | Sends `apiKey` in a header |
| `apiKeyQuery` | Sends `apiKey` in the address. Use this one for SearchApi |
| `customHeader` | Sends the key in a header with the name you choose |

This page was tested with `GET` and `apiKeyQuery` only.

### Retries

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `retryAttempts` | `number` | ❌ No | `4` | Maximum number of attempts |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First waiting time between two attempts, in milliseconds |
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
| `success` | `object` | The patents found |
| `error` | `Error` | The API refused the request |

The `success` output has these fields:

| Field | Description |
|---|---|
| `success` | `true` when the API answered |
| `provider` | Always `google-patents` in our tests |
| `query` | The words you searched for |
| `count` | Number of patents in `results` |
| `results` | List of patents |
| `rawResponse` | Full answer of the API. We saw it when no patent was found |

Each patent has these fields:

| Field | Description |
|---|---|
| `title` | Title of the patent |
| `abstract` | Short extract of the text |
| `raw` | All the details from the API: `publication_number`, `inventor`, `assignee`, `filing_date`, `publication_date`, `pdf` and more |
| `id`, `authors`, `year`, `publishedDate`, `url`, `source` | Empty with SearchApi. Use the fields in `raw` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The key is left out of this example.

### Example: Search Patents with SearchApi

```json
{
  "query": "solar panel",
  "limit": 10,
  "apiBaseUrl": "https://www.searchapi.io",
  "endpointPath": "/api/v1/search",
  "method": "GET",
  "authType": "apiKeyQuery",
  "authQueryName": "api_key",
  "queryParamName": "q",
  "limitParamName": "num",
  "additionalParamsJson": "{\"engine\":\"google_patents\"}",
  "resultsPath": "organic_results"
}
```

**Output** (shortened to one patent):

```json
{
  "success": true,
  "provider": "google-patents",
  "query": "solar panel",
  "count": 10,
  "results": [
    {
      "id": null,
      "title": "Apparatus for two-way tracing and concentrating sunlight of roof installation ...",
      "abstract": "a plurality of second open push rods which have one sides hinge-coupled to ...",
      "authors": [],
      "year": null,
      "publishedDate": null,
      "url": null,
      "source": null,
      "raw": {
        "position": 1,
        "patent_id": "patent/EP2264377A2/en",
        "priority_date": "2009-06-03",
        "filing_date": "2009-12-04",
        "publication_date": "2010-12-22",
        "assignee": "Green Plus Co. Ltd.",
        "publication_number": "EP2264377A2",
        "language": "en",
        "pdf": "https://patentimages.storage.googleapis.com/ab/e8/1b/b4e5e04347805d/EP2264377A2.pdf"
      }
    }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search patents
```

1. Open the **Google Patents Access** node and put your SearchApi key in `apiKey`.
2. Write your words in `query`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the patents.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `count` is 0

**Cause:** No patent matches the search, or `resultsPath` is wrong. The node sends both cases to `success`.

**Solution:** Look at `rawResponse`. If it contains patents, correct `resultsPath`. For SearchApi, it is `organic_results`.

#### There is one result with an empty title

**Cause:** `resultsPath` is empty, so the node takes the wrong part of the answer.

**Solution:** Fill in `resultsPath`.

#### `429 Too Many Requests`

**Cause:** The service refuses the request for now. We received this error from SerpApi, because the phone number of the account was not verified.

**Solution:** Read the message after the error number: it gives the reason. The node tries again by itself, up to `retryAttempts` times.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lens Scholarly / Patent](/docs/scientific-lens) - Search patents and scientific works on Lens.org
- [SerpApi](/docs/serp-api) - Search Google and other search engines
- [Split Out](/docs/split-out) - Handle the patents one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
