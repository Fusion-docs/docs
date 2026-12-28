---
node_id: "google-kms-inventory"
title: "Google KMS Inventory"
description: "List Cloud KMS keys and find the resources they protect."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - kms
  - encryption-keys
  - audit
  - inventory
related_nodes:
  - google-cloud-storage
  - schedule-trigger
---

<!-- SECTION: header -->
# Google KMS Inventory

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

List Cloud KMS keys and find the resources they protect.

> ⚠️ **This node was not tested.** Cloud KMS needs billing enrollment, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google KMS Inventory** node reads information about the keys of Google Cloud Key Management Service and about the resources they protect. It does not encrypt anything and does not change keys.

### Use Cases

- Audit the keys of a project
- See what depends on a key before you change it
- Build a key report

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

Fill in `refreshToken` or `accessToken`. To get them, follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) with an account that has the needed permissions. The role **Cloud KMS Viewer** is enough to list keys.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `listCryptoKeys` | What to read. See the list below |
| `project` | `string` | ⚠️ Depends | — | Google Cloud project ID. Google needs it to list keys |

| Operation | What it does |
|---|---|
| `listCryptoKeys` | Lists the keys of a project |
| `getProtectedResourcesSummary` | Counts the resources protected by one key |
| `searchProtectedResources` | Finds the resources protected by one key |

The fields of the last two operations were not checked. See the [KMS Inventory API](https://docs.cloud.google.com/kms/docs/reference/inventory/rest) and the [prices](https://cloud.google.com/kms/pricing).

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
| `success` | `object` | The keys or the protected resources |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. According to Google, inventory data can be a little out of date.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Keys

```json
{
  "operation": "listCryptoKeys",
  "project": "your-project-id"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the KMS keys of a project
```

1. Enable the Cloud KMS Inventory API in your project.
2. Open the node and fill in `clientId`, `clientSecret` and `refreshToken` or `accessToken`.
3. Put your project ID in `project`.
4. Save, start the workflow and fire the **Manual Trigger**.
5. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The request is refused for authentication

**Cause:** A token is missing, expired or revoked, or the account lacks a permission.

**Solution:** Create a new token and check the roles of the account.

#### The API is refused

**Cause:** The API is not enabled, or billing is missing.

**Solution:** Enable the API and check the billing of the project.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Cloud Storage](/docs/google-cloud-storage) - Work with buckets and objects
- [Schedule Trigger](/docs/schedule-trigger) - Run an inventory at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
