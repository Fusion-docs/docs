---
node_id: "google-kms-inventory"
title: "Google KMS Inventory node"
description: "The Google KMS Inventory node retrieves metadata about cryptographic keys managed by Google Cloud Key Management Service (Cloud KMS) and the resources they protect."
category: "Web Search & Information"
subcategory: "Search & Reference"
language: "en"
---

# Google KMS Inventory node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google KMS Inventory node retrieves metadata about cryptographic keys managed by Google Cloud Key Management Service (Cloud KMS) and the resources they protect. It supports key inventory, security auditing and dependency assessment without performing encryption or modifying keys.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-kms-inventory |
| Documentation status | Partially complete — live execution pending |

### Available operations

| Operation | Purpose |
|---|---|
| listCryptoKeys | List Cloud KMS cryptographic keys in a Google Cloud project. |
| getProtectedResourcesSummary | Retrieve aggregate information about resources protected by a specified key. |
| searchProtectedResources | Find metadata for resources protected by a specified key within an authorized project or organization. |

Operations match the supplied selector and the [Google KMS Inventory API reference](https://docs.cloud.google.com/kms/docs/reference/inventory/rest). The summary and search fields are not visible in the supplied form; their node-level names and mapping require confirmation.

### Billing and access requirements

Google requires Cloud KMS billing enrollment before use. Its pricing distinguishes active key versions, cryptographic operations and free administrative key operations. Creating or retaining test keys can incur charges, even if the inventory request itself does not perform cryptography. Use an existing approved project and keys to avoid unnecessary resources; consult [Cloud KMS pricing](https://cloud.google.com/kms/pricing).

### Inventory use cases

- Audit key inventory across project locations.
- Review key dependencies before an authorized key lifecycle change.
- Generate read-only key and protected-resource inventory reports.

Key inventory responses contain metadata; the node is not intended to expose raw private key material. Treat project and resource identifiers as sensitive operational information.

## 2. Configuration

The supplied node form is configured for listCryptoKeys. The fields below reflect the visible interface, not inferred parameters for other operations.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the inventory task. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| redirectUri | No | OAuth callback URI. Default: http://localhost. |
| refreshToken | No | OAuth credential used to request a new access token. |
| accessToken | No | OAuth access token for authorized API requests. |
| operation | Selector | Select the inventory action. Displayed: listCryptoKeys. |
| project | No | Target Google Cloud project identifier; required by the underlying list API. |

The node supports expression mode for parameters. The Google API expects a parent resource in projects/PROJECT_ID format; how the node transforms its project field must be verified.

### Prerequisites

- A company-approved Google Cloud project with KMS billing enrollment and an existing test key, if available.
- Enable the Cloud KMS Inventory API in the appropriate project.
- Use authorized OAuth credentials, an approved redirect URI, and appropriate access tokens.
- Grant the read-only Cloud KMS Viewer role (roles/cloudkms.viewer), or a narrower role with the required cloudkms.cryptoKeys.list permission.

References: [View keys by project](https://docs.cloud.google.com/kms/docs/view-keys-by-project); [list method](https://docs.cloud.google.com/kms/docs/reference/inventory/rest/v1/projects.cryptoKeys/list).

### Other operation requirements

The Google API requires a full CryptoKey resource name for the protected-resource summary, and a key plus a project or organization scope for protected-resource search. Check the node’s operation-specific form and required IAM permissions before configuring these actions.

See [summary method](https://docs.cloud.google.com/kms/docs/reference/inventory/rest/v1/projects.locations.keyRings.cryptoKeys/getProtectedResourcesSummary) and [search method](https://docs.cloud.google.com/kms/docs/reference/inventory/rest/v1/projects.protectedResources/search).

## 3. Example workflow and validation

```fusion-workflow
src: example.workflow.json
```

Objective: list existing keys in an authorized test project without creating, rotating, or deleting any keys.

| Manual Trigger | Google KMS Inventory |
|---|---|
| Start execution on demand. | listCryptoKeys — retrieve project key metadata. |

### Example configuration

| Field | Value |
|---|---|
| Label | KMS-List-Crypto-Keys |
| Description | Retrieve key inventory for a test project. |
| clientId / clientSecret | Authorized OAuth credentials; secure storage. |
| redirectUri | Authorized OAuth redirect URI. |
| refreshToken / accessToken | Authorized token(s), as applicable. |
| operation | listCryptoKeys |
| project | PROJECT_ID — approved target project. |

### Execution steps

1. Connect a Manual Trigger to the Google KMS Inventory node.
2. Select listCryptoKeys, fill in the project and authorized credentials, and save the workflow.
3. Execute the workflow and compare the returned inventory against the Google Cloud console. Capture the exact node response and any errors.

### Expected result

An authorized API call returns a collection of CryptoKey metadata (possibly empty), with a continuation token if further results exist. Google notes that inventory data is based on snapshots and may be temporarily out of date. The Fusion Automation output schema and pagination behavior remain unverified.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid project and authorization | Key metadata or empty collection. |
| Invalid or expired credentials | Authentication rejected or refreshed. |
| Missing IAM permission | Access denied. |
| API disabled / billing prerequisite unmet | Provider may reject the request. |
| Protected-resource operations | Pending: verify scope, key fields and permissions. |

Done partiel — documentation and proposed workflow completed. Live validation is pending on an approved KMS-enabled project; billing enrollment and potentially billable key resources must be considered.
