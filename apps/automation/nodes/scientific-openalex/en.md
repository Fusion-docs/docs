---
node_id: "scientific-openalex"
title: "OpenAlex Research"
description: "Search scholarly works on OpenAlex, or get one work by DOI, and return normalized article records."
category: "research"
subcategory: "academic-search"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - openalex
  - scholarly
  - articles
  - research
related_nodes:
  - scientific-lens
  - scientific-web-of-science
  - crossref-search
---

<!-- SECTION: header -->
# OpenAlex Research

> **Category:** Research | **Type:** Action Node

Search scholarly works with the free [OpenAlex](https://openalex.org) API, or get one work from its DOI.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **OpenAlex Research** node calls `https://api.openalex.org/works` and returns the works in the same record shape as the other research nodes (title, abstract, authors, year, DOI, venue, citations, keywords…). When a work has no abstract or no citation count, the node can fill them from Semantic Scholar.

### Key Features

- **Two operations:** `search` (by words) and `getByDoi`
- **Year filter:** `fromYear` / `toYear` on the publication date
- **Abstracts:** rebuilt from the OpenAlex inverted index
- **Enrichment:** missing abstracts and citation counts filled from Semantic Scholar (on by default)
- **Rich metadata:** open access, topics, locations, references, FWCI… in `metadata`
- **Retries:** waits and retries on `429` and temporary errors

### Use Cases

- Find recent articles on a topic, sorted by relevance
- Get the full record of an article from its DOI
- Feed a literature review workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ✅ Yes | `search` | `search` or `getByDoi` |
| `query` | `string` | For `search`* | — | Words to search for. *If empty, `query` or `title` of the input is used. |
| `doi` | `string` | For `getByDoi`* | — | DOI, e.g. `10.1038/nature12373` (a `https://doi.org/` prefix is removed). *If empty, `doi` or `id` of the input is used. |
| `limit` | `number` | ❌ No | `10` | Maximum number of results (1 to 50) |
| `fromYear` | `number` | ❌ No | — | Only works published from 1 January of this year (`search`) |
| `toYear` | `number` | ❌ No | — | Only works published until 31 December of this year (`search`) |
| `mailto` | `string` | ❌ No | — | Your email, sent to OpenAlex for its faster "polite pool" |
| `apiKey` | `string` | ❌ No | — | OpenAlex API key, for higher limits |
| `enrichMissingFields` | `boolean` | ❌ No | `true` | Fill missing abstracts and citation counts from Semantic Scholar |
| `semanticScholarApiKey` | `string` | ❌ No | — | Semantic Scholar API key, for higher limits on the enrichment |
| `retryAttempts` | `number` | ❌ No | `4` | Total attempts for `429` and temporary errors (1 to 8) |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First wait before a retry, in ms |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest wait between retries, in ms |

### What the Node Sends

`GET https://api.openalex.org/works` with `per-page` = `limit` and `sort=relevance_score:desc`, plus:

- `search`: `search=<query>` and, if set, `filter=from_publication_date:…,to_publication_date:…`
- `getByDoi`: `filter=doi:<doi>`

`mailto` and `api_key` are added when set. No key is needed for normal use.

> **Note on `getByDoi`:** the node also sends `sort=relevance_score:desc` without a `search`. OpenAlex only accepts this sort with a search, so `getByDoi` can fail with a `400` error. If it does, use `search` with the DOI as query, or the [Crossref Search](/docs/crossref-search) node.

### Semantic Scholar Enrichment

For works that miss an abstract or a citation count, the node sends one batch request to the Semantic Scholar API. If that request fails (e.g. rate limit), the results are still returned without enrichment, and `enrichment.warning` explains why. Set `enrichMissingFields` to `false` to skip it.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. If `query` (or `doi`) is empty, the node reads it from the input (`query`, `title`, `doi` or `id`, or the input itself if it is text). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `provider`, `total`, `count`, `results` (normalized records) and `enrichment` |
| `error` | `object` | Emitted when the query or DOI is missing, or the OpenAlex call fails |

### Output Example

```json
{
  "success": true,
  "provider": "openalex",
  "total": 18342,
  "count": 1,
  "results": [
    {
      "id": "https://openalex.org/W4200000000",
      "title": "Large language models in medicine",
      "abstract": "…",
      "authors": ["A. Martin", "L. Chen"],
      "year": 2023,
      "publishedDate": "2023-07-17",
      "source": "openalex",
      "venue": "Nature Medicine",
      "doi": "https://doi.org/10.1038/s41591-023-00000-0",
      "url": "https://www.nature.com/articles/s41591-023-00000-0",
      "citationCount": 812,
      "keywords": ["Large language model", "Medicine"],
      "metadata": {
        "type": "article",
        "language": "en",
        "openAccess": { "is_oa": true },
        "fieldWeightedCitationImpact": 95.2
      }
    }
  ],
  "enrichment": {
    "provider": "semantic-scholar",
    "enrichedCount": 0
  }
}
```

`metadata` also holds `ids`, `topics`, `primaryLocation`, `bestOpenAccessLocation`, `locations`, `referencedWorks`, `relatedWorks`, `countsByYear`, `authorDetails` and more (shortened above).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Recent Articles on a Topic

```json
{
  "operation": "search",
  "query": "large language models in medicine",
  "fromYear": 2023,
  "limit": 10,
  "mailto": "you@example.com"
}
```

### Example 2: One Work by DOI

```json
{
  "operation": "getByDoi",
  "doi": "https://doi.org/10.1038/nature12373"
}
```

See the note on `getByDoi` in Configuration.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search OpenAlex works
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **OpenAlex Research** searches 10 works on `large language models in medicine` published since 2023.
3. **Log** shows the records.

No key is needed: run the workflow as is.

### Common Patterns

- **OpenAlex + Lens → Article Deduplicate**: merge results from several sources
- **Schedule → OpenAlex → Email**: send new articles on a topic every week

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Search query is required.`

**Cause:** `operation` is `search` and `query` and the input are empty.

**Solution:** Fill `query`, or send `{ "query": "…" }` from the previous node.

#### `DOI is required for getByDoi.`

**Cause:** `operation` is `getByDoi` and `doi` and the input are empty.

**Solution:** Fill `doi`.

#### `400 Bad Request` with `getByDoi`

**Cause:** OpenAlex refuses `sort=relevance_score:desc` without a search (see the note in Configuration).

**Solution:** Use `search` with the DOI, or the Crossref Search node.

#### `429 Too Many Requests (after 4 attempts)`

**Cause:** The OpenAlex rate limit is reached.

**Solution:** Set `mailto` or `apiKey`, run less often, or raise `retryAttempts`.

#### `enrichment.warning` is set

**Cause:** The Semantic Scholar request failed, often because of its rate limit.

**Solution:** Add a `semanticScholarApiKey`, or set `enrichMissingFields` to `false`. The OpenAlex results are still returned.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lens Scholarly / Patent](/docs/scientific-lens) - Search scholarly works and patents on Lens.org
- [Web of Science Search](/docs/scientific-web-of-science) - Search Web of Science
- [Crossref Search](/docs/crossref-search) - Search Crossref metadata

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
