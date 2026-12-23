---
  node_id: "encode-base64"
  title: "Encode Base64"
  description: "Turns text into a Base64 string."
  category: "data-transformation-etl"
  subcategory: "encoding-hashing"
  language: "en"
  last_updated: "2026-12-23"
  tags:
    - encode-base64
    - encoding-hashing
  related_nodes:
    - decode-base64
    - log
---

<!-- SECTION: overview -->
# Encode Base64

> **Category:** Data Transformation (ETL) | **Type:** Action Node

Turns text into a Base64 string.

### Use Cases

Use it when another system expects a text field in Base64. Base64 is not encryption.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No settings are needed for this example. Send the text to the **Input** port.
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Input: text. **Success** returns its Base64 representation.
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Encode a short string
```

1. Connect Once to Function and set Function to `return "Tea";`.
2. Pass the result to Encode Base64, then connect its **Success** output to Log.
3. Start the workflow. Log should show `VGVh`.
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

If the result is not what you expect, check for spaces or line breaks in the input before encoding it.
<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Decode Base64](/docs/decode-base64)
- [Log](/docs/log)
<!-- /SECTION: related -->
