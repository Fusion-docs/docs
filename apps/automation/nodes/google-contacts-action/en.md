---
node_id: "google-contacts-action"
title: "Google Contacts"
description: "Create, read, search, update and delete the contacts of a Google account."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-contacts
  - contacts
  - address-book
  - crm
related_nodes:
  - gmail
  - google-calendar
---

<!-- SECTION: header -->
# Google Contacts

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Work with the address book of a Google account: create, read, search, update and delete contacts.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node runs one operation on Google Contacts each time it is started.

### Use Cases

- Create a contact when a form is submitted.
- Look up a phone number or an email from a name.
- Keep an address book in step with a CRM.

### How It Works

1. The node gets an access token from the refresh token.
2. It runs the chosen operation on the contacts of that account.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id from Google Cloud Console |
| `clientSecret` | `string` | Yes | — | OAuth client secret of the same client |
| `refreshToken` | `string` | Yes | — | Refresh token with access to Google Contacts |

### Getting the token

1. In Google Cloud Console, enable the API of this service and create an OAuth client.
2. In Fusion Automation, open **Google token helper** in the left menu. Register the redirect URI it shows on your OAuth client.
3. Enter the client id and the client secret, and select the scope **contacts**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | — | `Create`, `Delete`, `Get`, `Get Many`, `Update` |
| `contactId` | `string` | No | — | Id of the contact, for example `c123456789`, without the `people/` prefix |
| `searchQuery` | `string` | No | — | Text to find in names, emails or phones. Empty lists the contacts |
| `limit` | `number` | No | `10` | Maximum number of contacts |

| Operation | Fields to fill |
|-----------|----------------|
| `Create` | `GivenName`, `familyName`, and the details you need |
| `Get`, `Delete` | `contactId` |
| `Get Many` | `searchQuery`, `limit` |
| `Update` | `contactId`, and the fields to change |

### Details of the contact

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `GivenName` | `string` | No | — | First name. Mind the capital `G` |
| `familyName` | `string` | No | — | Last name |
| `additionalFields` | `select` | Yes | `no` | `yes` shows the fields below |
| `middleName`, `honorificPrefix`, `honorificSuffix`, `fileAs` | `string` | No | — | Other parts of the name, and the name used to sort the contact |
| `birthday` | `date` | No | — | Date of birth |
| `gender` | `select` | No | — | `male`, `female` or `unspecified` |
| `notes` | `string` | No | — | Free notes |

### Lists

| Field | Each entry holds |
|-------|------------------|
| `emails` | `type` (`Home`, `Work`, `Other`), `value` |
| `phone` | `type` (`Home`, `Main`, `Other`, `Pager`), `value` |
| `address` | `streetAddress`, `city`, `region`, `countryCode`, `postalCode`, `type` |
| `companies` | `name`, `title`, `domain`, `current` |
| `events` | `date`, `type` (`Anniversary`, `Other`) |
| `relations` | `person`, `type`, for example `Manager` or `Spouse` |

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
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

`Get Many` without a search text returns the contacts in `connections`, with the page token and the totals:

```json
{
  "connections": [
    {
      "resourceName": "people/c123456789",
      "etag": "...",
      "names": [{ "displayName": "Jane Doe", "givenName": "Jane" }],
      "phoneNumbers": [{ "value": "+212 600 000 000" }]
    }
  ],
  "nextPageToken": "...",
  "totalPeople": 120,
  "totalItems": 120
}
```

A contact only carries the fields that are filled: one without a phone number has no `phoneNumbers`. The contact id to use in the other operations is `resourceName` without `people/`.

`Create`, `Get` and `Update` work on one contact, and `Delete` removes one.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Search a contact

```json
{
  "operation": "Get Many",
  "searchQuery": "Dupont",
  "limit": 10
}
```

### Create a contact

```json
{
  "operation": "Create",
  "GivenName": "{{input.firstName}}",
  "familyName": "{{input.lastName}}",
  "additionalFields": "yes",
  "emails": [
    {
      "type": "Work",
      "value": "{{input.email}}"
    }
  ]
}
```

### Read one contact

```json
{
  "operation": "Get",
  "contactId": "c123456789"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Search the contacts of a Google account
```

The workflow is **Manual Trigger -> Google Contacts -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **People API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### The contact is not found

Write the id without `people/`. Run `Get Many` first and take the id from the answer.

#### Emails, phones or addresses cannot be filled

Set `additionalFields` to `yes`: these fields are hidden otherwise.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [gmail](/docs/gmail)
- [google-calendar](/docs/google-calendar)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
