---
node_id: "wufoo-trigger"
title: "Wufoo Trigger"
description: "Start a workflow on every new entry of a Wufoo form, through a Wufoo webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Wufoo"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - wufoo
  - forms
  - surveys
  - trigger
  - webhook
related_nodes:
  - wufoo
  - fillout-trigger
  - typeform-trigger
---

<!-- SECTION: overview -->
# Wufoo Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Wufoo form receives a new entry**. You only give an API key, your account subdomain and a form ID: the node creates the Wufoo webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Wufoo.

### Use Cases

- **Lead capture:** Send each new contact form to a CRM as soon as it is submitted.
- **Notifications:** Post new registrations or orders in a chat channel.
- **Data entry:** Add each entry to a spreadsheet or a database.

### How it works

1. **Workflow starts:** The node reads the fields of the form and the number of its last entry, then creates a Wufoo webhook on the form. The webhook address ends with a random secret, new for each run. Entries that already exist never start the workflow.
2. **Someone submits the form:** Wufoo calls that address.
3. **The node reads the new entries** through the Wufoo API with your key: every entry whose number is above the last one it has seen, oldest first. Only these entries start the workflow: the content of the request is never used.
4. **The workflow runs** once for each new entry.
5. **Workflow stops:** The node deletes the Wufoo webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Wufoo API key, used to create and delete the webhook and to read the new entries. |
| `subdomain` | `string` | Yes | First part of your account address: `acme` for `acme.wufoo.com`. The full address is accepted too. |

To get the key: in Wufoo, open **Forms**, then **More → API Information** on any form.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `formId` | `string` | Yes | Hash of the form to watch (`Hash` in the output of the **Wufoo** node's `listForms`) or its title slug, e.g. `z7x4a9`. |

### Requirements

- Wufoo must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/wufoo-trigger/<node id>/<secret>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.
- Webhooks are a Wufoo integration: check that your Wufoo plan allows integrations. A form can have at most 10 integrations.
- **API calls:** each start uses 3 calls, each new entry 1, and each stop 1. The free Wufoo plan allows 100 calls a day.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new entry (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message, status }`, e.g. the new entries could not be read (`status` is the HTTP status from Wufoo, when there is one). |

Problems when the workflow starts (bad key, wrong subdomain, unknown form, too many integrations, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `formId` | The form. |
| `entryId` | Number of the entry. Use it with the **Wufoo** node (`listComments`, filters on `EntryId`). |
| `dateCreated`, `createdBy` | When and by whom the entry was made (`public` for a visitor). Wufoo gives dates in Pacific time. |
| `dateUpdated`, `updatedBy` | When and by whom the entry was last changed, if it was. |
| `answers` | Answers by field title, e.g. `{ "Email": "ada@example.com" }`. A checkbox gives the list of checked values, a name or address an object by part. When a title is empty or used twice, the field API ID is used instead. |
| `entry` | The entry as Wufoo returns it, keyed by field API ID (`Field1`, `Field2`...). |

### Output Example

```json
{
  "formId": "z7x4a9",
  "entryId": 42,
  "dateCreated": "2026-12-30 09:00:00",
  "createdBy": "public",
  "dateUpdated": "",
  "updatedBy": null,
  "answers": {
    "Name": { "First": "Ada", "Last": "Lovelace" },
    "Email": "ada@example.com",
    "Colors": ["Red", "Green"]
  },
  "entry": {
    "EntryId": "42",
    "Field1": "Ada",
    "Field2": "Lovelace",
    "Field3": "ada@example.com",
    "Field4": "Red",
    "Field5": "",
    "Field6": "Green",
    "DateCreated": "2026-12-30 09:00:00",
    "CreatedBy": "public",
    "DateUpdated": "",
    "UpdatedBy": null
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
title: Run a workflow on each new Wufoo entry
```

### How it flows

1. **Wufoo Trigger:** Starts the workflow when the form receives an entry.
2. **Log Node:** Displays the entry.

### Example Configurations

#### Watch a contact form

```json
{
  "apiKey": "{{ secrets.WUFOO_API_KEY }}",
  "subdomain": "acme",
  "formId": "z7x4a9"
}
```

Use the answers in the next node with expressions, e.g. `{{ input.answers.Email }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

Wufoo does not sign its webhooks. The node protects the workflow in two ways instead:

- **Secret address:** the webhook address ends with a random 64-character secret, new each time the workflow starts. Requests to any other address never reach the node.
- **Read through the API:** a call from Wufoo only tells the node that something new arrived. The node then reads the new entries through the Wufoo API with your key. Even someone who learned the address could not inject data: at most, they make the node read Wufoo again.

Also:
- The key acts with the permissions of its Wufoo user: use the key of a user who only sees the forms the workflow needs.
- The key is never logged and is replaced by `[REDACTED]` if Wufoo sends it back in an error.
- Entries hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Wufoo Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Wufoo cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Wufoo Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Wufoo error [401]: ... Check the API key and the subdomain ...`
- **Cause:** The key is wrong, or it belongs to another account than the subdomain.
- **Solution:** Check both in **Forms → More → API Information**.

#### `Wufoo error [403]: ...` when the workflow starts
- **Cause:** The key's user cannot see the form, or the form already has 10 integrations.
- **Solution:** Give the user access to the form, or remove an integration from the form in Wufoo.

#### `Wufoo Trigger: Could not read the new Wufoo entries: Wufoo error [421]: ...`
- **Cause:** The daily API quota of the Wufoo plan is used up.
- **Solution:** The entries are not lost: the node reads them on the next call from Wufoo once the quota resets the next day. Start and stop the workflow less often, or move to a larger plan.

#### `Wufoo Trigger: could not delete the Wufoo webhook: ...` when the workflow stops
- **Cause:** Wufoo refused the delete (key changed, network problem). The address is closed anyway.
- **Solution:** Remove the leftover webhook in the form's **Integrations** settings in Wufoo. Its calls fail harmlessly until then.

#### No event after an entry
- **Cause:** The workflow is not running, the entry is on another form, or the plan does not allow integrations.
- **Solution:** Start the workflow and check the form ID and the form's **Integrations** in Wufoo. Entries made while the workflow is **paused** are not lost: they start the workflow when it is resumed. Entries made while it is **stopped** are skipped, because the next start only watches new entries.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
