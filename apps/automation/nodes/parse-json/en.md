---
node_id: "parse-json"
title: "Parse JSON"
description: "Reads JSON text and turns it into structured data."
category: "Data Transformation (ETL)"
subcategory: "Parsing & Serialization"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - json
  - parse
  - object
  - serialization
related_nodes:
  - stringify-json
  - parse-xml
---

<!-- SECTION: header -->
# Parse JSON

> **Category:** Data Transformation (ETL) | **Subcategory:** Parsing & Serialization | **Type:** Action Node

Reads JSON text and turns it into structured data.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Data** field supplies the JSON text. **Success** returns the parsed object: `orderId` is a number and `paid` is a boolean.

### Use Cases

- Use it when you need fields from a JSON string, rather than the string itself.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Example value | Description |
| --- | --- | --- | --- | --- |
| `data` | `string` | Set for this example | `{"orderId":101,"paid":true}` | JSON text to parse. |

The table shows the values used in the test, not the builder defaults.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | Event | Starts the node. This example supplies its JSON through Data. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | `object` in this example | Parsed JSON; numbers and booleans keep their types. |
| `error` | `Error` | Parsing failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read an order from JSON

Expected output for this example:

```json
{
  "orderId": 101,
  "paid": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read an order from JSON
```

1. Connect Once to Parse JSON and fill in **Data** with the sample above.
2. Connect Parse JSON’s **Success** output to Log. Start the workflow.
3. Log should show `orderId: 101` and `paid: true`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If you get an empty object, check that **Data** contains the sample JSON. Use double quotes around JSON field names and remove trailing commas.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Stringify JSON](/docs/stringify-json) - Turn a structured value back into JSON text.
- [Parse XML](/docs/parse-xml) - Parse data in XML format.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
