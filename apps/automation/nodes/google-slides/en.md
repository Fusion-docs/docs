---
node_id: "google-slides"
title: "Google Slides"
description: "Create, read and update Google Slides presentations."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-slides
  - presentations
  - slides
  - google-workspace
related_nodes:
  - google-drive-search
  - google-drive-file
  - gmail
---

<!-- SECTION: header -->
# Google Slides

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Create a Google Slides presentation, read it or one of its slides, or change it with a list of edits.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation on a presentation each time it is started.

### Use Cases

- Create a presentation for each customer or each month.
- Read the text of the slides and send it to another node.
- Fill a presentation with the data of a workflow.

### How It Works

1. The node signs in to Google with the token.
2. It runs the chosen operation.
3. The answer leaves on `success`; a refusal leaves on `error`.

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
3. Enter the client id and the client secret, and select the scope **presentations**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `getPresentation` | `createPresentation`, `getPresentation`, `getPage`, `batchUpdatePresentation` |
| `presentationId` | `string` | No | — | Id of the presentation, for every operation except `createPresentation` |
| `presentationTitle` | `string` | No | — | Title of the new presentation |
| `pageObjectId` | `string` | No | — | Id of the slide, for `getPage` |
| `batchUpdateRequests` | `any` | No | — | The edits: an array, or its JSON text |

### Finding the ids

The presentation id is the part of the address between `/d/` and `/edit`:

```text
https://docs.google.com/presentation/d/PRESENTATION_ID/edit
```

The id of a slide is the `objectId` that `getPresentation` gives for it.

### Writing the edits

`batchUpdateRequests` takes the requests described in the [Google Slides API](https://developers.google.com/workspace/slides/api/reference/rest/v1/presentations/request).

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

`createPresentation` gives the whole new presentation. Shortened example:

```json
{
  "presentationId": "1AbCdEfGhIjKlMnOpQrStUvWxYz",
  "pageSize": {
    "width": { "magnitude": 9144000, "unit": "EMU" },
    "height": { "magnitude": 5143500, "unit": "EMU" }
  },
  "slides": [
    {
      "objectId": "p",
      "pageElements": [{ "objectId": "i0" }]
    }
  ]
}
```

- Use `{{input.presentationId}}` in the next node to open or change the presentation.
- A new presentation already has one slide, whose id is `p`.
- The answer is large, about 100 KB even for a new presentation, so the **Log** node shows it as **Truncated**. This is only the display; the run is successful.

`getPage` gives one slide, and `batchUpdatePresentation` gives the result of the edits.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Create a presentation

```json
{
  "operation": "createPresentation",
  "presentationTitle": "Report of {{input.month}}"
}
```

### Read a presentation

```json
{
  "operation": "getPresentation",
  "presentationId": "your-presentation-id"
}
```

### Replace a word everywhere

```json
{
  "operation": "batchUpdatePresentation",
  "presentationId": "your-presentation-id",
  "batchUpdateRequests": [
    {
      "replaceAllText": {
        "containsText": {
          "text": "CUSTOMER",
          "matchCase": true
        },
        "replaceText": "{{input.customer}}"
      }
    }
  ]
}
```

This is the simplest way to fill a model: write the words to replace in the slides, then replace them.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Create a Google Slides presentation
```

The workflow is **Manual Trigger -> Google Slides -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `No access, refresh token, API key or refresh handler callback is set`

`refreshToken` and `accessToken` are both empty. Fill `refreshToken` and run the workflow again.

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **Google Slides API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### `404 Not Found`

The id is wrong, or the account behind the token cannot open the presentation.

#### The edits are refused

One invalid request cancels the whole list. Try the requests one by one to find it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-drive-search](/docs/google-drive-search)
- [google-drive-file](/docs/google-drive-file)
- [gmail](/docs/gmail)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
