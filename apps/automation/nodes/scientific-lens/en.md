---
node_id: "scientific-lens"
title: "Lens Scholarly / Patent"
description: "Search scholarly works or patents on Lens.org and return normalized records."
category: "research"
subcategory: "academic-search"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - lens
  - patents
  - scholarly
  - research
related_nodes:
  - scientific-google-scholar-access
  - scientific-web-of-science
  - google-scholar
---

<!-- SECTION: header -->
# Lens Scholarly / Patent

> **Category:** Research | **Type:** Action Node

Search scholarly works or patents with the [Lens.org](https://www.lens.org) API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Lens Scholarly / Patent** node sends a search to the Lens Scholarly API or the Lens Patent API, then returns the results in the same record shape as the other research nodes (title, abstract, authors, year, DOI, link…).

### Key Features

- **Two collections:** `scholarly` (articles) and `patent`
- **Simple search:** words matched in title, abstract, and authors (scholarly) or claims (patent)
- **Raw query:** send your own Lens query as JSON
- **Retries:** waits and retries on `429` and temporary errors

### Use Cases

- Find articles or patents on a topic
- Watch the new patents of a field
- Feed a literature review workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `collection` | `enum` | ✅ Yes | `scholarly` | `scholarly` or `patent` |
| `query` | `string` | ❌ No* | — | Words to search for. *If empty, `query` or `title` of the input is used. |
| `token` | `string` | ✅ Yes | — | API token from lens.org |
| `limit` | `number` | ❌ No | `10` | Maximum number of results (1 to 100) |
| `rawQueryJson` | `string` | ❌ No | — | Full Lens request, as JSON. Used instead of `query` and `limit`. |
| `retryAttempts` | `number` | ❌ No | `4` | Total attempts for `429` and temporary errors (1 to 8) |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First wait before a retry, in ms |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest wait between retries, in ms |

### What the Node Sends

`POST https://api.lens.org/scholarly/search` (or `/patent/search`), with `Authorization: Bearer <token>`. Without `rawQueryJson`, the body is a `bool` / `should` query of `match` on `title`, `abstract`, and `author.display_name` (scholarly) or `claims` (patent), with `size` = `limit`.

### Token

Request API access on [lens.org](https://www.lens.org) (user menu → **Subscriptions** / **API**). The Scholarly and Patent APIs have separate access. Store the token in Fusion's **Secrets** vault.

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
| `success` | `object` | `provider`, `total`, `count` and `results` (normalized records) |
| `error` | `object` | Emitted when the query is missing or the API call fails |

### Output Example

```json
{
  "success": true,
  "provider": "lens-scholarly",
  "total": 1520,
  "count": 1,
  "results": [
    {
      "id": "020-123-456-789-012",
      "title": "CRISPR gene editing in plants",
      "abstract": "…",
      "authors": ["A. Martin", "L. Chen"],
      "year": 2024,
      "publishedDate": "2024-03-02",
      "source": "lens-scholarly",
      "venue": "Plant Biotechnology Journal",
      "doi": "10.1111/pbi.00000",
      "url": "https://www.lens.org/lens/020-123-456-789-012",
      "citationCount": 12,
      "keywords": ["Gene editing"],
      "metadata": {
        "patentNumber": "020-123-456-789-012",
        "legalStatus": null,
        "externalIds": {}
      }
    }
  ]
}
```

For patents, `authors` holds the inventors and applicants, and `metadata.patentNumber` the publication number, e.g. `EP1234567A1`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Scholarly Search

```json
{
  "collection": "scholarly",
  "query": "CRISPR gene editing",
  "token": "{{ secrets.LENS_TOKEN }}",
  "limit": 5
}
```

### Example 2: Patents with a Raw Query

```json
{
  "collection": "patent",
  "token": "{{ secrets.LENS_TOKEN }}",
  "rawQueryJson": "{\"query\":{\"match\":{\"title\":\"solid-state battery\"}},\"size\":20}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Lens scholarly works
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Lens Scholarly / Patent** searches 5 articles on `CRISPR gene editing`.
3. **Log** shows the records.

Set your Lens token, then run the workflow.

### Common Patterns

- **Lens → Article Deduplicate**: merge with results from other sources
- **Lens (patent) → Email**: send new patents of a field every week

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Search query or rawQueryJson is required.`

**Cause:** `query`, `rawQueryJson` and the input text are all empty.

**Solution:** Fill `query`, or send `{ "query": "…" }` from the previous node.

#### `Invalid rawQueryJson: …`

**Cause:** The text is not valid JSON.

**Solution:** Check it with a JSON validator.

#### `401 Unauthorized` / `403 Forbidden`

**Cause:** Wrong token, or no access to this collection (Scholarly and Patent are separate).

**Solution:** Check your API access on lens.org.

#### `429 Too Many Requests (after 4 attempts)`

**Cause:** The rate limit of your Lens plan is reached.

**Solution:** Run less often, or raise `retryAttempts` and `retryMaxDelayMs`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Scholar Access](/docs/scientific-google-scholar-access) - Search through a Google Scholar-compatible API
- [Web of Science Search](/docs/scientific-web-of-science) - Search Web of Science
- [Google Scholar](/docs/google-scholar) - Google Scholar search

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
