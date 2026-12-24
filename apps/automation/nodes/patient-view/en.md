---
node_id: "patient-view"
title: "PatientView"
description: "Interact with PatientView API to access patient data and observations."
category: "Healthcare & Life Sciences"
subcategory: "Patient Data"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - patientview
  - healthcare
  - patient-data
  - observations
  - medical
related_nodes:
  - hl7-client
  - pub-med-get-summaries
---

<!-- SECTION: header -->
# PatientView

> **Category:** Healthcare & Life Sciences | **Subcategory:** Patient Data | **Type:** Action Node

Sign in to a PatientView instance and read patient records and their observations.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads patient records and observations from a PatientView instance. PatientView is an installed service, so the address of the instance is always required: there is no public server to point at.

### Use Cases

- Read the latest observations of a patient to build a report.
- Follow a measurement over a period.
- Feed a dashboard with data already held in PatientView.

### How It Works

1. A first call signs in and returns a token.
2. The next calls send that token and name the patient.
3. The answer leaves on `success`; any refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | — | Address of the PatientView API |
| `operation` | `select` | Yes | `getPatient` | `login`, `getPatient` or `listObservations` |
| `authToken` | `string` | No | — | Token of an earlier `login`, used by the other operations |
| `username` | `string` | No | — | User name, for `login` |
| `password` | `string` | No | — | Password, for `login` |
| `patientId` | `string` | No | — | Id of the patient, for `getPatient` and `listObservations` |
| `observationParams` | `object` | No | — | `from` and `to`, the date range of the observations |

### The two steps

The node is used twice in a row. A first node runs `login` with the user name and the password and returns a token; the next node runs `getPatient` or `listObservations` with that token in `authToken`.

### Health data

The answers hold medical data about a named person. Keep the token and the results inside the workflow, never in a file committed to a repository, and give the account only the rights the workflow needs.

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
| `success` | `object` | The token, the patient, or the observations |
| `error` | `Error` | The credentials were refused, or the patient was not found |

### Output Structure

| Operation | Content |
|-----------|---------|
| `login` | The authentication token to pass to the next call |
| `getPatient` | The record of the patient |
| `listObservations` | The observations, inside the date range when one is given |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Sign in

```json
{
  "baseUrl": "https://patientview.example.org/api",
  "operation": "login",
  "username": "the-account",
  "password": "the-password"
}
```

### Read a patient with the token

```json
{
  "baseUrl": "https://patientview.example.org/api",
  "operation": "getPatient",
  "authToken": "{{input.token}}",
  "patientId": "12345"
}
```

### Observations over a period

```json
{
  "baseUrl": "https://patientview.example.org/api",
  "operation": "listObservations",
  "authToken": "{{input.token}}",
  "patientId": "12345",
  "observationParams": { "from": "2026-01-01", "to": "2026-06-30" }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a patient record and log it
```

The workflow is **Manual Trigger -> patient-view -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401 Unauthorized`

The token is missing or has expired. Run `login` again and pass the new token to the next node.

#### `404 Not Found`

The `baseUrl` does not point at the API of the instance, or the patient id does not exist on that instance.

#### The observations come back empty

The date range is too narrow, or the account may not see that patient. Try without `observationParams` first.

#### No instance to connect to

The node needs a PatientView server. Without one, the node can only be documented, not run.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [hl7-client](/docs/hl7-client)
- [pub-med-get-summaries](/docs/pub-med-get-summaries)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
