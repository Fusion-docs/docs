---
node_id: "ncbi-ipg"
title: "NCBI Protein Clusters"
description: "Search the NCBI Identical Protein Groups (IPG) database, or read one group by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - ipg
  - identical-protein-groups
  - protein
  - life-sciences
related_nodes:
  - ncbi-proteinclusters
  - ncbi-protein
  - uni-prot-kb
  - split-out
---

<!-- SECTION: header -->
# NCBI Protein Clusters

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find groups of identical proteins in the NCBI [Identical Protein Groups](https://www.ncbi.nlm.nih.gov/ipg/) (IPG) database. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The same protein sequence is often stored many times under different accession numbers. IPG puts all the identical copies in one group and shows how many there are.

The node has two operations:

- **`search`** finds groups with a query and returns one page of results.
- **`getById`** reads one group when you already know its ID.

> The platform shows this node as **NCBI Protein Clusters**, but it searches **Identical Protein Groups**. For the Protein Clusters database, use [ncbi-proteinclusters](/docs/ncbi-proteinclusters).

> The node gives the number of proteins in the group, not the list of their accession numbers.

### Use Cases

- Find the group of a protein from its accession number
- See how many copies of a protein exist, and in how many species
- Remove duplicates from a list of proteins

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `NP_009225.1` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | Numeric ID of the group, e.g. `969764`. An accession number does not work here |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `NP_009225.1` | The group that contains this protein |
| `BRCA1 AND human[orgn]` | Groups of human proteins that mention BRCA1 |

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
| `success` | `object` | The results of the search, or the group |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The groups on this page. Each one has the fields listed below |
| `total` | Number of groups that match |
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
| `id` | Numeric ID of the group |
| `title` | Name of the protein |
| `url` | Page of the group on NCBI |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the group |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `accession` | Accession number of the protein that represents the group |
| `proteincount` | Number of proteins in the group |
| `slen` | Length of the protein |
| `organism` | Species or wider group |
| `speciescount` | Number of species |
| `modificationdate` | Date of the last change |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "NP_009225.1",
  "page": 1,
  "pageSize": 3
}
```

**Output** (`metadata` shortened):

```json
{
  "results": [
    {
      "id": "969764",
      "title": "breast cancer type 1 susceptibility protein isoform 1",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/ipg/969764",
      "metadata": {
        "database": "ipg",
        "uid": "969764",
        "caption": "NP_001394522",
        "ipg": 969764,
        "proteincount": 97,
        "accession": "NP_001394522.1",
        "modificationdate": "2026/11/15 00:00",
        "slen": 1863,
        "organism": "Homo sapiens",
        "speciescount": 2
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

### Example: Read One Group

```json
{
  "operation": "getById",
  "id": "969764"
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
title: Find identical proteins in NCBI
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `NP_009225.1`.
3. To read one group instead, stop the workflow, set `operation` to `getById`, enter `969764` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI Protein Clusters (`search`) → Split Out (`results`) → next node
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

#### The accession in the result is not the one I searched for

**Cause:** NCBI shows one protein to represent the whole group. In the example, `NP_009225.1` is in the group represented by `NP_001394522.1`.

**Solution:** This is normal: all the proteins in the group have the same sequence.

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

- [NCBI Protein Clusters](/docs/ncbi-proteinclusters) - Search the Protein Clusters database
- [NCBI Protein](/docs/ncbi-protein) - Find protein sequences
- [UniProtKB](/docs/uni-prot-kb) - Find what a protein does
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
