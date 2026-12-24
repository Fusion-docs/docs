---
node_id: "req-res"
title: "ReqRes"
description: "Get sample users from the ReqRes test API to try out a workflow."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - testing
  - demo
  - mock
  - api
  - sample-data
related_nodes:
  - random-user
  - beeceptor
  - http-request
---

<!-- SECTION: header -->
# ReqRes

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Get sample users from [ReqRes](https://reqres.in/), a public API made for tests and demos.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The data is invented and always the same, which makes it useful to build and test a workflow before connecting real data. The `users` resource works without an API key.

### Use Cases

- Test a workflow with predictable data
- Learn how to process a list or several pages
- Prepare a demo

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `resource` | `string` | No | `users` | Collection to read |
| `page` | `number` | No | `1` | Page of results to return |
| `id` | `number` | No | — | ID of one item. Leave empty to get a list |

Use `users`. ReqRes asks for an API key for other resources, and this node has no field for it.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Values are read from the parameters |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The sample data |
| `error` | `Error` | The item does not exist, or access was refused |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the request succeeded |
| `resource` | `string` | Resource that was read |
| `page` | `number` | Page that was requested |
| `id` | `number` or `null` | Item that was requested |
| `pagination` | `object` | `page`, `per_page`, `total` and `total_pages`. The values are `null` with `id` |
| `data` | `array` or `object` | A list of users, or one user with `id` |
| `note` | `string` | Reminder about the resources |

Each user has an `id`, `email`, `first_name`, `last_name` and `avatar`.

```json
{
  "success": true,
  "resource": "users",
  "page": 1,
  "id": null,
  "pagination": { "page": 1, "per_page": 6, "total": 12, "total_pages": 2 },
  "data": [
    {
      "id": 1,
      "email": "george.bluth@reqres.in",
      "first_name": "George",
      "last_name": "Bluth",
      "avatar": "https://reqres.in/img/faces/1-image.jpg"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Get the Second Page

```json
{
  "resource": "users",
  "page": 2
}
```

### Get One User

```json
{
  "resource": "users",
  "id": 2
}
```

### Return Only the Names

Add a **Function** node after this one:

```javascript
return input.data.map(user => `${user.first_name} ${user.last_name}`);
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get sample users with ReqRes
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `ReqRes lookup failed: ReqRes API error: 401`

The resource needs an API key. Use `users`.

#### `ReqRes lookup failed: ReqRes API error: 404`

No item has this ID. The user IDs go from 1 to 12.

#### `input.data.map` fails

With `id`, `data` is a single object, not a list.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [RandomUser](/docs/random-user) - Get random user profiles
- [Beeceptor](/docs/beeceptor) - Create your own test API
- [HTTP Request](/docs/http-request) - Call a real API

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
