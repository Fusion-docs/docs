---
node_id: "salesforce-user"
title: "Salesforce - User"
description: "Fetch single users, list users, and view User object summary."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - users
related_nodes:
  - hub-spot
  - odoo
  - gmail
---

<!-- SECTION: header -->
# Salesforce - User

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Read the users of a Salesforce org.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node only reads: it cannot create, change or deactivate a user.

### Use Cases

- Find the id of a person to make them the owner of a record.
- List the users of the org.
- Compare the users with another tool.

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

`operation` is required. Default: `getAll`.

| Operation | What it does | Required fields |
|-----------|--------------|-----------------|
| `get` | Read one user | `userId` |
| `getAll` | Read the users | — |
| `getSummary` | Read the fields and the metadata of the object | — |

### Finding and reading users

`userId` and `fields` are used by `get`, the others by `getAll`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `userId` | `string` | Id of the user. It starts with `005` |
| `fields` | `string` | Fields to return, for example `Id,Name`. Empty: the default fields |
| `autoFetch` | `boolean` | Default `true`. Keep reading pages until all the records, or `maxFetch`, are read |
| `maxFetch` | `number` | Maximum number of records to return |
| `scanAll` | `boolean` | Default `false`. Also return deleted and archived records |

### Making a user the owner of a record

Use the `Id` of the user as `ownerId` in the other Salesforce nodes.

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

Shortened example for `getAll`:

```json
{
  "totalSize": 8,
  "done": true,
  "records": [
    {
      "attributes": {
        "type": "User",
        "url": "/services/data/v60.0/sobjects/User/005XXXXXXXXXXXXXXX"
      },
      "Id": "005XXXXXXXXXXXXXXX",
      "FirstName": "Sara",
      "LastName": "Alami",
      "Email": "sara@example.com",
      "Username": "sara@example.com",
      "IsActive": true,
      "Profile": {}
    }
  ]
}
```

- `totalSize` is the number of users in the org. It can be higher than the number of users received when `maxFetch` is set.
- The result holds personal data: keep only the fields you need.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read ten users

```json
{
  "operation": "getAll",
  "maxFetch": 10
}
```

### Read one user

```json
{
  "operation": "get",
  "userId": "{{input.OwnerId}}",
  "fields": "Id,Name,Email,IsActive"
}
```

This gives the owner of a record read by another Salesforce node.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read the Salesforce users
```

The workflow is **Manual Trigger -> Salesforce - User -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. For a first run that changes nothing in Salesforce, choose `getAll`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The list holds users you do not know

Salesforce creates some technical users in each org.

#### `NOT_FOUND` or a malformed id

The record does not exist, was deleted, or belongs to another org.

#### The Log node still shows `Waiting for output...`

The display was not refreshed. Open the logs of the workflow: when the node shows `success`, the run is complete and the result is there.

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
