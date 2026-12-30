---
node_id: "wufoo"
title: "Wufoo"
description: "List Wufoo forms, fields, entries, reports and comments, count entries and submit an entry."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - wufoo
  - forms
  - surveys
related_nodes:
  - wufoo-trigger
  - fillout
  - typeform
---

<!-- SECTION: overview -->
# Wufoo

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Wufoo** forms from a workflow: list your forms and their fields, read and count entries with filters, submit an entry, and read reports and comments. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Reporting:** Read the entries of the last week and send them to a spreadsheet or a BI tool.
- **Data import:** Submit entries from another system, so all answers live in Wufoo.
- **Search:** Find the entries that contain an email address before answering a customer.
- **Monitoring:** Count today's entries of a form and alert a team when it drops.

### Operations

| Operation | Wufoo endpoint | What it does |
|-----------|----------------|--------------|
| `listForms` | `GET /forms.json` | Forms you can access (`Name`, `Hash`, `Url`, ...). |
| `getForm` | `GET /forms/{formId}.json` | One form. |
| `listFields` | `GET /forms/{formId}/fields.json` | Fields of a form, with their API IDs (`Field1`, `Field2`...). |
| `listEntries` | `GET /forms/{formId}/entries.json` | Entries of a form, with filters, sort and paging. |
| `countEntries` | `GET /forms/{formId}/entries/count.json` | Number of entries, with the same filters. |
| `createEntry` | `POST /forms/{formId}/entries.json` | Submits one entry. |
| `listReports` | `GET /reports.json` | Reports you can access. |
| `getReportEntries` | `GET /reports/{reportId}/entries.json` | Entries of a report. |
| `listComments` | `GET /forms/{formId}/comments.json` | Comments on the entries of a form. |

Wufoo's API cannot change or delete an entry, so the node does not offer it.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Wufoo API key, sent as the user name of HTTP Basic authentication. |
| `subdomain` | `string` | Yes | First part of your account address: `acme` for `acme.wufoo.com`. `acme.wufoo.com` and `https://acme.wufoo.com` are accepted too. |

To get the key: in Wufoo, open **Forms**, then **More → API Information** on any form. The key belongs to the user who opens the page and has that user's permissions.

The REST API is available on every Wufoo plan, but the number of calls per day depends on the plan: **100 a day on the free plan**.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listForms` | One of the operations above. |
| `formId` | `string` | getForm, listFields, listEntries, countEntries, createEntry, listComments | | Hash of the form (`Hash` in the output of `listForms`) or its title slug, as in `acme.wufoo.com/forms/<slug>/`. Letters, digits, `-` and `_` only. |
| `reportId` | `string` | getReportEntries | | Hash of the report (`Hash` in the output of `listReports`) or its title slug. |
| `includeTodayCount` | `boolean` | listForms, getForm | `false` | Add `EntryCountToday`, the number of entries received today. |
| `system` | `boolean` | listFields, listEntries, getReportEntries | `false` | Also return system fields: `IP`, `LastPage`, `CompleteSubmission`, `Status` and payment details. |
| `filters` | `object[]` | listEntries, countEntries | | Only entries that match (see below). |
| `match` | `enum` | listEntries, countEntries | `AND` | `AND`: entries that match every filter. `OR`: at least one. |
| `sortField` | `string` | listEntries | | Field API ID to sort on, e.g. `EntryId`, `DateCreated` or `Field1`. |
| `sortDirection` | `enum` | listEntries | `ASC` | `ASC` or `DESC`. Used only with `sortField`. |
| `pageStart` | `number` | listEntries, listComments | `0` | Number of items to skip, for paging. |
| `pageSize` | `number` | listEntries, listComments | `25` | Items per call, from 1 to 100. |
| `entryId` | `string` | listComments | | Only the comments on this entry. |
| `values` | `object` | createEntry | | Answers of the entry, by field API ID (see below). |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Wufoo, from 1000 to 300000 ms. |

#### Filters

A list of `{ "field": "<field API ID>", "operator": "<operator>", "value": <value> }`. Get the field API IDs with `listFields`.

Operators: `Contains`, `Does_not_contain`, `Begins_with`, `Ends_with`, `Is_less_than`, `Is_greater_than`, `Is_on`, `Is_before`, `Is_after`, `Is_not_equal_to`, `Is_equal_to`, `Is_not_NULL` (no value).

Dates are written `YYYY-MM-DD HH:MM:SS` and Wufoo reads them in **Pacific time**.

```json
[
  { "field": "Field3", "operator": "Contains", "value": "@example.com" },
  { "field": "DateCreated", "operator": "Is_after", "value": "2026-12-01 00:00:00" }
]
```

#### Values of a new entry

An object keyed by field API ID. A checkbox, name or address field has one ID per part: `listFields` shows them under `SubFields`. Dates are written `YYYYMMDD`.

```json
{
  "Field1": "Ada",
  "Field2": "Lovelace",
  "Field3": "ada@example.com"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.formId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Wufoo answer, as Wufoo returns it. `countEntries` returns `{ formId, count }`. |
| `error` | `Error` | Missing or invalid field, an entry refused by Wufoo, or the Wufoo error (e.g. `Wufoo error [404]: ...` followed by the Wufoo answer). |

#### listEntries (shortened)

```json
{
  "Entries": [
    {
      "EntryId": "42",
      "Field1": "Ada",
      "Field2": "Lovelace",
      "Field3": "ada@example.com",
      "DateCreated": "2026-12-30 09:00:00",
      "CreatedBy": "public",
      "DateUpdated": "",
      "UpdatedBy": null
    }
  ]
}
```

#### createEntry

```json
{
  "Success": 1,
  "EntryId": 43,
  "EntryLink": "https://acme.wufoo.com/api/v3/forms/z7x4a9/entries.json?Filter1=EntryId+Is_equal_to+43"
}
```

When Wufoo refuses the entry (a required field is empty, an email is invalid...), the node sends it to `error` with Wufoo's reasons, e.g. `Wufoo error: the entry was refused. Errors have been highlighted below. Field3: Invalid email.`

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Wufoo forms
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Wufoo Node:** Lists the forms of the account.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read the 100 newest entries that use a company email

```json
{
  "apiKey": "{{ secrets.WUFOO_API_KEY }}",
  "subdomain": "acme",
  "operation": "listEntries",
  "formId": "z7x4a9",
  "filters": [{ "field": "Field3", "operator": "Ends_with", "value": "@acme.com" }],
  "sortField": "EntryId",
  "sortDirection": "DESC",
  "pageSize": 100
}
```

#### Submit an entry from upstream data

```json
{
  "apiKey": "{{ secrets.WUFOO_API_KEY }}",
  "subdomain": "acme",
  "operation": "createEntry",
  "formId": "z7x4a9",
  "values": { "Field1": "{{ input.firstName }}", "Field3": "{{ input.email }}" }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key acts with the permissions of its Wufoo user: use the key of a user who only sees the forms the workflow needs.
- Requests only go to `<subdomain>.wufoo.com`, never follow redirects, and stop after `timeoutMs`.
- The key is never logged. If Wufoo sends it back in an error, it is replaced by `[REDACTED]`.
- `createEntry` is never retried: a retry could submit the entry twice.
- Entries hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Wufoo error: apiKey is required. ...`
- **Cause:** The API key is empty.
- **Solution:** Copy it from **Forms → More → API Information**, ideally as `{{ secrets.WUFOO_API_KEY }}`.

#### `Wufoo error [401]: ... Check the API key and the subdomain: the key only works on its own account.`
- **Cause:** The key is wrong, or it belongs to another account than the subdomain.
- **Solution:** Check both in **API Information**: the page shows the key and the account address.

#### `Wufoo error [403]: ...`
- **Cause:** The key's user cannot see this form or report.
- **Solution:** Give the user access to the form in Wufoo, or use the key of a user who has it.

#### `Wufoo error [404]: ... Check the form or report identifier ...`
- **Cause:** The form or report ID is wrong.
- **Solution:** Run `listForms` or `listReports` and use the `Hash`.

#### `Wufoo error [421]: ... The daily API quota of the Wufoo plan is used up ...`
- **Cause:** The account made more API calls today than its plan allows (100 on the free plan).
- **Solution:** Wait for the next day, call Wufoo less often, or move to a larger plan.

#### `Wufoo error [429]: ... Wufoo allows 50 entry submissions per user in 5 minutes ...`
- **Cause:** Too many `createEntry` calls in a short time.
- **Solution:** Space out the workflows that submit entries in a loop.

#### `Wufoo error: the entry was refused. ...`
- **Cause:** Wufoo checked the answers and refused them; the message names each field and the reason.
- **Solution:** Fix the values, using the field API IDs and types from `listFields`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
