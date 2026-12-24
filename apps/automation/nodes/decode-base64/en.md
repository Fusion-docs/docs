---
node_id: "decode-base64"
title: "Decode Base64"
description: "Turns Base64 text back into the original text."
category: "Data Transformation (ETL)"
subcategory: "Encoding & Hashing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - base64
  - decode
  - encoding
  - text
related_nodes:
  - binary-to-text
  - function
---

<!-- SECTION: header -->
# Decode Base64

> **Category:** Data Transformation (ETL) | **Subcategory:** Encoding & Hashing | **Type:** Action Node

Turns Base64 text back into the original text.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Input: a Base64 string. **Success** returns the decoded text in this example.

### Use Cases

- Read a Base64-encoded text field before passing it to the next node.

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
| `input` | `string` | Base64 text to decode. |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `success` | `string` | Decoded text in this example. |
| `error` | `Error` | Decoding failed. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Decode a short string

Expected output for this example:

```json
"Tea"
```

<!-- /SECTION: examples -->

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

- [Binary to Text](/docs/binary-to-text) - Read binary data as text.
- [Function](/docs/function) - Read or transform a field before decoding it.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation and workflow example |


<!-- /SECTION: changelog -->
