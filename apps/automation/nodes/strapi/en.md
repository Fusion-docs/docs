---
node_id: "strapi"
title: "Strapi"
description: "Manage the content and the media files of a Strapi site."
category: "Security & Networking"
subcategory: "APIs & Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - strapi
  - cms
  - content
  - media
  - api
related_nodes:
  - contentful
  - ghost
  - http-request
---

<!-- SECTION: header -->
# Strapi

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols | **Type:** Action Node

Read, create, update and delete the content of your Strapi site, and add files to its Media Library.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Strapi** node connects a workflow to Strapi, a tool to manage the content of a website or an app. It uses the REST API of Strapi version 4.

> ⚠️ **Strapi Cloud is a paid service.** This page describes the settings of the node, but the node was not tested with a real account.

### Use Cases

- Publish an article from a form or a spreadsheet
- Send the latest entries to another tool
- Copy images from the web to your Media Library

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `host` | `string` | ✅ Yes | — | Address of your Strapi site, e.g. `https://my-strapi.example.com` |
| `apiToken` | `string` | ✅ Yes | — | API token of your Strapi site |

> ⚠️ Keep the token private. Remove it before you export or share the workflow.

### How to Get the Token

1. Open the admin panel of your Strapi site.
2. Go to **Settings → API Tokens** and create a new token.
3. Give it a name, and choose what it can do. To create, update or delete, the token needs more than read access.
4. Copy the token and paste it in `apiToken`.

You can use [Strapi Cloud](https://strapi.io/pricing-cloud), which is paid, or install Strapi on your own server.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `listEntries` | What to do. See the list below |
| `entryParams.contentType` | `string` | For entries | — | Plural API ID of the content type, e.g. `articles` |
| `entryId` | `string` | For one entry | — | Numeric ID of the entry |
| `entryData` | `object` | For create and update | — | The fields to write, e.g. `title` |

| Operation | What it does | Fields used |
|---|---|---|
| `listEntries` | List the entries of a content type | `entryParams`, `listParams` |
| `getEntry` | Read one entry | `entryParams`, `entryId` |
| `createEntry` | Add an entry | `entryParams`, `entryData` |
| `updateEntry` | Change an entry | `entryParams`, `entryId`, `entryData` |
| `deleteEntry` | Delete an entry | `entryParams`, `entryId` |
| `listContentTypes` | List the content types | — |
| `uploadMedia` | Add a file to the Media Library | `uploadParams` |
| `listMedia` | List the files of the Media Library | `listMediaParams` |

### List Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `listParams.pageSize` | `number` | ❌ No | `25` | Entries per page |
| `listParams.page` | `number` | ❌ No | `1` | Page to read |
| `listParams.sort` | `object` | ❌ No | — | Field and direction, e.g. `createdAt` and `desc` |
| `listParams.filters` | `object` | ❌ No | — | Strapi filter in JSON |
| `listMediaParams.limit` | `number` | ❌ No | `25` | Number of files to read |
| `listMediaParams.start` | `number` | ❌ No | `0` | Number of files to skip |

### Upload Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `uploadParams.fileUrl` | `string` | ✅ Yes | — | Public address of the file |
| `uploadParams.fileName` | `string` | ✅ Yes | — | Name of the file in Strapi, e.g. `photo.jpg` |
| `uploadParams.mimeType` | `enum` | ❌ No | `application/octet-stream` | Type of the file, e.g. `image/jpeg` or `application/pdf` |

### Strapi 5

The node is made for Strapi 4, where each entry has a numeric ID. Strapi 5 uses a `documentId` instead, and its answers have another shape. [Strapi explains the change here](https://docs.strapi.io/cms/migration/v4-to-v5/breaking-changes/new-response-format).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Strapi |
| `error` | `Error` | Strapi refused the request, or a setting is wrong |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The token is left out.

### Example: List the Latest Articles

```json
{
  "host": "https://my-strapi.example.com",
  "operation": "listEntries",
  "entryParams": {
    "contentType": "articles"
  },
  "listParams": {
    "pageSize": 10,
    "page": 1,
    "sort": {
      "createdAt": "desc"
    },
    "filters": {
      "title": {
        "$contains": "hello"
      }
    }
  }
}
```

### Example: Create an Article

```json
{
  "host": "https://my-strapi.example.com",
  "operation": "createEntry",
  "entryParams": {
    "contentType": "articles"
  },
  "entryData": {
    "title": "My first article"
  }
}
```

### Example: Upload an Image

```json
{
  "host": "https://my-strapi.example.com",
  "operation": "uploadMedia",
  "uploadParams": {
    "fileUrl": "https://www.example.com/photo.jpg",
    "fileName": "photo.jpg",
    "mimeType": "image/jpeg"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List articles from Strapi
```

1. Open the **Strapi** node. Fill in `host` and `apiToken`.
2. If your site has no `articles`, change `contentType`.
3. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from Strapi.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Strapi refuses the token

**Cause:** The token is wrong, expired, or does not have the right to do this operation.

**Solution:** Create a new token in **Settings → API Tokens**, and give it access to the content type.

#### The content type is not found

**Cause:** `contentType` is not the plural API ID.

**Solution:** Use the plural name, e.g. `articles` and not `article`. The Content-Type Builder of Strapi shows it.

#### An entry is not found with its ID

**Cause:** Your site uses Strapi 5, which has a `documentId` in place of the numeric ID.

**Solution:** See the Strapi 5 part of the configuration section above.

#### The file is not uploaded

**Cause:** `fileUrl` is not public.

**Solution:** Open the address in a private browser window. If you cannot see the file, Strapi cannot get it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Contentful](/docs/contentful) - Manage content in Contentful
- [Ghost](/docs/ghost) - Posts and pages of a Ghost site
- [HTTP Request](/docs/http-request) - Call any other API

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
