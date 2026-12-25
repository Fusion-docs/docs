---
node_id: "azure-dev-ops"
title: "Azure DevOps"
description: "Manage the pipelines created by Azure DevOps Starter. This service is closed."
category: "DevOps & Cloud Management"
subcategory: "CI/CD"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - devops
  - pipeline
related_nodes:
  - http-request
  - github
  - bitbucket
---

<!-- SECTION: header -->
# Azure DevOps

> **Category:** DevOps & Cloud Management | **Subcategory:** CI/CD | **Type:** Action Node

Manage the pipelines that were created by Azure DevOps Starter.

> **This service is closed.** Microsoft [retired Azure DevOps Starter and its API](https://learn.microsoft.com/en-us/previous-versions/azure/devops-project/retirement-and-migration) on March 31, 2023. Azure DevOps itself is still open: use it with the [HTTP Request](/docs/http-request) node, as explained below.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **pipeline** builds, tests and deploys your code automatically. This node used the Azure API `Microsoft.DevOps` to create pipelines from ready templates.

This page helps you understand an old workflow, and do the same work with the current API of Azure DevOps.

### Use Cases

- Read an old workflow that contains this node
- List and start your pipelines with **HTTP Request**

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

You need a personal access token (PAT) of Azure DevOps:

1. Sign in to `https://dev.azure.com/` followed by the name of your organization.
2. Open the **User settings**, then **Personal access tokens**, and click **New Token**.
3. Under **Scopes**, choose **Build**: **Read & execute**.
4. Click **Create** and copy the token. Azure does not show it again.

Then add an **HTTP Request** node in place of **Azure DevOps**, as in the examples below, and delete the old node.

### Parameters

These are the fields of the old node:

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| accessToken | `accessToken` | `string` | ✅ Yes | — | An Azure access token |
| subscriptionId | `subscriptionId` | `string` | For the pipelines | — | The ID of the Azure subscription |
| apiVersion | `apiVersion` | `string` | ❌ No | `2019-07-01-preview` | The version of the Azure API |
| Operation | `operation` | `string` | ✅ Yes | `listOperations` | What to do: see the table below |
| Resource Group Name | `resourceGroupName` | `string` | For the pipelines | — | The Azure group that contains the pipeline |
| Pipeline Name | `pipelineName` | `string` | For one pipeline | — | The name of the pipeline |
| Pipeline Data | `pipelineData` | `object` | For `createOrUpdatePipeline` | — | The settings of the pipeline |

### Operations

| Old operation | What it did | Now, with HTTP Request |
|---------------|-------------|------------------------|
| `listOperations` | List what the API could do | Not needed |
| `listPipelineTemplates` | List the ready templates | Not needed. The templates are on the Azure DevOps website |
| `listPipelines` | List the pipelines of a group | `GET` `/_apis/pipelines` |
| `getPipeline` | Read one pipeline | `GET` `/_apis/pipelines/{id}` |
| `createOrUpdatePipeline` | Create a pipeline from a template | `POST` `/_apis/pipelines` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of the old API |
| `error` | `Error` | The API refused the request. This is the case since it closed |

### Output Structure

**Old node:** the list was in `value`.

```json
{
  "value": [
    {
      "name": "my-pipeline",
      "type": "Microsoft.DevOps/pipelines",
      "location": "westeurope",
      "properties": {
        "organization": { "name": "my-company" },
        "project": { "name": "website" }
      }
    }
  ]
}
```

**With HTTP Request:** the list is in `body.value`.

```json
{
  "status": 200,
  "body": {
    "count": 1,
    "value": [{ "id": 12, "name": "website-build", "folder": "\\", "revision": 3 }]
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Your Pipelines

Use an **HTTP Request** node:

| Field | Value |
|-------|-------|
| URL | `https://dev.azure.com/my-company/website/_apis/pipelines?api-version=7.1` |
| Method | `GET` |
| Authentication | `basic` |
| Username | Any word, such as `fusion` |
| Password | Your personal access token |

In the address, `my-company` is the organization and `website` is the project.

---

### Example: Start a Pipeline

| Field | Value |
|-------|-------|
| URL | `https://dev.azure.com/my-company/website/_apis/pipelines/12/runs?api-version=7.1` |
| Method | `POST` |
| Authentication | `basic` |
| Username | Any word, such as `fusion` |
| Password | Your personal access token |
| Body Format | `json` |
| Body | The object below |

```json
{
  "resources": {
    "repositories": {
      "self": { "refName": "refs/heads/main" }
    }
  }
}
```

`12` is the `id` of the pipeline, from the list. `main` is the branch to build.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old Azure DevOps workflow
```

This example shows how the node was used. It cannot give a result, because the service is closed.

### Common Patterns

- **Before:** Manual Trigger → Azure DevOps → Log
- **Now:** Manual Trigger → HTTP Request → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Azure DevOps API error` | The service is closed. Your token is not always the cause | Replace the node, as explained in **Configuration** |
| `resource group name are required`, `pipeline name are required` | A field of the old node is empty | Replace the node |
| `401` in **HTTP Request** | The personal access token is wrong or too old | Create a new token |
| `404` in **HTTP Request** | The organization, the project or the pipeline does not exist | Check the address |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Use the current API of Azure DevOps
- [GitHub](/docs/github) - Work with the repositories of GitHub
- [Bitbucket](/docs/bitbucket) - Work with the repositories of Bitbucket

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
