---
node_id: "zoho-crm"
title: "Zoho CRM"
description: "Read, create, update, delete and search records in Zoho CRM."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - zoho
  - crm
  - leads
  - contacts
  - sales
related_nodes:
  - hub-spot
  - pipedrive
  - split-out
---

<!-- SECTION: header -->
# Zoho CRM

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Read, create, update, delete and search the records of your Zoho CRM.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Zoho CRM** node works with the records of your Zoho CRM account. Records are grouped in **modules**, such as `Leads`, `Contacts` and `Deals`.

### Use Cases

- Add a lead when someone fills in a form on your website
- Find a contact by name before you send an email
- Send the new leads to a spreadsheet each day

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `dataCenter` | `enum` | ✅ Yes | `US` | Region of your account: `US`, `EU`, `IN`, `AU`, `JP`, `CA`, `SA` or `CN` |
| `apiVersion` | `string` | ✅ Yes | `v8` | Version of the Zoho CRM API |
| `refreshToken` | `string` | ⚠️ See below | — | Long-lived token. The node uses it to log in by itself |
| `clientId` | `string` | ⚠️ See below | — | Client ID of your Zoho client. Needed with the refresh token |
| `clientSecret` | `string` | ⚠️ See below | — | Client Secret of the same client. Needed with the refresh token |
| `accessToken` | `string` | ⚠️ See below | — | Short-lived token, valid for one hour |

Fill in `refreshToken`, `clientId` and `clientSecret`, or fill in only `accessToken`. The refresh token is the better choice, because an access token stops working after one hour.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### How to Get the Login Values

Zoho CRM has a [free edition](https://www.zoho.com/crm/zohocrm-pricing.html) for 3 users, and it includes API access.

1. Log in to the [Zoho API Console](https://api-console.zoho.com). If your Zoho address ends with `.eu` or `.in`, use the same ending here.
2. Choose **Self Client**, then **Create Now**. Copy the **Client ID** and the **Client Secret**.
3. Open **Generate Code** and enter this scope. Choose a duration, write a description and click **Create**:

   ```
   ZohoCRM.modules.ALL
   ```

4. Copy the code. It expires after a few minutes, so use it right away.
5. Exchange the code for a refresh token with this command. Use the address of your own region:

   ```bash
   curl -X POST "https://accounts.zoho.com/oauth/v2/token" \
     -d "grant_type=authorization_code" \
     -d "client_id=YOUR_CLIENT_ID" \
     -d "client_secret=YOUR_CLIENT_SECRET" \
     -d "code=YOUR_CODE"
   ```

6. Copy the `refresh_token` from the answer. It does not expire.

Zoho explains these steps in its [authorization guide](https://www.zoho.com/crm/developer/docs/api/v8/auth-request.html).

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `Get Many Records` | What to do. See the list below |
| `module` | `string` | ✅ Yes | `Leads` | API name of the module, e.g. `Leads`, `Contacts` or `Deals` |
| `recordId` | `string` | ⚠️ Depends | — | ID of the record |
| `recordData` | `string` | ⚠️ Depends | — | The record as a JSON object, or a list of up to 100 objects |
| `fields` | `string` | ⚠️ Depends | — | Names of the fields to read, separated by commas |
| `criteria` | `string` | ⚠️ Depends | — | What to search for, e.g. `(Last_Name:equals:Doe)`. Up to 10 conditions |
| `page` | `number` | ❌ No | `1` | Page number |
| `perPage` | `number` | ❌ No | `200` | Records per page, from 1 to 200 |
| `failOnRecordError` | `boolean` | ✅ Yes | `true` | What to do when only some records of a list fail. See below |

### Available Operations

| Operation | What it does | Fields it uses |
|---|---|---|
| `Get Many Records` | Lists the records of a module | `fields` (required), `page`, `perPage` |
| `Get Record` | Reads one record | `recordId`, `fields` |
| `Create Record` | Adds one or more records | `recordData` |
| `Update Record` | Changes one record | `recordId`, `recordData` |
| `Upsert Record` | Updates the record if it exists, or adds it | `recordData` |
| `Delete Record` | Deletes one record | `recordId` |
| `Search Records` | Finds the records that match `criteria` | `criteria`, `page`, `perPage` |

In our test, `Upsert Record` recognized an existing lead by its `Email`.

### When Only Some Records Fail

If you send a list, Zoho can save some records and refuse the others.

- **`failOnRecordError` on:** the node uses the `error` output. The correct records are still saved in Zoho.
- **`failOnRecordError` off:** the node uses the `success` output, and each record has its own `status`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Zoho CRM |
| `error` | `Error` | Zoho refused the request, or a setting is missing |

| Operation | Content of `success` |
|---|---|
| `Get Many Records`, `Search Records` | `data`: the list of records. `info`: the page, the number of records, and `more_records` |
| `Get Record` | `data`: a list with one record |
| `Create Record`, `Update Record`, `Upsert Record`, `Delete Record` | `data`: for each record, the `status`, a `message`, and its ID in `details` |

If a search finds nothing, `data` is an empty list and `count` is 0. This is not an error.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples, and some outputs are shortened.

### Example: List Leads

```json
{
  "dataCenter": "US",
  "module": "Leads",
  "operation": "Get Many Records",
  "fields": "Last_Name,Company,Email",
  "page": 1,
  "perPage": 10
}
```

**Output:**

```json
{
  "data": [
    {
      "Company": "Rangoni Of Florence",
      "Email": "christopher-maclead@noemail.invalid",
      "Last_Name": "Maclead (Sample)",
      "id": "5725767000000708262"
    }
  ],
  "info": {
    "per_page": 10,
    "count": 1,
    "page": 1,
    "more_records": false
  }
}
```

### Example: Add a Lead

```json
{
  "dataCenter": "US",
  "module": "Leads",
  "operation": "Create Record",
  "recordData": "{\"Last_Name\":\"Doe\",\"Company\":\"Acme\",\"Email\":\"doe@example.com\"}"
}
```

**Output:**

```json
{
  "data": [
    {
      "code": "SUCCESS",
      "details": {
        "id": "5725767000000524157"
      },
      "message": "record added",
      "status": "success"
    }
  ]
}
```

### Example: Update or Add a Lead

```json
{
  "dataCenter": "US",
  "module": "Leads",
  "operation": "Upsert Record",
  "recordData": "{\"Last_Name\":\"Doe\",\"Company\":\"Acme Europe\",\"Email\":\"doe@example.com\"}"
}
```

**Output** (the lead already existed):

```json
{
  "data": [
    {
      "code": "SUCCESS",
      "duplicate_field": "Email",
      "action": "update",
      "details": {
        "id": "5725767000000524157"
      },
      "message": "record updated",
      "status": "success"
    }
  ]
}
```

### Example: Search for a Lead

```json
{
  "dataCenter": "US",
  "module": "Leads",
  "operation": "Search Records",
  "criteria": "(Last_Name:equals:Doe)"
}
```

**Output** (nothing found):

```json
{
  "data": [],
  "info": {
    "count": 0,
    "more_records": false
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
title: List leads from Zoho CRM
```

1. Open the **Zoho CRM** node. Choose your `dataCenter`, and fill in `refreshToken`, `clientId` and `clientSecret`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the name, company and email of up to 10 leads.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `fields is required for Get Many Records`

**Cause:** The `fields` setting is empty.

**Solution:** Enter the names of the fields to read, e.g. `Last_Name,Company,Email`.

#### `MANDATORY_NOT_FOUND: required field not found`

**Cause:** A record misses a field that Zoho needs. The name of the field is in `api_name`.

**Solution:** Add the field to `recordData`. A lead needs `Last_Name`.

#### `Zoho rejected 1 record(s)`

**Cause:** One record of your list is wrong. The other records are already saved.

**Solution:** Look at `json_path` in the message: `$.data[1]` is the second record. Correct it, and send only that record again.

#### `invalid_code` when you ask for the refresh token

**Cause:** The code has expired, or you have already used it.

**Solution:** Generate a new code and use it right away.

#### `invalid_client` when you ask for the refresh token

**Cause:** The Client ID or Client Secret is wrong, or the address is for another region.

**Solution:** Check both values, and use the address of your region, e.g. `accounts.zoho.eu`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HubSpot](/docs/hub-spot) - Another CRM
- [Pipedrive](/docs/pipedrive) - Another CRM, made for sales
- [Split Out](/docs/split-out) - Handle the records one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
