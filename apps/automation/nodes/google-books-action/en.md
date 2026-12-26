---
node_id: "google-books-action"
title: "Google Books"
description: "Manage your Google Books shelves, search books and read a book."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-books
  - books
  - bookshelf
  - library
related_nodes:
  - google-books-search
  - function
  - loop
  - google-sheets-values
---

<!-- SECTION: header -->
# Google Books

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Work with the books and the shelves of [Google Books](https://books.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A shelf is a list of books in your Google account, such as "Favorites" or "To read". This node reads your shelves, and adds, moves or removes books.

### How the Node Works

1. The node signs in to Google with **Client ID**, **Client Secret** and **Refresh Token**. It gets a new access token at each run.
2. It reads **Resource** and **Operation**, then the fields of this operation.
3. It calls the Google Books API: your shelves (My Library), the public shelves of another person, or the catalogue of Google Books.
4. For a `Get Many`, it reads the pages of Google, 40 books at a time, until **Limit**, or until the end with **Return All**.
5. The node gives the answer of Google on the `success` output. When Google refuses, the reason goes to the `error` output.

### Key Features

- **Shelves:** List them, or read one
- **Books of a shelf:** Add, move, remove, list, or remove all
- **Catalogue:** Search books, or read one book

### Use Cases

- Add a book to "To read" from a form
- Save the list of the books that you have read
- Search a book and put it on a shelf

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Google Books** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Google Books** node. Fill in **Client ID**, **Client Secret** and **Refresh Token**. In **Resource**, choose `Bookshelf`, then the operation `Get Many`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your shelves.

### Get Your Google Keys

1. In the [Google Cloud Console](https://console.cloud.google.com), choose or create a project. In **APIs & Services → Library**, turn on **Books API**.
2. Set up the **OAuth consent screen**. While its status is `Testing`, add your own Google address to the test users.
3. In **APIs & Services → Credentials**, create an **OAuth client ID** of type **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the client ID and the client secret.
4. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
5. In **Step 1**, type the scope `https://www.googleapis.com/auth/books`, click **Authorize APIs** and sign in with your Google account. In **Step 2**, click **Exchange authorization code for tokens**, then copy the **Refresh token**.

While the consent screen is in `Testing`, a refresh token stops working after 7 days. Publish the app to keep it longer.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Client ID | `clientId` | `string` | ✅ Yes | — | The OAuth client ID |
| Client Secret | `clientSecret` | `string` | ✅ Yes | — | The OAuth client secret |
| Refresh Token | `refreshToken` | `string` | ✅ Yes | — | The refresh token of your Google account |
| Resource | `resource` | `string` | ✅ Yes | — | `Bookshelf`, `Bookshelf Volume` or `Volume` |
| Operation | `bookshelfOperation`, `bookshelfVolumeOperation` or `volumeOperation` | `string` | ✅ Yes | — | What to do: see the table below |

### Operations

| Resource | Operation | What it does | Fields to fill in |
|----------|-----------|--------------|-------------------|
| `Bookshelf` | `Get` | Read a shelf | **Bookshelf ID** |
| `Bookshelf` | `Get Many` | List the shelves | **Return All** or **Limit** |
| `Bookshelf Volume` | `Add` | Add a book to a shelf | **Bookshelf ID**, **Volume ID** |
| `Bookshelf Volume` | `Move` | Change the place of a book on a shelf | **Bookshelf ID**, **Volume ID**, **Volume Position** |
| `Bookshelf Volume` | `Remove` | Remove a book from a shelf | **Bookshelf ID**, **Volume ID** |
| `Bookshelf Volume` | `Clear` | Remove all the books of a shelf | **Bookshelf ID** |
| `Bookshelf Volume` | `Get Many` | List the books of a shelf | **Bookshelf ID**, **Return All** or **Limit** |
| `Volume` | `Get` | Read a book | **Volume ID** |
| `Volume` | `Get Many` | Search books | **Search Query**, **Return All** or **Limit** |

### Shelves

These fields are for `Bookshelf` and `Bookshelf Volume`.

| Field in the form | Type | Required | Default | Description |
|-------------------|------|----------|---------|-------------|
| My Library | `string` | ❌ No | `true` | `true` for your own shelves, `false` for the public shelves of another person |
| User ID | `string` | When **My Library** is `false` | — | The number of the other person |
| Bookshelf ID | `string` | For all, except `Bookshelf` → `Get Many` | — | The number of the shelf: see the table below |
| Volume ID | `string` | For `Add`, `Move`, `Remove` | — | The ID of the book: `zyTCAlFPjgYC` |
| Volume Position | `number` | For `Move` | — | The new place. `0` is the first |

| Bookshelf ID | Shelf |
|--------------|-------|
| `0` | Favorites |
| `1` | Purchased |
| `2` | To read |
| `3` | Reading now |
| `4` | Have read |
| `5` | Reviewed |
| `6` | Recently viewed |
| `7` | My eBooks |
| `8` | Books for you |
| More than `1000` | The shelves that you created |

You can only change your own shelves. The **User ID** is in the address of a public library: `https://books.google.com/books?uid=112233445566778899`.

### Books

These fields are for `Volume`.

| Field in the form | Type | Required | Default | Description |
|-------------------|------|----------|---------|-------------|
| Volume ID | `string` | For `Get` | — | The ID of the book, from a search |
| Search Query | `string` | For `Get Many` | — | Words, or `intitle:`, `inauthor:`, `subject:`, `isbn:`. Example: `intitle:clean code` |

### Number of Results

These fields are for each `Get Many`.

| Field in the form | Type | Required | Default | Description |
|-------------------|------|----------|---------|-------------|
| Return All | `string` | ❌ No | — | `true` returns all the results, `false` stops at **Limit** |
| Limit | `number` | ❌ No | `40` | The number of results to return |

### Find the ID of a Book

Each book of Google Books has an ID, such as `zyTCAlFPjgYC`. To find it:

- Run `Volume` → `Get Many` with a search: the ID of each book is in `items[].id`.
- Or open the book on [Google Books](https://books.google.com): the address has `id=` followed by the ID, as in `https://books.google.com/books?id=zyTCAlFPjgYC`.

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, after a **Google Books Search** node: `outputs.Google Books Search.success.results.0.id` in **Volume ID**.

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
| `success` | `object` | The answer of Google Books |
| `error` | `Error` | A field is missing, or Google refused the request |

### Output Structure

**`Bookshelf` → `Get Many`:**

```json
{
  "kind": "books#bookshelves",
  "items": [
    { "kind": "books#bookshelf", "id": 0, "title": "Favorites", "access": "PUBLIC", "volumeCount": 3 },
    { "kind": "books#bookshelf", "id": 2, "title": "To read", "access": "PRIVATE", "volumeCount": 12 }
  ]
}
```

**`Bookshelf` → `Get`:** one shelf, with the same fields.

**`Volume` → `Get Many` and `Bookshelf Volume` → `Get Many`:**

```json
{
  "kind": "books#volumes",
  "totalItems": 1,
  "items": [
    {
      "id": "zyTCAlFPjgYC",
      "volumeInfo": {
        "title": "The Google Story",
        "authors": ["David A. Vise", "Mark Malseed"],
        "publishedDate": "2005-11-15",
        "pageCount": 207,
        "categories": ["Browsers (Computer programs)"],
        "language": "en"
      }
    }
  ]
}
```

**`Volume` → `Get`:** one book, with the same fields.

**`Add`, `Move`, `Remove` and `Clear`:** Google returns an empty answer when it is done.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Add a Book to "To Read"

| Field | Value |
|-------|-------|
| Resource | `Bookshelf Volume` |
| Operation | `Add` |
| Bookshelf ID | `2` |
| Volume ID | `zyTCAlFPjgYC` |

---

### Example: List the Books That You Have Read

| Field | Value |
|-------|-------|
| Resource | `Bookshelf Volume` |
| Operation | `Get Many` |
| Bookshelf ID | `4` |
| Return All | `true` |

---

### Example: Search Five Books

| Field | Value |
|-------|-------|
| Resource | `Volume` |
| Operation | `Get Many` |
| Search Query | `subject:cooking` |
| Return All | `false` |
| Limit | `5` |

The ID of each book is in `items[0].id`, `items[1].id`, and so on.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the books of a Google Books shelf
```

Fill in your own keys, then start the workflow and click the **Manual Trigger**. **Google Books** reads the shelf "To read", the **Function** node keeps the title and the authors, and the **Log** node shows them.

### Common Patterns

- **Add from a form:** Webhook → Google Books (`Volume` → `Get Many`) → Google Books (`Add`)
- **Save a shelf:** Schedule Trigger → Google Books (`Bookshelf Volume` → `Get Many`) → Function → Google Sheets Values

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### `items` is missing in the result

**Cause:** The shelf is empty, or the search found no book.

**Solution:** In a **Function** node, use `input.items ?? []`.

#### The shelf of another person is not found

**Cause:** Only public shelves can be read.

**Solution:** Ask this person to make the shelf public in Google Books.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `invalid_client` | **Client ID** or **Client Secret** is wrong | Copy them again from the Google Cloud Console |
| `invalid_grant` | The refresh token is expired or was made with another client | Create a new refresh token |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Books Search](/docs/google-books-search) - Search books with only an API key
- [Function](/docs/function) - Change the data with your own code
- [Loop](/docs/loop) - Repeat steps for each item
- [Google Sheets Values](/docs/google-sheets-values) - Save the books in a spreadsheet

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
