---
node_id: "google-tag-manager"
title: "Google Tag Manager"
description: "Read the accounts, containers, workspaces, tags, triggers and variables of Google Tag Manager."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-tag-manager
  - gtm
  - tags
  - tracking
  - analytics
related_nodes:
  - google-big-query-query
  - google-sheets-values
---

<!-- SECTION: header -->
# Google Tag Manager

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read the content of Google Tag Manager: accounts, containers, workspaces, tags, triggers and variables.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads one level of Google Tag Manager each time it is started. It **does not change anything**: all its operations are `list`, `get` or `lookup`.

### Use Cases

- List the tags of a site for an audit.
- Save a copy of the settings of a container in a sheet.
- Check that a tag exists before a campaign starts.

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
3. Enter the client id and the client secret, and select the scope **tagmanager.readonly**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `listAccounts` | What to read, see the table below |
| `accountPath` | `string` | No | — | `accounts/ACCOUNT_ID` |
| `containerPath` | `string` | No | — | `accounts/ACCOUNT_ID/containers/CONTAINER_ID` |
| `workspacePath` | `string` | No | — | `accounts/ACCOUNT_ID/containers/CONTAINER_ID/workspaces/WORKSPACE_ID` |
| `destinationId` | `string` | No | — | For example `AW-123456789` |
| `tagPath`, `triggerPath`, `variablePath` | `string` | No | — | Full path of the tag, the trigger or the variable |

| Operation | Field to fill |
|-----------|---------------|
| `listAccounts` | None |
| `getAccount`, `listContainers` | `accountPath` |
| `getContainer`, `listWorkspaces` | `containerPath` |
| `lookupContainer` | `destinationId` |
| `getWorkspace`, `listTags`, `listTriggers`, `listVariables` | `workspacePath` |
| `getTag`, `getTrigger`, `getVariable` | `tagPath`, `triggerPath`, `variablePath` |

### Going down the levels

Each level needs the path of the one above. Start with `listAccounts`, take a path from the answer, and use it in the next operation. The `GTM-XXXXXXX` code shown on a site is not a path.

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

The `list` operations give the elements of one level, and the `get` operations one element. In the Google Tag Manager API, each element carries its `path`, which is the value to use in the next operation.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### List the accounts

```json
{
  "operation": "listAccounts"
}
```

### List the containers of an account

```json
{
  "operation": "listContainers",
  "accountPath": "accounts/123456"
}
```

### List the tags of a workspace

```json
{
  "operation": "listTags",
  "workspacePath": "accounts/123456/containers/7890/workspaces/2"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: List the Google Tag Manager accounts
```

The workflow is **Manual Trigger -> Google Tag Manager -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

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

Enable the **Tag Manager API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### `listAccounts` gives `{}`

The call is successful, but there is nothing to list: the answer is an empty object, not an empty list. The Google account behind the token has no access to Google Tag Manager, or has no account there yet.

#### `404` or an invalid path

Write the full path, starting with `accounts/`, and take it from the answer of the operation above.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-big-query-query](/docs/google-big-query-query)
- [google-sheets-values](/docs/google-sheets-values)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
