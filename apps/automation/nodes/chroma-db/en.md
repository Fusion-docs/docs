---
node_id: "chroma-db"
title: "ChromaDB Manager"
description: "Store texts with their vectors in ChromaDB, then find the closest ones to a question."
category: "Databases & Memory"
subcategory: "Vector Stores & RAG"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - chromadb
  - vector-database
  - embeddings
  - rag
  - semantic-search
related_nodes:
  - qdrant
  - function
  - http-request
  - if-else
---

<!-- SECTION: header -->
# ChromaDB Manager

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Manage a [ChromaDB](https://www.trychroma.com) database: create collections, add texts and search them by meaning.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A vector is a list of numbers that represents the meaning of a text. An AI model creates it. Two texts with a similar meaning have vectors that are close to each other.

ChromaDB keeps the texts and their vectors in collections. You give the vector of a question, and it returns the closest texts. This is how an assistant finds the right documents before it answers.

The node does not create the vectors. Get them from an embeddings model first, and use the same model for the texts and for the questions.

### Key Features

- **Eight operations:** Manage collections, add texts, search and check the server
- **Search in several collections:** One sorted list from all of them
- **Filters:** Search only in the texts with some properties
- **Your own server or a protected one:** The API key is optional

### Use Cases

- Give the right documents to an AI assistant
- Find similar customer reviews or support requests
- Search in a knowledge base by meaning, not by exact words

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Start a ChromaDB server. On your computer, with Python:

```bash
pip install chromadb
chroma run --path ./chroma-data
```

The server answers on `http://localhost:8000`.

2. Drag a **Manual Trigger**, a **ChromaDB Manager** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
3. Open the **ChromaDB Manager** node, choose `heartbeat` in **Operation** and save.
4. Start the workflow, then click the **Manual Trigger**. If the **Log** node shows a number, the connection works.

`localhost` works only when Fusion runs on the same computer. In the other cases, type the public address of your ChromaDB server.

### Connection

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Base URL | `baseUrl` | `string` | ❌ No | `http://localhost:8000` | The address of the ChromaDB server |
| API Key | `apiKey` | `string` | ❌ No | — | Only for a protected server. It is sent in the `x-chroma-token` header |
| Tenant | `tenant` | `string` | ❌ No | `default_tenant` | The tenant that owns the database |
| Database | `database` | `string` | ❌ No | `default_database` | The name of the database |
| Operation | `operation` | `string` | ❌ No | `query` | What to do, from the table below |

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `heartbeat` | Checks that the server answers | None |
| `create_collection` | Creates a collection, or returns it if it already exists | **Collection Name**, **Metadata** |
| `get_collection` | Returns the information of a collection | **Collection Name** |
| `list_collections` | Returns all the collections | None |
| `delete_collection` | Deletes a collection and everything in it. This cannot be undone | **Collection Name** |
| `add_documents` | Adds texts with their vectors | **Collection Name**, **Documents**, **Embeddings**, **IDs**, **Metadatas** |
| `query` | Searches in one collection | **Collection Name**, **Query Embeddings**, **Number of Results**, **Where** |
| `search_all` | Searches in several collections | **Query Embeddings**, **Collection Prefix**, **Number of Results**, **Where** |

### Fields of the Operations

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Collection Name | `collectionName` | `string` | For most operations | — | From 3 to 512 letters, numbers, `.`, `_` or `-`. It starts and ends with a letter or a number |
| Metadata | `metadata` | JSON text | ❌ No | — | Information about the collection: `{"team":"support"}` |
| Documents | `documents` | JSON text | For `add_documents` | — | The list of texts: `["Fast delivery","Broken product"]` |
| Embeddings | `embeddings` | JSON text | For `add_documents` | — | One vector for each text, in the same order: `[[0.1,0.2],[0.3,0.4]]` |
| IDs | `ids` | JSON text | ❌ No | Created by the node | One ID for each text: `["review-1","review-2"]` |
| Metadatas | `metadatas` | JSON text | ❌ No | — | One object for each text: `[{"rating":5},{"rating":1}]` |
| Query Embeddings | `queryEmbeddings` | JSON text | For `query` and `search_all` | — | The vector of the question: `[[0.1,0.2]]` |
| Query Texts | `queryTexts` | JSON text | ❌ No | — | The question as a text, only as a reminder. The search uses **Query Embeddings** |
| Number of Results | `nResults` | `number` | ❌ No | `5` | The maximum number of texts to return |
| Where | `where` | JSON text | ❌ No | — | A filter on the metadatas, explained below |
| Collection Prefix | `collectionPrefix` | `string` | ❌ No | All collections | For `search_all`: search only in the collections with a name that starts with this text |

JSON uses double quotes: `{"team":"support"}`, not `{'team':'support'}`.

### Rules for Adding Texts

- All the vectors of a collection have the same length. The first text you add decides it.
- **IDs** and **Metadatas** must have as many items as **Documents**. Otherwise, new IDs are created and the metadatas are not saved.
- A text with an ID that already exists is not added, and the old text is kept.

### Filters

| Filter | Keeps the texts where |
|--------|-----------------------|
| `{"rating":5}` | `rating` is 5 |
| `{"rating":{"$gte":4}}` | `rating` is 4 or more |
| `{"rating":{"$lt":3}}` | `rating` is below 3 |
| `{"rating":{"$ne":1}}` | `rating` is not 1 |
| `{"$and":[{"rating":5},{"lang":"en"}]}` | Both are true |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use a text from the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer, different for each operation |
| `error` | `Error` | A field is missing or not correct, or the server refused the request |

### Output Structure

| Operation | Result |
|-----------|--------|
| `heartbeat` | An object with the time of the server, in `nanosecond heartbeat` |
| `create_collection`, `get_collection` | The collection: `id`, `name`, `metadata`, `dimension` and its settings |
| `list_collections` | A list of collections |
| `add_documents`, `delete_collection` | An empty object, `{}`: the operation succeeded |
| `query` | The texts found, in the format below |
| `search_all` | A simple list, in the format below |

#### Result of query

```json
{
  "ids": [["a", "b"]],
  "embeddings": null,
  "documents": [["Fast delivery", "Broken product"]],
  "uris": null,
  "metadatas": [[{ "rating": 5 }, { "rating": 1 }]],
  "distances": [[0.020000005, 1.6199999]],
  "include": ["documents", "metadatas", "distances"]
}
```

Each field has one list for each vector in **Query Embeddings**. With one vector, the texts are in `documents[0]`. The closest text is first, and a small distance means a similar meaning.

#### Result of search_all

```json
[
  {
    "collection": "reviews_2026",
    "document": "Fast delivery",
    "distance": 0,
    "metadata": { "rating": 5 },
    "id": "a"
  }
]
```

The list is sorted, the closest text first. **Number of Results** is the maximum for all the collections together. Only the first vector is used. A collection with vectors of another length is not searched.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Add and Search Reviews

This is the workflow at the end of the page. The vectors have only three numbers, to be easy to read. A real model gives hundreds of them.

1. **ChromaDB Manager** with `create_collection`, and `reviews` in **Collection Name**.
2. A second **ChromaDB Manager** with `add_documents`:

```json
{
  "collectionName": "reviews",
  "documents": "[\"Fast delivery\",\"Broken product\",\"Kind support\"]",
  "embeddings": "[[1,0,0],[0,1,0],[0,0,1]]",
  "ids": "[\"a\",\"b\",\"c\"]",
  "metadatas": "[{\"rating\":5},{\"rating\":1},{\"rating\":4}]"
}
```

3. A third **ChromaDB Manager** with `query`, `[[0.9,0.1,0]]` in **Query Embeddings** and `2` in **Number of Results**.

The result has `Fast delivery` first, then `Broken product`.

---

### Example: Search Only the Good Reviews

In the example before, type `{"rating":{"$gte":4}}` in **Where**. The result has `Fast delivery` and `Kind support`.

---

### Example: Prepare the Texts and the Vectors

The fields need a JSON text. When you have a list, change it in a **Function** node before **ChromaDB Manager**:

```javascript
const reviews = [
  { text: "Fast delivery", vector: [1, 0, 0] },
  { text: "Broken product", vector: [0, 1, 0] },
];
return {
  documents: JSON.stringify(reviews.map((item) => item.text)),
  embeddings: JSON.stringify(reviews.map((item) => item.vector)),
};
```

1. In **ChromaDB Manager**, click **Expression** next to **Documents**, open **Function**, then `success`, and choose `documents`.
2. Do the same for **Embeddings** with `embeddings`.

---

### Example: Give the Texts to an AI Model

Add a **Function** node after `query` to put the texts found in one text:

```javascript
return { context: input.documents[0].join("\n") };
```

Use `context` in the prompt of the AI node, followed by the question.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add three reviews to ChromaDB and search them
```

Start the workflow, then click the **Manual Trigger**. A ChromaDB server must run on `http://localhost:8000`. The texts found appear in the **Log** node.

### Common Patterns

- **Fill the database:** get the documents → embeddings model → Function → ChromaDB Manager (`add_documents`)
- **Answer a question:** question → embeddings model → Function → ChromaDB Manager (`query`) → Function → AI model
- **Check before working:** ChromaDB Manager (`heartbeat`) → the other steps

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The results have no relation with the question

**Cause:** The texts and the question do not use the same embeddings model.

**Solution:** Use one model for both, and add the texts again if you change it.

#### The new version of a text is not saved

**Cause:** Its ID already exists.

**Solution:** Use a new ID, or delete the collection and add the texts again.

#### `search_all` returns an empty list

**Cause:** No collection starts with **Collection Prefix**, or the collections are empty.

**Solution:** Check the names with `list_collections`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `ChromaDB Request Failed: fetch failed` | The server is stopped, or **Base URL** is not correct | Start ChromaDB, then try `heartbeat` |
| `ChromaDB Request Failed: ChromaDB Error (404): Collection [reviews] does not exist` | The collection was not created | Run `create_collection` first, or check the name |
| `Collection expecting embedding with dimension of 3, got 2` | The vector does not have the length used in the collection | Use the same embeddings model for everything |
| `Expected a name containing 3-512 characters` | **Collection Name** is too short or has a forbidden character | Use at least 3 letters or numbers |
| `collectionName is required` | **Collection Name** is empty | Type the name of the collection |
| `documents must be a JSON array of strings.` | **Documents** is empty or is not a list | Type a list: `["text 1","text 2"]` |
| `embeddings must be a JSON array of number vectors (e.g. [[0.1,0.2]]).` | **Embeddings** is empty or has something other than numbers. The same message exists for **Query Embeddings** | Type a list of vectors |
| `embeddings must contain one vector per document (3 documents, 1 vectors).` | There are not as many vectors as texts | Give one vector for each text |
| `Invalid JSON for 'metadata'` | The text is not correct JSON. The name of the field changes | Use double quotes, and check the commas and the brackets |
| `queryEmbeddings: Invalid string` | The value chosen with **Expression** is a list, not a text | Use `JSON.stringify` in a **Function** node, as in the example |
| `search_all failed for all collections` | No collection accepts the vector | Check the length of the vector |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Qdrant](/docs/qdrant) - Use another vector database
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service
- [If-Else](/docs/if-else) - Continue only when a condition is true

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-08-12 | Initial release |

<!-- /SECTION: changelog -->
