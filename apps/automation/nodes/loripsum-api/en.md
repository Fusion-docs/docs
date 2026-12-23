---
node_id: "loripsum-api"
title: "Loripsum API"
description: "Generate Lorem Ipsum placeholder text, as HTML or plain text, with optional headings, lists, quotes, links and code."
category: "Security & Networking"
subcategory: "APIs & Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - loripsum
  - lorem-ipsum
  - placeholder
  - text
  - testing
  - mock-data
related_nodes:
  - lorem-picsum
  - lorem-generator
  - function
  - log
---

<!-- SECTION: header -->
# Loripsum API

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols | **Type:** Action Node

Generate Lorem Ipsum placeholder text with [Loripsum.net](https://loripsum.net/). Choose how many paragraphs, how long, and which HTML elements to mix in — or ask for plain text. No API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Loripsum builds the text from options written into the URL path. The node turns your parameters into that path:

```text
GET https://loripsum.net/api/{paragraphs}/{option}/{option}/...
```

For example, 3 short paragraphs with headings and bullet lists:

```text
GET https://loripsum.net/api/3/short/headers/ul
```

The response is returned as a string in `text`, trimmed of surrounding whitespace.

### Key Features

- **Paragraph count** and **length**
- **Rich HTML:** Bold/italic, links, bullet, numbered and description lists, quotes, code, headings
- **Plain text mode:** No HTML at all
- **ALL CAPS** and a **prude** mode that drops words that may offend
- **No authentication**

### Use Cases

- Fill page templates, emails or PDFs with realistic text while designing
- Seed a CMS or database with sample content
- Test HTML rendering, sanitising or Markdown conversion
- Produce long text to test LLM, chunking or search pipelines

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `paragraphs` | `number` | ❌ No | `1` | Number of paragraphs |
| `length` | `string` | ❌ No | `medium` | Paragraph length: `short`, `medium`, `long` or `verylong` (see below) |
| `decorate` | `boolean` | ❌ No | `false` | Add bold, italic and marked text |
| `link` | `boolean` | ❌ No | `false` | Add links |
| `ul` | `boolean` | ❌ No | `false` | Add bullet lists |
| `ol` | `boolean` | ❌ No | `false` | Add numbered lists |
| `dl` | `boolean` | ❌ No | `false` | Add description lists |
| `bq` | `boolean` | ❌ No | `false` | Add block quotes |
| `code` | `boolean` | ❌ No | `false` | Add code samples |
| `headers` | `boolean` | ❌ No | `false` | Add headings |
| `allcaps` | `boolean` | ❌ No | `false` | Use ALL CAPS |
| `prude` | `boolean` | ❌ No | `false` | Remove words that may offend |
| `plaintext` | `boolean` | ❌ No | `false` | Return plain text, no HTML |

### How Length Is Sent

| `length` | Added to the path |
|----------|-------------------|
| `short` | `/short` |
| `medium` | nothing — Loripsum's default is medium |
| `long` | `/long` |
| `verylong` | nothing — medium paragraphs |

For the longest paragraphs, choose `long`.

### Paragraph Count

- Set `paragraphs` to 1 or more. When it is `0` or empty, Loripsum returns its default of 4 paragraphs.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The generated text and the options used |
| `error` | `Error` | A request failure |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | Always `true` on this output |
| `text` | `string` | The generated text — HTML unless `plaintext` is on |
| `options` | `object` | Every parameter, with its value or default |
| `note` | `string` | A fixed hint about the URL format |

```json
{
  "success": true,
  "text": "<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quae cum dixisset, finem ille. </p>",
  "options": {
    "paragraphs": 1,
    "length": "short",
    "decorate": false,
    "link": false,
    "ul": false,
    "ol": false,
    "dl": false,
    "bq": false,
    "code": false,
    "headers": false,
    "allcaps": false,
    "prude": false,
    "plaintext": false
  },
  "note": "Returns placeholder text with various formatting options. Example: /10/short/headers"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: One Medium Paragraph (defaults)

```json
{}
```

Requests `https://loripsum.net/api/1`.

---

### Example: Plain Text for a Database Field

```json
{
  "paragraphs": 2,
  "length": "short",
  "plaintext": true
}
```

Requests `https://loripsum.net/api/2/short/plaintext`.

---

### Example: A Rich Article for Template Testing

```json
{
  "paragraphs": 5,
  "length": "long",
  "headers": true,
  "decorate": true,
  "link": true,
  "ul": true,
  "bq": true
}
```

Requests `https://loripsum.net/api/5/long/decorate/link/ul/bq/headers`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Generate placeholder text with Loripsum
```

### Common Patterns

- **Seed a CMS:** Loop → Loripsum API + Lorem Picsum → CMS create post
- **Template test:** Loripsum API (HTML) → HTML to PDF → Storage
- **Pipeline test:** Loripsum API (long) → Text splitter → Embeddings

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### I got 4 paragraphs instead of 0 or 1

**Cause:** `paragraphs` was `0` or empty, so no count was sent and Loripsum used its default.

**Solution:** Set a positive number.

#### The text contains HTML tags

**Cause:** HTML is the default output.

**Solution:** Turn on `plaintext`.

#### `Loripsum API lookup failed: Loripsum API error: <status>`

**Cause:** Loripsum returned an error, or is temporarily down.

**Solution:** Retry later. The service is free and has no uptime guarantee — for offline use, try **Lorem Generator**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Loripsum API error: <status>` | Service error | Retry later |
| `fetch failed` | Network problem | Check the runner can reach `loripsum.net` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lorem Picsum](/docs/lorem-picsum) - Placeholder photos
- [Lorem Generator](/docs/lorem-generator) - Placeholder text without an external service
- [Function](/docs/function) - Post-process the text
- [Log](/docs/log) - Inspect the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
