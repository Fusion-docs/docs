---
node_id: "whatsable"
title: "WhatsAble"
description: "Send and schedule WhatsApp messages, and manage the contacts, labels, conversations, templates and broadcasts of WhatsAble."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - whatsable
  - whatsapp
  - messaging
  - broadcast
  - communication
related_nodes:
  - whatsapp
  - 360dialog
  - mindlytics
---

<!-- SECTION: overview -->
# WhatsAble

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send and schedule **WhatsApp** messages from your own number with **WhatsAble**, and manage its contacts, labels, conversations, templates and broadcasts. The node uses the WhatsAble API v1. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Notifications:** Confirm an order or an appointment with an approved template.
- **Follow-up:** Schedule a reminder that is sent only if the customer has not replied.
- **CRM:** Create the contact of a new lead, and give it a label.
- **Campaigns:** Send a template to all the contacts of a label, and follow the results.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `message` | `send` (default), `getAll`, `get`, `react` |
| `scheduledMessage` | `create`, `getAll`, `get`, `cancel` |
| `contact` | `getAll`, `get`, `create`, `update`, `addLabel`, `removeLabel`, `setFollowUps` |
| `label` | `getAll`, `create`, `update`, `delete` |
| `conversation` | `getAll`, `get`, `getTimeline`, `addNote`, `markRead`, `markUnread`, `setAi` |
| `template` | `getAll`, `get`, `create`, `delete` |
| `broadcast` | `getAll`, `get`, `getRecipients`, `create`, `createByLabel`, `pause`, `resume`, `cancel` |
| `account` | `getMe`, `getSetupStatus`, `getNumbers`, `getMembers`, `getSavedReplies`, `getAiBots` |
| `analytics` | `messages`, `templates`, `conversations`, `ai`, `broadcasts` |

### The 24-hour Window

WhatsApp accepts a free text, a file or buttons only if the person wrote to you in the **last 24 hours**. Otherwise, send a **template** approved by Meta (`messageType: template`).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | From **API keys** in the WhatsAble console. It starts with `nfy_live_`. **Full access** is needed for the labels, templates and broadcasts. |

> Connect a WhatsApp number in WhatsAble before you send messages or create templates and broadcasts. Contacts and labels work without a number.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `message`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `messageOperation`, `contactOperation`. |

### Send or Schedule a Message

| Parameter | Required | Description |
|-----------|----------|-------------|
| `recipient`, `conversationId`, `contactId` | Exactly one | Phone with its country code (`+15551234567`) or `@username`, conversation, or contact. `contactId` is only for `send`. |
| `messageType` | No | `text` (default), `template`, `image`, `video`, `audio`, `document`, `sticker` or `buttons`. |
| `text` | text, buttons | Text of the message, or text above the buttons. |
| `linkPreview` | No | `yes` shows a preview of the first link. |
| `buttons` | buttons | 1 to 3 answers of 20 characters at most: `Yes, No`, or with their IDs: `yes:Yes, no:No`. |
| `mediaUrl` | Files | Public `https` link of the file, or ID of a file already in WhatsAble. |
| `caption`, `fileName` | No | Text under an image, video or document. Name shown for a document. |
| `templateName`, `templateLanguage` or `templateId` | template | Name and language (`order_update`, `en_US`), or ID. |
| `variablesJson` | If the template has some | Values by key: `{"1":"John","2":"#1042"}`. For the file of a header: `{"url":"https://..."}`. Keys: see `variables` in template → `get`. |
| `fromNumber` | No | Your number that sends: ID or phone. Empty: default number of the key. |
| `channel` | No | `send`: `whatsapp` (default), `instagram`, `messenger` or `web`. |
| `replyToMessageId` | No | `send`: quotes a message. Not for a template or buttons. |
| `pauseAi` | No | `send`: `yes` stops the AI agent in this conversation. |
| `sendAt` | To schedule | Date with its time zone: `2027-02-01T09:00:00+01:00`. |
| `noReply` | No | Schedule: `since_last_message`, `never_replied`, `20m`... `72h` send only without a reply. `always` (default): no condition. |
| `onlyIfLabels`, `notIfLabels` | No | Schedule: sends only if the contact has, or does not have, one of these labels. Fill only one. |

### Read and React

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `messageId` | message get, react | Yes | Message, from `getAll`. |
| `emoji` | message react | No | Your reaction. Empty removes it. |
| `scheduledMessageId` | scheduledMessage get, cancel | Yes | From `getAll`. |

### Contact and Label

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `phone` | contact create, getAll | To create | With its country code. A contact that already exists is returned, not duplicated. |
| `contactId` | contact, except getAll and create | Yes | Contact, from `getAll`. |
| `name` | contact and label create, update | New label | Name. |
| `note`, `automationNote` | contact update | No | Notes of the contact. `none` removes them. |
| `label` | contact addLabel | Yes | Name or ID of a label that exists. |
| `labelId` | contact removeLabel, label update, delete | Yes | Label, from label → `getAll`. |
| `followUps` | contact setFollowUps | No | `off` (default) or `on`: the AI agent writes again when the contact is quiet. |
| `color` | label create, update | No | `label-1` to `label-6`. `default`: `label-1` for a new label, unchanged in an update. |
| `description`, `keywords` | label create, update | No | Text, and words that add the label by themselves. `none` removes them in an update. |

### Conversation

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `conversationId` | all except getAll | Yes | Conversation, from `getAll`. |
| `note` | addNote | Yes | Note for the team. The customer does not see it. |
| `entryTypes` | getTimeline | No | e.g. `message, note, label_added`. |
| `aiStatus`, `aiBotId` | setAi | At least one | `active` or `off`, and the agent that answers. `none`: default agent of the number. |
| `unread`, `awaitingReply`, `windowOpen` | getAll | No | `true` or `false`. `all` (default): no filter. |
| `assignedTo` | getAll | No | Member ID, or `none`. |

### Template

| Parameter | Required | Description |
|-----------|----------|-------------|
| `templateName`, `templateLanguage` | Yes | `order_update`, `en_US`. |
| `category` | No | `utility` (default), `marketing` or `authentication`. |
| `body` | Except authentication | Text with its variables written `{1}`, `{2}`: `Hello {1}, your order {2} is ready.` |
| `bodyExamples` | Recommended | One example for each variable, separated by a vertical bar: `John \| #1042`. |
| `headerType` | No | `none` (default), `text`, `image`, `video` or `document`. |
| `headerText`, `headerExample` | Text header | Up to 60 characters, with one variable `{1}` at most, and its example. |
| `mediaUrl` | File header | Public `https` link of the file. |
| `footer`, `buttonsJson` | No | Small text, and buttons: `[{"type":"quick_reply","text":"Yes"}]`. |
| `codeMinutes` | No | `authentication`: life of the code, 1 to 90 minutes. |
| `templateId` | get, delete | Template, from `getAll`. |

> Meta reviews each new template. Check that its `status` is `approved` before you use it.

### Broadcast

| Parameter | Required | Description |
|-----------|----------|-------------|
| `recipients` | create | Phones separated by commas or lines, or JSON: `[{"to":"+15551234567","variables":{"1":"John"}}]`. 10,000 at most. |
| `label` | createByLabel | Sends to all the contacts of this label. |
| `templateName`, `templateLanguage` or `templateId` | Yes | Approved template. |
| `variablesJson` | If the template has some | Values for everyone. Those of a recipient win. |
| `name`, `fromNumber`, `addLabels` | No | Name of the broadcast, number that sends, labels given to the contacts reached. |
| `sendAt` | No | Date with its time zone. **Empty: the broadcast starts now.** |
| `mode` | No | `regular` (default), `smart` or `risk`. |
| `batchSize`, `targetReadRate` | No | Messages a minute or in a batch, and part to be read before the next batch (`smart`). |
| `broadcastId` | Other operations | Broadcast, from `getAll`. |

### Lists and Analytics

| Parameter | Used by | Description |
|-----------|---------|-------------|
| `limit` | lists | Empty: 100. `0`: all the results. |
| `search` | contact, conversation, message | Part of the name or phone. For the messages: words of the text, with a conversation or a contact. |
| `status`, `numberId` | message, scheduledMessage, template, broadcast | Status and number. `numberId` also filters the conversations and the analytics. |
| `direction`, `createdBefore` | message | `inbound` or `outbound`, and end date. |
| `createdAfter` | message, contact, conversation | Only what is newer than this date, e.g. `2027-01-01T00:00:00Z`. |
| `contactId`, `conversationId`, `labelId` | lists where they are shown | Filters. |
| `channel` | message, conversation, contact | `whatsapp` (default), `instagram`, `messenger`, `web` or `all`. |
| `fromDate`, `toDate` | analytics | Days, e.g. `2027-01-31`. Empty: the last 7 days. 90 days at most. |
| `timeZone` | analytics | e.g. `Africa/Casablanca`. Empty: `UTC`. |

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
| `error` | `Error` | Missing field, WhatsAble error, or message refused by WhatsApp. |

#### message → send (shortened)

```json
{
  "success": true,
  "resource": "message",
  "operation": "send",
  "data": {
    "object": "message",
    "id": "msg_123",
    "conversation_id": "conv_123",
    "type": "text",
    "status": "sent"
  }
}
```

#### contact → create (shortened)

```json
{
  "success": true,
  "resource": "contact",
  "operation": "create",
  "data": {
    "object": "contact",
    "id": "contact_123",
    "phone": "+15551234567",
    "name": "John Smith",
    "follow_ups": "on",
    "labels": []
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
title: Send a WhatsApp message
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **WhatsAble Node:** Sends a text to one phone.
3. **Log Node:** Displays the result.

### Example Configurations

#### Send a text

```json
{
  "apiKey": "{{ secrets.WHATSABLE_API_KEY }}",
  "resource": "message",
  "messageOperation": "send",
  "recipient": "+15551234567",
  "messageType": "text",
  "text": "Hello John, your order is ready."
}
```

#### Send a template

```json
{
  "apiKey": "{{ secrets.WHATSABLE_API_KEY }}",
  "resource": "message",
  "messageOperation": "send",
  "recipient": "+15551234567",
  "messageType": "template",
  "templateName": "order_update",
  "templateLanguage": "en",
  "variablesJson": "{\"1\":\"John\",\"2\":\"#1042\"}"
}
```

#### Remind only if there is no reply

```json
{
  "apiKey": "{{ secrets.WHATSABLE_API_KEY }}",
  "resource": "scheduledMessage",
  "scheduledMessageOperation": "create",
  "recipient": "+15551234567",
  "messageType": "template",
  "templateName": "reminder",
  "templateLanguage": "en",
  "sendAt": "2027-02-01T09:00:00+01:00",
  "noReply": "since_last_message"
}
```

#### Give a label to a contact

```json
{
  "apiKey": "{{ secrets.WHATSABLE_API_KEY }}",
  "resource": "contact",
  "contactOperation": "addLabel",
  "contactId": "contact_123",
  "label": "VIP"
}
```

#### Send a broadcast to a label

```json
{
  "apiKey": "{{ secrets.WHATSABLE_API_KEY }}",
  "resource": "broadcast",
  "broadcastOperation": "createByLabel",
  "label": "VIP",
  "templateName": "new_offer",
  "templateLanguage": "en",
  "sendAt": "2027-02-01T09:00:00+01:00"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API Key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Anyone with the key can write to your contacts. Limit it to one number, or to **Send and read**, when that is enough.
- Send only to people who agreed to receive your messages: WhatsApp can limit a number reported as spam.
- Meta bills some WhatsApp messages separately.
- The node sends an `Idempotency-Key` when it creates something. If it has to try again, nothing is sent twice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `[session_window_closed]`
- **Cause:** The person has not written to you in the last 24 hours.
- **Solution:** Send an approved template.

#### `WhatsApp refused the message ...`
- **Cause:** WhatsAble saved the message, but WhatsApp did not accept it.
- **Solution:** Follow the advice at the end of the error. Check the phone and the payment method in Meta.

#### `WhatsAble error (401)`
- **Cause:** Wrong API Key, or key of the older API.
- **Solution:** Create a key in **API keys**. It must start with `nfy_live_`.

#### `[insufficient_scope]` or `[feature_not_in_plan]`
- **Cause:** The key or the plan does not allow this operation.
- **Solution:** Use a **Full access** key, or check the plan with account → `getMe`.

#### `[label_not_found]`
- **Cause:** The label does not exist.
- **Solution:** Create it with label → `create`, then add it to the contact.

#### `... must be a date with its time zone`
- **Cause:** The time zone is missing.
- **Solution:** Write `2027-02-01T09:00:00Z` or `2027-02-01T09:00:00+01:00`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
