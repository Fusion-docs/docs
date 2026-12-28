---
node_id: "ncbi-pccompound"
title: "NCBI PubChem Compound"
description: "Search PubChem for chemical compounds, or read one compound by its CID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - pubchem
  - compound
  - chemistry
  - life-sciences
related_nodes:
  - http-request
  - pub-med-search
  - ncbi-protein
  - split-out
---

<!-- SECTION: header -->
# NCBI PubChem Compound

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find chemical compounds and their properties in [PubChem Compound](https://pubchem.ncbi.nlm.nih.gov/). No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

PubChem Compound has one record for each unique chemical structure. It gives the formula, weight, structure and names of the compound. The ID of a compound is called a **CID**.

The node has two operations:

- **`search`** finds compounds with a query and returns one page of results.
- **`getById`** reads one compound when you already know its ID.

> `title` is always `No title` here. Use the first name in `metadata.synonymlist` instead.

> Samples sent by a supplier or laboratory are in a separate PubChem database, *Substance*.

### Use Cases

- Get the formula and molecular weight of a compound
- Turn a chemical name into a CID
- Get the SMILES or InChIKey of a compound for another tool

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `getById` | `search` or `getById` |
| `query` | `string` | For `search` | — | What to search for, e.g. `aspirin[CompleteSynonym]` |
| `page` | `number` | ❌ No | `1` | Page of results, for `search`. The first page is `1` |
| `pageSize` | `number` | ❌ No | `20` | Number of results per page, for `search` |
| `id` | `string` | For `getById` | — | CID of the compound, e.g. `2244` for aspirin. A name does not work here |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `aspirin[CompleteSynonym]` | The compound whose name is exactly aspirin |
| `aspirin` | Every compound with aspirin in its names, such as its impurities |
| `C9H8O4[MolecularFormula]` | Compounds with this formula |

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
| `success` | `object` | The results of the search, or the compound |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The compounds on this page. Each one has the fields listed below |
| `total` | Number of compounds that match |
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
| `id` | CID of the compound |
| `title` | Always `No title` |
| `url` | Page of the compound on PubChem |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the compound |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `synonymlist` | Names of the compound. This list can be very long |
| `iupacname` | Systematic name |
| `molecularformula` | Formula |
| `molecularweight` | Molecular weight, as text |
| `canonicalsmiles` | Structure as SMILES |
| `inchikey` | InChIKey |
| `pharmactionlist` | Known effects as a medicine |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search

```json
{
  "operation": "search",
  "query": "aspirin[CompleteSynonym]",
  "page": 1,
  "pageSize": 3
}
```

**Output** (`metadata` shortened):

```json
{
  "results": [
    {
      "id": "2244",
      "title": "No title",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://pubchem.ncbi.nlm.nih.gov/compound/2244",
      "metadata": {
        "database": "pccompound",
        "uid": "2244",
        "cid": 2244,
        "synonymlist": [
          "aspirin",
          "ACETYLSALICYLIC ACID",
          "50-78-2"
        ],
        "iupacname": "2-acetyloxybenzoic acid",
        "canonicalsmiles": "CC(=O)OC1=CC=CC=C1C(=O)O",
        "molecularformula": "C9H8O4",
        "molecularweight": "180.160",
        "inchikey": "BSYNRYMUTXBXSQ-UHFFFAOYSA-N"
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

### Example: Read One Compound

```json
{
  "operation": "getById",
  "id": "2244"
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
title: Find a chemical compound in PubChem
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `aspirin[CompleteSynonym]`.
3. To read one compound instead, stop the workflow, set `operation` to `getById`, enter `2244` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI PubChem Compound (`search`) → Split Out (`results`) → next node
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

#### The first result is not the compound I want

**Cause:** A plain name also finds compounds that only contain the word. `aspirin` returns "Aspirin Impurity 20" first.

**Solution:** Add `[CompleteSynonym]` after the name to match the exact name.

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

- [HTTP Request](/docs/http-request) - Call the PubChem API directly
- [PubMed Search](/docs/pub-med-search) - Find articles about a compound
- [NCBI Protein](/docs/ncbi-protein) - Find protein sequences
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
