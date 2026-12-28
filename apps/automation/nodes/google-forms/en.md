---
node_id: "google-forms"
title: "Google Forms"
description: "Create, read and update Google Forms, and read their responses."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-forms
  - forms
  - survey
  - responses
related_nodes:
  - google-sheets-values
  - google-drive-search
  - gmail
---

<!-- SECTION: header -->
# Google Forms

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Create and change a Google Form, and read the responses people have sent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation on a Google Form each time it is started.

### Use Cases

- Read the new responses of a form and save them in a sheet.
- Create a form for each event or training.
- Send an alert when a response needs an answer.

### How It Works

1. The node signs in to Google with the token.
2. It runs the chosen operation on the form.
3. The answer leaves on `success`; a refusal leaves on `error`.

The node does not wait for new responses. To follow a form, start the workflow on a schedule.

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
3. Enter the client id and the client secret, and select the scope **forms.body**, and **forms.responses.readonly** to read the responses.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `getForm` | `createForm`, `getForm`, `updateForm`, `batchUpdateForm`, `listResponses`, `getResponse` |
| `formId` | `string` | No | — | Id of the form, for every operation except `createForm` |
| `formTitle` | `string` | No | — | Title of the new form, for `createForm` |
| `documentTitle` | `string` | No | — | Name of the file in Google Drive |
| `formData` | `string` | No | — | The changes, as JSON text, for the update operations |
| `responseId` | `string` | No | — | Id of one response, for `getResponse` |
| `responseFilters` | `object` | No | — | `filter`, `pageSize` and `pageToken`, for `listResponses` |

### Finding the form id

Open the form in **edit** mode. The id is the part of the address between `/d/` and `/edit`:

```text
https://docs.google.com/forms/d/FORM_ID/edit
```

The public link, which contains `/d/e/`, holds another id that the API does not accept.

### Changing a form

`formData` is **text** that holds JSON, in the format of the [Google Forms API](https://developers.google.com/workspace/forms/api/reference/rest/v1/forms/batchUpdate).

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

`createForm` and `getForm` return the form itself, without a wrapper object:

```json
{
  "formId": "your-form-id",
  "info": { "title": "fusion-test", "documentTitle": "Untitled form" },
  "responderUri": "https://docs.google.com/forms/d/e/.../viewform"
}
```

`title` is what people see at the top of the form, and `documentTitle` is the name of the file in Google Drive. When `documentTitle` is empty, Google gives the file a default name, in the language of the account. `listResponses` works on a page of responses, and `getResponse` on one of them. In the Google Forms API, the answers are grouped by question id, not by the text of the question: read the form once with `getForm` to match them.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read a form

```json
{
  "operation": "getForm",
  "formId": "your-form-id"
}
```

### Read the responses

```json
{
  "operation": "listResponses",
  "formId": "your-form-id",
  "responseFilters": {
    "pageSize": 50
  }
}
```

### Read the responses received after a date

```json
{
  "operation": "listResponses",
  "formId": "your-form-id",
  "responseFilters": {
    "filter": "timestamp >= 2026-12-01T00:00:00Z"
  }
}
```

### Create a form

```json
{
  "operation": "createForm",
  "formTitle": "Customer satisfaction",
  "documentTitle": "Customer satisfaction 2026"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a Google Form
```

The workflow is **Manual Trigger -> Google Forms -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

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

Enable the **Google Forms API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### `404 Not Found`

The id comes from the public link, or the account behind the token cannot open the form. Take the id from the edit address.

#### The form opens but the responses are refused

The token was made without **forms.responses.readonly**. Create a new token with both scopes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-sheets-values](/docs/google-sheets-values)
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
