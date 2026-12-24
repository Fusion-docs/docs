---
node_id: "openfda-get-adverse-events"
title: "OpenFDA Get Adverse Events"
description: "Finds adverse-event reports that mention a drug."
category: "healthcare-life-sciences"
subcategory: "openfda"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - "openfda"
  - "drug"
  - "healthcare"
related_nodes:
  - openfda-get-drug-by-name
  - openfda-get-drug-by-generic-name
---

<!-- SECTION: header -->
# OpenFDA Get Adverse Events

> **Category:** Healthcare & Life Sciences | **Subcategory:** OpenFDA | **Type:** Action Node

Finds adverse-event reports that mention a drug.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Finds adverse-event reports that mention a drug. It reads public data from OpenFDA.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Example |
| --- | --- |
| Drug Name | “acetaminophen” |
| Limit | 1 |
| Seriousness | All |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the lookup. The search term comes from the node settings. |
| Success | Returns the lookup result. |
| Error | Receives execution errors. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

With Limit set to 1 and Seriousness set to “All”, the result contains one report with its ID, seriousness, and reported reactions.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: OpenFDA Get Adverse Events
```

Manual Trigger starts a lookup for “acetaminophen”. With Limit set to 1 and Seriousness set to “All”, the result contains one report with its ID, seriousness, and reported reactions.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

The reports record suspected events. A report does not establish that the drug caused the event.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OpenFDA Get Drug by Name](/docs/openfda-get-drug-by-name)
- [OpenFDA Get Drug by Generic Name](/docs/openfda-get-drug-by-generic-name)
<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2026-12-24 | Initial draft and tested workflow example. |
<!-- /SECTION: changelog -->
