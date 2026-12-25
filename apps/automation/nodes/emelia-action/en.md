---
node_id: "emelia-action"
title: "Emelia Node"
description: "Manage Emelia cold-email campaigns and contact lists: create, duplicate, start, pause and read campaigns, and add contacts to campaigns or lists."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - emelia
  - email
  - cold-email
  - prospecting
  - campaigns
related_nodes:
  - brevo-email-action
  - hub-spot
  - http-request
---

<!-- SECTION: overview -->
# Emelia Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Emelia**, a cold-email and prospecting platform: **campaigns** (create, duplicate, get one or many, start, pause, add a contact) and **contact lists** (list them, add a contact). Use it to send new leads from a form, a CRM or a spreadsheet straight into an Emelia campaign.

### Use Cases

- **Lead capture:** Add each new website lead to a prospecting campaign.
- **CRM sync:** Push contacts from HubSpot or a sheet into an Emelia list.
- **Campaign control:** Pause a campaign when a deal is won, or start it on a schedule.
- **Templates:** Duplicate a model campaign for each new client.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | Yes | Emelia API key, sent in the `Authorization` header. Find it in your Emelia account (**Settings → API**). |

### Parameters

| Parameter | Type | Resource / operation | Required | Description |
|-----------|------|----------------------|----------|-------------|
| `resource` | `enum` | all | Yes | `Campaign` (default) or `Contact List`. |
| `campaignOperation` | `enum` | Campaign | Yes | `Add Contact`, `Create`, `Duplicate`, `Get`, `Get Many`, `Pause`, `Start`. |
| `contactListOperation` | `enum` | Contact List | Yes | `Add` or `Get Many`. |
| `campaignId` | `string` | Add Contact, Duplicate, Get, Pause, Start | Yes | Campaign ID (from `Get Many`). |
| `campaignName` | `string` | Create | Yes | Name of the new campaign. |
| `newCampaignName` | `string` | Duplicate | Yes | Name of the copy. |
| `options` | `yes` / `no` | Duplicate | No | `yes` to choose what to copy (default copies settings, emails and provider, not contacts). |
| `copyContacts` / `copyEmailProvider` / `copyEmailSequence` / `copyGlobalSettings` | `boolean` | Duplicate, `options: yes` | No | Defaults `false` / `true` / `true` / `true`. |
| `contactEmail` | `string` | Campaign Add Contact | Yes | Email of the contact. |
| `additionalFields` | `yes` / `no` | Campaign Add Contact | No | `yes` to set `firstName`, `lastName`, `phoneNumber`, `lastContacted`, `lastOpen`, `lastReplied`, `mailsSent`. |
| `contactListId` | `string` | Contact List Add | Yes | List ID (from `Get Many`). |
| `contactListEmail` | `string` | Contact List Add | Yes | Email of the contact. |
| `contactListAdditionalFields` | `yes` / `no` | Contact List Add | No | `yes` to set `contactListFirstName`, `contactListLastName`, `contactListPhoneNumber`. |
| `returnAll` / `returnAllcontactList` | `boolean` | Get Many | No | Return everything; otherwise stop at the limit. |
| `limit` / `limitContactList` | `number` | Get Many | No | Maximum results. Default `50`. |

Phone numbers use the international format, e.g. `+212600000000`.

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
| `success` | `object` / `array` | The Emelia answer (see below). |
| `error` | `Error` | `Emelia API error (<status>): <message>` or `Emelia GraphQL error: <message>`. |

#### Campaign Get Many (shortened)

```json
[
  {
    "_id": "64f1c2b3a4d5e6f708192a3b",
    "name": "Q1 prospecting",
    "status": "RUNNING",
    "createdAt": "2026-12-01T09:00:00.000Z",
    "stats": {
      "mailsSent": 420,
      "opened": 198,
      "replied": 23,
      "bounced": 4
    }
  }
]
```

#### Campaign Get / Create

One campaign, in the same format.

#### Campaign Add Contact / Contact List Add

```json
{
  "contactId": "6578a1b2c3d4e5f60718293a"
}
```

#### Campaign Duplicate

```json
{
  "_id": "6578a1b2c3d4e5f607182900"
}
```

#### Contact List Get Many

```json
[
  {
    "_id": "65f0a1b2c3d4e5f607182930",
    "name": "Website leads",
    "contactCount": 312,
    "fields": [
      "email",
      "firstName",
      "lastName",
      "company"
    ],
    "usedInCampaign": true
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Emelia campaigns
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Emelia Node Node:** Lists the campaigns.
3. **Log Node:** Displays the result.

### Example Configurations

#### List campaigns

```json
{
  "token": "{{ secrets.EMELIA_API_KEY }}",
  "resource": "Campaign",
  "campaignOperation": "Get Many",
  "limit": 20
}
```

#### Add a lead to a campaign

```json
{
  "token": "{{ secrets.EMELIA_API_KEY }}",
  "resource": "Campaign",
  "campaignOperation": "Add Contact",
  "campaignId": "64f1c2b3a4d5e6f708192a3b",
  "contactEmail": "{{ input.email }}",
  "additionalFields": "yes",
  "firstName": "{{ input.firstName }}",
  "lastName": "{{ input.lastName }}"
}
```

#### Add a contact to a list

```json
{
  "token": "{{ secrets.EMELIA_API_KEY }}",
  "resource": "Contact List",
  "contactListOperation": "Add",
  "contactListId": "65f0a1b2c3d4e5f607182930",
  "contactListEmail": "{{ input.email }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Only add contacts you are allowed to email, and follow anti-spam and privacy rules (GDPR, opt-out).
- `Start` sends real emails to the campaign's contacts.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Emelia API error (401)` / `Unauthorized`
- **Cause:** Wrong or revoked API key.
- **Solution:** Copy the key again from your Emelia account.

#### `Emelia API error (404)`
- **Cause:** Wrong `campaignId`.
- **Solution:** Get the ID with `Get Many`.

#### `Emelia GraphQL error: ...` on Add Contact
- **Cause:** Invalid email, unknown campaign or list ID, or the contact is already in the campaign.
- **Solution:** Check the email and the ID.

#### `Start` fails
- **Cause:** The campaign has no email provider, no email sequence or no contacts.
- **Solution:** Finish the campaign set-up in Emelia first.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
