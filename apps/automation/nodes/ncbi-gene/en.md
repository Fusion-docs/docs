---
node_id: "ncbi-gene"
title: "NCBI Gene"
description: "Search the NCBI Gene database, or read one gene by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - gene
  - genomics
  - bioinformatics
  - life-sciences
related_nodes:
  - ncbi-clinvar
  - ncbi-protein
  - pub-med-search
  - split-out
---

<!-- SECTION: header -->
# NCBI Gene

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find genes and read what is known about them in the [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/) database. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

NCBI Gene describes the genes of humans and many other species: their official name, position on the chromosome, and a summary of what they do.

The node has two operations:

- **`search`** finds genes with a query and returns one page of results.
- **`getById`** reads one gene when you already know its ID.

### Use Cases

- Get the official name and summary of a gene
- Find the position of a gene on its chromosome
- Turn a gene name into an NCBI ID for other nodes

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `BRCA1[gene] AND human[orgn]` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | ID of the gene, e.g. `672` for BRCA1. A gene name does not work here |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `BRCA1[gene] AND human[orgn]` | The human BRCA1 gene |
| `BRCA1[gene]` | BRCA1 in every species |
| `kinase AND human[orgn]` | Human genes that mention kinase |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The results of the search, or the gene |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The genes on this page. Each one has the fields listed below |
| `total` | Number of genes that match |
| `page`, `pageSize` | The page returned and its size |
| `totalPages` | Number of pages |

### No Results

A search that finds nothing can end in two ways:

- **`success`** with an empty `results` list and `total: 0`, when every word is valid but nothing matches all of them.
- **`error`**, when NCBI does not know one of the words.

### Reading More Pages

One run returns one page. To get the next one, run the node again with `page` set one higher and the same `query` and `pageSize`. Stop when `page` reaches `totalPages`.

A page after the last one is not an error: it ends in `success` with an empty `results` list, and `total` still shows the real number of matches.

### Fields of a Record

`getById` returns these fields directly. `search` returns them for each item in `results`.

| Field | Description |
|-------|-------------|
| `id` | ID of the gene |
| `title` | Symbol of the gene |
| `abstract` | Summary of what the gene does |
| `url` | Page of the gene on NCBI |
| `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the gene |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `description` | Full name |
| `chromosome` | Chromosome |
| `maplocation` | Position on the chromosome |
| `otheraliases` | Other names |
| `organism.scientificname` | Species |
| `genomicinfo` | Exact coordinates |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "BRCA1[gene] AND human[orgn]",
  "page": 1,
  "pageSize": 3
}
```

**Output** (text and `metadata` shortened):

```json
{
  "results": [
    {
      "id": "672",
      "title": "BRCA1",
      "authors": [],
      "abstract": "This gene encodes a 190 kD nuclear phosphoprotein...",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/gene/672",
      "metadata": {
        "database": "gene",
        "uid": "672",
        "name": "BRCA1",
        "description": "BRCA1 DNA repair associated",
        "chromosome": "17",
        "maplocation": "17q21.31",
        "organism": {
          "scientificname": "Homo sapiens",
          "commonname": "human",
          "taxid": 9606
        }
      }
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 3,
  "totalPages": 1
}
```

---

### Example: Read One Gene

```json
{
  "operation": "getById",
  "id": "672"
}
```

The output is a single record with the same fields as an item of `results`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a gene in NCBI
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `BRCA1[gene] AND human[orgn]`.
3. To read one gene instead, stop the workflow, set `operation` to `getById`, enter `672` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI Gene (`search`) → Split Out (`results`) → next node
- **Read every page:** repeat the node with `page` + 1 until `page` equals `totalPages`. See [Reading more pages](#reading-more-pages)
- **Handle "nothing found":** check `total` with an [If-Else](/docs/if-else), and connect the `error` output too. See [No results](#no-results)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `ESearch: {"phrasesnotfound": [...]}`

**Cause:** NCBI does not know one of the words in `query`. The message lists them.

**Solution:** Check the spelling, or use fewer words.

#### `ESummary: no document summary returned for ID ...`

**Cause:** `id` is not a single valid ID. A list such as `672,675` is not accepted.

**Solution:** Enter one ID. To find it, use `search` and read `id` in the results.

#### `NCBI request failed with status 400`

**Cause:** NCBI rejected the request. A wrong `apiKey` gives this error.

**Solution:** Copy the key again from your NCBI account, or clear `apiKey`: the node works without one.

#### Requests start to fail when the workflow runs often

**Cause:** NCBI accepts 3 requests per second without an API key.

**Solution:** Add a [Delay](/docs/delay) between requests, or use an API key.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NCBI ClinVar](/docs/ncbi-clinvar) - Find variants and their link to diseases
- [NCBI Protein](/docs/ncbi-protein) - Find protein sequences
- [PubMed Search](/docs/pub-med-search) - Find articles about a gene
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
