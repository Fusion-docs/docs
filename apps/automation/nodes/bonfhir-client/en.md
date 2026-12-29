---
node_id: "bonfhir-client"
title: "bonFHIR Client"
description: "Connect to a FHIR Server using bonFHIR core client."
category: "healthcare-life-sciences"
subcategory: "fhir"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["bonfhir-client"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# bonFHIR Client

> **Category:** Healthcare & Life Sciences | **Type:** Action Node

Connect to a FHIR Server using bonFHIR core client.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Set Base URL to `https://terminology.hl7.org/fhir`, use no authentication, select `read`, and enter resource type `ValueSet` and ID `core-administrative-gender`.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `baseUrl` | text | Yes | `"http://localhost:8100/fhir/R4"` | FHIR Server Base URL. |
| `authType` | choice | Yes | `"none"` | Authentication method. Choices: `none`, `basic`, `bearer`, `custom`. |
| `token` | text | No | — | Bearer Token or 'user:pass' for Basic auth. |
| `operation` | choice | Yes | `"search"` | Choices: `read`, `vread`, `create`, `update`, `patch`, `delete`, `search`, `history`. |
| `resourceType` | text | Yes | `"Patient"` | FHIR Resource Type (e.g. Patient, Observation). |
| `id` | text | No | — | Resource ID. |
| `body` | text | No | — | JSON Resource body (for create/update) or Patch operations. |
| `searchParams` | text | No | — | URL Search parameters (e.g. name=Smith&active=true). |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a public FHIR terminology resource
```

Set Base URL to `https://terminology.hl7.org/fhir`, use no authentication, select `read`, and enter resource type `ValueSet` and ID `core-administrative-gender`.

Log shows the named ValueSet. The example reads public terminology only.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
