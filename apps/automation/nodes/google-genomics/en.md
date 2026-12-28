---
node_id: "google-genomics"
title: "Google Genomics node"
description: "The Google Genomics node is intended to submit genomics processing pipelines and manage their long-running operations through the legacy Google Cloud Genomics API."
category: "Web Search & Information"
subcategory: "Search & Reference"
language: "en"
---

# Google Genomics node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Genomics node is intended to submit genomics processing pipelines and manage their long-running operations through the legacy Google Cloud Genomics API.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-genomics |
| Documentation status | Partially complete — service compatibility pending |

### Available operations

| Operation | Purpose |
|---|---|
| runPipeline | Submit a pipeline for remote execution. |
| listOperations | List matching pipeline operations. |
| getOperation | Retrieve the status and details of an operation. |
| cancelOperation | Request cancellation of an existing operation. |

Operation names are confirmed from the supplied selector. The underlying endpoint, API version and operation-specific fields other than listOperations have not been verified.

### Service lifecycle and billing

Google Genomics was renamed Cloud Life Sciences (see [Google Cloud service summary](https://cloud.google.com/terms/services/index-20240312)). Cloud Life Sciences was discontinued on 8 July 2025; Google Cloud Batch is the replacement, as documented in the [Seqera service lifecycle notice](https://docs.seqera.io/platform-enterprise/25.1/compute-envs/google-cloud-lifesciences). The node’s advertised legacy API requires backend review before live testing.

A supported replacement pipeline can consume billable compute, storage and networking resources. Batch itself has no additional service fee; see [Google Cloud Batch pricing](https://cloud.google.com/batch/pricing). Enabling billing alone will not restore an obsolete endpoint. The example below is read-only and is not evidence that the legacy API remains available.

### Technical recommendation

Confirm which API and version the node invokes. If it still uses the discontinued service, migrate or replace the integration with a supported Batch implementation, then update the node documentation and perform functional tests.

## 2. Configuration

The supplied node form is configured for listOperations. All visible fields are documented here; other operations may reveal additional fields.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the workflow task. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| redirectUri | No | OAuth callback URI. Default: http://localhost. |
| refreshToken | No | Credential used to request a new access token. |
| accessToken | No | OAuth access token for authorized API calls. |
| operation | Selector | Select the action. Displayed: listOperations. |
| operationFilters | No | Group containing list filters and pagination. |

### Operation filters

| Nested parameter | Purpose |
|---|---|
| name | Parent resource name. Historical v2alpha1 example: projects/PROJECT_ID. |
| filter | Filter expression for selecting operations; syntax depends on the API version. |
| pageSize | Maximum requested number of operations per page. |
| pageToken | Continuation token from a previous list response. |

The list filter descriptions follow the historical [Google Genomics v2alpha1 client reference](https://googleapis.dev/ruby/google-api-client/v0.27.1/Google/Apis/GenomicsV2alpha1/GenomicsService.html). The form marks these fields optional; runtime requirements may differ. Expression mode is available for parameters.

### Prerequisites for future validation

- A supported backend endpoint and a company-approved Google Cloud project.
- Authorized OAuth credentials and the permissions required to list operations.
- An approved billing-enabled project for pipeline execution that consumes cloud resources.

## 3. Example workflow and validation

```fusion-workflow
src: example.workflow.json
```

Objective: illustrate the historical read-only operation listing workflow. Do not execute it against the retired API; first confirm that a compatible endpoint is available.

| Manual Trigger | Google Genomics |
|---|---|
| Start execution on demand. | listOperations — retrieve operation records. |

### Example configuration (legacy)

| Field | Value |
|---|---|
| Label | Genomics-List-Operations |
| Description | List pipeline operations for a test project. |
| clientId / clientSecret | Authorized OAuth credentials; use secure storage. |
| redirectUri | Authorized OAuth redirect URI. |
| refreshToken / accessToken | Authorized token(s), when applicable. |
| operation | listOperations |
| operationFilters.name | projects/PROJECT_ID (historical v2alpha1 format) |
| operationFilters.filter | Leave empty initially. |
| operationFilters.pageSize | 10 |
| operationFilters.pageToken | Leave empty for the first page. |

### Validation steps (after compatibility confirmation)

1. Connect a Manual Trigger to the node and select listOperations.
2. Configure the approved credentials and parent resource appropriate to the actual backend.
3. Run a read-only test, inspect returned records and pagination, and capture the exact Fusion Automation response.

### Expected result and outstanding checks

Historically, a supported listing endpoint returned matching operations and optionally a pagination token. The node’s actual response is unknown; do not treat this as a successful execution.

| Test | Status |
|---|---|
| List operations; get operation | Not run — API compatibility pending |
| Run and cancel pipeline | Not run — API compatibility and billing pending |
| Auth and pagination errors | Not run |

Done partiel — documentation and illustrative workflow completed. Live validation requires a supported backend and appropriate credentials; pipeline resources may require billing.
