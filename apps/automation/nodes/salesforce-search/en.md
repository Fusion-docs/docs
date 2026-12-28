---
node_id: "salesforce-search"
title: "Salesforce - Search"
description: "Search Salesforce with SOQL, SOSL, or parameterized search."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - search
  - soql
  - sosl
related_nodes:
  - hub-spot
  - postgres-action
  - google-sheets-values
---

<!-- SECTION: header -->
# Salesforce - Search

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Find records in Salesforce with a SOQL query, a SOSL search or a simple term.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Use SOQL when you know the object and the condition, as in a database. Use SOSL or a simple term to look for a word in several objects at once.

### Use Cases

- Find the account or the contact that has a given email.
- List the records changed today.
- Look for a word everywhere in the org.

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

`operation` is required. Default: `sosl`.

| Operation | What it does | Required fields |
|-----------|--------------|-----------------|
| `soql` | Run a SOQL query | `soqlQuery` |
| `sosl` | Run a SOSL search | `soslQuery` |
| `parameterized` | Search a term without writing SOSL | `searchTerm` |

### SOQL

| Parameter | Type | Description |
|-----------|------|-------------|
| `soqlQuery` | `string` | The query |
| `autoFetch` | `boolean` | Default `true`. Keep reading pages until all the records, or `maxFetch`, are read |
| `maxFetch` | `number` | Maximum number of records to return |
| `scanAll` | `boolean` | Default `false`. Also return deleted and archived records |

### SOSL

| Parameter | Type | Description |
|-----------|------|-------------|
| `soslQuery` | `string` | The search |

### Simple term

For `parameterized`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `searchTerm` | `string` | Text to look for |
| `objectNamesCsv` | `string` | Objects to search, for example `Account,Contact` |
| `fieldNamesCsv` | `string` | Fields to return, for example `Id,Name` |
| `inScope` | `string` | Fields to search in: `ALL`, `NAME`, `EMAIL`, `PHONE` or `SIDEBAR` |
| `maxFetch` | `number` | Maximum number of records to return |

### Values that come from outside

A value placed in a query with `{{input.field}}` becomes part of the query. A quote in it can break the query or change its meaning, so check the values that come from a form before using them.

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

A SOQL query gives the records found, with the fields named in the query:

```json
{
  "totalSize": 0,
  "done": true,
  "records": []
}
```

`totalSize` at `0` is not an error: no record matches the query.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read accounts with SOQL

```json
{
  "operation": "soql",
  "soqlQuery": "SELECT Id, Name FROM Account ORDER BY CreatedDate DESC LIMIT 10"
}
```

### Search a name with SOSL

```json
{
  "operation": "sosl",
  "soslQuery": "FIND {Acme} IN NAME FIELDS RETURNING Account(Id, Name), Contact(Id, Name)"
}
```

### Search a simple term

```json
{
  "operation": "parameterized",
  "searchTerm": "Acme",
  "objectNamesCsv": "Account,Contact",
  "fieldNamesCsv": "Id,Name",
  "inScope": "NAME"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Search records in Salesforce
```

The workflow is **Manual Trigger -> Salesforce - Search -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. For a first run that changes nothing in Salesforce, choose `soql`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `MALFORMED_QUERY`

Check the query. In SOQL, the text goes between single quotes, and `SELECT *` does not exist: name each field.

#### `INVALID_FIELD` or `INVALID_TYPE`

The field or the object does not exist, or the user cannot see it. Custom names end with `__c`.

#### A new record is not found by SOSL

The search index needs some time. Use SOQL to read a record just created.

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
- [postgres-action](/docs/postgres-action)
- [google-sheets-values](/docs/google-sheets-values)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
