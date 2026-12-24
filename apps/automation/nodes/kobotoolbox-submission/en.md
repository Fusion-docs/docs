---
node_id: "kobotoolbox-submission"
title: "KoboToolbox Submission"
description: "Read, filter, delete and validate KoboToolbox form submissions, with optional reformatting of groups, multi-select answers, numbers and GPS data."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kobotoolbox
  - submissions
  - surveys
  - data-collection
  - geojson
related_nodes:
  - kobotoolbox
  - kobotoolbox-form
  - kobotoolbox-file
  - kobotoolbox-hook
---

<!-- SECTION: overview -->
# KoboToolbox Submission

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with the **submissions** (collected answers) of a **KoboToolbox** form: read many with filters, sorting and field selection (up to 30,000), read or delete one, and read or change its **validation status**. The node can also **reformat** the answers into a cleaner structure: groups as nested objects, multi-select answers as lists, numbers as numbers and GPS answers as GeoJSON.

### Use Cases

- **Reporting:** Send new submissions to a sheet, a database or a dashboard every hour.
- **Data quality:** Check answers and mark submissions as approved or not approved.
- **Mapping:** Get GPS points as GeoJSON for a map.
- **Clean-up:** Delete test submissions.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiToken` | `string` | Yes | KoboToolbox API token, sent as `Authorization: Token <token>`. |
| `baseUrl` | `string` | No | Server URL. Default `https://kf.kobotoolbox.org` (global server); use `https://eu.kobotoolbox.org` for the EU server, or your own server. Must be HTTPS. |

Get the token in KoboToolbox: **Account settings → Security → API Key** (or open `<server>/token/?format=json` while logged in). The token has the same rights as your account.

The **form ID** (`formId`) is the asset UID, e.g. `aBcD3fGh1JkLmN0pQr`. It is in the form URL: `.../#/forms/<formId>/summary`.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `getMany` (default), `get`, `delete`, `getValidationStatus` or `updateValidationStatus`. |
| `formId` | `string` | all | Yes | Form UID. |
| `submissionId` | `string` | all but `getMany` | Yes | Submission ID (`_id`, e.g. `1042`). |
| `validationStatus` | `enum` | `updateValidationStatus` | Yes | `validation_status_approved`, `validation_status_not_approved` or `validation_status_on_hold`. |
| `query` | `string` | `getMany` | No | MongoDB-style JSON filter, e.g. `{"_submission_time": {"$gt": "2026-12-01"}}`. |
| `fields` | `string` | `getMany` | No | Fields to return: `_id, household/head_name` or a JSON array. |
| `sort` | `string` | `getMany` | No | MongoDB-style JSON sort, e.g. `{"_id": -1}` (newest first). |
| `start` | `number` | `getMany` | No | Offset. Default `0`. |
| `limit` | `number` | `getMany` | No | Number of submissions, 1 to 30,000. Above 1,000 the node reads several pages for you. |

#### Reformatting options (`getMany`, `get`)

| Parameter | Type | Description |
|-----------|------|-------------|
| `reformat` | `boolean` | Turn `group/question` keys into nested objects. |
| `multiselectMask` | `string` | Questions whose space-separated answers become lists, e.g. `crops, *_select`. `*` and `?` wildcards; comma-separated. |
| `numberMask` | `string` | Questions whose text answers become numbers, e.g. `*_count, members`. |
| `parseGeodata` | `boolean` | Turn GPS answers into GeoJSON (`Point`, `LineString`, `Polygon`). Applied only to questions whose name contains `geo`, `location`, `point`, `gps`, `trace` or `shape`. |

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
| `success` | `object` | The KoboToolbox answer, reformatted if asked (see below). |
| `error` | `Error` | `KoboToolbox API error (<status>): <message>`, a `Validation Error: ...` for a missing value, or `Node network error: ...`. The token is never shown in error messages. |

#### getMany without reformatting (shortened)

```json
{
  "count": 184,
  "next": "https://kf.kobotoolbox.org/api/v2/assets/aBcD3fGh1JkLmN0pQr/data/?format=json&limit=1&start=1",
  "previous": null,
  "results": [
    {
      "_id": 1042,
      "_uuid": "6c0f1e2a-5b3d-4e8f-9a7b-1c2d3e4f5a6b",
      "_submission_time": "2026-12-20T09:41:12",
      "_validation_status": {},
      "household/head_name": "Amina",
      "household/members": "5",
      "crops": "maize beans",
      "gps_location": "33.5731 -7.5898 25 5"
    }
  ]
}
```

#### Same submission with `reformat`, `multiselectMask: crops`, `numberMask: members`, `parseGeodata`

```json
{
  "count": 184,
  "results": [
    {
      "_id": 1042,
      "_uuid": "6c0f1e2a-5b3d-4e8f-9a7b-1c2d3e4f5a6b",
      "_submission_time": "2026-12-20T09:41:12",
      "_validation_status": {},
      "household": {
        "head_name": "Amina",
        "members": 5
      },
      "crops": [
        "maize",
        "beans"
      ],
      "gps_location": {
        "type": "Point",
        "coordinates": [
          -7.5898,
          33.5731,
          25
        ]
      }
    }
  ]
}
```

#### delete

```json
{
  "success": true,
  "message": "Submission 1042 successfully deleted."
}
```

#### getValidationStatus / updateValidationStatus

```json
{
  "timestamp": 1766570400,
  "uid": "validation_status_approved",
  "by_whom": "aba_fusion",
  "color": "#00ff00",
  "label": "Approved"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read KoboToolbox submissions
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **KoboToolbox Submission Node:** Reads the submissions.
3. **Log Node:** Displays the result.

### Example Configurations

#### Submissions of the last days, newest first, reformatted

```json
{
  "operation": "getMany",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "query": "{\"_submission_time\": {\"$gt\": \"2026-12-20\"}}",
  "sort": "{\"_id\": -1}",
  "limit": 500,
  "reformat": true,
  "multiselectMask": "crops",
  "numberMask": "members",
  "parseGeodata": true
}
```

#### Approve a submission

```json
{
  "operation": "updateValidationStatus",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "submissionId": "1042",
  "validationStatus": "validation_status_approved"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token has all the rights of its account: use a dedicated account with only the permissions the workflow needs.
- Submissions often hold **personal data** (names, phone numbers, GPS points): only send them to systems allowed to store them, and avoid logging them.
- `delete` cannot be undone.
<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `KoboToolbox API error (401)` / `(403)`
- **Cause:** Wrong token, or the account has no rights on this form.
- **Solution:** Copy the token again, and check the form is shared with the account (with the needed permission).

#### `KoboToolbox API error (404)`
- **Cause:** Wrong `formId` (or another ID), or the form is on another server.
- **Solution:** Copy the UID from the form URL, and set `baseUrl` (e.g. `https://eu.kobotoolbox.org`).

#### `Validation Error: baseUrl must use HTTPS protocol`
- **Cause:** `baseUrl` starts with `http://`.
- **Solution:** Use `https://`.

#### `KoboToolbox API error (400)` on `getMany`
- **Cause:** `query` or `sort` is not valid JSON.
- **Solution:** Use double quotes, e.g. `{"_id": -1}`.

#### GPS answers are not converted
- **Cause:** The question name does not contain `geo`, `location`, `point`, `gps`, `trace` or `shape`.
- **Solution:** Convert it in a following step, or rename the question in the form.

#### Fewer results than `limit`
- **Cause:** The form has fewer submissions matching the filter.
- **Solution:** Check `count` in the answer.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: parameter tables, output examples, example workflow |
| 1.0.0 | 2026-10-12 | Initial documentation |

<!-- /SECTION: changelog -->
