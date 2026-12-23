---
node_id: "high-level-action"
title: "HighLevel"
description: "Manage contacts, opportunities, contact tasks and calendar appointments in HighLevel (GoHighLevel / LeadConnector) through the HighLevel API v2."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - highlevel
  - gohighlevel
  - crm
  - contacts
  - opportunities
  - appointments
related_nodes:
  - hub-spot
  - if-else
  - slack
---

<!-- SECTION: overview -->
# HighLevel

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with a **HighLevel** (GoHighLevel, LeadConnector) sub-account from a workflow, through the **HighLevel API v2** (`services.leadconnectorhq.com`). The node covers:

| Area | Operations |
|------|------------|
| Contacts | `listContacts`, `getContact`, `createContact`, `updateContact`, `deleteContact` |
| Opportunities | `listOpportunities`, `getOpportunity`, `createOpportunity`, `updateOpportunity`, `deleteOpportunity` |
| Contact tasks | `listTasks`, `getTask`, `updateTask`, `deleteTask` |
| Calendars | `listCalendars`, `bookAppointment` |

### Use Cases

- **Lead capture:** Create a contact with tags from a website form, a chatbot or an ad lead.
- **Sales pipeline:** Create an opportunity for a new lead, then move it to another stage or mark it won.
- **Booking:** Book an appointment on a calendar when a customer picks a time in another tool.
- **Sync:** Read contacts and opportunities and push them to a sheet, a database or another CRM.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | Yes | **Private Integration token** (or an OAuth access token) of the sub-account, sent as `Authorization: Bearer <token>`. |
| `locationId` | `string` | For list, create and booking operations | ID of the sub-account (location). |

- **Token:** in the sub-account, **Settings → Private Integrations → Create new Integration**. Give it the scopes the workflow needs: contacts (read / write), opportunities (read / write), calendars and calendar events (read / write). The token is shown once.
- **Location ID:** **Settings → Business Profile**, or in the sub-account URL (`/location/<locationId>/...`).

The node sends the header `Version: 2021-07-28` on every request.

### Parameters

| Parameter | Type | Used by | Description |
|-----------|------|---------|-------------|
| `operation` | `enum` | All | One of the operations above. Default: `listContacts`. |
| `contactId` | `string` | `getContact`, `updateContact`, `deleteContact`, all task operations | Contact ID. |
| `listContactsParams` | `object` | `listContacts` | `limit` (default `20`, max `100`), `query` (name, email or phone). |
| `contactData` | `object` | `createContact`, `updateContact` | `firstName`, `lastName`, `email`, `phone` (e.g. `+212600000000`), `tags` (array), `source` (create only). |
| `opportunityId` | `string` | `getOpportunity`, `updateOpportunity`, `deleteOpportunity` | Opportunity ID. |
| `listOpportunitiesParams` | `object` | `listOpportunities` | `limit` (default `20`, max `100`), `pipelineId`, `status` (`open`, `won`, `lost`, `abandoned`), `query` (max 75 characters). |
| `opportunityData` | `object` | `createOpportunity`, `updateOpportunity` | `name`, `pipelineId`, `pipelineStageId` (all 3 required to create), `monetaryValue`, `status` (default `open`), `assignedTo` (user ID), `contactId` (create only). |
| `taskId` | `string` | `getTask`, `updateTask`, `deleteTask` | Task ID. |
| `taskData` | `object` | `updateTask` | `title`, `body` (description), `dueDate` (ISO 8601, e.g. `2026-12-30T10:00:00+00:00`), `assignedTo` (user ID). |
| `calendarId` | `string` | `bookAppointment` | Calendar ID. |
| `appointmentData` | `object` | `bookAppointment` | `contactId` and `startTime` (required), `endTime`, `title`, `appointmentStatus` (`new`, `confirmed`, `cancelled`, `showed`, `noshow`, `invalid`; default `new`), `assignedUserId`, `toNotify` (default `true`). Times in ISO 8601 with timezone. |

### Operations

| Operation | Request |
|-----------|---------|
| `listContacts` | `GET /contacts/?locationId=&limit=&query=` |
| `getContact` | `GET /contacts/{contactId}` |
| `createContact` | `POST /contacts/` |
| `updateContact` | `PUT /contacts/{contactId}` (only the fields you fill are changed) |
| `deleteContact` | `DELETE /contacts/{contactId}` |
| `listOpportunities` | `GET /opportunities/search?location_id=&limit=&pipeline_id=&status=&q=` |
| `getOpportunity` | `GET /opportunities/{opportunityId}` |
| `createOpportunity` | `POST /opportunities/` |
| `updateOpportunity` | `PUT /opportunities/{opportunityId}` |
| `deleteOpportunity` | `DELETE /opportunities/{opportunityId}` |
| `listTasks` | `GET /contacts/{contactId}/tasks` |
| `getTask` | `GET /contacts/{contactId}/tasks/{taskId}` |
| `updateTask` | `PUT /contacts/{contactId}/tasks/{taskId}` |
| `deleteTask` | `DELETE /contacts/{contactId}/tasks/{taskId}` |
| `listCalendars` | `GET /calendars/?locationId=` |
| `bookAppointment` | `POST /calendars/events/appointments` |

### Finding IDs

- **Contact ID:** `id` in the output of `listContacts` or `createContact`, or the end of the contact's URL in HighLevel.
- **Pipeline and stage IDs:** in HighLevel **Opportunities → Pipelines**, or in the `pipelineId` / `pipelineStageId` fields of `listOpportunities`.
- **Calendar ID:** `id` in the output of `listCalendars`.
- **User ID:** in **Settings → My Staff**, or `assignedTo` of an existing opportunity.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. form answers) in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The HighLevel response (see examples). |
| `error` | `Error` | `HighLevel operation failed: <reason>`: a missing field (e.g. `contactId is required`, `locationId is required for listContacts`) or `HighLevel API error (<status>): <message>` from HighLevel. |

### Output Examples

IDs and dates change on each run.

#### `listContacts`

```json
{
  "contacts": [
    {
      "id": "ocQHyuzHvysMo5N5VsXc",
      "locationId": "ve9EPM428h8vShlRW1KT",
      "firstName": "Sara",
      "lastName": "Alami",
      "email": "sara@example.com",
      "phone": "+212600000000",
      "tags": [
        "lead",
        "webinar"
      ],
      "source": "website",
      "dateAdded": "2026-12-23T10:12:44.000Z"
    }
  ],
  "count": 1
}
```

#### `createContact` / `getContact` / `updateContact`

```json
{
  "contact": {
    "id": "ocQHyuzHvysMo5N5VsXc",
    "locationId": "ve9EPM428h8vShlRW1KT",
    "firstName": "Sara",
    "lastName": "Alami",
    "email": "sara@example.com",
    "phone": "+212600000000",
    "tags": [
      "lead",
      "webinar"
    ],
    "source": "website",
    "dateAdded": "2026-12-23T10:12:44.000Z"
  }
}
```

#### `deleteContact` / `deleteOpportunity` / `deleteTask`

```json
{
  "succeeded": true
}
```

#### `listOpportunities`

```json
{
  "opportunities": [
    {
      "id": "yWQobCRIhRguQtD2llvk",
      "name": "Website redesign",
      "monetaryValue": 2500,
      "pipelineId": "bCkKGpDsyPP4peuKowkG",
      "pipelineStageId": "7915dedc-8f18-44d5-8bc3-77c04e994a10",
      "status": "open",
      "assignedTo": "082goXVW3lIExEQPOnd3",
      "contactId": "ocQHyuzHvysMo5N5VsXc",
      "locationId": "ve9EPM428h8vShlRW1KT",
      "createdAt": "2026-12-23T10:15:02.000Z",
      "updatedAt": "2026-12-23T10:15:02.000Z"
    }
  ],
  "meta": {
    "total": 1
  }
}
```

#### `createOpportunity` / `getOpportunity` / `updateOpportunity`

```json
{
  "opportunity": {
    "id": "yWQobCRIhRguQtD2llvk",
    "name": "Website redesign",
    "monetaryValue": 2500,
    "pipelineId": "bCkKGpDsyPP4peuKowkG",
    "pipelineStageId": "7915dedc-8f18-44d5-8bc3-77c04e994a10",
    "status": "open",
    "contactId": "ocQHyuzHvysMo5N5VsXc",
    "locationId": "ve9EPM428h8vShlRW1KT"
  }
}
```

#### `listTasks`

```json
{
  "tasks": [
    {
      "id": "lJpzYrWdpkC2hX6t2yue",
      "title": "Call back",
      "body": "Discuss the quote",
      "assignedTo": "082goXVW3lIExEQPOnd3",
      "dueDate": "2026-12-30T10:00:00.000Z",
      "completed": false,
      "contactId": "ocQHyuzHvysMo5N5VsXc"
    }
  ]
}
```

#### `listCalendars`

```json
{
  "calendars": [
    {
      "id": "ocQHyuzHvysMo5N5VsXc",
      "name": "Discovery call",
      "locationId": "ve9EPM428h8vShlRW1KT",
      "slotDuration": 30,
      "isActive": true
    }
  ]
}
```

#### `bookAppointment`

```json
{
  "id": "0TkCdp9PfvLeWKYRRvIz",
  "calendarId": "ocQHyuzHvysMo5N5VsXc",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "contactId": "ocQHyuzHvysMo5N5VsXc",
  "title": "Discovery call with Sara",
  "appointmentStatus": "new",
  "assignedUserId": "082goXVW3lIExEQPOnd3",
  "startTime": "2026-12-30T10:00:00+00:00",
  "endTime": "2026-12-30T10:30:00+00:00"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use HighLevel in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HighLevel Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### Create a lead from a form

```json
{
  "accessToken": "{{ secrets.HIGHLEVEL_TOKEN }}",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "operation": "createContact",
  "contactData": {
    "firstName": "{{ input.firstName }}",
    "lastName": "{{ input.lastName }}",
    "email": "{{ input.email }}",
    "phone": "{{ input.phone }}",
    "tags": [
      "lead",
      "website"
    ],
    "source": "website"
  }
}
```

#### Search contacts

```json
{
  "accessToken": "{{ secrets.HIGHLEVEL_TOKEN }}",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "operation": "listContacts",
  "listContactsParams": {
    "query": "sara@example.com",
    "limit": 10
  }
}
```

#### Create an opportunity

```json
{
  "accessToken": "{{ secrets.HIGHLEVEL_TOKEN }}",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "operation": "createOpportunity",
  "opportunityData": {
    "name": "Website redesign",
    "pipelineId": "bCkKGpDsyPP4peuKowkG",
    "pipelineStageId": "7915dedc-8f18-44d5-8bc3-77c04e994a10",
    "monetaryValue": 2500,
    "contactId": "{{ input.contactId }}"
  }
}
```

#### Mark an opportunity as won

```json
{
  "accessToken": "{{ secrets.HIGHLEVEL_TOKEN }}",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "operation": "updateOpportunity",
  "opportunityId": "yWQobCRIhRguQtD2llvk",
  "opportunityData": {
    "status": "won"
  }
}
```

#### Book an appointment

```json
{
  "accessToken": "{{ secrets.HIGHLEVEL_TOKEN }}",
  "locationId": "ve9EPM428h8vShlRW1KT",
  "operation": "bookAppointment",
  "calendarId": "ocQHyuzHvysMo5N5VsXc",
  "appointmentData": {
    "contactId": "{{ input.contactId }}",
    "startTime": "2026-12-30T10:00:00+00:00",
    "endTime": "2026-12-30T10:30:00+00:00",
    "title": "Discovery call"
  }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the Private Integration only the scopes the workflow uses, and one integration per tool so you can revoke it alone.
- `deleteContact` and `deleteOpportunity` cannot be undone: check the IDs before running them.
- Contacts hold personal data (email, phone): only sync them to systems allowed to store it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HighLevel API error (401): Invalid JWT` / `Unauthorized`
- **Cause:** The token is wrong, revoked, or a v1 API key (v1 keys do not work with the v2 API).
- **Solution:** Create a Private Integration token in the sub-account and paste it without `Bearer`.

#### `HighLevel API error (401): The token is not authorized for this scope.`
- **Cause:** The Private Integration does not have the scope of the operation (e.g. `opportunities.write`).
- **Solution:** Edit the integration, add the scope and use the new token.

#### `HighLevel API error (403): The token does not have access to this location.`
- **Cause:** `locationId` is another sub-account than the token's.
- **Solution:** Use the Location ID of the sub-account where the token was created.

#### `HighLevel API error (400/422): ...`
- **Cause:** A value is not accepted, e.g. a wrong pipeline or stage ID, a badly formatted phone or date, or a time slot that is not free on the calendar.
- **Solution:** Check the IDs and use ISO 8601 times with timezone (`2026-12-30T10:00:00+00:00`).

#### `locationId is required for <operation>` / `contactId is required` / `opportunityData.<field> is required`
- **Cause:** A field the operation needs is empty.
- **Solution:** Fill in the field named in the message.

#### `HighLevel API error (429): ...`
- **Cause:** Rate limit of the HighLevel API reached.
- **Solution:** Space out the runs and retry later.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: contacts, opportunities, contact tasks, calendars and appointment booking |

<!-- /SECTION: changelog -->
