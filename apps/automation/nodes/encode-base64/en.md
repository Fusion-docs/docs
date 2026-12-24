---
node_id: "encode-base64"
title: "Encode Base64"
description: "Turns text into a Base64 string."
category: "Data Transformation (ETL)"
subcategory: "Encoding & Hashing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - base64
  - encode
  - encoding
  - text
related_nodes:
  - text-to-binary
  - function
---

<!-- SECTION: header -->
# Encode Base64

> **Category:** Data Transformation (ETL) | **Subcategory:** Encoding & Hashing | **Type:** Action Node

Turns text into a Base64 string.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: text. **Success** returns its Base64 representation.

### Use Cases

- Use it when another system expects a text field in Base64. Base64 is not encryption.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

No node settings are needed for this example.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
| --- | --- | --- |
| `input` | `string` | Text to encode. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | `string` | Base64-encoded text. |
| `error` | `Error` | Encoding failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Encode a short string

Expected output for this example:

```json
"VGVh"
```

<!-- /SECTION: examples -->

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

- [Text to Binary](/docs/text-to-binary) - Convert a text value to binary data.
- [Function](/docs/function) - Prepare a value before encoding it.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
