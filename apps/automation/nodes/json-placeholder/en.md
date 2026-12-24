---
node_id: "json-placeholder"
title: "JSONPlaceholder"
description: "Get fake test data (posts, comments, users, todos, albums, photos) from the free JSONPlaceholder REST API, for demos and workflow tests."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - test-data
  - fake-api
  - demo
  - rest
related_nodes:
  - http-request
  - http-bin
---

<!-- SECTION: overview -->
# JSONPlaceholder

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get **fake data** from **JSONPlaceholder**, a free public REST API made for tests and demos. It has 6 collections: `posts` (100), `comments` (500), `albums` (100), `photos` (5000), `todos` (200) and `users` (10). No account or key is needed.

### Use Cases

- **Tests:** Feed a workflow with realistic data before connecting the real system.
- **Demos and training:** Show loops, filters and transformations with ready-made data.
- **Debugging:** Check that the Fusion server can call an external API.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `resource` | `string` | No | `posts` | Collection: `posts`, `comments`, `albums`, `photos`, `todos` or `users`. |
| `id` | `number` | No | — | ID of one item. Leave empty to get the whole collection. |
| `subresource` | `string` | No | — | Items linked to `id`, e.g. `comments` of a post, `posts` / `todos` / `albums` of a user, `photos` of an album. Used only when `id` is set. |

Request examples:

| `resource` | `id` | `subresource` | URL called |
|------------|------|---------------|------------|
| `users` | — | — | `/users` |
| `posts` | `1` | — | `/posts/1` |
| `posts` | `1` | `comments` | `/posts/1/comments` |
| `users` | `3` | `todos` | `/users/3/todos` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.userId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `resource`, `id`, `subresource`, `url` (URL called), `data` (one item or a list) and a fixed `note`. |
| `error` | `Error` | `JSONPlaceholder lookup failed: JSONPlaceholder API error: <status>`, e.g. `404` for an unknown ID or collection. |

### Output Examples

#### One post (`resource: posts`, `id: 1`)

```json
{
  "success": true,
  "resource": "posts",
  "id": 1,
  "subresource": null,
  "url": "https://jsonplaceholder.typicode.com/posts/1",
  "data": {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum\nreprehenderit molestiae ut ut quas totam\nnostrum rerum est autem sunt rem eveniet architecto"
  },
  "note": "Common resources: posts, comments, albums, photos, todos, users"
}
```

#### Comments of a post (`resource: posts`, `id: 1`, `subresource: comments`), shortened

```json
{
  "success": true,
  "resource": "posts",
  "id": 1,
  "subresource": "comments",
  "url": "https://jsonplaceholder.typicode.com/posts/1/comments",
  "data": [
    {
      "postId": 1,
      "id": 1,
      "name": "id labore ex et quam laborum",
      "email": "Eliseo@gardner.biz",
      "body": "laudantium enim quasi est quidem magnam voluptate ipsam eos..."
    }
  ],
  "note": "Common resources: posts, comments, albums, photos, todos, users"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get test data
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **JSONPlaceholder Node:** Gets the data.
3. **Log Node:** Displays it.

### Example Configurations

#### All users

```json
{
  "resource": "users"
}
```

#### Todos of user 3

```json
{
  "resource": "users",
  "id": 3,
  "subresource": "todos"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The data is fake and public; never use this node to store or send real data.
- The node only reads data (GET). For write tests, use an **HTTP Request** node on the same API: JSONPlaceholder answers as if it saved the data, but nothing is stored.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `JSONPlaceholder API error: 404`
- **Cause:** Unknown collection (e.g. `post` instead of `posts`) or an ID that does not exist (e.g. `posts/101`).
- **Solution:** Use one of the 6 collections and an existing ID.

#### `subresource` is ignored
- **Cause:** `id` is empty, so the node calls the whole collection.
- **Solution:** Set `id` together with `subresource`.

#### `data` is a list of 5000 items
- **Cause:** `resource: photos` without `id`.
- **Solution:** Set an `id`, or use `albums` + `id` + `photos`.

#### `JSONPlaceholder lookup failed: fetch failed`
- **Cause:** The Fusion server cannot reach `jsonplaceholder.typicode.com`.
- **Solution:** Check the network or proxy settings of the server.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
