---
node_id: "google-big-query-project"
title: "Google BigQuery - Project"
description: "List BigQuery projects and get a project's service account"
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
  - project
related_nodes:
  - google-big-query-dataset
  - google-big-query-table
  - google-big-query-job
  - google-big-query-query
---

<!-- SECTION: header -->
# Google BigQuery - Project

> **Category:** Databases & Memory | **Subcategory:** Data Platforms | **Type:** Action Node

List the Google Cloud projects you can use with BigQuery, or get the BigQuery service account of a project.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[BigQuery](https://cloud.google.com/bigquery) is the Google Cloud service that stores and searches large tables. Everything in it belongs to a **project**. The other BigQuery nodes need the ID of that project, and this node finds it.

### Use Cases

- Find the project ID that the other BigQuery nodes need
- Check that your Google login works
- Get the service account that needs access to an encryption key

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
| `operation` | `enum` | ✅ Yes | `listProjects` | `listProjects` or `getServiceAccount` |
| `projectId` | `string` | For `getServiceAccount` | — | ID of the project, e.g. `my-project-id`. This is not its display name |

### Available Operations

| Operation | What it does |
|---|---|
| `listProjects` | Lists the projects your account can use |
| `getServiceAccount` | Returns the email address of the service account that BigQuery uses for encryption keys |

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

**`listProjects`**

```json
{
  "kind": "bigquery#projectList",
  "etag": "N7d0BExample==",
  "projects": [
    {
      "kind": "bigquery#project",
      "id": "my-project-id",
      "numericId": "123456789012",
      "projectReference": { "projectId": "my-project-id" },
      "friendlyName": "My Project"
    }
  ],
  "totalItems": 1
}
```

Use `projects[0].projectReference.projectId` in the other BigQuery nodes.

**`getServiceAccount`**

```json
{
  "kind": "bigquery#getServiceAccountResponse",
  "email": "bq-123456789012@bigquery-encryption.iam.gserviceaccount.com"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: List Your Projects

```json
{ "operation": "listProjects" }
```

### Example: Get the Service Account

```json
{ "operation": "getServiceAccount", "projectId": "my-project-id" }
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your BigQuery projects
```

1. Open the **Google BigQuery - Project** node and fill in `clientId`, `clientSecret` and `refreshToken`.
2. Save the workflow and start it.
3. Fire the **Manual Trigger**.

The **Log** node shows your projects.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Project ID is required`

**Cause:** `getServiceAccount` was used without `projectId`.

**Solution:** Fill in `projectId`. Run `listProjects` to find it.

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

- [Google BigQuery - Dataset](/docs/google-big-query-dataset) - Create and manage datasets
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
