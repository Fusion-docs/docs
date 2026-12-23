---
  node_id: "decode-base64"
  title: "Decode Base64"
  description: "Turns Base64 text back into the original text."
  category: "data-transformation-etl"
  subcategory: "encoding-hashing"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - decode-base64
    - encoding-hashing
  related_nodes:
    - encode-base64
    - log
---

<!-- SECTION: overview -->
# Decode Base64

> **Category:** Data Transformation (ETL) | **Type:** Action Node

Turns Base64 text back into the original text.

### Use Cases

Read a Base64-encoded text field before passing it to the next node.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No settings are needed for this example. Send the Base64 string into the **Input** port.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: a Base64 string. **Success** returns the decoded text in this example.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Decode a short string
```

1. Connect Once to Function and set Function to `return "VGVh";`.
2. Connect Function to Decode Base64, then connect Decode Base64’s **Success** output to Log.
3. Start the workflow. Log should show `Tea`.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If decoding fails, check that the upstream node sends the encoded string itself, not a JSON object containing it.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Encode Base64](/docs/encode-base64)
- [Log](/docs/log)
<!-- /SECTION: related -->
