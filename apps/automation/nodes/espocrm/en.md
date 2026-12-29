---
node_id: "espocrm"
title: "EspoCRM"
description: "Read, create, update and delete EspoCRM records of any entity, manage relationships, post to streams and read metadata."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - espocrm
  - crm
  - sales
  - contacts
  - open-source
related_nodes:
  - twenty
  - hub-spot
  - pipedrive
  - zoho-crm
---

<!-- SECTION: overview -->
# EspoCRM

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **EspoCRM**, the open-source CRM: read, create, update and delete records of any entity (Account, Contact, Lead, Opportunity, Case, Task, Meeting, Call and custom entities), list, link and unlink related records, read and post to a record's stream, and read the entities and fields of your EspoCRM. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Lead capture:** Create a lead or a contact from a form, an email or a chat. Duplicate detection stops copies unless you skip it.
- **Account sync:** Find an account by a field (e.g. its website or email) and update it, or create it if it does not exist.
- **Activity log:** Post a note on the stream of an account, a contact or an opportunity when something happens in another tool.
- **Relationships:** Link contacts to accounts, opportunities to contacts, documents to records.
- **Reporting:** Read records with filters (e.g. leads created in the last 7 days) and send them to a sheet, a warehouse or an AI node.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `record` (any entity) | `getAll`, `get`, `create`, `update`, `delete` |
| `related` (records linked to a record) | `getAll`, `link`, `unlink` |
| `stream` (notes of a record) | `getAll`, `post` |
| `metadata` | `entities`, `fields` |
| `user` | `me` (the API user; checks the connection) |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | Yes | Address of your EspoCRM, e.g. `https://crm.example.com` or `https://yourname.espocloud.com` (without `/api/v1`). |
| `apiKey` | `string` | Yes | API key of an API user, sent as `X-Api-Key`. |

To get the key, as an administrator in EspoCRM:
1. **Administration → Roles → Create Role**: enable the entities the workflow needs (e.g. Account, Contact, Lead, Note) with the create, read, edit and delete levels you want.
2. **Administration → API Users → Create API User**: authentication method **API Key**, add the role, save, and copy the key.

An API user without a role has no access (errors `403 No read access`).

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | `record` (default), `related`, `stream`, `metadata` or `user`. |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `recordOperation`. Each resource only lists its own operations. |
| `entityType` | `string` | Most operations | Entity type, as in **Administration → Entity Manager**: `Account`, `Contact`, `Lead`, `Opportunity`, `Case`, `Task`, `Meeting`, `Call`, or a custom entity such as `CPet`. |
| `id` | `string` | get, update, delete, related, stream | ID of the record. |
| `link` | `string` | related | Name of the relationship, e.g. `contacts`, `opportunities`, `cases`, `documents` (Entity Manager → Relationships). |
| `foreignId` | `string` | link, unlink | ID of the record to link or unlink. Several IDs: comma-separated. |

### Lists (getAll)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `filterField` | `string` | | Field to filter on, e.g. `status`, `emailAddress`, `createdAt`. |
| `filterType` | `enum` | `equals` | `equals`, `notEquals`, `contains`, `notContains`, `startsWith`, `endsWith`, `like`, `greaterThan`, `greaterThanOrEquals`, `lessThan`, `lessThanOrEquals`, `in`, `notIn`, `isNull`, `isNotNull`, `isTrue`, `isFalse`, `today`, `past`, `future`, `lastXDays`, `nextXDays`, `after`, `before`, `between`, `linkedWith`, `notLinkedWith`. Used only when `filterField` is set. |
| `filterValue` | `string` | | Value to compare with. Lists (`in`, `notIn`, `between`, `linkedWith`): comma-separated. Not needed for `isNull`, `isNotNull`, `isTrue`, `isFalse`, `today`, `past`, `future`. |
| `whereJson` | `string` | | More filters, as an EspoCRM where array, e.g. `[{"type": "equals", "attribute": "status", "value": "New"}]`. Combined with the filter above (AND). |
| `textFilter` | `string` | | Full-text search, as in the search bar (`*` wildcard). |
| `primaryFilter` | `string` | | Named list filter, e.g. `open`, `actual`, `completed`. |
| `boolFilterList` | `string` | | Named bool filters, comma-separated, e.g. `onlyMy, followed`. |
| `orderBy` | `string` | | Field to sort by, e.g. `createdAt`. |
| `order` | `enum` | `desc` | `desc` or `asc`. Used only with `orderBy`. |
| `select` | `string` | | Comma-separated fields to return, e.g. `id,name,emailAddress`. |
| `returnAll` | `boolean` | `false` | Read every page instead of stopping at `limit`. Also on stream. |
| `limit` | `number` | `50` | Maximum number of results. Also on stream. |

### Create and update (record)

On **update**, only the fields you fill are changed.

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Name (accounts, opportunities, cases, tasks, meetings…). |
| `firstName`, `lastName` | `string` | Contacts and leads. |
| `emailAddress`, `phoneNumber` | `string` | Email and phone. |
| `status` | `string` | Status, as in your EspoCRM (e.g. `New`, `Planned`, `Completed`). |
| `description` | `string` | Description. |
| `accountId` | `string` | Related account. |
| `assignedUserId` | `string` | User the record is assigned to. |
| `dataJson` | `string` | Any other fields as a JSON object, e.g. `{"industry": "Software", "amount": 12500, "closeDate": "2027-03-31"}`. Overrides the fields above. |
| `skipDuplicateCheck` | `boolean` | Create only. Create even if EspoCRM finds a possible duplicate. Off: EspoCRM refuses with a 409 error listing the duplicates. |

Use **Metadata → fields** to see the field names of an entity.

### Stream

| Parameter | Type | Description |
|-----------|------|-------------|
| `post` | `string` | Text of the note to post on the record's stream. |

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
| `error` | `Error` | Missing field, bad JSON, or the EspoCRM error (e.g. `EspoCRM API error (403): No read access.`). |

`data` is the EspoCRM record or list. Deletes return `{ deleted: true, id }`; link and unlink return `{ linked: true }` / `{ unlinked: true }` with the IDs.

#### Record → create (shortened)

```json
{
  "success": true,
  "resource": "record",
  "operation": "create",
  "data": {
    "id": "5b99701bd35724d8f",
    "name": "Acme",
    "deleted": false,
    "industry": "Software",
    "description": "New customer",
    "createdAt": "2026-12-29 14:44:30"
  }
}
```

#### Record → getAll (shortened)

```json
{
  "success": true,
  "resource": "record",
  "operation": "getAll",
  "count": 1,
  "total": 12,
  "data": [
    {
      "id": "7bf707619de3fb381",
      "name": "Sara Alami",
      "emailAddress": "sara@acme.com"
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
title: Add a lead to EspoCRM
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **EspoCRM Node:** Creates a lead in EspoCRM from the trigger data.
3. **Log Node:** Displays the result.

### Example Configurations

#### Create a lead

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "record",
  "recordOperation": "create",
  "entityType": "Lead",
  "firstName": "Sara",
  "lastName": "Alami",
  "emailAddress": "sara@acme.com",
  "status": "New",
  "dataJson": "{\"source\": \"Web Site\"}"
}
```

#### Leads of the last 7 days

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "record",
  "recordOperation": "getAll",
  "entityType": "Lead",
  "filterField": "createdAt",
  "filterType": "lastXDays",
  "filterValue": "7",
  "orderBy": "createdAt",
  "order": "desc",
  "returnAll": true
}
```

#### Find an account by website

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "record",
  "recordOperation": "getAll",
  "entityType": "Account",
  "filterField": "website",
  "filterType": "equals",
  "filterValue": "https://acme.com",
  "limit": 1
}
```

#### Update an opportunity

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "record",
  "recordOperation": "update",
  "entityType": "Opportunity",
  "id": "5b99701bd35724d8f",
  "dataJson": "{\"stage\": \"Closed Won\", \"amount\": 12500}"
}
```

#### Link a contact to an account

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "related",
  "relatedOperation": "link",
  "entityType": "Account",
  "id": "5b99701bd35724d8f",
  "link": "contacts",
  "foreignId": "7bf707619de3fb381"
}
```

#### Post a note on an account

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "stream",
  "streamOperation": "post",
  "entityType": "Account",
  "id": "5b99701bd35724d8f",
  "post": "Invoice paid in Stripe."
}
```

#### List the fields of an entity

```json
{
  "baseUrl": "https://crm.example.com",
  "apiKey": "<your EspoCRM API key>",
  "resource": "metadata",
  "metadataOperation": "fields",
  "entityType": "Contact"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Use a dedicated API user with a role that only covers the entities the workflow needs.
- Deleting a record cannot be undone from the node. Test on a copy or with a role without delete access first.
- Use an HTTPS `baseUrl`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `EspoCRM API error (401)`
- **Cause:** Wrong API key, or the API user is inactive.
- **Solution:** Copy the key again from **Administration → API Users** and check that the user is active. Use the **user → me** operation to test the connection.

#### `EspoCRM API error (403): No read access` / `No create access`
- **Cause:** The API user's role has no access to this entity or action.
- **Solution:** In **Administration → Roles**, enable the entity and set the create, read, edit and delete levels, then check that the role is set on the API user.

#### `EspoCRM API error (409): duplicate; possible duplicates: …`
- **Cause:** EspoCRM found a record that looks the same (e.g. same name or email).
- **Solution:** Update the existing record (its ID is in the message), or turn on `skipDuplicateCheck`.

#### `EspoCRM API error (400)` on a filter or a field
- **Cause:** The field name does not exist on this entity.
- **Solution:** Check the names with **metadata → fields** and use them in `filterField`, `select` or `dataJson`.

#### `entityType is required for this operation`
- **Cause:** No entity given.
- **Solution:** Fill `entityType` with the name from the Entity Manager, e.g. `Account`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
