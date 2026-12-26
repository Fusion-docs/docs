---
node_id: "scientific-web-of-science"
title: "Web of Science"
description: "Search the documents of Web of Science with the Clarivate Starter API, and get their journal, year, DOI and times cited, with the abstracts added from Semantic Scholar."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - web-of-science
  - clarivate
  - citations
  - research
related_nodes:
  - scientific-semantic-scholar
  - scientific-pubmed
  - scientific-relevance-filter
  - scientific-article-deduplicate
  - function
---

<!-- SECTION: header -->
# Web of Science

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search [Web of Science](https://clarivate.com/academia-government/scientific-and-academic-research/research-discovery-and-referencing/web-of-science/), the citation database of Clarivate, with the **Web of Science Starter API** and your own Clarivate API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You write a search with the field tags of Web of Science, such as `TS=crispr`. The node returns the documents found, each with its title, authors, journal, year, DOI and times cited, in the same shape as the other research nodes of Fusion.

The Starter API does not give the abstracts. When **Enrich Missing Fields** is on, the node adds them from Semantic Scholar.

### Key Features

- **Advanced search:** The field tags of Web of Science (`TS`, `TI`, `AU`, `PY`, `DO`…) with `AND`, `OR` and `NOT`
- **Times cited:** The citations in Web of Science, with plans that include them
- **Several databases:** The Core Collection by default, or MEDLINE, BIOSIS, preprints and more
- **Abstracts:** Added from Semantic Scholar when **Enrich Missing Fields** is on

### Use Cases

- Find the most cited documents of a topic
- Get the times cited of the articles of your team
- Add the Web of Science results to a literature review

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Web of Science** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **Web of Science** node. Type `TS=crispr` in **Query**, and your key in **API Key**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the documents.

### Get Your API Key

1. Sign in to the [Clarivate Developer Portal](https://developer.clarivate.com).
2. Open the [Web of Science Starter API](https://developer.clarivate.com/apis/wos-starter), and register an application with a plan.
3. Copy the API key of the application, and save it in the Fusion **Secrets**.

| Plan | Requests | Times cited |
|------|----------|-------------|
| Free Trial | 50 per day, 1 per second | ❌ Not returned |
| Free Institutional Member | 5,000 per day, 5 per second | ✅ Returned |
| Free Institutional Integration | 20,000 per day, 5 per second. For the staff of the institution | ✅ Returned |

The institutional plans need an institution that subscribes to Web of Science.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Query | `query` | `string` | ✅ Yes, or from the input | — | The search, with field tags: `TS=(crispr AND rice)` |
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Clarivate API key |
| Limit | `limit` | `number` | ❌ No | `10` | The number of documents, 50 at most |
| Database ID | `databaseId` | `string` | ❌ No | `WOS` | The database: see below |
| Enrich Missing Fields | `enrichMissingFields` | `boolean` | ❌ No | `true` | Add the abstracts, and the missing citations, from Semantic Scholar |
| Semantic Scholar API Key | `semanticScholarApiKey` | `string` | ❌ No | — | A Semantic Scholar key for the enrichment. Without it, the enrichment can be slower |
| RetryAttempts | `retryAttempts` | `number` | ❌ No | `4` | The number of tries when the service is busy (`429`) or has a temporary error, from 1 to 8 |
| RetryBaseDelayMs | `retryBaseDelayMs` | `number` | ❌ No | `3000` | The first wait before trying again, in milliseconds. It doubles at each try |
| RetryMaxDelayMs | `retryMaxDelayMs` | `number` | ❌ No | `30000` | The longest wait between two tries, in milliseconds |

When **Query** is empty, the node reads `query`, `title` or `doi` of the input. These values must be written with field tags too.

### Field Tags

| Tag | Searches in | Example |
|-----|-------------|---------|
| `TS` | The topic: title, abstract and keywords | `TS=machine learning` |
| `TI` | The title | `TI=climate change` |
| `AU` | The authors | `AU=Doudna J*` |
| `AI` | The author identifier (ResearcherID, ORCID) | `AI=A-1234-2010` |
| `SO` | The journal or the book | `SO=Nature` |
| `PY` | The year | `PY=2024` or `PY=2020-2024` |
| `DOP` | The date of publication | `DOP=2024-01-01/2024-06-30` |
| `DO` | The DOI | `DO=10.1038/nature14539` |
| `PMID` | The PubMed ID | `PMID=31978945` |
| `OG` | The organization | `OG=Stanford University` |
| `DT` | The document type | `DT=Review` |
| `IS` | The ISSN or the ISBN | `IS=0028-0836` |
| `UT` | The Web of Science number | `UT=WOS:000270372400005` |

Combine the tags with `AND`, `OR` and `NOT`, and group with brackets: `TS=(crispr AND rice) AND PY=2024`. The Starter API does not accept all the tags of the Web of Science site.

### Databases

| Database ID | Database |
|-------------|----------|
| `WOS` | Web of Science Core Collection |
| `MEDLINE` | MEDLINE, of the US National Library of Medicine |
| `BIOABS` | Biological Abstracts |
| `BCI` | BIOSIS Citation Index |
| `BIOSIS` | BIOSIS Previews |
| `CCC` | Current Contents Connect |
| `DIIDW` | Derwent Innovations Index |
| `DRCI` | Data Citation Index |
| `PPRN` | Preprint Citation Index |
| `ZOOREC` | Zoological Record |
| `RC` | Research Commons |
| `WOK` | All the databases |

Your plan gives access only to the databases of your subscription.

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
| `success` | `object` | The documents found |
| `error` | `Error` | The search or the key is missing or wrong, or Clarivate refused the request |

### Output Structure

```json
{
  "success": true,
  "provider": "web-of-science",
  "total": 91,
  "count": 1,
  "results": [
    {
      "id": "WOS:001234567800001",
      "title": "CRISPR/Cas9-mediated editing of a rice gene",
      "abstract": "...",
      "authors": ["Wang, L", "Chen, Y"],
      "year": 2024,
      "publishedDate": "2024-03-01",
      "source": "web-of-science",
      "venue": "PLANT BIOTECHNOLOGY JOURNAL",
      "doi": "10.1111/pbi.00000",
      "url": "https://www.webofscience.com/api/gateway?GWVersion=2&SrcApp=...",
      "citationCount": 12,
      "keywords": ["CRISPR", "rice"],
      "metadata": {
        "documentTypes": ["Article"],
        "identifiers": { "doi": "10.1111/pbi.00000", "issn": "1467-7644" },
        "source": { "sourceTitle": "PLANT BIOTECHNOLOGY JOURNAL", "publishYear": 2024, "volume": "22" },
        "citations": [{ "db": "WOS", "count": 12 }],
        "links": { "record": "https://www.webofscience.com/api/gateway?..." }
      }
    }
  ],
  "enrichment": { "provider": "semantic-scholar", "enrichedCount": 1 },
  "note": "The Web of Science Starter API supplies basic metadata and times-cited counts but not abstracts; matching abstracts are enriched through Semantic Scholar."
}
```

| Field | Description |
|-------|-------------|
| `total` | The number of documents that match the search |
| `id` | The Web of Science number (`UT`) of the document |
| `url` | The page of the document on Web of Science, for the users of your institution |
| `citationCount` | The times cited in Web of Science. With the Free Trial plan, it comes only from Semantic Scholar |
| `abstract` | From Semantic Scholar, when **Enrich Missing Fields** is on |
| `enrichment.warning` | Present when Semantic Scholar could not complete the documents. The documents are still returned |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: The Documents of 2024 on a Topic

| Field | Value |
|-------|-------|
| Query | `TS=(crispr AND rice) AND PY=2024` |
| API Key | Your key, from the **Secrets** |
| Limit | `50` |

---

### Example: Find a Document by its DOI

| Field | Value |
|-------|-------|
| Query | `DO=10.1038/nature14539` |
| Limit | `1` |

---

### Example: The Articles of an Organization in MEDLINE

| Field | Value |
|-------|-------|
| Query | `OG=Mohammed V University AND PY=2023-2025` |
| Database ID | `MEDLINE` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Web of Science
```

Type your Clarivate API key, then start the workflow and click the **Manual Trigger**. The node searches the documents of 2024 on CRISPR and rice. The **Function** node keeps the title, the journal, the year, the citations and the DOI of each document, and the **Log** node shows them.

### Common Patterns

- **Most cited:** Web of Science → Function (sort by `citationCount`) → Google Sheets Values
- **Several sources:** Web of Science + PubMed Research → Article Deduplicate → Relevance Filter

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `citationCount` is empty or small

**Cause:** The Free Trial plan does not return the times cited.

**Solution:** Use an institutional plan, or keep **Enrich Missing Fields** on to get the citations of Semantic Scholar.

#### The search finds nothing

**Cause:** The search has no field tag, or a tag that the Starter API does not accept.

**Solution:** Start the search with a tag of the table above: `TS=` for a topic.

#### The daily limit is reached

**Cause:** The Free Trial plan allows 50 requests per day.

**Solution:** Wait until the next day, or ask your institution for a member plan.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Search query is required.` | **Query** and the input are empty | Fill in **Query** |
| `401 Unauthorized` | The API key is wrong or missing | Copy the key again from the Developer Portal |
| `400` | The search is not written right | Check the tags, the `=` and the brackets |
| `404` | No document matches the search | Make the search wider |
| `429` and `after` … `attempts` | The limit per second or per day of your plan is reached | Wait, or lower the number of runs |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Semantic Scholar Research](/docs/scientific-semantic-scholar) - Search papers in all fields, for free
- [PubMed Research](/docs/scientific-pubmed) - Search biomedical articles
- [Relevance Filter](/docs/scientific-relevance-filter) - Keep only the documents on your topic
- [Article Deduplicate](/docs/scientific-article-deduplicate) - Remove the documents found twice

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
