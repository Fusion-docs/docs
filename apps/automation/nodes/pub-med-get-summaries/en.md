---
node_id: "pub-med-get-summaries"
title: "PubMed Get Summaries"
description: "Get the title, authors, journal, abstract and DOI of articles from their PubMed IDs."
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
  - articles
related_nodes:
  - pub-med-search-ids
  - ncbi-toolkit
  - loop
---

<!-- SECTION: header -->
# PubMed Get Summaries

> **Category:** Healthcare & Life Sciences | **Subcategory:** PubMed | **Type:** Action Node

Get the details of one or more [PubMed](https://pubmed.ncbi.nlm.nih.gov/) articles, including the abstract, from their IDs (PMIDs).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node is the second step of a PubMed search. **PubMed Search IDs** finds the article IDs, then this node returns the details of each article. An API key is optional.

### Use Cases

- Read the abstracts returned by a PubMed search
- Build a bibliography from a list of PMIDs
- Give abstracts to an AI node to summarise

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | No | — | NCBI API key, for higher request limits |
| `pmids` | `string[]` | No | — | PubMed IDs, e.g. `31452104`. Leave empty to use the incoming data |

When `pmids` is empty, the incoming data can be:

- An array of IDs, such as `["31452104"]`
- The output of **PubMed Search IDs**, connected directly to this node

If there is no ID in either place, the node fails.

> If you use an API key, store it as a secret and never commit it in a workflow file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `array` or `object` | Article IDs, used when `pmids` is empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | One object per article found |
| `error` | `Error` | No ID was given, or the request failed |

### Article Fields

| Field | Type | Description |
|-------|------|-------------|
| `id`, `pmid` | `string` | PubMed ID |
| `title` | `string` | Article title |
| `authors` | `array` | Author names |
| `journal` | `string` | Short journal name |
| `year` | `string` | Publication year |
| `abstract` | `string` | Abstract, or `No abstract available` |
| `doi` | `string` | DOI, which can start with `doi: ` |

```json
[
  {
    "id": "31452104",
    "pmid": "31452104",
    "title": "Molegro Virtual Docker for Docking.",
    "authors": ["Bitencourt-Ferreira G", "de Azevedo WF Jr"],
    "journal": "Methods Mol Biol",
    "year": "2019",
    "abstract": "No abstract available",
    "doi": "doi: 10.1007/978-1-4939-9752-7_10"
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Get One Article

```json
{
  "pmids": ["31452104"]
}
```

### Search, Then Get the Details

1. Add **PubMed Search IDs** and set `searchTerm` to `malaria vaccine`.
2. Connect its `success` output to this node.
3. Leave `pmids` empty.

### Keep Articles with an Abstract

Add a **Function** node after this one:

```javascript
return input.filter(article => article.abstract !== "No abstract available");
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get article details with PubMed Get Summaries
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `PubMed get summaries failed: At least one PubMed ID (PMID) is required`

`pmids` is empty, and the incoming data contains no ID. Add an ID or connect a node that returns IDs.

#### The output is an empty list

The ID is not valid. The node returns `[]` instead of an error, so check that each PMID contains only digits.

#### `abstract` is `No abstract available`

PubMed has no abstract for this article.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NCBI Toolkit](/docs/ncbi-toolkit) - Use other NCBI services
- [Loop](/docs/loop) - Process the articles one by one
- [Function](/docs/function) - Filter or reshape the articles

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
