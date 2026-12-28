---
node_id: "ncbi-pcsubstance"
title: "NCBI PubChem Substance"
description: "Search PubChem for chemical substances sent by suppliers and laboratories, or read one substance by its SID."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ncbi
  - pubchem
  - substance
  - chemistry
  - life-sciences
related_nodes:
  - http-request
  - pub-med-search
  - split-out
---

<!-- SECTION: header -->
# NCBI PubChem Substance

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI | **Type:** Action Node

Find the chemical samples that suppliers and laboratories have registered in [PubChem Substance](https://pubchem.ncbi.nlm.nih.gov/). No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

PubChem Substance has one record for each sample sent to PubChem. The same chemical can appear many times, once for each supplier. The ID of a substance is called an **SID**.

The node has two operations:

- **`search`** finds substances with a query and returns one page of results.
- **`getById`** reads one substance when you already know its ID.

> `title` is always `No title` here. Use the first name in `metadata.synonymlist` instead.

> For the properties of a chemical, such as its formula, use the compound instead. Its CID is in `metadata.compoundidlist`.

### Use Cases

- Find suppliers of a chemical
- Get the supplier's page and product number
- Find the compound (CID) that matches a supplier's product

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
| `id` | `string` | For `getById` | — | SID of the substance, e.g. `534280717`. A name does not work here, and a CID is a different number |
| `apiKey` | `string` | ❌ No | empty | NCBI API key. Raises the limit from 3 to 10 requests per second |

> ⚠️ Leave `apiKey` empty unless you need the higher limit. If you use one, never put it in a workflow you share.

### Writing a Query

Queries use the NCBI search language. Add a field name in square brackets to search only that field, and join parts with `AND`, `OR` or `NOT` in capital letters.

| Query | Finds |
|-------|-------|
| `aspirin[CompleteSynonym]` | Substances with the exact name aspirin |
| `aspirin` | Substances with aspirin anywhere in their record |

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
| `success` | `object` | The results of the search, or the substance |
| `error` | `Error` | The request failed, the ID does not exist, or the search contains a word NCBI does not know |

### Output of `search`

| Field | Description |
|-------|-------------|
| `results` | The substances on this page. Each one has the fields listed below |
| `total` | Number of substances that match |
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
| `id` | SID of the substance |
| `title` | Always `No title` |
| `url` | Page of the substance on PubChem |
| `abstract`, `authors`, `journal`, `year` | Empty for this database |
| `metadata` | All the details NCBI gives for the substance |

Useful fields in `metadata`:

| Field | Description |
|-------|-------------|
| `synonymlist` | Names of the substance |
| `currentsourcename` | Supplier or laboratory |
| `sourceid` | Product number at the supplier |
| `sburl` | Page of the product at the supplier |
| `registrynumber` | CAS number |
| `compoundidlist` | CIDs of the matching compounds |
| `modifydate` | Date of the last change |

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

**Output** (only the first result, with `metadata` shortened. New records are added often, so your results can differ):

```json
{
  "results": [
    {
      "id": "534280717",
      "title": "No title",
      "authors": [],
      "abstract": "",
      "journal": "",
      "year": "",
      "url": "https://pubchem.ncbi.nlm.nih.gov/substance/534280717",
      "metadata": {
        "database": "pcsubstance",
        "uid": "534280717",
        "sid": 534280717,
        "currentsourcename": "Adooq BioScience",
        "sourceid": "A11797",
        "registrynumber": "50-78-2",
        "sburl": "https://www.adooq.com/aspirin.html",
        "synonymlist": [
          "aspirin",
          "ACETYLSALICYLIC ACID",
          "50-78-2",
          "ASA",
          "A11797"
        ],
        "compoundidlist": [
          "2244"
        ]
      }
    }
  ],
  "total": 186,
  "page": 1,
  "pageSize": 3,
  "totalPages": 62
}
```

---

### Example: Read One Substance

```json
{
  "operation": "getById",
  "id": "534280717"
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
title: Find a chemical substance in PubChem
```

1. Start the workflow and fire the **Manual Trigger**.
2. The **Log** shows the results for `aspirin[CompleteSynonym]`.
3. To read one substance instead, stop the workflow, set `operation` to `getById`, enter `534280717` in `id`, save, and run it again.

### Common Patterns

- **Handle each result:** NCBI PubChem Substance (`search`) → Split Out (`results`) → next node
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

#### The same chemical appears many times

**Cause:** Each supplier has its own record.

**Solution:** Compare `metadata.compoundidlist`: records with the same CID are the same chemical.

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
- [PubMed Search](/docs/pub-med-search) - Find articles about a chemical
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
