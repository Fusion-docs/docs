---
node_id: "google-big-query-job"
title: "Google BigQuery - Job"
description: "List, inspect, submit, cancel, and delete BigQuery jobs"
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
  - job
related_nodes:
  - google-big-query-project
  - google-big-query-dataset
  - google-big-query-table
  - google-big-query-query
---

<!-- SECTION: header -->
# Google BigQuery - Job

> **Category:** Databases & Memory | **Subcategory:** Data Platforms | **Type:** Action Node

Submit BigQuery jobs, such as a query, and follow, cancel or delete them.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[BigQuery](https://cloud.google.com/bigquery) is the Google Cloud service that stores and searches large tables. Each query, load, copy or export runs as a **job**. This node submits jobs and shows their state.

> ⚠️ This node returns the details of a job, **not the rows** of a query. To get rows, use the [Query](/docs/google-big-query-query) node.

### Use Cases

- Submit a long query without waiting for its rows
- Check if a job is finished
- Cancel a job that takes too long
- List the last jobs of a project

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
| `operation` | `enum` | ✅ Yes | `listJobs` | What to do, see below |
| `projectId` | `string` | ✅ Yes | — | ID of your Google Cloud project, e.g. `my-project-id`. This is not its display name |
| `jobId` | `string` | For `getJob`, `cancelJob` and `deleteJob` | — | ID of the job, from `jobReference.jobId`. Do not use the longer `id` |
| `acknowledgeRisk` | `boolean` | For `insertJob` with SQL | `false` | Confirms that you trust the SQL of the job |

### Available Operations

| Operation | What it does | Extra settings |
|---|---|---|
| `listJobs` | Lists the jobs of the project | `jobListParams` |
| `getJob` | Returns the details and the state of one job | — |
| `insertJob` | Submits a new job | `jobData` |
| `cancelJob` | Asks BigQuery to cancel a job. A finished job does not change | — |
| `deleteJob` | Deletes the record of a job. This operation was not tested, because it permanently removes the job record from the project | — |

### `jobListParams`

| Field | Type | Description |
|---|---|---|
| `allUsers` | `boolean` | List the jobs of all users, not only yours |
| `maxResults` | `number` | How many jobs to return |
| `pageToken` | `string` | The `nextPageToken` of the last answer, to get the next page |
| `stateFilter` | `array` | Only jobs in these states: `pending`, `running` or `done` |
| `projection` | `enum` | `minimal` or `full`. `full` also returns the configuration of each job |

### `jobData`

| Field | Type | Description |
|---|---|---|
| `configuration` | `object` | What the job does. See the [Google reference](https://cloud.google.com/bigquery/docs/reference/rest/v2/Job#jobconfiguration) |
| `jobReference` | `object` | Optional `projectId`, `jobId` and `location`, to choose your own job ID or the location |

> ⚠️ Never put text from a user directly in the SQL. Use [query parameters](https://cloud.google.com/bigquery/docs/parameterized-queries) for values you do not control. The node accepts one SQL statement per job.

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

**`insertJob` and `getJob`** return the job. This answer is shortened:

```json
{
  "kind": "bigquery#job",
  "id": "my-project-id:US.job_abc123",
  "configuration": {
    "query": { "query": "SELECT 1 AS number", "useLegacySql": false },
    "jobType": "QUERY"
  },
  "jobReference": { "projectId": "my-project-id", "jobId": "job_abc123", "location": "US" },
  "statistics": { "totalBytesProcessed": "0" },
  "status": { "state": "DONE" }
}
```

`status.state` is `PENDING`, `RUNNING` or `DONE`. A job that failed is also `DONE`, and has a `status.errorResult`.

**`listJobs`** returns the jobs in `jobs`. **`cancelJob`** returns the job in `job`. **`deleteJob`** should return `{ "success": true }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: Submit a Query

```json
{
  "operation": "insertJob",
  "projectId": "my-project-id",
  "acknowledgeRisk": true,
  "jobData": {
    "configuration": {
      "query": { "query": "SELECT 1 AS number", "useLegacySql": false }
    }
  }
}
```

### Example: Check a Job

```json
{
  "operation": "getJob",
  "projectId": "my-project-id",
  "jobId": "job_abc123"
}
```

### Example: List the Last 10 Finished Jobs

```json
{
  "operation": "listJobs",
  "projectId": "my-project-id",
  "jobListParams": { "maxResults": 10, "stateFilter": ["done"] }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your BigQuery jobs
```

1. Open the **Google BigQuery - Job** node and fill in `clientId`, `clientSecret` and `refreshToken`. Replace `my-project-id` with the ID of your project.
2. Save the workflow and start it.
3. Fire the **Manual Trigger**.

The **Log** node shows your jobs. If the project has none, the answer has no `jobs` list.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The rows of the query are missing

**Cause:** This node returns the job, not its rows.

**Solution:** Use the [Query](/docs/google-big-query-query) node, or set a `destinationTable` in the configuration and read that table.

#### A job is not found

**Cause:** `jobId` contains the long `id`, or the job ran outside `US` and `EU`. For other locations Google needs the location, and the node has no field for it in `getJob`.

**Solution:** Use `jobReference.jobId`. For other locations, use `listJobs`.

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
- [Google BigQuery - Dataset](/docs/google-big-query-dataset) - Create and manage datasets
- [Google BigQuery - Table](/docs/google-big-query-table) - Work with the tables of a dataset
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
