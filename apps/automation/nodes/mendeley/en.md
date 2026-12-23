---
node_id: "mendeley"
title: "Mendeley Catalog"
description: "Search the Mendeley Catalog for academic papers, or fetch one paper by its Mendeley ID or DOI."
category: "Healthcare & Life Sciences"
subcategory: "Mendeley"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - mendeley
  - academic
  - research
  - papers
  - publications
  - doi
  - citations
  - catalog
related_nodes:
  - function
  - if
  - http-request
  - log
---

<!-- SECTION: header -->
# Mendeley Catalog

> **Category:** Healthcare & Life Sciences | **Subcategory:** Mendeley | **Type:** Action Node

Search the [Mendeley](https://www.mendeley.com/) Catalog for academic papers, or look one up by its Mendeley ID or DOI. Results come back with authors, abstract, identifiers and reader counts in a tidy format.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node works with two operations:

| Operation | Endpoint |
|-----------|----------|
| `search` | `GET https://api.mendeley.com/search/catalog?query=...&view=stats` |
| `getById` | `GET https://api.mendeley.com/catalog/{id}?view=all` or `GET https://api.mendeley.com/catalog?doi=...&view=all` |

### Authentication

The node signs in with the OAuth 2.0 **client credentials** flow:

```text
POST https://api.mendeley.com/oauth/token
Authorization: Basic base64(clientId:clientSecret)
grant_type=client_credentials&scope=all
```

The access token is kept and reused until a minute before it expires. If a request is answered with `401`, the node fetches a new token and retries **once**.

### Rate Limiting

Requests from the same node are spaced at least **200 ms** apart (at most 5 per second).

### Key Features

- **Search** with a result limit, a minimum year and three sort orders
- **Lookup by ID or DOI** — the node detects which one you gave
- **Clean output:** Author names joined, DOI/PMID/ISBN pulled out, reader counts grouped
- **Input-driven:** The query or ID can come from the previous node

### Use Cases

- Build a literature search step for a research assistant
- Enrich a list of DOIs with titles, abstracts and authors
- Find recent papers on a topic and post them to a channel
- Feed abstracts into an LLM or a RAG index

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | ✅ Yes* | `""` | Client ID of your Mendeley app |
| `clientSecret` | `string` | ✅ Yes* | `""` | Client secret of your Mendeley app |
| `operation` | `enum` | ❌ No | `search` | `search` or `getById` |
| `query` | `string` | For `search` | — | Words to search for |
| `limit` | `number` | ❌ No | `20` | Maximum number of results (`search`) |
| `sort` | `enum` | ❌ No | `relevance` | `relevance`, `most_recent` or `most_cited` (`search`) |
| `minYear` | `number` | ❌ No | — | Earliest publication year (`search`) |
| `documentId` | `string` | For `getById` | — | Mendeley Catalog ID or DOI |

\* Optional in the form, but every request fails without them.

### Sort Orders

| `sort` | Sent to Mendeley |
|--------|------------------|
| `relevance` | nothing (Mendeley's default) |
| `most_recent` | `sort=year&order=desc` |
| `most_cited` | `sort=citation_count&order=desc` |

### Where the Query or ID Comes From

**`search`:** the `query` parameter, otherwise the input.

When the previous node outputs a plain string, it is used as the search text. Otherwise, set `query` to the field that holds the topic, e.g. `{{input.topic}}`.

**`getById`:** the `documentId` parameter, otherwise:

1. the input, if it's a string
2. the input's `id`, `documentId` or `doi` field, if it's an object

### ID or DOI?

A value that **starts with `10.` and contains `/`** is treated as a DOI (e.g. `10.1038/nature14539`) and looked up with `?doi=`. Anything else is used as a Mendeley Catalog ID.

### Credentials

1. Sign in to the [Mendeley Developer Portal](https://dev.mendeley.com/myapps.html) and register an app.
2. Copy its **Client ID** and **Client Secret**.
3. Store them in Fusion's secret system:

```json
{
  "clientId": "{{secrets.mendeleyClientId}}",
  "clientSecret": "{{secrets.mendeleyClientSecret}}"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node, and supplies the query or ID when the parameter is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object \| null` | Search results, or one paper (`null` if a DOI matched nothing) |
| `error` | `Error` | An authentication, validation or API failure |

### `search` Output

```json
{
  "results": [
    {
      "id": "8a3f5c1e-1234-3d6b-9f0a-abcdef123456",
      "title": "Deep learning",
      "type": "journal",
      "source": "Nature",
      "year": 2015,
      "identifiers": { "doi": "10.1038/nature14539", "issn": "00280836" },
      "authors": ["Yann LeCun", "Yoshua Bengio", "Geoffrey Hinton"],
      "abstract": "Deep learning allows computational models...",
      "link": "https://www.mendeley.com/catalogue/...",
      "pdfStatus": "Not Available",
      "stats": { "readers": 15234, "citations": null },
      "metadata": { "doi": "10.1038/nature14539", "isbn": null }
    }
  ],
  "count": 1
}
```

| Field | Description |
|-------|-------------|
| `authors` | `"first last"` for each author |
| `pdfStatus` | `Attached` or `Not Available` |
| `stats.readers` | Number of Mendeley readers |
| `stats.citations` | Citation count, when Mendeley provides one |
| `metadata.doi` / `metadata.isbn` | Shortcuts into `identifiers` |

### `getById` Output

```json
{
  "id": "8a3f5c1e-1234-3d6b-9f0a-abcdef123456",
  "title": "Deep learning",
  "type": "journal",
  "source": "Nature",
  "year": 2015,
  "identifiers": { "doi": "10.1038/nature14539", "pmid": "26017442" },
  "authors": ["Yann LeCun", "Yoshua Bengio", "Geoffrey Hinton"],
  "abstract": "Deep learning allows computational models...",
  "link": "https://www.mendeley.com/catalogue/...",
  "keywords": ["deep learning", "neural networks"],
  "stats": { "readers": 15234 },
  "metadata": { "doi": "10.1038/nature14539", "pmid": "26017442" }
}
```

Fields Mendeley doesn't have for a paper are absent or `undefined`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search Recent Papers

```json
{
  "clientId": "{{secrets.mendeleyClientId}}",
  "clientSecret": "{{secrets.mendeleyClientSecret}}",
  "operation": "search",
  "query": "CRISPR gene editing",
  "limit": 10,
  "sort": "most_recent",
  "minYear": 2023
}
```

---

### Example: Look Up by DOI

```json
{
  "clientId": "{{secrets.mendeleyClientId}}",
  "clientSecret": "{{secrets.mendeleyClientSecret}}",
  "operation": "getById",
  "documentId": "10.1038/nature14539"
}
```

---

### Example: ID from the Previous Node

With `documentId` empty and an input like `{ "doi": "10.1038/nature14539" }`:

```json
{
  "clientId": "{{secrets.mendeleyClientId}}",
  "clientSecret": "{{secrets.mendeleyClientSecret}}",
  "operation": "getById"
}
```

---

### Example: Titles and DOIs Only

Add a **Function** node after a search:

```javascript
input.results.map(p => ({ title: p.title, year: p.year, doi: p.metadata.doi }))
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Search the Mendeley Catalog
```

### Common Patterns

- **Weekly digest:** Schedule → Mendeley (`most_recent`) → Function (format) → Email
- **DOI enrichment:** Spreadsheet of DOIs → Loop → Mendeley (`getById`) → Database
- **Research assistant:** Chat → LLM (extract keywords) → Mendeley → LLM (summarise abstracts)
- **Filtering:** Mendeley → If (`stats.readers` > 100) → Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Mendeley search failed: Mendeley Client ID and Client Secret are required.`

**Cause:** One of the credentials is empty.

**Solution:** Fill in both, and check the secrets resolve.

#### `Mendeley search failed: Mendeley Auth failed: 401 Unauthorized`

**Cause:** Wrong client ID or secret, or the app was deleted.

**Solution:** Copy them again from the Developer Portal.

#### The results have nothing to do with my topic

**Cause:** `query` is empty and the input is not a plain string with the search text.

**Solution:** Set `query`.

#### `Mendeley getById failed: Document ID or DOI is required for getById`

**Cause:** No `documentId`, and the input has no `id`, `documentId` or `doi`.

**Solution:** Set `documentId`, or pass one of those fields.

#### `getById` returns `null`

**Cause:** No paper in the catalog has that DOI.

**Solution:** Check the DOI. Add an **If** node to handle empty results.

#### `Mendeley API Request failed: 404 Not Found`

**Cause:** The Mendeley ID doesn't exist.

**Solution:** Check the ID, or use the DOI instead.

#### `most_cited` returns an error or looks unsorted

**Cause:** `sort=citation_count` may not be accepted by every Mendeley endpoint.

**Solution:** Use `relevance`, then sort by `stats.readers` in a **Function** node.

#### `Mendeley API Request failed: 429 Too Many Requests`

**Cause:** Mendeley's hourly quota was reached.

**Solution:** Spread requests over time.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Client ID and Client Secret are required` | Missing credentials | Fill them in |
| `Mendeley Auth failed: 401` | Wrong credentials | Check the app |
| `Search query is required` | Empty query and no input | Set `query` |
| `Document ID or DOI is required for getById` | No ID | Set `documentId` |
| `API Request failed: 404` | Unknown ID | Check it |
| `API Request failed: 429` | Quota reached | Slow down |
| `Request failed after retry` | Still unauthorised after a fresh token | Check the app's access |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Reshape the results
- [If](/docs/if) - Branch on reader counts or empty results
- [HTTP Request](/docs/http-request) - Call other Mendeley endpoints
- [Mendeley API documentation](https://dev.mendeley.com/) - Full API reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
