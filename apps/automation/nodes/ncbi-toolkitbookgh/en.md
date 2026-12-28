---
node_id: "ncbi-toolkitbookgh"
title: "NCBI Toolkit Book GH"
description: "Search and read books, chapters and sections of NCBI Bookshelf (books database) with the NCBI E-utilities API."
category: "Healthcare & Life Sciences"
subcategory: "NCBI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - ncbi
  - bookshelf
  - books
  - entrez
  - life-sciences
related_nodes:
  - ncbi-books
  - ncbi-toolkitall
  - ncbi-toolkit
---

<!-- SECTION: overview -->
# NCBI Toolkit Book GH

> **Category:** Healthcare & Life Sciences | **Subcategory:** NCBI &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search and read **NCBI Bookshelf** content (books, chapters and sections in life sciences and health care) through the free **NCBI E-utilities** API, database `books`.

> **About the name:** `toolkitbookgh` was the Entrez database of the NCBI C++ Toolkit Book. NCBI removed it from Entrez (it now answers *Invalid db name specified*). The book is published in NCBI Bookshelf, so the node keeps its ID and always searches the `books` database. It works like the **NCBI Books** node.

### Use Cases

- **Reference lookup:** Find chapters on a topic in NCBI Bookshelf (GeneReviews, StatPearls, The NCBI Handbook…).
- **Citations:** Get the title and link of a Bookshelf section by its UID.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | No | `getById` | `search` (find records with a query) or `getById` (read one record). |
| `query` | `string` | search | — | Entrez search terms, e.g. `"C++ Toolkit"` or `BRCA1 AND GeneReviews[book]`. If empty, a text input is used. |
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
| `error` | `Error` | `NCBI books <operation> failed: <reason>`. |

#### getById (`4476450`, tested)

```json
{
  "id": "4476450",
  "title": "References",
  "authors": [],
  "abstract": "",
  "journal": "",
  "year": "2013/01/01",
  "url": "https://www.ncbi.nlm.nih.gov/books/4476450",
  "publicationDate": "2013/01/01 00:00",
  "metadata": {
    "database": "books",
    "uid": "4476450",
    "title": "References",
    "pubdate": "2013/01/01 00:00",
    "id": "handbook2e/glossary/sec/glossary.References/PMC",
    "accessionid": "NBK470040",
    "rtype": "sec",
    "rid": "NBK470040/glossary.References",
    "bookinfo": "<Info><Path><Parent ...><Title>The NCBI Handbook</Title></Parent>...</Info>"
  }
}
```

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

Bookshelf specifics:
- `metadata.rtype`: `book`, `chapter`, `sec`… ; `metadata.accessionid`: the `NBK…` accession.
- `metadata.bookinfo` is an **XML string** with the book path, contributors and a teaser. `authors` and `abstract` stay empty.
- `year` holds the full date (`2013/01/01`), because Bookshelf dates use `/`.
- `url` uses the UID (`/books/4476450`); NCBI redirects it to the `NBK…` page.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search NCBI Bookshelf
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NCBI Toolkit Book GH Node:** Reads a Bookshelf section by UID.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read a section by UID

```json
{
  "operation": "getById",
  "id": "4476450"
}
```

#### Search Bookshelf

```json
{
  "operation": "search",
  "query": "\"C++ Toolkit\"",
  "page": 1,
  "pageSize": 10,
  "apiKey": "{{ secrets.NCBI_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the NCBI API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Bookshelf content has its own copyright: check the license of each book before reusing its text.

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
