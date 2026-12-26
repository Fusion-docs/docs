---
node_id: "scientific-semantic-scholar"
title: "Semantic Scholar Research"
description: "Search scientific papers in Semantic Scholar, or read one paper by its ID or DOI, with the abstract, the authors, the citations and the open PDF link."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - semantic-scholar
  - papers
  - research
  - citations
related_nodes:
  - scientific-pdf-fetch
  - scientific-relevance-filter
  - scientific-article-deduplicate
  - scientific-lens
  - function
---

<!-- SECTION: header -->
# Semantic Scholar Research

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search the papers of [Semantic Scholar](https://www.semanticscholar.org), a free database of scientific papers in all fields, or read one paper by its ID.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node returns each paper in the same shape as the other research nodes of Fusion: `title`, `abstract`, `authors`, `year`, `doi`, `url`, `citationCount` and more. So the results can go to the same next steps, such as [Relevance Filter](/docs/scientific-relevance-filter) or [Scientific PDF Fetch](/docs/scientific-pdf-fetch).

A key is not needed. It only gives your workflows their own limit.

### Key Features

- **Search:** Find papers by words, sorted by relevance, up to 100 per run
- **One paper:** Read a paper by its Semantic Scholar ID, DOI, arXiv ID, PubMed ID and more
- **Rich record:** Abstract, citations, influential citations, fields of study, a one-sentence summary (`tldr`) and the open PDF link
- **Retries:** The node waits and tries again when Semantic Scholar is busy

### Use Cases

- Collect the papers of a topic for a literature review
- Get the number of citations of a list of DOIs
- Find the free PDF of a paper, then download it with Scientific PDF Fetch

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Semantic Scholar Research** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **Semantic Scholar Research** node. Keep the operation `search`, and type `graph neural networks` in **Query**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the papers.

### Get an API Key (Optional)

Without a key, all the users without a key share one limit, so Semantic Scholar can answer `429` when it is busy. A key gives you your own limit, 1 request per second to start.

1. Open the [Semantic Scholar API page](https://www.semanticscholar.org/product/api), and fill in the **Request an API key** form.
2. You receive the key by email. Save it in the Fusion **Secrets**, and use it in **API Key**.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `search` | `search` to find papers, `getById` to read one paper |
| Query | `query` | `string` | For `search` | — | The words to search for |
| Paper ID | `paperId` | `string` | For `getById` | — | The ID of the paper: see below |
| Limit | `limit` | `number` | ❌ No | `10` | With `search`: the number of papers, 100 at most |
| API Key | `apiKey` | `string` | ❌ No | — | Your Semantic Scholar API key |
| RetryAttempts | `retryAttempts` | `number` | ❌ No | `4` | The number of tries when the service is busy (`429`) or has a temporary error, from 1 to 8 |
| RetryBaseDelayMs | `retryBaseDelayMs` | `number` | ❌ No | `3000` | The first wait before trying again, in milliseconds. It doubles at each try |
| RetryMaxDelayMs | `retryMaxDelayMs` | `number` | ❌ No | `30000` | The longest wait between two tries, in milliseconds |

When **Query** is empty, the node reads `query` or `title` of the input. When **Paper ID** is empty, it reads `paperId`, `doi` or `id` of the input.

### Paper IDs

| Kind of ID | Write it like this |
|------------|--------------------|
| Semantic Scholar ID | `649def34f8be52c8b66281af98ae884c09aef38b` |
| DOI | `DOI:10.18653/v1/N18-3011` |
| arXiv | `ARXIV:2106.15928` |
| PubMed | `PMID:19872477` |
| PubMed Central | `PMCID:2323736` |
| Semantic Scholar corpus | `CorpusId:215416146` |
| ACL Anthology | `ACL:W12-3903` |
| A link of semanticscholar.org, arxiv.org, aclweb.org, acm.org or biorxiv.org | `URL:https://arxiv.org/abs/2106.15928` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It can give the query or the ID: see above |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The papers found |
| `error` | `Error` | The query or the ID is empty, the paper does not exist, or Semantic Scholar refused the request |

### Output Structure

```json
{
  "success": true,
  "provider": "semantic-scholar",
  "total": 18234,
  "count": 1,
  "results": [
    {
      "id": "a1d19b72a8a4a9e2db4a913265415be374e8bb9e",
      "title": "Do You Even Need Attention? A Stack of Feed-Forward Layers Does Surprisingly Well on ImageNet",
      "abstract": "The strong performance of vision transformers on image classification...",
      "authors": ["Luke Melas-Kyriazi"],
      "year": 2021,
      "publishedDate": "2021-05-06",
      "source": "semantic-scholar",
      "venue": "arXiv.org",
      "doi": "10.48550/arXiv.2105.02723",
      "url": "https://www.semanticscholar.org/paper/a1d19b72a8a4a9e2db4a913265415be374e8bb9e",
      "citationCount": 126,
      "keywords": ["Computer Science"],
      "metadata": {
        "externalIds": { "ArXiv": "2105.02723", "DOI": "10.48550/arXiv.2105.02723", "CorpusId": 233864618 },
        "journal": { "name": "ArXiv", "volume": "abs/2105.02723" },
        "referenceCount": 16,
        "influentialCitationCount": 7,
        "publicationTypes": ["JournalArticle"],
        "isOpenAccess": false,
        "openAccessPdf": null,
        "openAccessStatus": null,
        "tldr": { "model": "tldr@v2.0.0", "text": "This short report replaces the attention layer in a vision transformer with a feed-forward layer..." },
        "authorDetails": [{ "authorId": "1414052539", "name": "Luke Melas-Kyriazi" }]
      }
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `total` | The number of papers that match. With `getById`, it is `1` |
| `count` | The number of papers in `results` |
| `abstract` | The abstract. Empty when Semantic Scholar does not have it |
| `keywords` | The fields of study of the paper |
| `metadata.openAccessPdf` | The link of a free PDF, or `null` |
| `metadata.tldr.text` | A summary of the paper in one sentence, when there is one |
| `metadata.influentialCitationCount` | The citations where this paper had a strong role |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search Papers

| Field | Value |
|-------|-------|
| Operation | `search` |
| Query | `large language models in medicine` |
| Limit | `20` |

---

### Example: Read a Paper by its DOI

| Field | Value |
|-------|-------|
| Operation | `getById` |
| Paper ID | `DOI:10.18653/v1/N18-3011` |

The paper is `results[0]`.

---

### Example: Read the Paper of the Previous Step

The previous step returns `{ "doi": "10.18653/v1/N18-3011" }`. Leave **Paper ID** empty: the node reads `doi` of the input.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search papers on Semantic Scholar
```

Start the workflow and click the **Manual Trigger**. The node finds 5 papers on large language models in medicine. The **Function** node keeps the title, the year, the citations and the free PDF of each paper, and the **Log** node shows them.

### Common Patterns

- **Literature review:** Semantic Scholar Research → Relevance Filter → Google Sheets Values
- **Free PDFs:** Semantic Scholar Research → Loop → Scientific PDF Fetch
- **Several sources:** Semantic Scholar Research + PubMed Research → Article Deduplicate

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The run takes a long time

**Cause:** Semantic Scholar answered `429` (busy), and the node waits before each new try.

**Solution:** Use an API key, or lower **RetryAttempts** to fail sooner.

#### The abstract is empty

**Cause:** Semantic Scholar does not have the abstract of all the papers, often because of the rights of the publisher.

**Solution:** Look for the paper in [PubMed Research](/docs/scientific-pubmed) or open its `url`.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Search query is required.` | **Query** and the input are empty | Fill in **Query** |
| `paperId, DOI, arXiv ID, PMID, or Corpus ID is required for getById.` | **Paper ID** and the input are empty | Fill in **Paper ID** |
| `404 Not Found` | Semantic Scholar does not know this paper, or the ID is written wrong | Check the ID, with its prefix such as `DOI:` |
| `429` and `after` … `attempts` | Semantic Scholar was busy at each try | Use an API key, or try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Scientific PDF Fetch](/docs/scientific-pdf-fetch) - Download the free PDF of a paper
- [Relevance Filter](/docs/scientific-relevance-filter) - Keep only the papers on your topic
- [Article Deduplicate](/docs/scientific-article-deduplicate) - Remove the papers found twice
- [Lens Scholarly / Patent](/docs/scientific-lens) - Search scholarly works and patents on Lens.org

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
