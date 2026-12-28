---
node_id: "ncbi-protfam"
title: "NCBI Protein Family"
description: "Search the NCBI Protein Family Models database, or read one family by its ID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - protein-family
  - protein
  - annotation
  - life-sciences
related_nodes:
  - ncbi-cdd
  - ncbi-protein
  - uni-prot-kb
  - split-out
---

<!-- SECTION: header -->
# NCBI Protein Family

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find protein families and what they do in [NCBI Protein Family Models](https://www.ncbi.nlm.nih.gov/protfam/). No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A protein family is a set of related proteins that usually do the same job. NCBI uses these families to name new proteins. Each record gives the name of the family, a short description and its functions.

The node has two operations:

- **`search`** finds families with a query and returns one page of results.
- **`getById`** reads one family when you already know its ID.

> `title` is always `No title` here. Use `metadata.dispproductname` instead.

### Use Cases

- Find what a family of proteins does
- Get the Gene Ontology (GO) terms of a family
- Check whether a family was reviewed by an expert

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `hexokinase` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | Numeric ID of the family, e.g. `518688` |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `hexokinase` | Families that mention hexokinase |
| `insulin` | Families that mention insulin |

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
| `success` | `object` | The results of the search, or the family |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The families on this page. Each one has the fields listed below |
| `total` | Number of families that match |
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
| `id` | Numeric ID of the family |
| `title` | Always `No title` |
| `url` | Page of the family on NCBI |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the family |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `dispproductname` | Name of the protein, as a list |
| `dispdescription` | What the protein does, as a list |
| `dispfamilyacc` | Accession number of the family |
| `dispgotermlist` | GO terms: functions and processes |
| `dispreviewlevel` | Level of review, e.g. `curated` |
| `dispmethod` | Method used to build the family, e.g. `Sparcle` |
| `disppubdate` | Date of the record |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "hexokinase",
  "page": 1,
  "pageSize": 3
}
```

**Output** (only the first result, with `metadata` shortened):

```json
{
  "results": [
    {
      "id": "518688",
      "title": "No title",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://www.ncbi.nlm.nih.gov/protfam/518688",
      "metadata": {
        "database": "protfam",
        "uid": "518688",
        "dispproductname": [
          "hexokinase"
        ],
        "dispdescription": [
          "hexokinase catalyzes the phosphorylation of various hexoses to hexose 6-phosphate"
        ],
        "dispfamilyacc": "2714201",
        "disppubdate": "2026/12/10 00:00",
        "dispreviewlevel": "curated",
        "dispmethod": "Sparcle",
        "dispgotermlist": [
          {
            "dispgotermid": "GO:0004396",
            "dispgoontology": "Molecular Function",
            "dispgodescription": "hexokinase activity"
          }
        ]
      }
    }
  ],
  "total": 61,
  "page": 1,
  "pageSize": 3,
  "totalPages": 21
}
```

---

### Example: Read One Family

```json
{
  "operation": "getById",
  "id": "518688"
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
title: Find a protein family in NCBI
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `hexokinase`.
3. To read one family instead, stop the workflow, set `operation` to `getById`, enter `518688` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI Protein Family (`search`) → Split Out (`results`) → next node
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

#### Several results have the same name

**Cause:** Different families can have the same protein name. The first three results for `hexokinase` are all called hexokinase.

**Solution:** Use `metadata.dispfamilyacc` to tell them apart.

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

- [NCBI Conserved Domains](/docs/ncbi-cdd) - Find the domains of a protein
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
