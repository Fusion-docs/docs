---
node_id: "salesforce-task"
title: "Salesforce - Task"
description: "Create, update, fetch, list, and delete Salesforce Tasks."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - tasks
  - activities
related_nodes:
  - hub-spot
  - odoo
  - gmail
---

<!-- SECTION: header -->
# Salesforce - Task

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Create, read, change and delete the tasks of a Salesforce org.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In Salesforce, a task is an action to do, such as a call or an email. It can be linked to a person and to another record.

### Use Cases

- Create a follow-up task after a form is sent.
- Record a phone call made with another tool.
- Read the tasks to prepare a daily summary.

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
| `create` | Create a task | `createSubject` |
| `update` | Change it | `taskId` |
| `get` | Read one record | `taskId` |
| `getAll` | Read the records | — |
| `delete` | Delete it | `taskId` |
| `getSummary` | Read the fields and the metadata of the object | — |

### Finding and reading records

`taskId` is used by every operation on one record, `fields` by `get`, and the others by `getAll`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `taskId` | `string` | Id of the record, from a `create` or `getAll` result |
| `fields` | `string` | Fields to return, for example `Id,Name`. Empty: the default fields |
| `autoFetch` | `boolean` | Default `true`. Keep reading pages until all the records, or `maxFetch`, are read |
| `maxFetch` | `number` | Maximum number of records to return |
| `scanAll` | `boolean` | Default `false`. Also return deleted and archived records |

### Content of the task

For `create` and `update`. An empty field is not sent, so it does not erase the value in Salesforce.

| Parameter | Type | Description |
|-----------|------|-------------|
| `createSubject` | `string` | Subject, for `create` |
| `subject` | `string` | New subject, for `update` |
| `whoId` | `string` | Id of the contact or the lead |
| `whatId` | `string` | Id of the account, the opportunity or another record |
| `activityDate` | `string` | Due date, as `YYYY-MM-DD` |
| `status` | `string` | Status, a value of the picklist |
| `priority` | `string` | Priority, a value of the picklist, for example `High` |
| `description` | `string` | Description |
| `ownerId` | `string` | Id of the user who owns the record |
| `isReminderSet` | `boolean` | Turn on a reminder |
| `reminderDateTime` | `string` | When to remind, for example `2027-01-15T09:00:00Z` |

### Repeated task

| Parameter | Type | Description |
|-----------|------|-------------|
| `isRecurrence` | `boolean` | Repeat the task |
| `recurrenceType` | `string` | For example `RecursDaily` or `RecursWeekly` |
| `recurrenceStartDateOnly`, `recurrenceEndDateOnly` | `string` | First and last date, as `YYYY-MM-DD` |
| `recurrenceInterval` | `number` | Repeat every this many days or weeks |

### Phone call

| Parameter | Type | Description |
|-----------|------|-------------|
| `callType` | `string` | `Inbound`, `Outbound` or `Internal` |
| `callDurationInSeconds` | `number` | Length of the call |
| `callDisposition` | `string` | Result of the call |
| `callObject` | `string` | Identifier given by the call center |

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
  "id": "00TXXXXXXXXXXXXXXX",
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

- `records` holds the records, with their Salesforce field names, such as `Id` and `Subject`.
- `totalSize` is the number of records in the org. It can be higher than the number of records received when `maxFetch` is set.
- `totalSize` at `0` is not an error: the org holds no record of this type.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Create a follow-up task

```json
{
  "operation": "create",
  "createSubject": "Call {{input.name}}",
  "whoId": "{{input.contactId}}",
  "activityDate": "2027-01-15",
  "priority": "High"
}
```

### Close a task

```json
{
  "operation": "update",
  "taskId": "{{input.id}}",
  "status": "Completed"
}
```

### Read ten tasks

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
title: Work with Salesforce tasks
```

The workflow is **Manual Trigger -> Salesforce - Task -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. For a first run that changes nothing in Salesforce, choose `getAll`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `REQUIRED_FIELD_MISSING`

The org can require more fields than Salesforce does by default. The message gives the name of the missing field.

#### `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST`

The value is not in the list of the org. Take the exact value from **Object Manager** in Salesforce Setup, or from `getSummary`.

#### The person or the record is refused

`whoId` takes a contact or a lead. `whatId` takes the other records, such as an account.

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
