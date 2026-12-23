---
node_id: "parse-csv"
title: "Parse CSV"
description: "Reads CSV text and turns its rows into data the next node can use."
category: "Data Transformation (ETL)"
subcategory: "Parsing & Serialization"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - csv
  - parse
  - rows
  - serialization
related_nodes:
  - to-csv
  - parse-xml
---

<!-- SECTION: header -->
# Parse CSV

> **Category:** Data Transformation (ETL) | **Subcategory:** Parsing & Serialization | **Type:** Action Node

Reads CSV text and turns its rows into data the next node can use.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: CSV text. **Success** produced two rows in this example. The `qty` values were strings, not numbers.

### Use Cases

- Read rows from comma-separated text before filtering them or sending them elsewhere.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| `headers` | `boolean` | Set for this example | `true` | Use the first row as field names. |

The table shows the values used in the test, not the builder defaults.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `string` | CSV text. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | Rows | Parsed rows. In this example the quantity values are strings. |
| `error` | `Error` | Parsing failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read two inventory rows

Expected output for this example:

```json
[
  {
    "item": "Tea",
    "qty": "2"
  },
  {
    "item": "Paint",
    "qty": "1"
  }
]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read two inventory rows
```

1. Connect Once to Function. Set Function to `return "item,qty\nTea,2\nPaint,1";`.
2. Wire Function to Parse CSV and Parse CSV’s **Success** output to Log.
3. Start the workflow. Log should show Tea with `qty: "2"` and Paint with `qty: "1"`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If the first line appears as a data row, check the headers setting. Convert quantities before running numeric comparisons.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [To CSV](/docs/to-csv) - Create CSV text from rows.
- [Parse XML](/docs/parse-xml) - Parse data in XML format.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
