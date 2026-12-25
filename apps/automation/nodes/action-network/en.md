---
node_id: "action-network"
title: "Action Network"
description: "Manage people, events, attendances, petitions, signatures and tags in Action Network."
category: "Security & Networking"
subcategory: "Network Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - action-network
  - activism
  - events
  - petitions
  - people
  - crm
related_nodes:
  - hub-spot
  - baserow
  - cron
  - function
  - loop
---

<!-- SECTION: header -->
# Action Network

> **Category:** Security & Networking | **Subcategory:** Network Tools | **Type:** Action Node

Manage people, events, attendances, petitions, signatures and tags in [Action Network](https://actionnetwork.org/), a platform for organizing campaigns and communities. The node needs an Action Network API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You choose one **Operation**, and the node sends one request to the Action Network API v2:

```text
https://actionnetwork.org/api/v2
```

It returns the API's answer unchanged on the `success` output.

### Key Features

- **Six resources:** People, events, attendances, petitions, signatures and tags
- **Paging and filters:** Choose the page, the page size and a filter for lists
- **Dynamic values:** IDs and data can come from earlier steps through expressions

### Use Cases

- Send a daily list of new events to a team channel
- Register an attendee when a form is submitted
- Add signatures collected on another site to a petition
- Copy events or petitions to a database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **Action Network** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Action Network** node and set its **API Key**. See [Get an API Key](#get-an-api-key).
3. Leave **Operation** on `listPeople` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The people of your list appear in the **Log** node. Your key works, and you can choose another operation.

### Get an API Key

1. Ask Action Network for API access. API keys are only available to its partners.
2. Open the **API & Sync** page from the **Start Organizing** menu.
3. Choose the list or group the key is for, then generate the key.
4. In Fusion, save the key as a secret, then import that secret in the settings of your workflow.
5. In the node, click **Expression** next to **API Key** and choose your secret under `secrets`.

> Each key gives access to one user account or group only.

### Operations

| Resource | Operation | What it does | Required fields |
|----------|-----------|--------------|-----------------|
| People | `listPeople` | List people | — |
| People | `getPerson` | Get one person | Person ID |
| People | `createPerson` | Create a person | — (fill in at least Email) |
| People | `updatePerson` | Update a person | Person ID |
| People | `deletePerson` | Delete a person. Not allowed by Action Network: see [Notes](#notes) | Person ID |
| Events | `listEvents` | List events | — |
| Events | `getEvent` | Get one event | Event ID |
| Events | `createEvent` | Create an event | Title |
| Events | `updateEvent` | Update an event | Event ID |
| Events | `deleteEvent` | Delete an event. Not allowed by Action Network: see [Notes](#notes) | Event ID |
| Attendances | `listAttendances` | List the attendances of an event | Event ID |
| Attendances | `getAttendance` | Get one attendance | Event ID, Attendance ID |
| Attendances | `createAttendance` | Add an attendee to an event | Event ID, Email |
| Petitions | `listPetitions` | List petitions | — |
| Petitions | `getPetition` | Get one petition | Petition ID |
| Petitions | `createPetition` | Create a petition | Title |
| Petitions | `updatePetition` | Update a petition | Petition ID |
| Petitions | `deletePetition` | Delete a petition. Not allowed by Action Network: see [Notes](#notes) | Petition ID |
| Signatures | `listSignatures` | List the signatures of a petition | Petition ID |
| Signatures | `getSignature` | Get one signature | Petition ID, Signature ID |
| Signatures | `createSignature` | Add a signature to a petition | Petition ID, Email |
| Tags | `listTags` | List tags | — |
| Tags | `getTag` | Get one tag | Tag ID |
| Tags | `createTag` | Create a tag | Tag Name |
| Tags | `addTagToPerson` | Add a tag to a person | Person ID, Tag ID |
| Tags | `removeTagFromPerson` | Remove a tag from a person | Person ID, Tag ID, Tagging ID |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Action Network API key |
| Operation | `operation` | `string` | ✅ Yes | `listPeople` | The operation to run |
| Person ID | `personId` | `string` | Depends | — | ID of the person |
| Event ID | `eventId` | `string` | Depends | — | ID of the event |
| Attendance ID | `attendanceId` | `string` | Depends | — | ID of the attendance |
| Petition ID | `petitionId` | `string` | Depends | — | ID of the petition |
| Signature ID | `signatureId` | `string` | Depends | — | ID of the signature |
| Tag ID | `tagId` | `string` | Depends | — | ID of the tag |
| Tagging ID | `taggingId` | `string` | Depends | — | ID of the link between a tag and a person |

The form only shows the fields used by the selected operation.

### Find an ID

Every resource has an `identifiers` list in its result:

```json
"identifiers": ["action_network:8a625981-67a4-4457-8b55-2e30b267b2c2"]
```

The ID is the part after `action_network:`. Here, it is `8a625981-67a4-4457-8b55-2e30b267b2c2`.

| ID you need | Where to find it |
|-------------|------------------|
| Person ID | Run `listPeople`, or use the result of `createPerson` |
| Event ID | Run `listEvents`, or use the result of `createEvent` |
| Attendance ID | Run `listAttendances` with the Event ID |
| Petition ID | Run `listPetitions`, or use the result of `createPetition` |
| Signature ID | Run `listSignatures` with the Petition ID |
| Tag ID | Run `listTags`, or use the result of `createTag` |
| Tagging ID | Use the result of `addTagToPerson` |

### Use an ID from an Earlier Step

1. Add a **Function** node after the step that returns the resource. This code takes the ID of the first event of `listEvents`:

   ```javascript
   const event = input._embedded["osdi:events"][0];
   return event.identifiers
     .find((id) => id.startsWith("action_network:"))
     .replace("action_network:", "");
   ```

   After an operation that returns one resource, such as `createEvent`, use `const event = input;` instead.

2. In the next **Action Network** node, click **Expression** next to the ID field and choose the `success` output of the **Function** node under `outputs`.

### List Filters (`listFilters`)

Used by all the `list…` operations.

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Per Page | `perPage` | `number` | Results per page, up to 25 |
| Page | `page` | `number` | Page number, starting from 1 |
| Filter (ODATA) | `filter` | `string` | Which results to keep. See the table below |

A filter has the form `field operator 'value'`. The operators are `eq` (equal to), `gt` (greater than) and `lt` (less than).

| Resource | Fields you can filter | Example |
|----------|-----------------------|---------|
| People | `identifier`, `created_date`, `modified_date`, `given_name`, `family_name`, `email_address`, `phone_number`, `region`, `postal_code` | `email_address eq 'jane@example.com'` |
| Events | `identifier`, `created_date`, `modified_date`, `origin_system`, `title`, `start_date`, `end_date` | `start_date gt '2026-06-01'` |
| Petitions | `identifier`, `created_date`, `modified_date`, `origin_system`, `title` | `title eq 'Save the Park'` |
| Attendances, signatures | `identifier`, `created_date`, `modified_date` | `created_date gt '2026-01-01'` |

### Person Data (`personData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| First Name | `givenName` | `string` | First name |
| Last Name | `familyName` | `string` | Last name |
| Email | `email` | `string` | Email address |
| Phone | `phone` | `string` | Phone number |
| Postal Code | `postalCode` | `string` | Postal code |
| Custom Fields (JSON) | `customFieldsJson` | `object` | Your own fields. See [JSON Fields](#json-fields) |

### Event Data (`eventData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Title | `title` | `string` | Title. Required for `createEvent` |
| Description | `description` | `string` | Public description |
| Instructions | `instructions` | `string` | Instructions shown to people who sign up |
| Start Date | `startDate` | `string` | Start, in the local time of the event and in this format: `2026-06-01T10:00:00Z` |
| End Date | `endDate` | `string` | End, in the same format |
| Venue | `venue` | `string` | Name of the place |
| Address Line 1 | `addressLine1` | `string` | Street address |
| City | `city` | `string` | City |
| Region / State | `region` | `string` | State or region code |
| Postal Code | `postalCode` | `string` | Postal code |
| Country | `country` | `string` | Two-letter country code, such as `MA` |
| Capacity | `capacity` | `number` | Maximum number of attendees. See [Notes](#notes) |

### Attendance Data (`attendanceData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Email | `email` | `string` | Email of the attendee. Required |
| First Name | `givenName` | `string` | First name |
| Last Name | `familyName` | `string` | Last name |
| Attended | `attended` | `boolean` | Whether the person came to the event |

### Petition Data (`petitionData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Title | `title` | `string` | Title. Required for `createPetition` |
| Description | `description` | `string` | Public description |
| Petition Text | `petitionText` | `string` | Text of the petition |
| Targets (JSON Array) | `targetsJson` | `array` | Who the petition is addressed to. See [JSON Fields](#json-fields) |

### Signature Data (`signatureData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Email | `email` | `string` | Email of the signer. Required |
| First Name | `givenName` | `string` | First name |
| Last Name | `familyName` | `string` | Last name |
| Comments | `comments` | `string` | Comment left by the signer |

### Tag Data (`tagData`)

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| Tag Name | `name` | `string` | Name of the tag. Required |

### JSON Fields

**Custom Fields (JSON)** and **Targets (JSON Array)** take JSON. Put the names and the texts between double quotes.

| Field | Type this in the form |
|-------|-----------------------|
| Custom Fields (JSON) | `{"source": "web", "level": "activist"}` |
| Targets (JSON Array) | `[{"name": "Governor Smith"}]` |

### Notes

- **Dates:** End the date with `Z`, but type the local time of the place. For an event at 18:00 in Rabat, enter `18:00:00Z`.
- **Capacity:** Action Network sets this value itself and can ignore the one you type.
- **Deletion:** Action Network does not allow people, events and petitions to be deleted through its API. `deletePerson`, `deleteEvent` and `deletePetition` return an error: delete them on its site.
- **Event address:** Fill in at least the venue, the address line or the city. You can then add the region, postal code and country.
- **Updates:** Fill in only the fields you want to change. The others keep their current value.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is only used through expressions in the fields |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from Action Network |
| `error` | `Error` | A missing field, a refused request or a network problem |

### Output Structure

**List operations** return one page of results. The items are in `_embedded`, under a name that depends on the resource, such as `osdi:events` or `osdi:people`:

```json
{
  "total_pages": 10,
  "per_page": 25,
  "page": 1,
  "total_records": 250,
  "_links": {
    "next": { "href": "https://actionnetwork.org/api/v2/events?page=2" }
  },
  "_embedded": {
    "osdi:events": [
      {
        "identifiers": ["action_network:8a625981-67a4-4457-8b55-2e30b267b2c2"],
        "title": "House Party for Justice",
        "status": "confirmed",
        "created_date": "2014-03-18T22:17:36Z",
        "capacity": 10
      }
    ]
  }
}
```

> This example is shortened from the Action Network API documentation. `listPeople` does not return `total_records` or `total_pages`.

**Get, create and update operations** return the resource itself, with the same fields as an item in the list.

**`removeTagFromPerson`** returns `success`, `personId` and `taggingId`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above. The API key is left out.

### Example: List Recently Changed Events

```json
{
  "operation": "listEvents",
  "listFilters": {
    "perPage": 25,
    "page": 1,
    "filter": "modified_date gt '2026-01-01'"
  }
}
```

---

### Example: Create an Event

```json
{
  "operation": "createEvent",
  "eventData": {
    "title": "Community Meeting",
    "description": "Monthly meeting, open to everyone.",
    "startDate": "2027-02-01T18:00:00Z",
    "endDate": "2027-02-01T20:00:00Z",
    "venue": "City Library",
    "city": "Rabat",
    "country": "MA"
  }
}
```

---

### Example: Get One Event

```json
{
  "operation": "getEvent",
  "eventId": "8a625981-67a4-4457-8b55-2e30b267b2c2"
}
```

See [Find an ID](#find-an-id) to get the ID.

---

### Example: Create a Person with Custom Fields

```json
{
  "operation": "createPerson",
  "personData": {
    "givenName": "Jane",
    "familyName": "Doe",
    "email": "jane@example.com",
    "postalCode": "20009",
    "customFieldsJson": { "source": "web" }
  }
}
```

---

### Example: Create a Tag

```json
{
  "operation": "createTag",
  "tagData": {
    "name": "volunteer"
  }
}
```

---

### Example: Add a Tag to a Person

```json
{
  "operation": "addTagToPerson",
  "personId": "c945d6fe-929e-11e3-a2e9-12313d316c29",
  "tagId": "71f8feef-61c8-4e6b-9745-ec1d7752f298"
}
```

---

### Example: Add a Signature to a Petition

```json
{
  "operation": "createSignature",
  "petitionId": "9f837109-710d-442f-8a99-857a21f36d25",
  "signatureData": {
    "email": "jane@example.com",
    "givenName": "Jane",
    "familyName": "Doe",
    "comments": "I support this."
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List events from Action Network
```

Add your API key to the **Action Network** node, start the workflow, then click the **Manual Trigger**. The first 10 events appear in the **Log** node.

### Common Patterns

- **Daily event list:** Cron → Action Network (`listEvents`) → Slack Action
- **Copy events to a table:** Action Network (`listEvents`) → Loop over `_embedded["osdi:events"]` → Baserow Action

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### I only get 25 results

**Cause:** The API returns 25 results per page at most.

**Solution:** Increase `page` until the result has no `next` link in `_links`.

#### My custom fields or petition targets are missing

**Cause:** The value is not valid JSON.

**Solution:** Enter the value as shown in [JSON Fields](#json-fields).

### Error Reference

All messages from an operation start with `Action Network operation failed:`.

| Message | Cause | Solution |
|---------|-------|----------|
| `Action Network API error (403): API Key invalid or not present …` | The API key is wrong or was revoked | Check the key on the **API & Sync** page |
| `Person ID is required`, `Event ID is required`, … | A required ID is empty | Fill in the ID, or check the expression that provides it |
| `Event title is required`, `Petition title is required` | The title is empty | Fill in the title |
| `Attendee email is required`, `Signer email is required` | The email is empty | Fill in the email |
| `eventData.startDate: Invalid format` | The date is not in the expected format | Use a date such as `2026-06-01T10:00:00Z` |
| `Action Network API error (…)` with `deletePerson`, `deleteEvent` or `deletePetition` | Action Network does not allow this through its API | Delete it on the Action Network site |
| `fetch failed` | Network problem | Check that the server running Fusion can reach `actionnetwork.org` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HubSpot](/docs/hub-spot) - Manage contacts in a CRM
- [Baserow Action](/docs/baserow) - Store events and people in a table
- [Cron](/docs/cron) - Run the workflow on a schedule
- [Function](/docs/function) - Take an ID out of a result
- [Loop](/docs/loop) - Go through the items of a list

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
