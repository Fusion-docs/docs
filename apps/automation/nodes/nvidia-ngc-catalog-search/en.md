---
node_id: "nvidia-ngc-catalog-search"
title: "NVIDIA NGC: Catalog Search"
description: "Search the NVIDIA NGC catalog for models, containers and other assets."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - ngc
  - catalog
  - search
  - models
related_nodes:
  - nvidia-ngc-asset-metadata
  - nvidia-cloud-function-invoke
  - http-request
---

<!-- SECTION: header -->
# NVIDIA NGC: Catalog Search

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Search the [NVIDIA NGC](https://catalog.ngc.nvidia.com/) catalog for models, containers and other assets.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

NGC is the NVIDIA catalog of models, containers, Helm charts and resources. This node searches it by text and returns the matching assets, page by page.

Public assets can be searched without a key. A key is only needed for the assets of your own organization.

### Use Cases

- Find a model or a container before deploying it
- Watch a catalog entry for new versions
- Build an internal list of available assets

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | No | — | NGC API key. Optional for public assets |
| `baseUrl` | `string` | Yes | `https://api.ngc.nvidia.com/v2/search/catalog/resources` | NGC search endpoint |
| `query` | `string` | Yes | — | The text to search for |
| `resourceType` | `enum` | Yes | `MODEL` | `MODEL`, `CONTAINER`, `HELM_CHART`, `RESOURCE` or `COLLECTION` |
| `page` | `number` | No | `0` | Page of results. The first page is `0` |
| `pageSize` | `number` | No | `25` | Results per page |

An NGC key is not the same as an `nvapi-` key from build.nvidia.com. Create it from your NGC account when you need one.

### API Key

Create a key at [build.nvidia.com](https://build.nvidia.com): sign in, open any model page and click **Get API Key**. The key starts with `nvapi-`. The developer tier is free and rate limited, and is meant for development and testing.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The matching assets |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `results` | `array` | The assets found, with their name and their namespace |
| `page` | `number` | Page that was returned |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Search for a Model

```json
{
  "query": "llama",
  "resourceType": "MODEL",
  "pageSize": 5
}
```

### Read the Next Page

```json
{
  "query": "llama",
  "resourceType": "MODEL",
  "page": 1,
  "pageSize": 5
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search the NGC catalog
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### No result for an asset you can see in the web catalog

The asset may be private to an organization. Add an NGC key, or search for another `resourceType`.

#### `401 Unauthorized`

The key is missing, misspelled or no longer valid. Create a new one at [build.nvidia.com](https://build.nvidia.com).

#### `429 Too Many Requests`

The free tier limits how many requests you can send per minute. Wait, then send fewer requests.

#### `404 Not Found`

The model id does not exist or is not available on this endpoint. Copy the id from the model page at [build.nvidia.com](https://build.nvidia.com).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NVIDIA NGC: Asset Metadata](/docs/nvidia-ngc-asset-metadata) - Details of one asset
- [NVIDIA Cloud Function: Invoke](/docs/nvidia-cloud-function-invoke) - Call a deployed function
- [HTTP Request](/docs/http-request) - Call another NGC endpoint

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
