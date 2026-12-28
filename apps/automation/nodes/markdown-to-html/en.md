---
node_id: "markdown-to-html"
title: "Markdown to HTML Converter"
description: "Convert Markdown text into HTML."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - markdown
  - html
  - converter
  - text
  - gfm
related_nodes:
  - aws-ses
  - sendgrid
---

<!-- SECTION: header -->
# Markdown to HTML Converter

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Convert Markdown text into HTML.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Markdown to HTML Converter** node turns a Markdown text into HTML. It supports GitHub Flavored Markdown (GFM), such as tables, and it can clean the HTML. It needs no account.

### Use Cases

- Prepare the body of an HTML email
- Publish text written in Markdown on a web page

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `markdown` | `string` | ✅ Yes | — | The Markdown text |
| `sanitize` | `boolean` | ❌ No | `true` | Remove unsafe HTML |
| `gfm` | `boolean` | ❌ No | `true` | GitHub Flavored Markdown, for example tables |
| `breaks` | `boolean` | ❌ No | `false` | Turn simple line breaks into `<br>` |

Keep `sanitize` on for a text that comes from other people.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | `html`, the original `markdown`, and `length` |
| `error` | `Error` | The request failed or a setting is wrong |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Headings, List and Table

```json
{
  "markdown": "# Fusion Automation\n\nThis is a **test document** with *italic text*.\n\n## Features\n\n- Node testing\n- Documentation\n- Workflow validation\n\n| Node | Status |\n| --- | --- |\n| JWT | Done |\n| Markdown | In progress |\n\n[Visit Fusion AI](https://cloud.fusion-ai.com)",
  "sanitize": true,
  "gfm": true,
  "breaks": false
}
```

**Output** (`markdown` left out, `html` shortened):

```json
{
  "html": "<h1>Fusion Automation</h1>\n<p>This is a <strong>test document</strong> with <em>italic text</em>.</p>\n<h2>Features</h2>\n<ul>\n<li>Node testing</li>...",
  "length": 448
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Convert Markdown to HTML
```

1. Change the text in `markdown` if you want.
2. Save, start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the HTML.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A table appears as plain text

**Cause:** `gfm` is off.

**Solution:** Turn `gfm` on.

#### Line breaks disappear

**Cause:** `breaks` is off.

**Solution:** Turn `breaks` on, or leave an empty line between paragraphs.

#### Some HTML is missing

**Cause:** `sanitize` removed it.

**Solution:** Keep it on unless you trust the text.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS SES v2: Send Email](/docs/aws-ses) - Send the HTML by email
- [SendGrid](/docs/sendgrid) - Send the HTML by email

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
