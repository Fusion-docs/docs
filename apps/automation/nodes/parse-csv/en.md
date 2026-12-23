---
  node_id: "parse-csv"
  title: "Parse CSV"
  description: "Reads CSV text and turns its rows into data the next node can use."
  category: "data-transformation-etl"
  subcategory: "parsing-serialization"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - parse-csv
    - parsing-serialization
  related_nodes:
    - parse-json
    - log
---

<!-- SECTION: overview -->
# Parse CSV

> **Category:** Data Transformation (ETL) | **Type:** Action Node

Reads CSV text and turns its rows into data the next node can use.

### Use Cases

Read rows from comma-separated text before filtering them or sending them elsewhere.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

Turn on headers for this example so `item` and `qty` become field names.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: CSV text. **Success** produced two rows in this example. The `qty` values were strings, not numbers.
<!-- /SECTION: inputs-outputs -->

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

- [Parse JSON](/docs/parse-json)
- [Log](/docs/log)
<!-- /SECTION: related -->
