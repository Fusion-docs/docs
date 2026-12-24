---
node_id: "pub-med-search-ids"
title: "PubMed Search IDs"
description: "Search PubMed and get the IDs (PMIDs) of the matching articles."
category: "Healthcare & Life Sciences"
subcategory: "PubMed"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - pubmed
  - ncbi
  - medical
  - research
  - search
related_nodes:
  - pub-med-get-summaries
  - pub-med-search
  - ncbi-toolkit
---

<!-- SECTION: header -->
# PubMed Search IDs

> **Category:** Healthcare & Life Sciences | **Subcategory:** PubMed | **Type:** Action Node

Search [PubMed](https://pubmed.ncbi.nlm.nih.gov/) and get the IDs (PMIDs) of the matching articles.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node is the first step of a PubMed search. It returns only the article IDs. Connect it to **PubMed Get Summaries** to get the titles, authors and abstracts. An API key is optional.

### Use Cases

- Follow new publications on a topic
- Count the articles about a subject
- Prepare a list of articles for an AI node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `searchTerm` | `string` | Yes, unless the input is a string | — | Words to search for, e.g. `asthma children` |
| `maxResults` | `number` | No | `200` | Maximum number of IDs to return |
| `retstart` | `number` | No | `0` | Index of the first result, to read the next page |
| `year` | `number` | No | — | Only this publication year |
| `author` | `string` | No | — | Author name, e.g. `Smith J` |
| `journal` | `string` | No | — | Journal name, e.g. `Nature` |
| `articleType` | `string` | No | — | Kind of article, e.g. `Review` |
| `language` | `string` | No | — | Language, e.g. `english` |
| `apiKey` | `string` | No | — | NCBI API key, for higher request limits |
| `useDateRange` | `boolean` | No | `false` | Show the date fields below |
| `dateType` | `enum` | No | — | `pdat` (publication), `edat` (entry), `crdt` (creation) or `mhda` (MeSH date) |
| `minDate`, `maxDate` | `string` | No | — | First and last date, e.g. `2020/01/01` |

`year`, `author`, `journal`, `articleType` and `language` narrow the search, so use them together with `searchTerm`.

> The date range fields currently have no effect on the results. To filter by date, use `year`, or write the dates in `searchTerm`. See *Filter by Date* below.

When `searchTerm` is empty and the incoming data is a string, the node searches for that string.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` | Words to search for, used when `searchTerm` is empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The IDs that were found |
| `error` | `Error` | The request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `count` | `number` | Number of matching articles in PubMed |
| `ids` | `array` | IDs returned, up to `maxResults` |

```json
{
  "count": 12661,
  "ids": ["43226733", "43226132", "43226098"]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Simple Search

```json
{
  "searchTerm": "malaria vaccine",
  "maxResults": 10
}
```

### Recent Reviews in English

```json
{
  "searchTerm": "asthma",
  "year": 2024,
  "articleType": "Review",
  "language": "english",
  "maxResults": 20
}
```

### Filter by Date

```json
{
  "searchTerm": "asthma AND 2020/01/01:2020/01/31[pdat]",
  "maxResults": 20
}
```

### Read the Next Page

```json
{
  "searchTerm": "malaria vaccine",
  "maxResults": 10,
  "retstart": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search articles with PubMed Search IDs
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The results have nothing to do with the topic

`searchTerm` is empty and the incoming data is not a string. The node does not show an error in this case. Fill in `searchTerm`.

#### `ids` is empty

No article matches. Check the spelling, or remove a filter such as `author` or `journal`.

#### The date range is ignored

Use `year` or write the dates in `searchTerm`, as shown in *Filter by Date*.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [PubMed Search](/docs/pub-med-search) - Search PubMed with another node
- [NCBI Toolkit](/docs/ncbi-toolkit) - Use other NCBI services
- [PubMed help](https://pubmed.ncbi.nlm.nih.gov/help/) - Learn the search syntax

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
