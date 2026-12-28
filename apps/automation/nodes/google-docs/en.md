---
node_id: "google-docs"
title: "Google Docs"
description: "Create, read and update Google Docs documents."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-docs
  - documents
  - text
  - google-workspace
related_nodes:
  - google-drive-file
  - google-drive-search
  - gmail
---

<!-- SECTION: header -->
# Google Docs

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Create a Google Docs document, read its content, or change it with a list of edits.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation on a Google Docs document each time it is started.

### Use Cases

- Create a document for each new project or customer.
- Read a document and send its text to another node.
- Add text to a report from the data of a workflow.

### How It Works

1. The node signs in to Google with the token.
2. It creates, reads or updates the document.
3. The answer leaves on `success`; a refusal leaves on `error`.

To find a document by its name, use [Google Drive - Search](/docs/google-drive-search) first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id from Google Cloud Console |
| `clientSecret` | `string` | Yes | — | OAuth client secret of the same client |
| `redirectUri` | `string` | No | `http://localhost` | Redirect URI registered on the OAuth client |
| `refreshToken` | `string` | Yes\* | — | Refresh token; the node uses it to get a new access token |
| `accessToken` | `string` | No\* | — | Access token, to use instead of the refresh token |

> **A token is required, even though the form says otherwise.** The form shows `RefreshToken` and `AccessToken` as **(Optional)** because either one is enough, but the node does not work with both empty. The client id and the client secret identify the application; only the token gives access to a Google account. Fill `refreshToken`: an access token expires quickly.

### Getting the token

1. In Google Cloud Console, enable the API of this service and create an OAuth client.
2. In Fusion Automation, open **Google token helper** in the left menu. Register the redirect URI it shows on your OAuth client.
3. Enter the client id and the client secret, and select the scope **documents**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `getDocument` | `createDocument`, `getDocument` or `batchUpdateDocument` |
| `documentId` | `string` | No | — | Id of the document, for `getDocument` and `batchUpdateDocument` |
| `documentTitle` | `string` | No | — | Title of the new document, for `createDocument` |
| `suggestionsViewMode` | `select` | No | — | How to show the suggested edits: `DEFAULT_FOR_CURRENT_ACCESS`, `SUGGESTIONS_INLINE`, `PREVIEW_SUGGESTIONS_ACCEPTED`, `PREVIEW_WITHOUT_SUGGESTIONS` |
| `batchUpdateRequests` | `string` | No | — | The edits, as the JSON text of an array |

### Finding the document id

The id is the part of the address between `/d/` and `/edit`:

```text
https://docs.google.com/document/d/DOCUMENT_ID/edit
```

### Writing the edits

`batchUpdateRequests` takes the array of requests described in the [Google Docs API](https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/request). It is **text**, not an object. Positions start at `1`, which is the beginning of the body.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

`createDocument` and `getDocument` return the document itself, without a wrapper object. Shortened, it looks like this:

```json
{
  "title": "fusion-test",
  "body": {
    "content": [
      { "startIndex": 1, "endIndex": 2, "paragraph": { "elements": [{ "textRun": { "content": "\n" } }] } }
    ]
  },
  "documentId": "your-document-id"
}
```

The text is split into paragraphs and elements inside `body.content`. Even an empty document gives a long answer, because the styles are included, so the Log node may show it as text and shorten it. `batchUpdateDocument` gives the result of the edits, not the new text.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read a document

```json
{
  "operation": "getDocument",
  "documentId": "your-document-id"
}
```

### Create a document

```json
{
  "operation": "createDocument",
  "documentTitle": "Report of {{input.date}}"
}
```

The new document is empty. Add its text with `batchUpdateDocument`.

### Add text at the beginning

```json
{
  "operation": "batchUpdateDocument",
  "documentId": "your-document-id",
  "batchUpdateRequests": "[{\"insertText\":{\"location\":{\"index\":1},\"text\":\"Hello\\n\"}}]"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a Google Docs document
```

The workflow is **Manual Trigger -> Google Docs -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `No access, refresh token, API key or refresh handler callback is set`

`refreshToken` and `accessToken` are both empty. The form does not mark them as required, but the node needs one of them. Fill `refreshToken` and run the workflow again.

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **Google Docs API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### `404 Not Found`

The id is wrong, or the account behind the token cannot open the document. Copy the id from the address, and share the document with that account.

#### The edits are refused

Check that `batchUpdateRequests` is a valid JSON array and that each `index` exists in the document. An empty document only accepts index `1`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-drive-file](/docs/google-drive-file)
- [google-drive-search](/docs/google-drive-search)
- [gmail](/docs/gmail)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
