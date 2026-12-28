---
node_id: "webflow"
title: "Webflow"
description: "List your Webflow sites and CMS collections, and read, create and update CMS items."
category: "Business & Commerce"
subcategory: "CMS & Publishing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - webflow
  - cms
  - website
  - blog
  - publishing
related_nodes:
  - contentful
  - ghost
  - schedule-trigger
---

<!-- SECTION: header -->
# Webflow

> **Category:** Business & Commerce | **Subcategory:** CMS & Publishing | **Type:** Action Node

Read and update the content of your Webflow site. You need a Webflow site (the free plan is enough) and its API token.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[Webflow](https://webflow.com) is a website builder. Its CMS stores content in **collections**, such as Blog Posts. Each entry of a collection is an **item**, such as one blog post.

The **Webflow** node reads your sites, collections and items. It can also create and update items.

### Use Cases

- Create a draft blog post from a form or a spreadsheet
- Update an item when its data changes in another app
- Read your blog posts to send them by email

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get a Site Token

1. In Webflow, click the gear icon of your **site** to open the site settings.
2. Choose **Apps & integrations** and scroll down to **API access**.
3. Click **Generate API token** and give it a name.
4. Choose these permissions: **Sites**: read, and **CMS**: read and write.
5. Generate the token and copy it into `apiToken`.

> ⚠️ Use a token from the **site** settings, not from the workspace settings. A workspace token does not have the permissions this node needs.

> ⚠️ Keep the token private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiToken` | `string` | ✅ Yes | — | Token of your site |
| `operation` | `select` | ✅ Yes | `getSites` | What to do, see below |
| `siteId` | `string` | See below | — | ID of the site |
| `collectionId` | `string` | See below | — | ID of the collection |
| `itemId` | `string` | See below | — | ID of the item |
| `itemData` | `string` | ❌ No | — | Fields of the item, in JSON. If it is empty, the node uses the data it receives on its input |
| `limit` | `number` | ❌ No | `100` | Number of items to read, from 1 to 100 |
| `offset` | `number` | ❌ No | `0` | Number of items to skip |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `getSites` | Lists your sites | — |
| `getCollections` | Lists the collections of a site | `siteId` |
| `getItems` | Reads the items of a collection | `collectionId`, `limit`, `offset` |
| `createItem` | Creates an item | `collectionId`, `itemData` |
| `updateItem` | Changes an item | `collectionId`, `itemId`, `itemData` |

### Find the IDs

1. Run `getSites` and copy the `id` of your site.
2. Run `getCollections` with this ID and copy the `id` of your collection.
3. Run `getItems` with this ID to see the `id` and the fields of each item.

> ⚠️ The node cannot delete or publish an item. You can do it in Webflow.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Also used as item data when `itemData` is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from Webflow |
| `error` | `Error` | Webflow refused the request |

### Main Fields of `success`

| Operation | Field | Content |
|-----------|-------|---------|
| `getSites` | `sites` | List of sites, with `id`, `displayName` and `lastPublished` |
| `getCollections` | `collections` | List of collections, with `id`, `displayName` and `slug`. The list is empty if the site has no collection |
| `getItems` | `items` | List of items, with `id`, `isDraft` and `fieldData` (the fields) |
| `createItem`, `updateItem` | `id`, `isDraft`, `fieldData` | The item |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Collections of a Site

```json
{
  "operation": "getCollections",
  "siteId": "64f0a1b2c3d4e5f6a7b8c901"
}
```

**Result:**

```json
{
  "collections": [
    {
      "id": "64f0a1b2c3d4e5f6a7b8c902",
      "displayName": "Blog Posts",
      "singularName": "Blog Post",
      "slug": "post",
      "createdOn": "2026-12-25T10:20:19.021Z",
      "lastUpdated": "2026-12-25T10:20:22.838Z"
    }
  ]
}
```

### Example 2: Create an Item

```json
{
  "operation": "createItem",
  "collectionId": "64f0a1b2c3d4e5f6a7b8c902",
  "itemData": "{\"name\": \"Hello from Fusion\", \"slug\": \"hello-from-fusion\"}"
}
```

**Result** (shortened):

```json
{
  "id": "64f0a1b2c3d4e5f6a7b8c903",
  "lastPublished": null,
  "createdOn": "2026-12-25T10:23:25.893Z",
  "isArchived": false,
  "isDraft": true,
  "fieldData": {
    "post-body": null,
    "post-summary": null,
    "featured": false,
    "name": "Hello from Fusion",
    "slug": "hello-from-fusion"
  }
}
```

The new item is a draft. It is not visible on your site until you publish it in Webflow.

### Example 3: Update an Item

Write only the fields you want to change:

```json
{
  "operation": "updateItem",
  "collectionId": "64f0a1b2c3d4e5f6a7b8c902",
  "itemId": "64f0a1b2c3d4e5f6a7b8c903",
  "itemData": "{\"name\": \"Hello again from Fusion\"}"
}
```

The name changes, and the slug stays `hello-from-fusion`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Webflow sites
```

1. Open the **Webflow** node, paste your token in `apiToken`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows your sites with their IDs.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Webflow API error 403: ... You are missing the following scopes - 'sites:read'`

**Cause:** The token does not have the permission named in the message. This also happens with a workspace token.

**Solution:** Create a new token in the settings of the **site**, with **Sites**: read, and **CMS**: read and write.

#### `getCollections` returns an empty list

**Cause:** The site has no collection.

**Solution:** Open the site in the Webflow Designer and create a collection in the CMS panel.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Contentful](/docs/contentful) - Manage content in another CMS
- [Ghost](/docs/ghost) - Manage a Ghost blog
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
