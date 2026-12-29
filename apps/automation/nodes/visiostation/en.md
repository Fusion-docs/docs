---
node_id: "visiostation"
title: "Visiostation"
description: "Interact with Visiostation API (statistics, prescriptions, consultations)"
category: "healthcare-life-sciences"
subcategory: "general-healthcare"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["visiostation"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# Visiostation

> **Category:** Healthcare & Life Sciences | **Type:** Action Node

Interact with Visiostation API (statistics, prescriptions, consultations).
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an approved Visiostation test tenant and a login restricted to sample records. Set Base URL, select Get Overview Statistics, and enter a sample date range.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `auth` | object | Yes | — | Object with properties: login, password |
| `auth.login` | text | Yes | — | Sets login. |
| `auth.password` | text | Yes | — | Connection credential. Bind securely through Fusion Secrets. |
| `operation` | choice | Yes | `"getOverviewStatistics"` | Choices: `getOverviewStatistics`, `getAllStatistics`, `getPrescriptions`, `getConsultationPrescriptions`, `getConsultationInsights`. |
| `dashbordType` | choice | No | `"Administration"` | Choices: `Administration`, `MedicalPharmaceutical`, `ClinicalEpidemiology`, `Telemedecine`, `Facturation`, `Appointement`. |
| `from` | text | No | — | Sets from. |
| `to` | text | No | — | Sets to. |
| `regionId` | text | No | — | Sets regionId. |
| `provinceId` | text | No | — | Sets provinceId. |
| `centerId` | text | No | — | Sets centerId. |
| `baseURL` | text | Yes | — | Address of the service to connect to. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read synthetic overview statistics
```

Use an approved Visiostation test tenant and a login restricted to sample records. Set Base URL, select Get Overview Statistics, and enter a sample date range.

Log shows the statistics returned for that tenant and date range.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
