---
node_id: "directus"
title: "Directus"
description: "Read and write Directus items, files, users, roles and collections."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - directus
  - headless-cms
  - cms
  - content
  - database
  - files
related_nodes:
  - contentful
  - strapi
  - storyblok
---

<!-- SECTION: overview -->
# Directus

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read and write data in **Directus**, the headless CMS that adds an API and an admin app on top of a SQL database: items of your collections, files and folders, users and roles, the data model, the history and the server status. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Publishing:** Create or update articles and products from another system.
- **Synchronisation:** Read the published items and send them to a site, a CRM or a spreadsheet.
- **Media:** Upload generated files, or import images from a URL, into the file library.
- **Accounts:** Invite users with the right role.
- **Audit:** Read who changed what.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `item` | `getAll` (default), `get`, `create`, `update`, `delete` |
| `file` | `getAll`, `get`, `upload`, `import`, `update`, `delete` |
| `folder` | `getAll`, `get`, `create`, `update`, `delete` |
| `user` | `getAll`, `get`, `getMe`, `create`, `invite`, `update`, `delete` |
| `role` | `getAll`, `get`, `create`, `update`, `delete` |
| `collection` | `getAll`, `get`, `create`, `update`, `delete` |
| `field` | `getAll`, `get`, `create`, `update`, `delete` |
| `activity`, `revision` | `getAll`, `get` |
| `server` | `info`, `health` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | Yes | Address of your Directus, e.g. `https://cms.example.com` or `http://localhost:8055`. |
| `accessToken` | `string` | Yes | Static token of a Directus user, sent as `Authorization: Bearer <token>`. |

To get a token, open **User Directory** in Directus, open a user, generate a **Token**, then **save the user**. The node can do what the role of this user allows.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `item`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `itemOperation`, `fileOperation`. |

### Records

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `collection` | item, field; collection get, create, update, delete | Name of the collection. |
| `recordId` | get, update, delete of item, file, folder, user, role, activity, revision | ID of the record. Leave it empty only to update a **singleton** collection. |
| `dataJson` | create, update; file upload, import | Values to save, as JSON. item `create` also accepts a **list** of objects. For the other resources: extra Directus fields. |

### Reading

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `fields` | getAll, get, getMe | Fields to return, separated by commas, e.g. `id,title,author.name`. |
| `filterJson` | getAll | Directus filter, e.g. `{"status": {"_eq": "published"}}`. |
| `search` | getAll | Only records containing this text. |
| `sort` | getAll | Fields to sort by; `-` in front for descending, e.g. `-date_created,title`. |
| `returnAll` | getAll | On: read every page. Off (default): only `limit` records. |
| `limit`, `offset` | getAll | How many records to return (100 when empty) and to skip. |

`collection` and `field` `getAll` always return the full list.

### Files and Folders

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `fileUrl` | file import | Yes | Public URL of the file. |
| `fileName` | file upload | Yes | Name with its extension, e.g. `report.pdf`. |
| `fileContent` | file upload | Yes | Content of the file, as base64 or plain text. |
| `fileEncoding` | file upload | No | `base64` (default, also accepts a `data:` URL) or `text`. |
| `mimeType` | file upload | No | Empty: found from the file name. |
| `title`, `folderId` | file upload, import, update | No | Title and folder in the file library. |
| `name` | folder, role create and update | create | Name of the folder or role. |
| `parentId` | folder create, update | No | Parent folder. |

### Users

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `email` | create, invite, update | create, invite | Email of the user. |
| `roleId` | create, invite, update | invite | Role, from role → `getAll`. |
| `password` | create | No | Password of the user. |
| `inviteUrl` | invite | No | Your own invite page. It must be allowed in the Directus configuration (`USER_INVITE_URL_ALLOW_LIST`). |

### Data Model

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `fieldName` | field get, create, update, delete | Yes | Name of the field. |
| `fieldType` | field create | No | `string` (default), `text`, `integer`, `bigInteger`, `float`, `decimal`, `boolean`, `date`, `time`, `dateTime`, `timestamp`, `json`, `csv`, `uuid` or `hash`. |

A new collection gets an automatic `id`. Add the other fields with field → `create`.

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
| `success` | `object` | `{ success, resource, operation, count?, total?, data }`. `count` is the number of records returned, `total` the number of records that match the filter. |
| `error` | `Error` | Missing field, or the Directus error with its code, e.g. `Directus error (401): Invalid user credentials. [INVALID_CREDENTIALS] Check the access token.` |

#### item → getAll

```json
{
  "success": true,
  "resource": "item",
  "operation": "getAll",
  "count": 2,
  "total": 9,
  "data": [
    {
      "id": 12,
      "title": "New shoes",
      "status": "published"
    },
    {
      "id": 11,
      "title": "Winter sale",
      "status": "published"
    }
  ]
}
```

#### file → upload (shortened)

```json
{
  "success": true,
  "resource": "file",
  "operation": "upload",
  "data": {
    "id": "53472353-5cb5-4013-b3c1-4dc1d92c464e",
    "filename_download": "report.pdf",
    "title": "Report",
    "type": "application/pdf",
    "folder": null
  }
}
```

#### item → delete

```json
{
  "success": true,
  "resource": "item",
  "operation": "delete",
  "data": {
    "deleted": true,
    "id": "12"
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
title: Read Directus items
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Directus Node:** Reads the items of the collection.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read the published articles

```json
{
  "baseUrl": "https://cms.example.com",
  "accessToken": "{{ secrets.DIRECTUS_TOKEN }}",
  "resource": "item",
  "itemOperation": "getAll",
  "collection": "articles",
  "filterJson": "{\"status\": {\"_eq\": \"published\"}}",
  "sort": "-date_created",
  "fields": "id,title,status",
  "limit": 20
}
```

#### Create an item

```json
{
  "baseUrl": "https://cms.example.com",
  "accessToken": "{{ secrets.DIRECTUS_TOKEN }}",
  "resource": "item",
  "itemOperation": "create",
  "collection": "articles",
  "dataJson": "{\"title\": \"{{ input.title }}\", \"status\": \"draft\"}"
}
```

#### Import an image

```json
{
  "baseUrl": "https://cms.example.com",
  "accessToken": "{{ secrets.DIRECTUS_TOKEN }}",
  "resource": "file",
  "fileOperation": "import",
  "fileUrl": "https://example.com/photo.jpg",
  "title": "Product photo"
}
```

#### Invite a user

```json
{
  "baseUrl": "https://cms.example.com",
  "accessToken": "{{ secrets.DIRECTUS_TOKEN }}",
  "resource": "user",
  "userOperation": "invite",
  "email": "john.smith@example.com",
  "roleId": "{{ input.roleId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Create a **dedicated Directus user** for Fusion, with a role limited to the collections it needs. Avoid an administrator token.
- collection and field `delete` remove the table or column **and all its data**. They cannot be undone from the node.
- Use `https://` for any Directus that is not on your own machine.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Directus error (401)`
- **Cause:** Wrong token, or a token generated without saving the user.
- **Solution:** Generate the token again and save the user.

#### `Directus error (403)`
- **Cause:** The record or collection does not exist, or the role has no access to it. Directus gives the same answer in both cases.
- **Solution:** Check the name and the ID, then the permissions of the role.

#### `This address does not answer like a Directus API`
- **Cause:** `baseUrl` points to another site.
- **Solution:** Use the address of Directus, without `/items`.

#### `Directus cannot be reached`
- **Cause:** Directus is stopped, or the Fusion server cannot reach this address. In Docker, `localhost` is the container itself.
- **Solution:** Check the address from the Fusion server, e.g. `http://host.docker.internal:8055` from a container.

#### `Service "external-file" is unavailable` on `import`
- **Cause:** The Directus server cannot download this URL, or the URL is on a private address that Directus blocks.
- **Solution:** Use a public URL, or `upload` with the content.

#### Records are missing in `getAll`
- **Cause:** Only 100 records are returned by default.
- **Solution:** Turn on `returnAll`, or set `limit`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
