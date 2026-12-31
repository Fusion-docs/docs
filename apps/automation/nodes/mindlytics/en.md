---
node_id: "mindlytics"
title: "Mindlytics"
description: "Manage WhatsApp contacts, templates, conversations and campaigns with Mindlytics."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - mindlytics
  - whatsapp
  - contacts
  - messaging
  - marketing
related_nodes:
  - whatsapp
  - 360dialog
  - chatwoot
---

<!-- SECTION: overview -->
# Mindlytics

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **WhatsApp Business** with Mindlytics from your workflows: keep the contacts up to date, send approved templates, answer the customers, and prepare campaigns. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Contacts:** Add the leads of a form or a spreadsheet, with their tags and custom fields.
- **Notifications:** Send an order or appointment template to one customer.
- **Support:** Read the open conversations, answer them, and assign them to a teammate.
- **Campaigns:** Check a campaign (recipients, cost, preview), then schedule it.
- **Consent:** Opt a contact out when the person unsubscribes in another tool.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `contact` | `getAll` (default), `get`, `search`, `create`, `update`, `delete`, `import`, `optOut`, `optIn`, `getFields`, `getFieldValues` |
| `template` | `getAll`, `get`, `create` |
| `message` | `sendTemplate`, `get`, `retry` |
| `conversation` | `getAll`, `get`, `getMessages`, `reply`, `update`, `markRead` |
| `broadcast` | `getAll`, `get`, `create`, `update`, `delete` |
| `media` | `getAll`, `import` |
| `account` | `get`, `getTeam` |

> The `contact`, `media` and `account` resources work without a WhatsApp number. To create templates, send messages and run campaigns, connect a WhatsApp Business number in Mindlytics first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Mindlytics API key (`wbp_api_...`), from **Settings → API Keys**. Give it only the scopes you need. |

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `contact`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `contactOperation`, `messageOperation`. |

### Contact

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `contactId` | get, update, delete, optOut, optIn | Yes | Contact, from `getAll`. |
| `phoneNumber` | create | Yes | With the country code, e.g. `+12025550123`. |
| `name`, `email` | create, update | No | Name and email. |
| `tags` | create, update | No | Separated by commas. An update replaces the current tags; `none` removes them all. |
| `customFieldsJson` | create, update | No | e.g. `{"city":"Paris"}`. An update keeps the other fields; `{"city":null}` removes one. |
| `contactStatus` | getAll, update | No | `ACTIVE`, `INACTIVE`, `BLOCKED`, `OPTED_OUT` or `default`. |
| `contactsJson` | import | Yes | 1 to 1000 contacts, each with a `phoneNumber`. |
| `reason` | optOut, optIn | No | Kept in the history of the contact. |
| `filterJson` | search | No | Campaign filter, e.g. `{"tags":{"names":["vip"]}}`. Empty: every contact who can get a campaign. |
| `search`, `tag` | getAll | No | Part of the name, number or email, and one tag. |
| `fieldKey` | getFieldValues | Yes | Custom field, from `getFields`. Up to 200 values. |

> Mindlytics does not erase a **deleted** contact: it stays in `getAll` with the status `INACTIVE`, and its number cannot be created again. Set `contactStatus` to `ACTIVE` to restore it, or to filter the list.

### Template and Message

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `templateId` or `templateName` | sendTemplate, broadcast create | One of them | An **approved** template. Add `language` when the name exists in several languages. |
| `contactId` or `phoneNumber` | sendTemplate | One of them | Person who gets the message. |
| `dryRun` | sendTemplate, broadcast create and update | No | `yes` (default): checks everything and shows the message, **sends nothing**. `no`: really sends or saves it. |
| `variablesJson` | sendTemplate, broadcast create and update | If the template has variables | `{"param_1":"John"}`, or a contact field: `{"param_1":{"contactField":"name","fallback":"customer"}}`. |
| `headerMediaUrl`, `headerFilename` | sendTemplate | If the template has a file | https link of the file, and the name shown for a document. Campaigns only use the link. |
| `messageId` | message get, retry | Yes | Given by `sendTemplate`. Only a failed message can be retried. |
| `templateName`, `category`, `language`, `componentsJson` | template create | Name and components | Content of the new template. It is sent to Meta for approval. |

> Read the template with template → `get`: its `requires` part lists the variables and the file it needs.

### Conversation

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `conversationId` | all except getAll | Yes | Chat, from `getAll`. |
| `replyType` | reply | No | `text` (default), `file`, `buttons`, `list` or `link`. |
| `message` | reply | Except for a file | Text of the reply. |
| `mediaId` | reply (file) | Yes | File, from media → `getAll`. |
| `buttons` | reply (buttons) | Yes | 1 to 3 buttons, `id:label`, e.g. `yes:Yes, no:No thanks`. |
| `buttonLabel`, `sectionsJson`, `linkUrl` | reply (list, link) | Yes | Label of the button, then the sections of the list or the address of the link. |
| `footer` | reply (buttons, list, link) | No | Small text under the message. |
| `conversationStatus`, `assignedTo` | getAll, update | No | Status, and teammate ID from account → `getTeam`. `none`: without teammate. |
| `phoneNumber`, `search` | getAll | No | Number, or part of the name or number, of the contact. |
| `direction`, `since` | getMessages | No | `inbound` or `outbound`, and a start date. |
| `typing` | markRead | No | `yes` also shows that you are writing. |

> A reply is possible only within **24 hours** of the customer's last message, and it is sent **at once**: `dryRun` does not apply. After 24 hours, use message → `sendTemplate`.

### Broadcast

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `broadcastId` | get, update, delete | Yes | Campaign, from `getAll`. Only a scheduled one can be updated. |
| `audience` | create, update | To create | `tags`, `filter`, `recipients` or `everyone`. |
| `audienceTags`, `filterJson`, `recipientsJson` | create, update | With the matching audience | Tags separated by commas, filter, or list of numbers. |
| `scheduledAt` | create, update | No | Date with its time zone, e.g. `2027-02-01T10:30:00+01:00`. Empty for a new campaign: sent now. |
| `name` | create, update | No | Name of the campaign. |
| `broadcastStatus` | getAll | No | Only the campaigns with this status. |

### Media and Lists

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `fileUrl`, `fileName` | media import | `fileUrl` | Public https link of a file, up to 16 MB, and its name in the library. |
| `mediaType`, `search` | media getAll | No | Kind of file, and part of its name. |
| `limit` | lists | No | Empty: 100. `0`: all the results. |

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
| `success` | `object` | `{ success, resource, operation, count?, data }`. `count` is given for the lists. |
| `error` | `Error` | Missing field, or the Mindlytics error with its code and advice, e.g. `Mindlytics error (409 CONTACT_EXISTS): ...`. |

#### contact → create (shortened)

```json
{
  "success": true,
  "resource": "contact",
  "operation": "create",
  "data": {
    "id": "CONTACT_ID",
    "phoneNumber": "+12025550123",
    "name": "John Smith",
    "email": "john.smith@example.com",
    "status": "ACTIVE",
    "optedOut": false,
    "tags": [
      {
        "id": "TAG_ID",
        "name": "vip"
      }
    ],
    "customFields": {
      "city": "Paris"
    }
  }
}
```

#### contact → import

```json
{
  "success": true,
  "resource": "contact",
  "operation": "import",
  "data": {
    "imported": 2,
    "failed": 0,
    "skippedByCap": 0,
    "errors": []
  }
}
```

#### account → get (shortened)

```json
{
  "success": true,
  "resource": "account",
  "operation": "get",
  "data": {
    "plan": {
      "name": "Engage"
    },
    "apiCallsToday": {
      "used": 1,
      "limit": 1000,
      "remaining": 999
    },
    "whatsapp": null
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Mindlytics contacts
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Mindlytics Node:** Lists the WhatsApp contacts of the account.
3. **Log Node:** Displays the result.

### Example Configurations

#### Create a contact

```json
{
  "apiKey": "{{ secrets.MINDLYTICS_API_KEY }}",
  "resource": "contact",
  "contactOperation": "create",
  "phoneNumber": "+12025550123",
  "name": "John Smith",
  "tags": "vip, newsletter",
  "customFieldsJson": "{\"city\":\"Paris\"}"
}
```

#### Check a template before sending it

```json
{
  "apiKey": "{{ secrets.MINDLYTICS_API_KEY }}",
  "resource": "message",
  "messageOperation": "sendTemplate",
  "phoneNumber": "+12025550123",
  "templateName": "order_update",
  "variablesJson": "{\"param_1\":\"John\",\"param_2\":\"4521\"}",
  "dryRun": "yes"
}
```

#### Answer with buttons

```json
{
  "apiKey": "{{ secrets.MINDLYTICS_API_KEY }}",
  "resource": "conversation",
  "conversationOperation": "reply",
  "conversationId": "CONVERSATION_ID",
  "replyType": "buttons",
  "message": "Do you confirm the appointment?",
  "buttons": "yes:Yes, no:No"
}
```

#### Schedule a campaign for a tag

```json
{
  "apiKey": "{{ secrets.MINDLYTICS_API_KEY }}",
  "resource": "broadcast",
  "broadcastOperation": "create",
  "templateName": "winter_sale",
  "audience": "tags",
  "audienceTags": "vip",
  "scheduledAt": "2027-02-01T10:30:00+01:00",
  "dryRun": "no"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Keep `dryRun` on `yes` until the message and the recipients are right: a WhatsApp message cannot be taken back, and Meta charges for it.
- Write only to people who agreed to receive your messages. Opt out the ones who ask for it.
- Contacts and conversations hold personal data: do not log or forward more than needed.
- The free plan allows **30 calls a minute** and **1,000 a day**. Use `import` instead of many `create`.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `CONTACT_EXISTS`
- **Cause:** The number is already used, maybe by a deleted contact.
- **Solution:** Find it with contact → `getAll` and `search`, then use `update`. Set `contactStatus` to `ACTIVE` to restore a deleted one.

#### `TEMPLATE_NOT_FOUND`
- **Cause:** The template does not exist, or Meta has not approved it yet.
- **Solution:** Check its status with template → `get`.

#### `MISSING_VARIABLES`
- **Cause:** A variable or the file of the template is missing.
- **Solution:** Read `requires` with template → `get`, then fill in `variablesJson` and `headerMediaUrl`.

#### `WINDOW_CLOSED`
- **Cause:** The last message of the customer is more than 24 hours old.
- **Solution:** Send a template with message → `sendTemplate`.

#### The message was not received
- **Cause:** `dryRun` is on `yes`: nothing is sent.
- **Solution:** Set it to `no` when everything is right.

#### `INSUFFICIENT_SCOPE` or `PLAN_UPGRADE_REQUIRED`
- **Cause:** The key does not have the right, or the plan does not include this operation.
- **Solution:** Edit the scopes of the key in **Settings → API Keys**, or change the plan.

#### `Mindlytics error (429 ...)`
- **Cause:** Too many calls in a minute, an hour or a day. The node waits and tries again once when the wait is under a minute.
- **Solution:** Space out the calls, or wait until the next day.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
