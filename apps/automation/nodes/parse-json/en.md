---
  node_id: "parse-json"
  title: "Parse JSON"
  description: "Reads JSON text and turns it into structured data."
  category: "data-transformation-etl"
  subcategory: "parsing-serialization"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - parse-json
    - parsing-serialization
  related_nodes:
    - parse-csv
    - log
---

<!-- SECTION: overview -->
# Parse JSON

> **Category:** Data Transformation (ETL) | **Type:** Action Node

Reads JSON text and turns it into structured data.

### Use Cases

Use it when you need fields from a JSON string, rather than the string itself.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Put `{"orderId":101,"paid":true}` in the **Data** field. In this example it holds the sample directly.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The **Data** field supplies the JSON text. **Success** returns the parsed object: `orderId` is a number and `paid` is a boolean.
<!-- /SECTION: inputs-outputs -->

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

- [Parse CSV](/docs/parse-csv)
- [Log](/docs/log)
<!-- /SECTION: related -->
