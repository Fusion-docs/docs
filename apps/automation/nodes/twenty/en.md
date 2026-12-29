---
node_id: "twenty"
title: "Twenty"
description: "Manage Twenty CRM people, companies, opportunities, notes, tasks and custom object records."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - twenty
  - crm
  - sales
  - contacts
  - open-source
related_nodes:
  - hub-spot
  - pipedrive
  - zoho-crm
  - salesforce-contact
---

<!-- SECTION: overview -->
# Twenty

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Twenty**, the open-source CRM: people, companies, opportunities, notes and tasks, links between notes or tasks and records, workspace members, and the records of any object, custom objects included. Pick a **Resource**, then one of the operations that resource supports; only the fields of that operation are shown.

### Use Cases

- **Lead capture:** Create a person and their company from a form, an email or a chat, with `upsert` so existing contacts are updated instead of duplicated.
- **Sales pipeline:** Create opportunities from quotes or payments and move their stage as deals progress.
- **Activity log:** Add a note or a task and link it to the person, company or opportunity it is about.
- **Sync and reporting:** Read records with a filter (e.g. everything created this week) and send them to a sheet, a warehouse or an AI node.
- **Custom objects:** Read and write any object of your data model with the `record` resource.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `person`, `company`, `opportunity`, `note`, `task` | `getAll`, `get`, `create`, `update`, `delete`, `restore` |
| `record` (any object, by its API name) | `getAll`, `get`, `create`, `update`, `delete`, `restore` |
| `noteTarget`, `taskTarget` (link a note or task to a record) | `getAll`, `create`, `delete` |
| `workspaceMember` | `getAll`, `get` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Twenty API key, sent as `Authorization: Bearer <key>`. |
| `baseUrl` | `string` | No | `https://api.twenty.com` (default) for Twenty Cloud, or the address of your self-hosted Twenty, e.g. `https://crm.example.com`. |

Create the key in Twenty: **Settings → APIs & Webhooks → Create API key**. The key acts with the role it is given there.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | What to work on (default `person`). |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `companyOperation`. Each resource only lists its own operations. |
| `objectName` | `string` | For `record` | API name of the object, plural, as shown in **Settings → Data model** (e.g. `people`, `pets`). |
| `id` | `string` | get, update, delete, restore | ID (UUID) of the record. |

### Lists (getAll)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `filter` | `string` | | `field[comparator]:value`, comma-separated. E.g. `name.firstName[eq]:John`, `emails.primaryEmail[ilike]:%@acme.com`, `createdAt[gte]:2026-01-01`. Comparators: `eq`, `neq`, `in`, `gt`, `gte`, `lt`, `lte`, `like`, `ilike`, `is` (`NULL` / `NOT_NULL`), `startsWith`. |
| `orderBy` | `string` | | `field[Direction]`, comma-separated, e.g. `createdAt[DescNullsLast]`. Directions: `AscNullsFirst`, `AscNullsLast`, `DescNullsFirst`, `DescNullsLast`. |
| `returnAll` | `boolean` | `false` | Read every page instead of stopping at `limit`. |
| `limit` | `number` | `50` | Maximum number of results. |
| `depth` | `number` | `1` | `0`: the record only. `1`: also its direct relations (e.g. a person's company). Also on get, create, update, restore. |
| `fieldsToReturn` | `string` | | Comma-separated fields to return, e.g. `id,name,emails`. Also on get. |

### Create and update fields

Only the fields of the chosen resource are shown. On **update**, only the fields you fill are changed.

| Resource | Fields |
|----------|--------|
| person | `firstName`, `lastName`, `email`, `phone`, `phoneCountry` (`MA`, `+212` or `MA +212`), `jobTitle`, `companyId`, `linkedinUrl` |
| company | `name` (required to create), `domain`, `linkedinUrl`, `amount` + `currencyCode` (annual revenue), `ownerId` (account owner) |
| opportunity | `name` (required to create), `amount` + `currencyCode` (default `USD`), `stage`, `closeDate`, `companyId`, `pointOfContactId`, `ownerId` |
| note | `title`, `body` (markdown) |
| task | `title`, `body` (markdown), `status` (`TODO`, `IN_PROGRESS`, `DONE`), `dueAt`, `assigneeId` |
| record | `dataJson` only |

| Parameter | Type | Description |
|-----------|------|-------------|
| `dataJson` | `string` | Fields as a JSON object in Twenty format. On the built-in objects it adds to or overrides the fields above, e.g. `{"address": {"addressCity": "Rabat"}}`; for `record` it is the whole record, e.g. `{"name": "Rex", "breed": "lab"}`. |
| `upsert` | `boolean` | Create only. Update the record if one with the same unique field (e.g. email, domain) already exists. |
| `permanent` | `boolean` | Delete only. Off (default): soft delete, the record goes to the trash and can be restored. On: deleted for good. |

Amounts are given in normal units (`12500.50`); the node sends them in micros, as Twenty stores them. `stage` and `status` are sent in upper case. Fields that do not exist in your workspace are refused by Twenty: check **Settings → Data model**, and use `dataJson` for your own fields.

### Note and task targets

| Parameter | Type | Description |
|-----------|------|-------------|
| `noteId` / `taskId` | `string` | The note or task. |
| `targetType` | `enum` | `person` (default), `company` or `opportunity`. |
| `targetId` | `string` | ID of that record. |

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
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` and `total` for lists. |
| `error` | `Error` | Missing field, bad JSON, or the Twenty error (e.g. `Twenty API error (400): Object person doesn't have any "city" field.`). |

`data` is the Twenty record or list. Deletes return `{ deleted: true, permanent, id }`.

#### Person → create (shortened)

```json
{
  "success": true,
  "resource": "person",
  "operation": "create",
  "data": {
    "id": "4d624379-be56-45f8-b6a7-ed5da6794555",
    "createdAt": "2026-12-29T10:18:20.452Z",
    "deletedAt": null,
    "name": {
      "firstName": "Sara",
      "lastName": "Alami"
    },
    "emails": {
      "primaryEmail": "sara@acme.com",
      "additionalEmails": null
    },
    "phones": {
      "primaryPhoneNumber": "612345678",
      "primaryPhoneCountryCode": "MA",
      "primaryPhoneCallingCode": "+212"
    },
    "jobTitle": "CTO",
    "companyId": "86371e96-f71b-4439-9a55-db7d0f87447d"
  }
}
```

#### Company → getAll (shortened)

```json
{
  "success": true,
  "resource": "company",
  "operation": "getAll",
  "count": 1,
  "total": 6,
  "data": [
    {
      "id": "86371e96-f71b-4439-9a55-db7d0f87447d",
      "name": "Acme",
      "domainName": {
        "primaryLinkUrl": "https://acme.com"
      },
      "annualRevenue": {
        "amountMicros": 250000000000,
        "currencyCode": "EUR"
      }
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a lead to Twenty
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Twenty Node:** Creates or updates a person in Twenty from the trigger data.
3. **Log Node:** Displays the result.

### Example Configurations

#### Add a lead (create or update)

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "person",
  "personOperation": "create",
  "firstName": "Sara",
  "lastName": "Alami",
  "email": "sara@acme.com",
  "phone": "612345678",
  "phoneCountry": "MA +212",
  "jobTitle": "CTO",
  "upsert": true
}
```

#### Create a company

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "company",
  "companyOperation": "create",
  "name": "Acme",
  "domain": "https://acme.com",
  "amount": 250000,
  "currencyCode": "EUR"
}
```

#### Create an opportunity

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "opportunity",
  "opportunityOperation": "create",
  "name": "Acme - annual plan",
  "amount": 12500.5,
  "currencyCode": "EUR",
  "stage": "PROPOSAL",
  "closeDate": "2027-03-31",
  "companyId": "86371e96-f71b-4439-9a55-db7d0f87447d"
}
```

#### People created this week

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "person",
  "personOperation": "getAll",
  "filter": "createdAt[gte]:2026-12-28",
  "orderBy": "createdAt[DescNullsLast]",
  "returnAll": true
}
```

#### Add a note and link it to a person

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "noteTarget",
  "noteTargetOperation": "create",
  "noteId": "80dbb0d2-51ac-4ff1-92f9-5d5ab830b8f5",
  "targetType": "person",
  "targetId": "4d624379-be56-45f8-b6a7-ed5da6794555"
}
```

#### Create a task

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "task",
  "taskOperation": "create",
  "title": "Send the proposal",
  "body": "Include the **annual** discount.",
  "status": "TODO",
  "dueAt": "2027-01-15T17:00:00Z"
}
```

#### Custom object record

```json
{
  "apiKey": "<your Twenty API key>",
  "baseUrl": "https://api.twenty.com",
  "resource": "record",
  "recordOperation": "create",
  "objectName": "pets",
  "dataJson": "{\"name\": \"Rex\", \"breed\": \"lab\"}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key can read and change every record its role allows. Give it a role with only the objects the workflow needs (**Settings → Roles**).
- Prefer soft delete (the default): records stay in the trash and can be restored. `permanent` cannot be undone.
- For self-hosted Twenty, use an HTTPS `baseUrl`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Twenty API error (401)`
- **Cause:** Wrong, revoked or expired API key, or a key from another workspace.
- **Solution:** Create a new key in **Settings → APIs & Webhooks** and check `baseUrl`.

#### `Object person doesn't have any "city" field.`
- **Cause:** The field does not exist in your workspace's data model (fields differ between versions and workspaces).
- **Solution:** Check the field names in **Settings → Data model** and send your fields with `dataJson`.

#### `objectName is required for this operation`
- **Cause:** The `record` resource needs the object's API name.
- **Solution:** Use the plural API name from **Settings → Data model**, e.g. `pets`.

#### `name is required for this operation`
- **Cause:** Companies and opportunities need a name to be created.
- **Solution:** Fill `name`.

#### A filter returns nothing or an error
- **Cause:** Wrong field path or comparator. Composite fields need their sub-field.
- **Solution:** Use e.g. `name.firstName[eq]:John` or `emails.primaryEmail[ilike]:%@acme.com`, not `name[eq]:John`.

#### The record is gone after delete
- **Cause:** Delete is a soft delete by default.
- **Solution:** Use `restore` with its ID, or open the trash in Twenty. Records deleted with `permanent` cannot be restored.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
