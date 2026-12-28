---
node_id: "google-fitness"
title: "Google Fitness"
description: "List, create, update and delete the data sources of Google Fit."
category: "Healthcare & Life Sciences"
subcategory: "General Healthcare"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-fit
  - fitness
  - health
  - data-source
related_nodes:
  - google-calendar
  - google-sheets-values
---

<!-- SECTION: header -->
# Google Fitness

> **Category:** Healthcare & Life Sciences | **Subcategory:** General Healthcare | **Type:** Action Node

Manage the data sources of a Google Fit account: list them, read one, create, update or delete one.

> **End of service.** Google supports the Google Fit API, REST API included, only until the end of 2026, and has accepted no new developers since May 1, 2024. Do not build a new workflow on this node. See the [Google Fit migration guide](https://developer.android.com/health-and-fitness/health-connect/migration/fit).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A data source describes where fitness data comes from: a phone, a watch or an app, and the type of data it records. The node manages these descriptions. It **does not read the steps or the heart rate** themselves.

### Use Cases

- List the devices and apps that feed a Google Fit account.
- Check that a data source exists before another step uses it.
- Remove a data source that is no longer used.

### How It Works

1. The node signs in to Google with the token.
2. It runs the chosen operation on the data sources of the user.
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
3. Enter the client id and the client secret, and select the scope `https://www.googleapis.com/auth/fitness.activity.read`, in the **Custom scope** field. To create, change or delete a data source, use `fitness.activity.write` instead.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `listDataSources` | `listDataSources`, `getDataSource`, `createDataSource`, `updateDataSource`, `deleteDataSource` |
| `userId` | `string` | No | `me` | `me` is the owner of the token |
| `dataSourceId` | `string` | No | — | Id of the data source, for get, update and delete |
| `dataSourceData` | `object` | No | — | `name`, `type`, `dataStreamName`, `device`, `application`, for create and update |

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

`listDataSources` works on the list of data sources, and the other operations on one of them.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### List the data sources

```json
{
  "operation": "listDataSources",
  "userId": "me"
}
```

### Read one data source

```json
{
  "operation": "getDataSource",
  "userId": "me",
  "dataSourceId": "{{input.dataSourceId}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: List the data sources of Google Fit
```

The workflow is **Manual Trigger -> Google Fitness -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **Fitness API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### The access is refused for a new project

Google has closed the Google Fit API to new developers. A project that did not use it before May 2024 cannot get access.

#### The list is empty

The account has no Google Fit data, or the scope does not cover the type of data you look for.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-calendar](/docs/google-calendar)
- [google-sheets-values](/docs/google-sheets-values)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
