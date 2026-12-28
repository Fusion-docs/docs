---
node_id: "ncbi-snp"
title: "NCBI SNP"
description: "Search the NCBI SNP database (dbSNP) for genetic variants, or read one variant by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - snp
  - dbsnp
  - variant
  - genomics
  - life-sciences
related_nodes:
  - ncbi-clinvar
  - ncbi-genome
  - pub-med-search
  - split-out
---

<!-- SECTION: header -->
# NCBI SNP

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find small genetic variants, such as `rs7412`, in the [NCBI SNP](https://www.ncbi.nlm.nih.gov/snp/) database, also called dbSNP. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

dbSNP lists small differences in human DNA. For each one it gives the position, the gene, how common it is in different populations, and its known clinical significance.

The node has two operations:

- **`search`** finds variants with a query and returns one page of results.
- **`getById`** reads one variant when you already know its ID.

> `title` is always `No title` here, because variants have no title. Use `metadata.snp_id` and `metadata.genes` to describe the variant.

### Use Cases

- Look up an rs number from a genetic report
- Find the gene and position of a variant
- See how common a variant is

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `rs7412` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | Number of the variant **without** `rs`, e.g. `7412` for rs7412 |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `rs7412` | The variant rs7412, including old numbers merged into it |
| `APOE[gene]` | Variants in the APOE gene |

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
| `success` | `object` | The results of the search, or the variant |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The variants on this page. Each one has the fields listed below |
| `total` | Number of variants that match |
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
| `id` | ID of the record |
| `title` | Always `No title` |
| `url` | Page of the variant on NCBI |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the variant |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `snp_id` | Current rs number, without `rs` |
| `genes` | Genes at this position |
| `chr` | Chromosome |
| `spdi` | Position and change, e.g. `NC_000019.10:44908821:C:T` |
| `clinical_significance` | Known clinical significance |
| `fxn_class` | Effect, e.g. `missense_variant` |
| `global_mafs` | How common it is in each study |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "rs7412",
  "page": 1,
  "pageSize": 3
}
```

**Output** (only the first result, with `metadata` shortened):

```json
{
  "results": [
    {
      "id": "3200542",
      "title": "No title",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/snp/3200542",
      "metadata": {
        "database": "snp",
        "uid": "3200542",
        "snp_id": 7412,
        "global_mafs": [
          {
            "study": "1000Genomes",
            "freq": "T=0.0750799/376"
          }
        ],
        "clinical_significance": "drug-response,risk-factor,benign,likely-benign,uncertain-significance,pathogenic,other",
        "genes": [
          {
            "name": "APOE",
            "gene_id": "348"
          }
        ],
        "chr": "19",
        "spdi": "NC_000019.10:44908821:C:T",
        "fxn_class": "missense_variant,coding_sequence_variant"
      }
    }
  ],
  "total": 2,
  "page": 1,
  "pageSize": 3,
  "totalPages": 1
}
```

---

### Example: Read One Variant

```json
{
  "operation": "getById",
  "id": "7412"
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
title: Find a genetic variant in NCBI
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `rs7412`.
3. To read one variant instead, stop the workflow, set `operation` to `getById`, enter `7412` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI SNP (`search`) → Split Out (`results`) → next node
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

#### The `id` is not the number I searched for

**Cause:** NCBI merges duplicate variants. An old record keeps its own `id`, but `metadata.snp_id` gives the current number.

**Solution:** Use `metadata.snp_id`. In the example above, record `3200542` is now rs7412.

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

- [NCBI ClinVar](/docs/ncbi-clinvar) - Find the link between variants and diseases
- [NCBI Genome](/docs/ncbi-genome) - Find genomes
- [PubMed Search](/docs/pub-med-search) - Find articles about a variant
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
