---
node_id: "parse-xml"
title: "Parse XML"
description: "Convert an XML string into a JSON object that later nodes can read."
category: "Data Transformation (ETL)"
subcategory: "Parsing & Serialization"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - xml
  - parse
  - json
  - etl
  - data-transformation
related_nodes:
  - http-request
  - function
  - stringify-json
---

<!-- SECTION: header -->
# Parse XML

> **Category:** Data Transformation (ETL) | **Subcategory:** Parsing & Serialization | **Type:** Action Node

Convert XML text into a JSON object, using tag names as keys.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads an XML string and returns nested JSON. It needs no credentials and makes no network request.

### Use Cases

- Read an XML response returned by an HTTP Request node
- Extract a few fields from a simple XML document
- Convert XML configuration into JSON

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data` | `string` | No | — | XML text to parse. Leave empty to use the incoming data |

When `data` is empty, the incoming value must be the XML **string** itself. To read XML from a field of an object, use an expression such as `{{input.body}}`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` | XML text, used when `data` is empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The parsed document |
| `error` | `Error` | Emitted if the node fails |

### Conversion Rules

| XML | Result |
|-----|--------|
| `<a><b>1</b></a>` | `{ "a": { "b": "1" } }` |
| Numbers and booleans | Kept as strings |
| Spaces around text | Trimmed |
| Attributes (`<item id="1">`) | Ignored |
| Repeated tags | Only the **last** one is kept |
| Text mixed with child tags | Only the child tags are kept |
| Tags with a prefix (`<x:name>`) | Ignored |
| Self-closing tags (`<empty/>`) | Ignored |
| `CDATA` content | Returned as `{}` |
| Entities (`&amp;`) | Not decoded |

> For XML that relies on lists, attributes, namespaces or `CDATA`, this node loses data. Check the output with a **Log** node first.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Parse a Simple Document

```json
{
  "data": "<order><customer>Sara</customer><total>120.50</total></order>"
}
```

Output:

```json
{
  "order": {
    "customer": "Sara",
    "total": "120.50"
  }
}
```

### Parse an HTTP Response

```json
{
  "data": "{{input.body}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Convert XML to JSON with Parse XML
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The output is `{}`

The input is empty, is an object instead of a string, or contains no XML tags. Pass the XML text itself.

#### Only one item of a list is returned

Repeated tags overwrite each other, so only the last one remains. Use a **Function** node to extract lists.

#### Invalid XML does not raise an error

The node does not validate the document. Malformed XML can return an empty or partial object on `success`, so check that the fields you need exist.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Fetch an XML document
- [Function](/docs/function) - Transform the parsed object
- [Stringify JSON](/docs/stringify-json) - Turn the object back into text

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
