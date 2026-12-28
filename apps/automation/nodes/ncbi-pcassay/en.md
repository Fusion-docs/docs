---
node_id: "ncbi-pcassay"
title: "NCBI PubChem Assay"
description: "Search PubChem for biological assays, or read one assay by its AID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - pubchem
  - bioassay
  - drug-discovery
  - life-sciences
related_nodes:
  - http-request
  - pub-med-search
  - ncbi-protein
  - split-out
---

<!-- SECTION: header -->
# NCBI PubChem Assay

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find laboratory tests of chemicals in [PubChem BioAssay](https://pubchem.ncbi.nlm.nih.gov/). No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A biological assay is a laboratory test that measures the effect of chemicals, for example on a protein or a cell. PubChem BioAssay describes each test and who ran it. The ID of an assay is called an **AID**.

The node has two operations:

- **`search`** finds assays with a query and returns one page of results.
- **`getById`** reads one assay when you already know its ID.

> `title` is always `No title` here. Use `metadata.assayname` instead.

> The node describes the assay. It does not return the measured value for each substance.

### Use Cases

- Find the tests in which a chemical was used
- Read what an assay measures and where it comes from
- See how many substances were tested and how many were active

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `aspirin[AssayName]` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | AID of the assay, e.g. `2013771` |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `aspirin[AssayName]` | Assays with aspirin in their name |
| `aspirin` | Assays with aspirin anywhere in their record |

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
| `success` | `object` | The results of the search, or the assay |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The assays on this page. Each one has the fields listed below |
| `total` | Number of assays that match |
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
| `id` | AID of the assay |
| `title` | Always `No title` |
| `url` | Page of the assay on PubChem |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the assay |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `assayname` | Name of the assay |
| `assaydescription` | Description. Its parts are separated by `_\|\|_` |
| `currentsourcename` | Who sent the assay, e.g. `ChEMBL` |
| `totalsidcount` | Number of substances tested |
| `activesidcount` | Number of active substances. Can be empty |
| `proteintargetlist` | Proteins tested, if any |
| `modifydate` | Date of the last change |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "aspirin[AssayName]",
  "page": 1,
  "pageSize": 3
}
```

**Output** (only the first result, with text and `metadata` shortened. New records are added often, so your results can differ):

```json
{
  "results": [
    {
      "id": "2013771",
      "title": "No title",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://pubchem.ncbi.nlm.nih.gov/bioassay/2013771",
      "metadata": {
        "database": "pcassay",
        "uid": "2013771",
        "assayname": "Antithrombotic activity FeCl3-induced ear injury bleeding New Zealand white rabbit model...",
        "assaydescription": "Title: Design and Preclinical Characterization Program toward Asundexian...",
        "assaysourceid": "CHEMBL5367504",
        "currentsourcename": "ChEMBL",
        "activesidcount": "",
        "totalsidcount": 1,
        "modifydate": "2026/06/14 00:00",
        "aid": 2013771,
        "proteintargetlist": []
      }
    }
  ],
  "total": 247,
  "page": 1,
  "pageSize": 3,
  "totalPages": 83
}
```

---

### Example: Read One Assay

```json
{
  "operation": "getById",
  "id": "2013771"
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
title: Find a biological assay in PubChem
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `aspirin[AssayName]`.
3. To read one assay instead, stop the workflow, set `operation` to `getById`, enter `2013771` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI PubChem Assay (`search`) → Split Out (`results`) → next node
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

#### The results do not seem related to my search

**Cause:** A plain word is searched in the whole record, not only in the name.

**Solution:** Add `[AssayName]` after the word to search only the name.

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

- [HTTP Request](/docs/http-request) - Call the PubChem API directly to get the measured values
- [PubMed Search](/docs/pub-med-search) - Find the article behind an assay
- [NCBI Protein](/docs/ncbi-protein) - Find the protein that was tested
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
