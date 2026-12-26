---
node_id: "scientific-pubmed"
title: "PubMed Research"
description: "Search the biomedical articles of PubMed, with their abstract, authors, journal, DOI and MeSH terms."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - pubmed
  - ncbi
  - medicine
  - research
related_nodes:
  - scientific-semantic-scholar
  - scientific-pdf-fetch
  - scientific-relevance-filter
  - scientific-article-deduplicate
  - function
---

<!-- SECTION: header -->
# PubMed Research

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search [PubMed](https://pubmed.ncbi.nlm.nih.gov), the free database of biomedical and life science articles of the US National Library of Medicine.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You type a search with the same words as on the PubMed site. The node returns the articles found, each with its abstract, authors, journal, date, DOI and MeSH terms, in the same shape as the other research nodes of Fusion.

PubMed does not give the number of citations. When **Enrich Missing Fields** is on, the node asks Semantic Scholar for the citations and for the abstracts that PubMed does not have.

The service is free. A key is not needed.

### Key Features

- **PubMed search:** Field tags such as `[Title]` and `[Author]`, dates, `AND`, `OR` and `NOT`
- **Full abstract:** With its parts (Background, Methods, Results…) in `metadata.abstractSections`
- **Medical terms:** The MeSH headings of each article
- **Citations:** Added from Semantic Scholar when **Enrich Missing Fields** is on

### Use Cases

- Follow the new articles on a disease or a drug every week
- Collect the articles of a topic for a review
- Find the articles of an author

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **PubMed Research** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **PubMed Research** node, and type `malaria vaccine` in **Query**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the articles.

### NCBI Key and Email (Optional)

NCBI, which runs PubMed, accepts 3 requests per second without a key, and 10 with a key. It also asks to know who sends the requests, with **Email** and **Tool**.

1. Sign in to [NCBI](https://www.ncbi.nlm.nih.gov/account/), then open **Account settings**.
2. In **API Key Management**, click **Create an API Key**, and copy it.
3. Save it in the Fusion **Secrets**, and use it in **API Key**.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Query | `query` | `string` | ✅ Yes, or from the input | — | The search, written as on the PubMed site: see below |
| Limit | `limit` | `number` | ❌ No | `10` | The number of articles, 100 at most |
| API Key | `apiKey` | `string` | ❌ No | — | Your NCBI API key |
| Email | `email` | `string` | ❌ No | — | Your email, so that NCBI can contact you about your requests |
| Tool | `tool` | `string` | ❌ No | `fusion-scientific-research` | The name of your application, for NCBI |
| Enrich Missing Fields | `enrichMissingFields` | `boolean` | ❌ No | `true` | Add the citations, and the missing abstracts, from Semantic Scholar |
| Semantic Scholar API Key | `semanticScholarApiKey` | `string` | ❌ No | — | A Semantic Scholar key for the enrichment. Without it, the enrichment can be slower |
| RetryAttempts | `retryAttempts` | `number` | ❌ No | `4` | The number of tries when the service is busy (`429`) or has a temporary error, from 1 to 8 |
| RetryBaseDelayMs | `retryBaseDelayMs` | `number` | ❌ No | `3000` | The first wait before trying again, in milliseconds. It doubles at each try |
| RetryMaxDelayMs | `retryMaxDelayMs` | `number` | ❌ No | `30000` | The longest wait between two tries, in milliseconds |

When **Query** is empty, the node reads `query`, `title` or `doi` of the input.

### Write the Search

| You want | Write |
|----------|-------|
| Words anywhere | `malaria vaccine` |
| Words in the title | `malaria vaccine[Title]` |
| An author | `Gao GF[Author]` |
| A year | `2025[dp]` |
| A period | `2024/01/01:2025/06/30[dp]` |
| A MeSH term | `Malaria Vaccines[MeSH Terms]` |
| One article by its PubMed ID | `31978945[uid]` |
| Combine | `malaria vaccine[Title] AND 2025[dp] NOT review[Publication Type]` |

Write `AND`, `OR` and `NOT` in capital letters. Test a search on the [PubMed site](https://pubmed.ncbi.nlm.nih.gov) first: the node uses the same search.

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
| `success` | `object` | The articles found |
| `error` | `Error` | The search is empty, or PubMed did not answer |

### Output Structure

```json
{
  "success": true,
  "provider": "pubmed",
  "total": 1,
  "count": 1,
  "results": [
    {
      "id": "31978945",
      "title": "A Novel Coronavirus from Patients with Pneumonia in China, 2019.",
      "abstract": "In December 2019, a cluster of patients with pneumonia of unknown cause was linked to a seafood wholesale market in Wuhan, China...",
      "authors": ["Na Zhu", "Dingyu Zhang", "Wenling Wang"],
      "year": 2020,
      "publishedDate": "2020 Feb 20",
      "source": "pubmed",
      "venue": "The New England journal of medicine",
      "doi": "10.1056/NEJMoa2001017",
      "url": "https://doi.org/10.1056/NEJMoa2001017",
      "citationCount": 25000,
      "keywords": [],
      "metadata": {
        "pmid": "31978945",
        "pmcid": "PMC7092803",
        "articleIds": { "pubmed": "31978945", "pmc": "PMC7092803", "doi": "10.1056/NEJMoa2001017" },
        "abstractSections": [{ "label": null, "text": "In December 2019, a cluster of patients..." }],
        "meshHeadings": ["Betacoronavirus", "Coronavirus Infections", "Pneumonia, Viral"],
        "authorDetails": [{ "name": "Na Zhu", "initials": "N", "orcid": null, "affiliations": ["NHC Key Laboratory of Biosafety..."] }],
        "grants": []
      }
    }
  ],
  "enrichment": { "provider": "semantic-scholar", "enrichedCount": 1 }
}
```

| Field | Description |
|-------|-------------|
| `total` | The number of articles that match the search on PubMed |
| `count` | The number of articles in `results` |
| `id` | The PubMed ID (PMID) of the article |
| `publishedDate` | The date as PubMed writes it: `2020 Feb 20`, `2026 Jan` |
| `keywords` | The keywords given by the authors |
| `citationCount` | From Semantic Scholar, when **Enrich Missing Fields** is on. Otherwise `null` |
| `metadata.abstractSections` | The parts of the abstract, with their title in `label` |
| `metadata.meshHeadings` | The MeSH terms of the article |
| `enrichment.enrichedCount` | The number of articles completed by Semantic Scholar |
| `enrichment.warning` | Present when Semantic Scholar could not complete the articles. The articles of PubMed are still returned |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: The Articles of 2025 with Words in the Title

| Field | Value |
|-------|-------|
| Query | `malaria vaccine[Title] AND 2025[dp]` |
| Limit | `20` |

---

### Example: One Article by its PubMed ID

| Field | Value |
|-------|-------|
| Query | `31978945[uid]` |
| Enrich Missing Fields | Off, to get the answer faster |

---

### Example: Only the Articles with a Free Full Text

| Field | Value |
|-------|-------|
| Query | `crispr therapy AND free full text[sb]` |

The PubMed Central ID of each article is in `metadata.pmcid`. Its page is `https://pmc.ncbi.nlm.nih.gov/articles/` followed by this ID.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search PubMed
```

Start the workflow and click the **Manual Trigger**. The node finds 5 articles of 2025 with "malaria vaccine" in the title. The **Function** node keeps the PubMed ID, the title, the journal, the date and the DOI of each article, and the **Log** node shows them. No key is needed.

### Common Patterns

- **Weekly watch:** Schedule Trigger → PubMed Research (`… AND "last 7 days"[dp]`) → Slack
- **Review:** PubMed Research → Relevance Filter → Google Sheets Values
- **Several sources:** PubMed Research + Semantic Scholar Research → Article Deduplicate

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node finds fewer articles than the PubMed site

**Cause:** **Limit** keeps only the first articles. `total` is the number found on PubMed.

**Solution:** Raise **Limit**, up to 100, or make the search more precise.

#### The run is slow

**Cause:** **Enrich Missing Fields** asks Semantic Scholar about each article, and Semantic Scholar can be busy.

**Solution:** Add a **Semantic Scholar API Key**, or turn off **Enrich Missing Fields** when you do not need the citations.

#### `citationCount` is `null`

**Cause:** **Enrich Missing Fields** is off, or Semantic Scholar does not know the article.

**Solution:** Turn on **Enrich Missing Fields**, and look at `enrichment.warning`.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Search query is required.` | **Query** and the input are empty | Fill in **Query** |
| `429` and `after` … `attempts` | Too many requests to NCBI | Add an **API Key**, or run the workflow less often |
| `500`, `502`, `503` | NCBI has a temporary problem | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Semantic Scholar Research](/docs/scientific-semantic-scholar) - Search papers in all fields
- [Scientific PDF Fetch](/docs/scientific-pdf-fetch) - Download the free PDF of an article
- [Relevance Filter](/docs/scientific-relevance-filter) - Keep only the articles on your topic
- [Article Deduplicate](/docs/scientific-article-deduplicate) - Remove the articles found twice

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
