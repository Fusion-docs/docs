---
node_id: "nvidia-ngc-asset-metadata"
title: "NVIDIA NGC: Asset Metadata"
description: "Fetch the details of one asset of the NVIDIA NGC catalog."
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
  - metadata
  - models
related_nodes:
  - nvidia-ngc-catalog-search
  - nvidia-cloud-function-invoke
  - http-request
---

<!-- SECTION: header -->
# NVIDIA NGC: Asset Metadata

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Fetch the details of one asset of the [NVIDIA NGC](https://catalog.ngc.nvidia.com/) catalog.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Where **Catalog Search** returns a list, this node returns everything about a single asset: its description, its versions and its publication details. It is the natural second step after a search.

An asset is identified by its namespace and its name, as shown in its catalog URL.

### Use Cases

- Read the versions of a model before pinning one
- Check when an asset was last updated
- Fill a deployment file from the catalog

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | No | — | NGC API key. Optional for public assets |
| `baseUrl` | `string` | Yes | `https://api.ngc.nvidia.com/v2` | NGC API address |
| `resourceType` | `enum` | Yes | `models` | `models`, `containers`, `helm-charts` or `resources` |
| `org` | `string` | Yes | — | Namespace of the asset, e.g. `nvidia` |
| `name` | `string` | Yes | — | Name of the asset |
| `team` | `string` | No | — | Team, when the asset belongs to one |

`resourceType` is written in the plural here (`models`), while **Catalog Search** uses the singular in capitals (`MODEL`). Copy `org` and `name` from the catalog URL of the asset.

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
| `success` | `object` | The details of the asset |
| `error` | `Error` | The asset does not exist, or access was refused |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `asset` | `object` | Description, versions and publication details |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Details of a Model

```json
{
  "resourceType": "models",
  "org": "nvidia",
  "name": "my-model"
}
```

### After a Search

```json
{
  "resourceType": "models",
  "org": "{{input.results[0].namespace}}",
  "name": "{{input.results[0].name}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read the details of an NGC asset
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `404 Not Found`

The namespace, the name or the resource type does not match. Take all three from the catalog URL of the asset, and remember that the type is plural here.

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

- [NVIDIA NGC: Catalog Search](/docs/nvidia-ngc-catalog-search) - Find the asset first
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
