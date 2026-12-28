---
node_id: "google-genomics"
title: "Google Genomics"
description: "Run genomics pipelines with the legacy Google Genomics API."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - genomics
  - pipelines
  - legacy
  - bioinformatics
related_nodes:
  - ncbi-gene
  - google-cloud-storage
---

<!-- SECTION: header -->
# Google Genomics

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Run genomics pipelines with the legacy Google Genomics API.

> ⚠️ **The service behind this node was closed.** Google Genomics became Cloud Life Sciences, which was [discontinued on 8 July 2025](https://docs.seqera.io/platform-enterprise/25.1/compute-envs/google-cloud-lifesciences). Its replacement is Google Cloud Batch. The node was not tested, and it may not work at all.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Genomics** node was made to start genomics pipelines and to follow their long-running operations.

### Use Cases

- Keep a record of how an older workflow was set up
- Prepare the move to Google Cloud Batch

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | OAuth 2.0 client ID |
| `clientSecret` | `string` | ✅ Yes | — | OAuth 2.0 client secret |
| `redirectUri` | `string` | ❌ No | `http://localhost` | Redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ Depends | — | Token used to get new access tokens |
| `accessToken` | `string` | ⚠️ Depends | — | Token used to call the API |

Fill in `refreshToken` or `accessToken`. To get them, follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) with an account that has the needed permissions.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `listOperations` | `runPipeline`, `listOperations`, `getOperation` or `cancelOperation` |
| `operationFilters` | `object` | ❌ No | — | Filters of `listOperations` |

| Filter | Description |
|---|---|
| `name` | Parent resource, e.g. `projects/your-project-id` |
| `filter` | Filter expression |
| `pageSize` | Number of results per page |
| `pageToken` | Token of the next page |

The fields of the other operations were not checked.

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
| `success` | `object` | The answer of the API |
| `error` | `Error` | The request failed or a setting is wrong |

No answer was received in Fusion.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Operations (legacy)

```json
{
  "operation": "listOperations",
  "operationFilters": {
    "name": "projects/your-project-id",
    "pageSize": 10
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List pipeline operations (legacy API)
```

1. Check first that the node calls an API that still exists.
2. Open the node and fill in `clientId`, `clientSecret` and `refreshToken` or `accessToken`.
3. Put your project in `operationFilters.name`.
4. Save, start the workflow and fire the **Manual Trigger**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The API is not found

**Cause:** The legacy Genomics / Life Sciences API is closed.

**Solution:** Use Google Cloud Batch. The node needs to be updated by its developers.

#### The request is refused for authentication

**Cause:** A token is missing, expired or revoked, or the account lacks a permission.

**Solution:** Create a new token and check the roles of the account.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NCBI Gene](/docs/ncbi-gene) - Search genes at NCBI
- [Google Cloud Storage](/docs/google-cloud-storage) - Store input and output files

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
