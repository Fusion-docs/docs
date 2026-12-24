---
node_id: "hub-spot"
title: "HubSpot"
description: "Read, create, update, search, batch and delete HubSpot CRM records (contacts, companies, deals, tickets, products, line items, quotes, notes, tasks, activities), and manage associations, properties and pipelines."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hubspot
  - crm
  - contacts
  - companies
  - deals
  - tickets
related_nodes:
  - high-level-action
  - if-else
  - slack
---

<!-- SECTION: overview -->
# HubSpot

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with the **HubSpot CRM** from a workflow, through the **HubSpot CRM API v3** (associations: **v4**). Each run makes one request and returns the HubSpot response as JSON.

| Area | Operations |
|------|------------|
| Contacts, companies, deals, tickets | list, get, create, update, delete, search, batch read / create / update / delete |
| Line items, products, quotes, notes, tasks | list, get, create, update, delete |
| Activities (calls, emails, meetings, notes, tasks) | create, update, delete |
| Associations | get, create (default type), delete |
| Properties | list, update |
| Pipelines | list, get |

### Use Cases

- **Lead capture:** Create a contact from a form, then a deal associated with it.
- **Sync:** Read or search contacts and companies and push them to a sheet, a database or another tool.
- **Sales automation:** Move a deal to another stage when something happens elsewhere (payment, signature).
- **Support:** Create a ticket from an email or a chat message, and log a note on it.
- **Activity logging:** Log calls, emails or meetings made in other tools on the HubSpot timeline.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | Yes | HubSpot access token, sent as `Authorization: Bearer <token>`. Can also come from the input (`accessToken`, `access_token`, `token` or `apiKey`). |

Use one of these tokens:

- **Private app token** (existing legacy private apps): **Development → Legacy apps →** your app **→ Auth → Show token**. HubSpot no longer lets you create new legacy private apps (since October 2026); existing ones keep working.
- **Service Key**: HubSpot's replacement for private apps for system-to-system integrations.
- **OAuth access token** of a HubSpot app.

Give the token the **scopes** of the objects you use, e.g. `crm.objects.contacts.read` / `.write`, `crm.objects.companies.*`, `crm.objects.deals.*`, `tickets`, `crm.schemas.*.read` for properties and pipelines.

### Parameters

| Parameter | Type | Used by | Description |
|-----------|------|---------|-------------|
| `operation` | `enum` | All | The operation (see below). Default: `getContacts`. |
| `contactId`, `companyId`, `dealId`, `ticketId` | `string` | get / update / delete of that object | Record ID. |
| `lineItemId`, `productId`, `quoteId`, `noteId`, `taskId` | `string` | get / update / delete of that object | Record ID. |
| `engagementType` | `enum` | `createEngagement`, `updateEngagement`, `deleteEngagement` | `calls`, `emails`, `meetings`, `notes` or `tasks`. |
| `engagementId` | `string` | `updateEngagement`, `deleteEngagement` | Activity ID. |
| `requestBody` | `string` (JSON) | create / update / batch create / batch update / `updateProperty` | The HubSpot request body as a JSON object (see **Request bodies**). |
| `searchQuery` | `string` | `searchContacts`, `searchCompanies`, `searchDeals`, `searchTickets` | Text to search in the default searchable properties (e.g. name, email, domain). |
| `objectIds` | `string` | batch read / batch delete | Comma-separated IDs, e.g. `101,102`. |
| `limit` | `number` | list operations, `getAssociations` | Results per page (HubSpot default 10, max 100). |
| `after` | `string` | list operations, `getAssociations` | Paging cursor: `paging.next.after` of the previous response. |
| `properties` | `string` | list, get, batch read | Comma-separated properties to return, e.g. `email,firstname,lastname`. Without it, HubSpot returns a few default properties. |
| `objectType` | `string` | associations, properties, pipelines | Object type, e.g. `contacts`, `companies`, `deals`, `tickets`. Default `contacts` for properties, `deals` for pipelines. |
| `fromObjectId` | `string` | associations | Source record ID. If empty, the ID field of `objectType` is used (e.g. `contactId` for `contacts`). |
| `toObjectType`, `toObjectId` | `string` | associations | Target object type and record ID. |
| `propertyName` | `string` | `updateProperty` | Internal name of the property. |
| `pipelineId` | `string` | `getPipeline` | Pipeline ID (`default` for the default deal pipeline). |

> IDs, the token and the body can also come from the input data with the same names (or `contact_id`, `deal_id`, `body`...). A value set in the node wins over the input.

### Operations

#### Contacts, companies, deals, tickets

`<Object>` is `Contact` / `Contacts`, `Company` / `Companies`, `Deal` / `Deals` or `Ticket` / `Tickets`.

| Operation | Request |
|-----------|---------|
| `get<Objects>` (e.g. `getContacts`) | `GET /crm/v3/objects/<type>?limit=&after=&properties=` |
| `get<Object>` | `GET /crm/v3/objects/<type>/{id}?properties=` |
| `create<Object>` | `POST /crm/v3/objects/<type>` with `requestBody` |
| `update<Object>` | `PATCH /crm/v3/objects/<type>/{id}` with `requestBody` |
| `delete<Object>` | `DELETE /crm/v3/objects/<type>/{id}` (moves it to the recycle bin) |
| `search<Objects>` | `POST /crm/v3/objects/<type>/search` with `{ "query": "<searchQuery>" }` |
| `batchRead<Objects>` | `POST /crm/v3/objects/<type>/batch/read` with the `objectIds` (and `properties`) |
| `batchCreate<Objects>` | `POST /crm/v3/objects/<type>/batch/create` with `requestBody` |
| `batchUpdate<Objects>` | `POST /crm/v3/objects/<type>/batch/update` with `requestBody` |
| `batchDelete<Objects>` | `POST /crm/v3/objects/<type>/batch/archive` with the `objectIds` |

#### Line items, products, quotes, notes, tasks

Same pattern with `line_items`, `products`, `quotes`, `notes`, `tasks`: `getLineItems`, `getLineItem`, `createLineItem`, `updateLineItem`, `deleteLineItem`, and the same for `Product`, `Quote`, `Note` and `Task`.

#### Activities

| Operation | Request |
|-----------|---------|
| `createEngagement` | `POST /crm/v3/objects/<engagementType>` with `requestBody` |
| `updateEngagement` | `PATCH /crm/v3/objects/<engagementType>/{engagementId}` with `requestBody` |
| `deleteEngagement` | `DELETE /crm/v3/objects/<engagementType>/{engagementId}` |

#### Associations (v4)

| Operation | Request |
|-----------|---------|
| `getAssociations` | `GET /crm/v4/objects/{objectType}/{fromObjectId}/associations/{toObjectType}` |
| `createAssociation` | `PUT /crm/v4/objects/{objectType}/{fromObjectId}/associations/default/{toObjectType}/{toObjectId}` (HubSpot's default association, e.g. contact ↔ company) |
| `deleteAssociation` | `DELETE /crm/v4/objects/{objectType}/{fromObjectId}/associations/{toObjectType}/{toObjectId}` (removes all association labels between the two records) |

#### Properties and pipelines

| Operation | Request |
|-----------|---------|
| `getProperties` | `GET /crm/v3/properties/{objectType}` |
| `updateProperty` | `PATCH /crm/v3/properties/{objectType}/{propertyName}` with `requestBody` (e.g. new label or options) |
| `getPipelines` | `GET /crm/v3/pipelines/{objectType}` (`deals` or `tickets`) |
| `getPipeline` | `GET /crm/v3/pipelines/{objectType}/{pipelineId}` |

### Request bodies

`requestBody` is the JSON body HubSpot expects, as text. Property values use the **internal names** of the properties (see `getProperties`).

**Create or update one record:**

```json
{ "properties": { "email": "sara@example.com", "firstname": "Sara", "lastname": "Alami" } }
```

**Create a deal already associated with a contact** (association type `3` = deal to contact):

```json
{
  "properties": { "dealname": "Website redesign", "amount": "2500", "pipeline": "default", "dealstage": "appointmentscheduled" },
  "associations": [
    { "to": { "id": "101" }, "types": [{ "associationCategory": "HUBSPOT_DEFINED", "associationTypeId": 3 }] }
  ]
}
```

**Batch create:**

```json
{ "inputs": [ { "properties": { "email": "a@example.com" } }, { "properties": { "email": "b@example.com" } } ] }
```

**Batch update:**

```json
{ "inputs": [ { "id": "101", "properties": { "lifecyclestage": "customer" } } ] }
```

**Log a call** (`createEngagement`, `engagementType: calls`):

```json
{ "properties": { "hs_timestamp": "2026-12-23T10:00:00Z", "hs_call_title": "Discovery call", "hs_call_body": "Discussed the quote", "hs_call_duration": "600000" } }
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` / `string` | Triggers the node. Can carry the token, IDs, `searchQuery` or the body (see **Parameters**). A plain string is used as the record ID for contact, company, deal and ticket get / update / delete. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The HubSpot response as JSON. A response without body (e.g. a delete) becomes `{ "status": 204 }`. |
| `error` | `Error` | `HubSpot <operation> failed: <reason>`: a missing field (e.g. `contactId is required for this operation`), invalid JSON, or `HubSpot API Error: <status> <text> - <HubSpot message>`. The token is never shown in errors. |

### Output Examples

IDs and dates change on each run.

#### `getContacts`

```json
{
  "results": [
    {
      "id": "101",
      "properties": {
        "createdate": "2026-12-23T10:12:44.123Z",
        "email": "sara@example.com",
        "firstname": "Sara",
        "lastname": "Alami",
        "hs_object_id": "101",
        "lastmodifieddate": "2026-12-23T10:12:44.123Z"
      },
      "createdAt": "2026-12-23T10:12:44.123Z",
      "updatedAt": "2026-12-23T10:12:44.123Z",
      "archived": false
    }
  ],
  "paging": {
    "next": {
      "after": "102",
      "link": "https://api.hubapi.com/crm/v3/objects/contacts?after=102"
    }
  }
}
```

#### `createContact` / `getContact` / `updateContact`

```json
{
  "id": "101",
  "properties": {
    "createdate": "2026-12-23T10:12:44.123Z",
    "email": "sara@example.com",
    "firstname": "Sara",
    "lastname": "Alami",
    "hs_object_id": "101",
    "lastmodifieddate": "2026-12-23T10:12:44.123Z"
  },
  "createdAt": "2026-12-23T10:12:44.123Z",
  "updatedAt": "2026-12-23T10:12:44.123Z",
  "archived": false
}
```

#### `searchContacts`

```json
{
  "total": 1,
  "results": [
    {
      "id": "101",
      "properties": {
        "createdate": "2026-12-23T10:12:44.123Z",
        "email": "sara@example.com",
        "firstname": "Sara",
        "lastname": "Alami",
        "hs_object_id": "101",
        "lastmodifieddate": "2026-12-23T10:12:44.123Z"
      },
      "createdAt": "2026-12-23T10:12:44.123Z",
      "updatedAt": "2026-12-23T10:12:44.123Z",
      "archived": false
    }
  ]
}
```

#### `batchReadContacts` / `batchCreateContacts` / `batchUpdateContacts`

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "id": "101",
      "properties": {
        "createdate": "2026-12-23T10:12:44.123Z",
        "email": "sara@example.com",
        "firstname": "Sara",
        "lastname": "Alami",
        "hs_object_id": "101",
        "lastmodifieddate": "2026-12-23T10:12:44.123Z"
      },
      "createdAt": "2026-12-23T10:12:44.123Z",
      "updatedAt": "2026-12-23T10:12:44.123Z",
      "archived": false
    }
  ],
  "startedAt": "2026-12-23T10:12:44.100Z",
  "completedAt": "2026-12-23T10:12:44.180Z"
}
```

#### `deleteContact` / `batchDeleteContacts` / `deleteAssociation`

```json
{
  "status": 204
}
```

#### `getAssociations` (contact → companies)

```json
{
  "results": [
    {
      "toObjectId": 2001,
      "associationTypes": [
        {
          "category": "HUBSPOT_DEFINED",
          "typeId": 279,
          "label": null
        },
        {
          "category": "HUBSPOT_DEFINED",
          "typeId": 1,
          "label": "Primary"
        }
      ]
    }
  ]
}
```

#### `createAssociation`

```json
{
  "status": "COMPLETE",
  "results": [
    {
      "from": {
        "id": "101"
      },
      "to": {
        "id": "2001"
      },
      "associationSpec": {
        "associationCategory": "HUBSPOT_DEFINED",
        "associationTypeId": 279
      }
    }
  ],
  "startedAt": "2026-12-23T10:15:02.000Z",
  "completedAt": "2026-12-23T10:15:02.050Z"
}
```

#### `getPipelines` (deals)

```json
{
  "results": [
    {
      "id": "default",
      "label": "Sales Pipeline",
      "displayOrder": 0,
      "archived": false,
      "stages": [
        {
          "id": "appointmentscheduled",
          "label": "Appointment Scheduled",
          "displayOrder": 0,
          "metadata": {
            "isClosed": "false",
            "probability": "0.2"
          }
        },
        {
          "id": "closedwon",
          "label": "Closed Won",
          "displayOrder": 5,
          "metadata": {
            "isClosed": "true",
            "probability": "1.0"
          }
        }
      ]
    }
  ]
}
```

#### Paging

List operations return up to `limit` records. When `paging.next.after` is present, run the node again with `after` set to that value to get the next page.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use HubSpot in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HubSpot Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### List contacts with chosen properties

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "getContacts",
  "limit": 50,
  "properties": "email,firstname,lastname,lifecyclestage"
}
```

#### Create a contact from a form

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "createContact",
  "requestBody": "{\"properties\": {\"email\": \"{{ input.email }}\", \"firstname\": \"{{ input.firstName }}\", \"lastname\": \"{{ input.lastName }}\"}}"
}
```

#### Search companies

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "searchCompanies",
  "searchQuery": "acme"
}
```

#### Move a deal to Closed Won

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "updateDeal",
  "dealId": "{{ input.dealId }}",
  "requestBody": "{\"properties\": {\"dealstage\": \"closedwon\"}}"
}
```

#### Associate a contact with a company

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "createAssociation",
  "objectType": "contacts",
  "fromObjectId": "101",
  "toObjectType": "companies",
  "toObjectId": "2001"
}
```

#### Read several contacts at once

```json
{
  "accessToken": "{{ secrets.HUBSPOT_TOKEN }}",
  "operation": "batchReadContacts",
  "objectIds": "101,102,103",
  "properties": "email,firstname"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the access token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the token only the scopes the workflow needs (read-only scopes for read-only workflows).
- Delete and batch delete operations move records to the HubSpot recycle bin; check IDs before running them.
- CRM records hold personal data: only sync them to systems allowed to store it.
- The node never follows HTTP redirects and removes the token from error messages.

<!-- /SECTION: security -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: HubSpot example workflow
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HubSpot API Error: 401 Unauthorized - ...`
- **Cause:** The token is wrong, expired (OAuth tokens last 30 minutes) or was rotated.
- **Solution:** Paste a valid token without the `Bearer` prefix.

#### `HubSpot API Error: 403 Forbidden - ... MISSING_SCOPES ...`
- **Cause:** The token does not have the scope of the object (e.g. `crm.objects.deals.write`).
- **Solution:** Add the scope to the app or Service Key and use the new token.

#### `HubSpot API Error: 404 Not Found - ...`
- **Cause:** The record ID does not exist (or was deleted), or the `objectType` is wrong.
- **Solution:** Check the ID with a list or search operation and use the plural object names (`contacts`, `companies`...).

#### `HubSpot API Error: 400 Bad Request - ... PROPERTY_DOESNT_EXIST ...` / `INVALID_OPTION`
- **Cause:** A property in `requestBody` is not an internal property name, or a value is not one of its options (e.g. a `dealstage` ID).
- **Solution:** Get the internal names and options with `getProperties`, and stage IDs with `getPipelines`.

#### `HubSpot API Error: 409 Conflict - Contact already exists ...`
- **Cause:** A contact with this email already exists.
- **Solution:** Search it first and use `updateContact`.

#### `Invalid JSON in requestBody: ...` / `requestBody must be a JSON object`
- **Cause:** `requestBody` is not valid JSON (single quotes, trailing comma, unescaped quotes from an expression) or is an array.
- **Solution:** Use a JSON object with double quotes, e.g. `{ "properties": { ... } }`.

#### `<field> is required for this operation` / `searchQuery is required for search operations` / `objectType and toObjectType are required for association operations`
- **Cause:** A field the operation needs is empty.
- **Solution:** Fill in the field named in the message (in the node or in the input).

#### `HubSpot API Error: 429 Too Many Requests`
- **Cause:** HubSpot rate limit reached.
- **Solution:** Space out the runs, and use batch operations for many records.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-23 | Rewritten: all operations with their requests, request bodies, output examples, authentication (private apps, Service Keys, OAuth), security and troubleshooting |
| 1.0.0 | 2026-10-12 | Initial page |

<!-- /SECTION: changelog -->
