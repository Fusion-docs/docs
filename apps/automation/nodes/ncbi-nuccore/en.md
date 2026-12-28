---
node_id: "ncbi-nuccore"
title: "NCBI Nucleotide"
description: "Search the NCBI Nucleotide database for DNA and RNA sequences, or read one record by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - nucleotide
  - dna
  - rna
  - sequence
  - life-sciences
related_nodes:
  - ncbi-protein
  - ncbi-genome
  - ncbi-sra
  - split-out
---

<!-- SECTION: header -->
# NCBI Nucleotide

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find DNA and RNA sequence records in the [NCBI Nucleotide](https://www.ncbi.nlm.nih.gov/nuccore/) database. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

NCBI Nucleotide collects DNA and RNA sequences from GenBank, RefSeq and other sources. The node returns the description of a sequence: its title, length, species and accession number.

The node has two operations:

- **`search`** finds sequence records with a query and returns one page of results.
- **`getById`** reads one sequence record when you already know its ID.

> The node returns **information about** the sequence, not the letters of the sequence itself.

### Use Cases

- Find the ID of a sequence from its accession number
- Check the length, type and species of a sequence
- List the sequences available for a gene

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `NM_007294[accn]` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | Numeric ID of the record, e.g. `1732746264`. An accession number such as `NM_007294.4` does not work here |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `NM_007294[accn]` | The record with this accession number |
| `BRCA1[gene] AND human[orgn]` | Human sequences for the BRCA1 gene |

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
| `success` | `object` | The results of the search, or the sequence record |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The sequence records on this page. Each one has the fields listed below |
| `total` | Number of sequence records that match |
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
| `title` | Description of the sequence |
| `url` | Page of the record on NCBI |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the sequence record |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `accessionversion` | Accession number with its version |
| `slen` | Length of the sequence |
| `moltype` | `dna` or `rna` |
| `biomol` | Kind of molecule, e.g. `mRNA` |
| `organism` | Species |
| `sourcedb` | Source, e.g. `refseq` |
| `updatedate` | Date of the last update |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "NM_007294[accn]",
  "page": 1,
  "pageSize": 3
}
```

**Output** (`metadata` shortened):

```json
{
  "results": [
    {
      "id": "1732746264",
      "title": "Homo sapiens BRCA1 DNA repair associated (BRCA1), transcript variant 1, mRNA",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/nuccore/1732746264",
      "metadata": {
        "database": "nuccore",
        "uid": "1732746264",
        "caption": "NM_007294",
        "updatedate": "2026/09/10",
        "taxid": 9606,
        "slen": 7088,
        "biomol": "mRNA",
        "moltype": "rna",
        "sourcedb": "refseq",
        "organism": "Homo sapiens",
        "accessionversion": "NM_007294.4"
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

### Example: Read One Sequence record

```json
{
  "operation": "getById",
  "id": "1732746264"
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
title: Find a DNA or RNA sequence in NCBI
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `NM_007294[accn]`.
3. To read one sequence record instead, stop the workflow, set `operation` to `getById`, enter `1732746264` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI Nucleotide (`search`) → Split Out (`results`) → next node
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

#### `getById` fails with an accession number

**Cause:** `getById` accepts only the numeric ID.

**Solution:** Use `search` with `NM_007294[accn]` first, then use the `id` from the results.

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

- [NCBI Protein](/docs/ncbi-protein) - Find protein sequences
- [NCBI Genome](/docs/ncbi-genome) - Find genomes
- [NCBI SRA](/docs/ncbi-sra) - Find raw sequencing data
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
