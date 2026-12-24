---
node_id: "openfda-get-drug-by-ndc"
title: "OpenFDA Get Drug by NDC"
description: "Finds a drug record by its National Drug Code (NDC)."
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
# OpenFDA Get Drug by NDC

> **Category:** Healthcare & Life Sciences | **Subcategory:** OpenFDA | **Type:** Action Node

Finds a drug record by its National Drug Code (NDC).
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Finds a drug record by its National Drug Code (NDC). It reads public data from OpenFDA.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Example |
| --- | --- |
| NDC Code | “69968-0815” |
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

The result contains one record for product code “69968-0815”, a Neutrogena sunscreen.
<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: OpenFDA Get Drug by NDC
```

Manual Trigger starts a lookup for “69968-0815”. The result contains one record for product code “69968-0815”, a Neutrogena sunscreen.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

The node accepted “69968-0815”. It rejected “50580-590” as an invalid format, with an error message in the Success output.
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
