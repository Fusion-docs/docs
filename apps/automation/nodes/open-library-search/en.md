---
node_id: "open-library-search"
title: "Open Library Search"
description: "Search books by keyword, title or author in the public Open Library catalogue."
category: "Web Search & Information"
subcategory: "Book Search"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - books
  - library
  - search
  - open-library
  - open-data
related_nodes:
  - wikipedia
  - loop
  - function
---

<!-- SECTION: header -->
# Open Library Search

> **Category:** Web Search & Information | **Subcategory:** Book Search | **Type:** Action Node

Search books by keyword, title or author in [Open Library](https://openlibrary.org/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node searches the Open Library catalogue and returns the matching books, with their authors and cover image. No API key is required.

### Use Cases

- Find a book from its title or author
- Show book covers in an application
- Build a reading list on a topic

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `q` | `string` | Conditional | — | Words to search for |
| `title` | `string` | Conditional | — | Book title |
| `author` | `string` | Conditional | — | Author name |

At least one of the three fields is needed. Fill in both `title` and `author` for a more precise search.

When all three are empty, the incoming data is used instead: a string becomes `q`, and an object can provide `title` and `author`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` or `object` | Search values, used when the fields are empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The books that were found |
| `error` | `Error` | No search value, or the request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `query` | `object` | The search values that were used |
| `total_results` | `number` | Number of matches in the catalogue |
| `start` | `number` | Position of the first result |
| `results` | `array` | The books, which can be fewer than `total_results` |
| `note` | `string` | Reminder about the link fields |

### Main Fields of a Book

| Field | Type | Description |
|-------|------|-------------|
| `title`, `subtitle` | `string` | Book title |
| `author` | `array` | Author names |
| `first_publish_year` | `number` | Year of the first edition |
| `edition_count` | `number` | Number of editions |
| `language` | `array` | Language codes, e.g. `eng` |
| `cover_url` | `string` | Cover image |
| `openlibrary_url` | `string` | Book page on Open Library |
| `ebook_access` | `string` | e.g. `borrowable` |

Other fields, such as `isbn`, `publisher` and `subject`, are present but are often empty.

```json
{
  "success": true,
  "query": { "title": "dune", "author": "herbert" },
  "total_results": 154,
  "start": 0,
  "results": [
    {
      "key": "/works/OL893414W",
      "title": "Dune",
      "author": ["Frank Herbert"],
      "first_publish_year": 1965,
      "edition_count": 156,
      "cover_url": "https://covers.openlibrary.org/b/id/11481354-L.jpg",
      "openlibrary_url": "https://openlibrary.org/works/OL893414W"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Search by Keyword

```json
{
  "q": "the hobbit"
}
```

### Search by Title and Author

```json
{
  "title": "dune",
  "author": "herbert"
}
```

### Keep the First Five Books

There is no limit setting. Add a **Function** node after this one:

```javascript
return input.results.slice(0, 5).map(book => ({
  title: book.title,
  author: book.author.join(", "),
  cover: book.cover_url
}));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search for books with Open Library Search
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `At least one search parameter (q, title, or author) is required`

All three fields are empty, and the incoming data has no usable value. Fill in at least one field.

#### `results` is empty

No book matches. The node returns an empty list, not an error. Check the spelling or use fewer words.

#### The incoming value is ignored

The configured fields have priority. Clear them to search with the incoming data.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Wikipedia](/docs/wikipedia) - Find more about a book or an author
- [Loop](/docs/loop) - Process the books one by one
- [Function](/docs/function) - Keep only the fields you need

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
