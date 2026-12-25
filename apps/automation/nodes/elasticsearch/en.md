---
node_id: "elasticsearch"
title: "Elasticsearch"
description: "Create, read, update, delete and search documents, and create, read, configure and delete indices in Elasticsearch."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - elasticsearch
  - search
  - database
  - index
related_nodes:
  - jina-search
  - http-request
  - jina-embeddings
---

<!-- SECTION: overview -->
# Elasticsearch

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Elasticsearch**: **documents** (create, get, list/search, update, delete, bulk create) and **indices** (create, get, list, delete, change settings and mapping). The node calls the Elasticsearch REST API with optional Basic authentication.

### Use Cases

- **Search backends:** Index products, articles or tickets, then search them.
- **Logging:** Store workflow results or events in an index.
- **Maintenance:** Create indices with their settings and field types, or clean up old indices.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `http://localhost:9200` | Elasticsearch address, e.g. `https://my-cluster.es.eu-west-3.aws.elastic-cloud.com:443`. |
| `username` / `password` | `string` | No | — | Basic authentication (e.g. the `elastic` user or a dedicated user). |
| `ignoreSSLIssues` | `boolean` | No | `false` | Meant to accept self-signed certificates (see Troubleshooting). |

### Parameters

| Parameter | Type | Resource / operation | Default | Description |
|-----------|------|----------------------|---------|-------------|
| `resource` | `enum` | all | `document` | `document` or `index`. |
| `operation` | `enum` | all | `get` | Document: `create`, `get`, `getAll`, `update`, `delete`. Index: `create`, `get`, `getAll`, `delete`, `updateSettings`, `updateMapping`. |
| `indexId` | `string` | all but index `getAll` | `my-index` | Index name (lower case). |
| `documentId` | `string` | document get, update, delete (create: optional) | — | Document ID. For `create`, empty = Elasticsearch generates an ID. |
| `document` | `object` | document create, update | `{}` | Document content. For `update`, only the given fields change. |
| `query` | `array` | document getAll | — | List of `{ field, value }` filters. Leave empty to list all documents. |
| `limit` | `number` | document getAll | `50` | Maximum number of documents. |
| `returnAll` | `boolean` | document getAll | `false` | Do not cut the result at `limit` (Elasticsearch still returns at most `limit` hits). |
| `simple` | `boolean` | document get, getAll | `false` | Return only `_id` and the document fields. |
| `bulkOperation` | `boolean` | document create | `false` | Create many documents at once from `documents`. |
| `documents` | `array` | document create (bulk) | — | `{ id?, doc }` items. |
| `settings` | `object` | index create, updateSettings | `{}` | Index settings, e.g. `{ "number_of_replicas": 1 }`. |
| `mapping` | `array` | index updateMapping | — | Field types: `{ field, type }` items, e.g. `{ "field": "price", "type": "float" }`. |

`updateSettings` **closes the index**, applies the settings and opens it again: the index is unavailable for a moment.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Elasticsearch answer (see below). |
| `error` | `Error` | `[<resource>/<operation>] Elasticsearch request failed: [<status>] <reason>`. |

#### document create / update / delete

```json
{
  "_index": "products",
  "_id": "p-1001",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

#### document get, `simple: true`

```json
{
  "_id": "p-1001",
  "name": "Wireless keyboard",
  "price": 49.9,
  "category": "accessories"
}
```

#### document getAll, `simple: true`

```json
[
  {
    "_id": "p-1001",
    "name": "Wireless keyboard",
    "price": 49.9
  },
  {
    "_id": "p-1002",
    "name": "USB-C hub",
    "price": 29.0
  }
]
```

#### index getAll

```json
[
  {
    "indexId": "products"
  },
  {
    "indexId": "orders"
  }
]
```

#### index get

```json
{
  "id": "products",
  "aliases": {},
  "mappings": {
    "properties": {
      "name": {
        "type": "text"
      },
      "price": {
        "type": "float"
      }
    }
  },
  "settings": {
    "index": {
      "number_of_shards": "1",
      "number_of_replicas": "1"
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get an Elasticsearch document
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Elasticsearch Node:** Reads the document.
3. **Log Node:** Displays the result.

### Example Configurations

#### Index a document

```json
{
  "baseUrl": "http://localhost:9200",
  "username": "{{ secrets.ES_USERNAME }}",
  "password": "{{ secrets.ES_PASSWORD }}",
  "resource": "document",
  "operation": "create",
  "indexId": "products",
  "documentId": "p-1001",
  "document": {
    "name": "Wireless keyboard",
    "price": 49.9,
    "category": "accessories"
  }
}
```

#### Get a document

```json
{
  "baseUrl": "http://localhost:9200",
  "username": "{{ secrets.ES_USERNAME }}",
  "password": "{{ secrets.ES_PASSWORD }}",
  "resource": "document",
  "operation": "get",
  "indexId": "products",
  "documentId": "p-1001",
  "simple": true
}
```

#### List documents

```json
{
  "baseUrl": "http://localhost:9200",
  "username": "{{ secrets.ES_USERNAME }}",
  "password": "{{ secrets.ES_PASSWORD }}",
  "resource": "document",
  "operation": "getAll",
  "indexId": "products",
  "query": [],
  "limit": 20,
  "simple": true
}
```

#### Add a field type

```json
{
  "baseUrl": "http://localhost:9200",
  "username": "{{ secrets.ES_USERNAME }}",
  "password": "{{ secrets.ES_PASSWORD }}",
  "resource": "index",
  "operation": "updateMapping",
  "indexId": "products",
  "mapping": [
    {
      "field": "rating",
      "type": "float"
    }
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the username and password in Fusion's **Secrets** vault.

- Use a dedicated Elasticsearch user with rights only on the needed indices, not the `elastic` superuser.
- Index `delete` and document `delete` cannot be undone.
- Do not expose Elasticsearch without authentication to the internet.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `[401]` / `security_exception`
- **Cause:** Wrong or missing username / password.
- **Solution:** Check the credentials and the user's role.

#### `[404] index_not_found_exception`
- **Cause:** The index does not exist (names are lower case).
- **Solution:** Create it with `index` / `create`, or check `indexId`.

#### `getAll` fails with a `[400]` parsing error when `query` has filters
- **Cause:** The `{ field, value }` list is sent to Elasticsearch as is, which is not a valid query.
- **Solution:** Leave `query` empty, or search with an HTTP Request node (`POST /<index>/_search` with a `match` query).

#### Bulk create fails with `[400]` "request body is required"
- **Cause:** Known issue of the node: an empty bulk request is sent before the real one.
- **Solution:** Create documents one by one (`bulkOperation: false`), or use an HTTP Request node on `/_bulk`.

#### Index `create` fails when `mapping` is set
- **Cause:** The mapping list is sent as is instead of Elasticsearch's `properties` format.
- **Solution:** Create the index without mapping, then use `updateMapping`.

#### A document is created empty
- **Cause:** `document` is empty (`{}`); the input data is not used.
- **Solution:** Set `document`, e.g. `{{ input }}`.

#### Certificate errors with `ignoreSSLIssues: true`
- **Cause:** The option is not applied by the HTTP client used by the node.
- **Solution:** Use a valid certificate (or the HTTP address on a private network).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
