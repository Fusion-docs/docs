---
node_id: "salesforce-lead"
title: "Salesforce - Lead"
description: "Create, update, upsert, fetch, delete, and note operations for Salesforce Leads."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - leads
  - sales
related_nodes:
  - hub-spot
  - odoo
  - gmail
---

<!-- SECTION: header -->
# Salesforce - Lead

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Create, read, change and delete the leads of a Salesforce org, and add notes to them.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In Salesforce, a lead is a person or a company that may become a customer. Once qualified, it is converted into an account, a contact and an opportunity.

### Use Cases

- Create a lead from a form on a website.
- Change the status of a lead after a call.
- Send the new leads to the sales team.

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
| `create` | Create a lead | `createLastName`, `createCompany` |
| `update` | Change it | `leadId` |
| `upsert` | Change the record that has this external id, or create it | `externalIdField`, `externalIdValue` |
| `get` | Read one record | `leadId` |
| `getAll` | Read the records | — |
| `delete` | Delete it | `leadId` |
| `addNote` | Add a note to it | `leadId`, and the note fields |
| `getSummary` | Read the fields and the metadata of the object | — |

### Finding and reading records

`leadId` is used by every operation on one record, `fields` by `get`, and the others by `getAll`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `leadId` | `string` | Id of the record, from a `create` or `getAll` result |
| `fields` | `string` | Fields to return, for example `Id,Name`. Empty: the default fields |
| `autoFetch` | `boolean` | Default `true`. Keep reading pages until all the records, or `maxFetch`, are read |
| `maxFetch` | `number` | Maximum number of records to return |
| `scanAll` | `boolean` | Default `false`. Also return deleted and archived records |

### External id

For `upsert`. The field must exist in Salesforce and be marked as **External ID**.

| Parameter | Type | Description |
|-----------|------|-------------|
| `externalIdField` | `string` | API name of a field marked as External ID, for example `External_Id__c` |
| `externalIdValue` | `string` | Value to look for in that field |

### Note

For `addNote`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `noteTitle` | `string` | Title of the note |
| `noteBody` | `string` | Text of the note |
| `noteIsPrivate` | `boolean` | Only the owner can see the note |

### Content of the lead

For `create`, `update` and `upsert`. An empty field is not sent, so it does not erase the value in Salesforce.

| Parameter | Type | Description |
|-----------|------|-------------|
| `createLastName` | `string` | Last name, for `create` |
| `createCompany` | `string` | Company, for `create` |
| `lastName` | `string` | New last name, for `update` and `upsert` |
| `company` | `string` | New company, for `update` and `upsert` |
| `firstName` | `string` | First name |
| `email` | `string` | Email address |
| `phone` | `string` | Phone number |
| `mobilePhone` | `string` | Mobile number |
| `title` | `string` | Job title |
| `website` | `string` | Website |
| `leadSource` | `string` | Where the person came from, a value of the picklist |
| `status` | `string` | Status, a value of the picklist |
| `industry` | `string` | Industry, a value of the picklist |
| `annualRevenue` | `number` | Yearly revenue |
| `numberOfEmployees` | `number` | Number of employees |
| `rating` | `string` | For example `Hot`, `Warm` or `Cold` |
| `street`, `city`, `state`, `postalCode`, `country` | `string` | Address |
| `fax` | `string` | Fax number |
| `description` | `string` | Description |
| `ownerId` | `string` | Id of the user who owns the record |
| `isConverted` | `boolean` | Whether the lead was converted |

### Converting a lead

This node has no operation to convert a lead. Convert it in Salesforce, which creates the account, the contact and the opportunity.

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
  "id": "00QXXXXXXXXXXXXXXX",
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

- `records` holds the records, with their Salesforce field names, such as `Id` and `Company`.
- `totalSize` is the number of records in the org. It can be higher than the number of records received when `maxFetch` is set.
- `totalSize` at `0` is not an error: the org holds no record of this type.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Create a lead from a form

```json
{
  "operation": "create",
  "createLastName": "{{input.lastName}}",
  "createCompany": "{{input.company}}",
  "firstName": "{{input.firstName}}",
  "email": "{{input.email}}",
  "leadSource": "Web"
}
```

### Change the status

```json
{
  "operation": "update",
  "leadId": "{{input.id}}",
  "status": "Working - Contacted"
}
```

The statuses depend on the org.

### Read ten leads

```json
{
  "operation": "getAll",
  "maxFetch": 10
}
```

Set `maxFetch` when the org holds many records: without it, `getAll` reads them all.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Work with Salesforce leads
```

The workflow is **Manual Trigger -> Salesforce - Lead -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. For a first run that changes nothing in Salesforce, choose `getAll`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `REQUIRED_FIELD_MISSING`

The org can require more fields than Salesforce does by default. The message gives the name of the missing field.

#### `DUPLICATES_DETECTED`

A duplicate rule of the org found a similar record. Search for the existing record, and update it instead.

#### `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST`

The value is not in the list of the org. Take the exact value from **Object Manager** in Salesforce Setup, or from `getSummary`.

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
