---
node_id: "ncbi-gds"
title: "NCBI GEO DataSets"
description: "Search GEO DataSets for gene expression studies, or read one record by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - geo
  - gene-expression
  - genomics
  - life-sciences
related_nodes:
  - ncbi-geoprofiles
  - ncbi-sra
  - pub-med-search
  - split-out
---

<!-- SECTION: header -->
# NCBI GEO DataSets

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find gene expression studies and their samples in [GEO DataSets](https://www.ncbi.nlm.nih.gov/gds/). No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

GEO is the NCBI archive of gene expression experiments. A record can be a whole study (`GSE`), a curated dataset (`GDS`), a platform (`GPL`) or a single sample (`GSM`).

The node has two operations:

- **`search`** finds records with a query and returns one page of results.
- **`getById`** reads one record when you already know its ID.

> The node returns the description of a study, not the measured data. The files are at `metadata.ftplink`.

### Use Cases

- Find studies about a disease
- List the samples of a study
- Get the download address of the data

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `breast cancer AND human[orgn]` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | Numeric ID of the record, e.g. `200351011` for GSE351011 |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `breast cancer AND human[orgn]` | Human records about breast cancer |
| `breast cancer AND human[orgn] AND gse[ETYP]` | The same, but only whole studies |
| `GSE351011[ACCN]` | The study GSE351011 and the records linked to it |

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
| `success` | `object` | The results of the search, or the record |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The records on this page. Each one has the fields listed below |
| `total` | Number of records that match |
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
| `id` | Numeric ID of the record |
| `title` | Title of the study |
| `abstract` | Summary of the study |
| `url` | Page of the record on NCBI |
| `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the record |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `accession` | GEO number, e.g. `GSE351011` |
| `entrytype` | Kind of record: `GSE`, `GDS`, `GPL` or `GSM` |
| `gdstype` | Kind of experiment |
| `taxon` | Species |
| `n_samples` | Number of samples |
| `samples` | List of the samples |
| `pdat` | Publication date |
| `ftplink` | Address of the files |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "breast cancer AND human[orgn]",
  "page": 1,
  "pageSize": 3
}
```

**Output** (only the first result, with `metadata` shortened. New studies are added every day, so your results will differ):

```json
{
  "results": [
    {
      "id": "200351011",
      "title": "ERα controls the epitranscriptome of breast cancer as an RNA-binding protein",
      "authors": [],
      "abstract": "This SuperSeries is composed of the SubSeries listed below.",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/gds/200351011",
      "metadata": {
        "database": "gds",
        "uid": "200351011",
        "accession": "GSE351011",
        "taxon": "Homo sapiens",
        "entrytype": "GSE",
        "gdstype": "Expression profiling by high throughput sequencing; Other",
        "pdat": "2026/12/22",
        "samples": [
          {
            "accession": "GSM10125635",
            "title": "WT RNA-BisSeq biol rep 1"
          }
        ],
        "n_samples": 35,
        "ftplink": "ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE351nnn/GSE351011/"
      }
    }
  ],
  "total": 186947,
  "page": 1,
  "pageSize": 3,
  "totalPages": 62316
}
```

---

### Example: Read One Record

```json
{
  "operation": "getById",
  "id": "200351011"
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
title: Find gene expression data in GEO
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `breast cancer AND human[orgn]`.
3. To read one record instead, stop the workflow, set `operation` to `getById`, enter `200351011` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI GEO DataSets (`search`) → Split Out (`results`) → next node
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

#### `getById` fails with a number such as `GSE351011`

**Cause:** `getById` accepts only the numeric ID.

**Solution:** Use `search` with `GSE351011[ACCN]`, then use the `id` of the result whose `metadata.accession` is `GSE351011`.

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

- [NCBI GEO Profiles](/docs/ncbi-geoprofiles) - Find the expression of one gene
- [NCBI SRA](/docs/ncbi-sra) - Find raw sequencing data
- [PubMed Search](/docs/pub-med-search) - Find articles about a study
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
