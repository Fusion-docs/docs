---
node_id: "google-big-query-dataset"
title: "Google BigQuery - Dataset"
description: "List, create, inspect, update, delete, and restore BigQuery datasets"
category: "Databases & Memory"
subcategory: "Data Platforms"
version: "1.0.1"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - integration
  - google-cloud
  - bigquery
  - dataset
related_nodes:
  - google-big-query-project
  - google-big-query-table
  - google-big-query-job
  - google-big-query-query
---

<!-- SECTION: header -->
# Google BigQuery - Dataset

> **Category:** Databases & Memory | **Subcategory:** Data Platforms | **Type:** Action Node

List, read, create, change, delete and restore the datasets of a BigQuery project.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[BigQuery](https://cloud.google.com/bigquery) is the Google Cloud service that stores and searches large tables. A **dataset** is a folder for tables inside a project. This node manages the datasets. To work with the tables, use the [Table](/docs/google-big-query-table) node.

### Use Cases

- Create a dataset before you load data
- List the datasets of a project
- Change the description or the expiration time of a dataset
- Restore a dataset that was deleted by mistake

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | Client ID of your Google OAuth client. It ends with `.apps.googleusercontent.com` |
| `clientSecret` | `string` | ✅ Yes | — | Client Secret of the same client |
| `redirectUri` | `string` | ❌ No | `http://localhost` | The redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ See below | — | Long-lived token. The node uses it to log in by itself |
| `accessToken` | `string` | ⚠️ See below | — | Short-lived token, valid for about one hour |

Fill in `refreshToken` or `accessToken`. The refresh token is the better choice, because an access token stops working after about one hour.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### How to Get the Login Values

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project. Set up the consent screen as **External**, and add your own address under **Test users**.
2. Under **Clients**, create a client of the type **Web application**. Add this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

3. Copy the **Client ID** and the **Client Secret**.
4. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
5. Enter this scope, authorize it, and exchange the code for tokens:

   ```
   https://www.googleapis.com/auth/bigquery
   ```

6. Copy the **Refresh token**. In the node, set `redirectUri` to the address of step 2.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `listDatasets` | What to do, see below |
| `projectId` | `string` | ✅ Yes | — | ID of your Google Cloud project, e.g. `my-project-id`. This is not its display name |
| `datasetId` | `string` | All except `listDatasets` | — | Name of the dataset, e.g. `sales`. Use letters, numbers and `_` |

### Available Operations

| Operation | What it does | Extra settings |
|---|---|---|
| `listDatasets` | Lists the datasets of the project | `datasetListParams` |
| `getDataset` | Returns the details of one dataset | — |
| `createDataset` | Creates an empty dataset | `datasetData` |
| `updateDataset` | Changes a dataset. Fields you leave empty stay the same | `datasetUpdateData` |
| `deleteDataset` | Deletes a dataset | — |
| `undeleteDataset` | Restores a dataset that was just deleted | — |

### `datasetListParams`

| Field | Type | Description |
|---|---|---|
| `maxResults` | `number` | How many datasets to return |
| `pageToken` | `string` | The `nextPageToken` of the last answer, to get the next page |
| `all` | `boolean` | Also list hidden datasets |
| `filter` | `string` | Filter by label, e.g. `labels.team:sales` |

### `datasetData` and `datasetUpdateData`

| Field | Type | Description |
|---|---|---|
| `friendlyName` | `string` | Display name |
| `description` | `string` | Description |
| `location` | `string` | Where the data is stored, e.g. `US` or `EU`. Only in `datasetData`, because it cannot be changed later |
| `defaultTableExpirationMs` | `string` | How long new tables are kept, in milliseconds |
| `defaultPartitionExpirationMs` | `string` | How long partitions of new tables are kept, in milliseconds |
| `labels` | `object` | Your own labels, as names and values |

> ⚠️ A restored dataset cannot be deleted again for 7 days.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer of BigQuery |
| `error` | `Error` | A setting is missing, the login failed, or BigQuery refused the request |

**`listDatasets`**

```json
{
  "kind": "bigquery#datasetList",
  "datasets": [
    {
      "kind": "bigquery#dataset",
      "id": "my-project-id:sales",
      "datasetReference": { "datasetId": "sales", "projectId": "my-project-id" },
      "location": "US",
      "type": "DEFAULT"
    }
  ]
}
```

**`getDataset`, `createDataset`, `updateDataset` and `undeleteDataset`** return the dataset. This answer is shortened:

```json
{
  "kind": "bigquery#dataset",
  "id": "my-project-id:sales",
  "datasetReference": { "datasetId": "sales", "projectId": "my-project-id" },
  "description": "Sales data",
  "creationTime": "1798461357949",
  "lastModifiedTime": "1798461485823",
  "location": "US",
  "type": "DEFAULT"
}
```

**`deleteDataset`**

```json
{ "success": true }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: Create a Dataset

```json
{
  "operation": "createDataset",
  "projectId": "my-project-id",
  "datasetId": "sales",
  "datasetData": { "location": "US" }
}
```

### Example: Change the Description

```json
{
  "operation": "updateDataset",
  "projectId": "my-project-id",
  "datasetId": "sales",
  "datasetUpdateData": { "description": "Sales data" }
}
```

### Example: Restore a Deleted Dataset

```json
{
  "operation": "undeleteDataset",
  "projectId": "my-project-id",
  "datasetId": "sales"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your BigQuery datasets
```

1. Open the **Google BigQuery - Dataset** node and fill in `clientId`, `clientSecret` and `refreshToken`. Replace `my-project-id` with the ID of your project.
2. Save the workflow and start it.
3. Fire the **Manual Trigger**.

The **Log** node shows your datasets. If the project has none, the answer has no `datasets` list.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Dataset … has been undeleted … cannot be deleted`

**Cause:** The dataset was restored less than 7 days ago. Google blocks a new deletion during this time.

**Solution:** Wait 7 days after the restore, then delete it.

#### Tables disappear after 60 days

**Cause:** The project uses the free BigQuery sandbox. New datasets get an expiration time of 60 days (`5184000000` milliseconds).

**Solution:** Turn on billing for the project if you need to keep tables longer.

#### `invalid_grant`

**Cause:** The refresh token has expired or was revoked. In **Testing** mode it lasts 7 days.

**Solution:** Create a new refresh token in the OAuth Playground.

#### The login is refused

**Cause:** `clientId`, `clientSecret` and `refreshToken` do not belong together, or `redirectUri` is not the one saved in the client.

**Solution:** Copy the three values again from the same client, and check `redirectUri`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google BigQuery - Project](/docs/google-big-query-project) - Find the ID of your projects
- [Google BigQuery - Table](/docs/google-big-query-table) - Work with the tables of a dataset
- [Google BigQuery - Job](/docs/google-big-query-job) - Submit and follow jobs
- [Google BigQuery - Query](/docs/google-big-query-query) - Run queries

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-28 | Tested the node, corrected the category, and added the missing sections and an example workflow |
| 1.0.0 | 2026-08-10 | Initial documentation |

<!-- /SECTION: changelog -->
