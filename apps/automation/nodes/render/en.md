---
node_id: "render"
title: "Render"
description: "List the services of a Render account, read one, or start a deploy."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - render
  - hosting
  - deploy
  - devops
  - cloud
related_nodes:
  - heroku
  - dokku
  - vercel
---

<!-- SECTION: header -->
# Render

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

List the services of a [Render](https://render.com/) account, read one, or start a deploy.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Render hosts web services, workers and databases. This node covers three operations: list every service of the account, read one service, or trigger a new deploy.

`list_services` needs nothing besides the key, so it is the easiest way to check that the key works and to find the id of a service.

### Use Cases

- Deploy after a workflow has finished its checks
- Read the state of a service before acting on it
- Keep an inventory of what runs on the account

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | Render API key |
| `operation` | `enum` | Yes | `list_services` | `list_services`, `get_service` or `trigger_deploy` |
| `serviceId` | `string` | With `get_service` and `trigger_deploy` | — | Id of the service, starting with `srv-` |
| `clearCache` | `boolean` | Yes | `false` | With `trigger_deploy`, build without the cache |

### API Key

Create a key in your Render dashboard under **Account Settings > API Keys**. The free plan allows it and asks for no payment card.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

The service id is the `srv-...` value shown in the URL of the service in the dashboard, and `list_services` returns it as well.

> `trigger_deploy` starts a real deploy on the account. Try the node with `list_services` first.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The services, the service, or the deploy that was started |
| `error` | `Error` | The request was refused or the service does not exist |

### Output Structure

The node returns the answer of the Render API as it is, so the shape depends on `operation`:

| Operation | Content of `success` |
|-----------|----------------------|
| `list_services` | An array, one entry per service. An **empty array** when the account has no service, which is a normal answer and not an error |
| `get_service` | The service and its settings |
| `trigger_deploy` | The deploy that was started, with its id and its state |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### List the Services

```json
{
  "operation": "list_services"
}
```

### Read One Service

```json
{
  "operation": "get_service",
  "serviceId": "srv-xxxxxxxxxxxxxxxxxxxx"
}
```

### Deploy Without the Cache

```json
{
  "operation": "trigger_deploy",
  "serviceId": "srv-xxxxxxxxxxxxxxxxxxxx",
  "clearCache": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the services of a Render account
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401 Unauthorized`

The key is missing or no longer valid. Create a new one under **Account Settings > API Keys**.

#### `404 Not Found`

The service id does not exist on this account. Copy it from the dashboard, or read it from `list_services`.

#### `list_services` returns `[]`

The account has no service yet. The node worked and the key is valid: there is simply nothing to list. A wrong key gives `401` instead.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Heroku](/docs/heroku) - The same kind of operations on Heroku
- [Dokku](/docs/dokku) - Self-hosted alternative
- [Vercel](/docs/vercel) - Hosting for front-end projects

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
