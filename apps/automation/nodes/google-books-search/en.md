---
node_id: "google-books-search"
title: "Google Books Search"
description: "Search books in Google Books by title, author, subject or ISBN."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-books
  - books
  - isbn
  - search
related_nodes:
  - google-books-action
  - google-scholar
  - function
  - google-sheets-values
---

<!-- SECTION: header -->
# Google Books Search

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Search the catalogue of [Google Books](https://books.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You type some words or an ISBN, and the node returns the first 10 books, with their author, publisher, ISBN and cover.

### How the Node Works

1. The node takes the words of **Query**. When **Query** is empty and the previous step gives a text, it searches this text.
2. It asks Google Books for the first page of results, with your **API Key**.
3. It changes each book into a simple object: title, authors, publisher, date, ISBN, pages, cover and links.
4. The node gives the books on the `success` output, 10 at most. When Google refuses, the reason goes to the `error` output.

### Key Features

- **Exact search:** By title, author, publisher, subject or ISBN
- **Full record:** ISBN, number of pages, categories, language, cover and links
- **One key:** No sign-in with a Google account

### Use Cases

- Fill in the details of a book from its ISBN
- Find the cover of a book
- List the books of an author

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Google Books Search** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Google Books Search** node. Type `isbn:9780132350884` in **Query**, and your key in **API Key**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the book.

### Get Your API Key

1. In the [Google Cloud Console](https://console.cloud.google.com), choose or create a project.
2. In **APIs & Services → Library**, turn on **Books API**.
3. In **APIs & Services → Credentials**, click **Create credentials**, then **API key**. Copy the key.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Query | `q` | `string` | ✅ Yes | — | What to search: see the table below |
| API Key | `key` | `string` | Recommended | — | Your Google API key. Without a key, Google often refuses the search |

**Query** accepts simple words, and these names:

| Name | Searches in | Example |
|------|-------------|---------|
| `intitle:` | The title | `intitle:clean code` |
| `inauthor:` | The author | `inauthor:martin` |
| `inpublisher:` | The publisher | `inpublisher:oreilly` |
| `subject:` | The category | `subject:cooking` |
| `isbn:` | The ISBN, without dashes | `isbn:9780132350884` |

Put a space between two conditions: `intitle:code inauthor:martin`. Type the names in small letters.

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, to search the ISBN sent by a form: `outputs.Webhook.success.body.isbn` in **Query**. Add `isbn:` before it to search only the ISBN.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The node uses the values of the fields. To use a value of a previous step in a field, see [Use a Value from a Previous Step](#use-a-value-from-a-previous-step) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The books found, 10 at most |
| `error` | `Error` | The query is empty, or Google refused the request |

### Output Structure

```json
{
  "success": true,
  "query": "isbn:9780132350884",
  "total_results": 1,
  "results": [
    {
      "id": "hjEFCAAAQBAJ",
      "title": "Clean Code",
      "subtitle": "A Handbook of Agile Software Craftsmanship",
      "authors": ["Robert C. Martin"],
      "publisher": "Pearson Education",
      "published_date": "2009",
      "isbn_10": "0132350882",
      "isbn_13": "9780132350884",
      "page_count": 464,
      "categories": ["Computers"],
      "language": "en",
      "images": { "small_thumbnail": "http://books.google.com/...", "thumbnail": "http://books.google.com/..." },
      "links": { "preview": "http://books.google.com/...", "info": "http://books.google.com/..." }
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `total_results` | An estimate of Google. It can change from one page to another |
| `description` | The summary of the book, when Google has one |
| `average_rating`, `ratings_count` | The rating of the readers, when there is one |
| `sale_info` | The price and the link of the e-book |
| `access_info` | If the book can be read online |

A field that Google does not have is empty.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Find a Book by ISBN

| Field | Value |
|-------|-------|
| Query | `isbn:9780132350884` |

---

### Example: Find the Books of an Author

| Field | Value |
|-------|-------|
| Query | `intitle:code inauthor:martin` |

---

### Example: Keep the Useful Fields

Add a **Function** node after **Google Books Search**:

```javascript
return input.results.map((book) => ({
  title: book.title,
  authors: (book.authors ?? []).join(", "),
  isbn: book.isbn_13,
  cover: book.images?.thumbnail,
}));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a book by ISBN
```

Type your own API key, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the title, the authors, the ISBN and the cover, and the **Log** node shows them.

### Common Patterns

- **Complete a list:** Google Sheets Values → Loop → Google Books Search → Google Sheets Values
- **Book form:** Webhook (ISBN) → Google Books Search → Function

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The list of results is empty

**Cause:** Google does not know this book, or the ISBN has dashes.

**Solution:** Type the ISBN with only numbers, or search by title and author.

#### The search returns only 10 books

**Cause:** The node reads the first page of Google Books.

**Solution:** Make the search more exact, or use the [Google Books](/docs/google-books-action) node with **Return All**.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Books API error: 429` | There is no API key, or its limit for the day is reached | Fill in **API Key**, or try again the next day |
| `Google Books API error: 400` | The API key or the query is wrong | Copy the key again, and check the query |
| `Search query is required` | **Query** is empty | Fill it in |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Books](/docs/google-books-action) - Work with your own shelves
- [Google Scholar](/docs/google-scholar) - Search scientific articles
- [Function](/docs/function) - Change the data with your own code
- [Google Sheets Values](/docs/google-sheets-values) - Save the books in a spreadsheet

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
