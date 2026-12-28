---
node_id: "salesforce-document"
title: "Salesforce - Document"
description: "Create, fetch, list, delete, and summarize Salesforce Documents."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - documents
  - files
related_nodes:
  - hub-spot
  - odoo
  - gmail
---

<!-- SECTION: header -->
# Salesforce - Document

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Add a file to a document folder of Salesforce, and read, list or delete the documents.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A document is a file stored in a folder and not linked to a record, such as a logo or a brochure. It belongs to Salesforce Classic; newer orgs mostly use Salesforce Files.

### Use Cases

- Store a logo or a brochure used by email templates.
- List the documents of an older org.
- Copy these files to another tool.

### How It Works

1. The node connects to your Salesforce org.
2. It runs the chosen operation.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `authType` | `select` | Yes | `accessToken` | `accessToken` or `usernamePassword` |
| `loginUrl` | `string` | No | `https://login.salesforce.com` | Use `https://test.salesforce.com` for a sandbox |
| `version` | `string` | No | `60.0` | Version of the Salesforce API |
| `instanceUrl` | `string` | With `accessToken` | — | Address of your org, for example `https://yourcompany.my.salesforce.com` |
| `accessToken` | `string` | With `accessToken` | — | Access token of the org |
| `refreshToken` | `string` | No | — | Not used yet: when the access token expires, enter a new one |
| `username` | `string` | With `usernamePassword` | — | Salesforce user name |
| `password` | `string` | With `usernamePassword` | — | Password of the user |
| `securityToken` | `string` | With `usernamePassword` | — | Security token of the user; the node adds it after the password |

### Getting an access token

The [Salesforce CLI](https://developer.salesforce.com/docs/platform/api-rest/guide/quickstart-oauth.html) gives the two values to enter:

```bash
sf org login web --alias my-org
sf org display --target-org my-org
sf org auth show-access-token --target-org my-org
```

Sign in from the page that opens. The second command gives the **Instance Url**, and the third one the access token, which recent versions of the CLI hide in the second.

> **Prefer the access token.** Salesforce turns off the login by user name and password in new orgs, and retires it in the Summer '27 release. See the [Salesforce documentation](https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html).

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

`operation` is required. Default: `create`.

| Operation | What it does | Required fields |
|-----------|--------------|-----------------|
| `create` | Create a document | `createName`, `createFolderId` |
| `get` | Read one record | `documentId` |
| `getAll` | Read the records | — |
| `delete` | Delete it | `documentId` |
| `getSummary` | Read the fields and the metadata of the object | — |

### Finding and reading records

`documentId` is used by every operation on one record, `fields` by `get`, and the others by `getAll`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `documentId` | `string` | Id of the record, from a `create` or `getAll` result |
| `fields` | `string` | Fields to return, for example `Id,Name`. Empty: the default fields |
| `autoFetch` | `boolean` | Default `true`. Keep reading pages until all the records, or `maxFetch`, are read |
| `maxFetch` | `number` | Maximum number of records to return |
| `scanAll` | `boolean` | Default `false`. Also return deleted and archived records |

### Content of the document

For `create`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `createName` | `string` | Name of the document |
| `createFolderId` | `string` | Id of the folder |
| `body` | `string` | Content of the file, in base64 |
| `contentType` | `string` | MIME type, for example `application/pdf` |
| `type` | `string` | Type of the file |
| `url` | `string` | Link, for a document that points to an address instead of a file |
| `keywords` | `string` | Words used by the search |
| `isPublic` | `boolean` | Make the document available outside the org |
| `description` | `string` | Description |

### Finding the folder

Run this query with the **Salesforce - Search** node, operation `soql`:

```sql
SELECT Id, Name FROM Folder WHERE Type = 'Document'
```

### Changing a document

This node has no `update` operation. Delete the document and create it again.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer of Salesforce for the chosen operation |
| `error` | `Error` | Salesforce refused the call, or a field is missing |

### Output Structure

`create` gives the id of the new record:

```json
{
  "id": "015XXXXXXXXXXXXXXX",
  "success": true,
  "errors": []
}
```

Keep this `id` for the next operations, with `{{input.id}}`.

`getAll` gives the records found:

```json
{
  "totalSize": 0,
  "done": true,
  "records": []
}
```

- `records` holds the records, with their Salesforce field names, such as `Id` and `Name`.
- `totalSize` is the number of records in the org. It can be higher than the number of records received when `maxFetch` is set.
- `totalSize` at `0` is not an error: the org holds no record of this type.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Create a text document

```json
{
  "operation": "create",
  "createName": "Welcome",
  "createFolderId": "your-folder-id",
  "body": "SGVsbG8gd29ybGQ=",
  "contentType": "text/plain",
  "type": "txt"
}
```

`SGVsbG8gd29ybGQ=` is `Hello world` in base64.

### Read ten documents

```json
{
  "operation": "getAll",
  "maxFetch": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Work with Salesforce documents
```

The workflow is **Manual Trigger -> Salesforce - Document -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. For a first run that changes nothing in Salesforce, choose `getAll`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The folder is refused

`createFolderId` must be the id of a document folder on which the user can write. See **Finding the folder**.

#### The file cannot be opened

`body` must be the content in base64, without a prefix such as `data:image/png;base64,`.

#### `NOT_FOUND` or a malformed id

The record does not exist, was deleted, or belongs to another org.

#### `Invalid URL`

Check `instanceUrl`: it starts with `https://` and has no space, even at the end. A value copied from a terminal often ends with a space.

#### `INVALID_SESSION_ID`

The access token has expired, or it belongs to another org than `instanceUrl`. Get a new token with the Salesforce CLI.

#### The login by user name and password is refused

Check the security token first. In a recent org, this login is turned off by default: use `accessToken`.

#### `INSUFFICIENT_ACCESS` or a missing field

The Salesforce user behind the token does not have the right on this object or this field. Ask the administrator of the org.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [hub-spot](/docs/hub-spot)
- [odoo](/docs/odoo)
- [gmail](/docs/gmail)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
