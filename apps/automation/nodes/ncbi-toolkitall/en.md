---
node_id: "ncbi-toolkitall"
title: "NCBI Toolkit All"
description: "Search and read records from any NCBI Entrez database (gene, PubMed, protein, taxonomy…) with the NCBI E-utilities API."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - ncbi
  - entrez
  - bioinformatics
  - genomics
  - life-sciences
related_nodes:
  - ncbi-toolkit
  - ncbi-toolkitbookgh
  - ncbi-gene
---

<!-- SECTION: overview -->
# NCBI Toolkit All

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search and read records from **any NCBI Entrez database** chosen in the node (Gene, PubMed, Protein, Nucleotide, Taxonomy, ClinVar…), through the free **NCBI E-utilities** API (`https://eutils.ncbi.nlm.nih.gov/entrez/eutils`).

> **About the name:** `toolkitall` was the Entrez database of the NCBI C++ Toolkit documentation. NCBI removed it from Entrez (it now answers *Invalid db name specified*). The node keeps its ID so saved workflows still load, and now searches the database you pick in `database`. It works exactly like the **NCBI Toolkit** node.

### Use Cases

- **Literature watch:** Search PubMed for new papers on a topic.
- **Gene lookup:** Read the summary of a gene by its UID.
- **One reusable node:** Change the database without changing the node.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `database` | `enum` | No | `gene` | Entrez database: `pubmed`, `pmc`, `gene`, `protein`, `nuccore`, `ipg`, `structure`, `genome`, `assembly`, `bioproject`, `biosample`, `biocollections`, `books`, `cdd`, `clinvar`, `dbvar`, `gap`, `gds`, `geoprofiles`, `gtr`, `medgen`, `mesh`, `nlmcatalog`, `omim`, `pcassay`, `pccompound`, `pcsubstance`, `proteinclusters`, `protfam`, `snp`, `sra`, `taxonomy`. |
| `operation` | `enum` | No | `getById` | `search` (find records with a query) or `getById` (read one record). |
| `query` | `string` | search | — | Entrez search terms, e.g. `BRCA1[gene] AND human[orgn]`. If empty, a text input is used. |
| `page` | `number` | No | `1` | Page of results, from 1 (search). |
| `pageSize` | `number` | No | `20` | Results per page (search). |
| `id` | `string` | getById | — | UID of the record. If empty, a text input or `input.id` is used. |
| `apiKey` | `string` | No | `""` | NCBI API key (free, in your NCBI account settings): 10 requests per second instead of 3. |

> The default operation is **`getById`**. Switch it to `search` to search.

A `search` runs `esearch.fcgi` (IDs) then `esummary.fcgi` (summaries), so it costs two requests. `getById` runs only `esummary.fcgi`. The node spaces its requests (334 ms without key, 100 ms with key) and retries up to 3 times on `429`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | A page of results (`search`) or one record (`getById`). |
| `error` | `Error` | `NCBI <database> <operation> failed: <reason>`. |

#### getById (`gene`, `672`, tested, shortened)

```json
{
  "id": "672",
  "title": "BRCA1",
  "authors": [],
  "abstract": "This gene encodes a 190 kD nuclear phosphoprotein that plays a role in maintaining genomic stability...",
  "journal": "",
  "year": "",
  "url": "https://www.ncbi.nlm.nih.gov/gene/672",
  "metadata": {
    "database": "gene",
    "uid": "672",
    "name": "BRCA1",
    "description": "BRCA1 DNA repair associated",
    "chromosome": "17",
    "organism": {
      "scientificname": "Homo sapiens",
      "commonname": "human",
      "taxid": 9606
    }
  }
}
```

Fields are a common shape over very different databases, so some are empty: for `gene`, `title` is the gene symbol (`name`), `abstract` is the gene summary, and the full name is in `metadata.description`; `year` and `publicationDate` are empty.

| Field | Description |
|-------|-------------|
| `id` | UID of the record. |
| `title` | Title (or name / caption). `"No title"` if none. |
| `authors` | Authors when the database has them, else `[]`. |
| `abstract` | Abstract or summary, else `""`. |
| `journal` | Source or journal, else `""`. |
| `year` | First word of `pubdate` (see note). |
| `url` | Link to the record on the NCBI website. |
| `publicationDate` | Full publication date. |
| `metadata` | `database` + every field NCBI returned. |

`search` returns `{ results: [records], total, page, pageSize, totalPages }`; `getById` returns one record.

> `year` is the first word of `pubdate`: `2026` for PubMed (`"2026 Mar 15"`), but the full date `2025/08/01` for Books.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search an NCBI database
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NCBI Toolkit All Node:** Reads the BRCA1 gene record.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read a gene by UID

```json
{
  "database": "gene",
  "operation": "getById",
  "id": "672"
}
```

#### Search PubMed

```json
{
  "database": "pubmed",
  "operation": "search",
  "query": "CRISPR[Title] AND 2025:2026[PDAT]",
  "page": 1,
  "pageSize": 20,
  "apiKey": "{{ secrets.NCBI_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the NCBI API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- NCBI data is public. Respect NCBI's usage policy (no more than 3 requests per second without a key, 10 with a key).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Search query is required` / `ID is required for getById operation`
- **Solution:** Set `query` or `id`, or send it from the previous node (a text, or `{ "id": "..." }` for getById).

#### `ESummary: no document summary returned for ID <id>`
- **Cause:** The UID does not exist in this database (UIDs are specific to each database).
- **Solution:** Take the ID from a `search` in the same database.

#### `NCBI rate limit exceeded (429). Maximum retries (3) reached.`
- **Solution:** Add an API key, or slow down the workflow. A `search` costs two requests.

#### A search returns nothing
- **Cause:** No match, or `query` is empty and the input is an object (the node then searches the text `[object Object]`).
- **Solution:** Test the query on the NCBI website, and pass the term as text (e.g. `{{ input.term }}`).

#### `NCBI request failed with status 400`
- **Cause:** Malformed query.
- **Solution:** Check the Entrez syntax (field tags in brackets, `AND` / `OR` in capitals).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
