---
node_id: "esc-pos-builder"
title: "ESC/POS Builder"
description: "Build the raw ESC/POS commands of a receipt for a thermal printer."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - escpos
  - printer
  - receipt
  - thermal
  - qr-code
related_nodes:
  - zpl-builder
  - print-file
  - function
---

<!-- SECTION: header -->
# ESC/POS Builder

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Build a receipt from simple elements and get the raw ESC/POS commands understood by many thermal printers.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node turns a list of elements (text, QR code, line feeds...) into ESC/POS commands. It does **not** print: send the result to your printer with another node. It needs no credentials.

### Use Cases

- Print a receipt after an order
- Print a ticket with a QR code
- Prepare kitchen or queue tickets

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `elements` | `array` | Yes | `[]` | Elements of the receipt, in print order |
| `includeInit` | `boolean` | No | `true` | Reset the printer at the start |
| `includeCut` | `boolean` | No | `false` | Cut the paper at the end |

### Elements

Each element has a `type`, and uses only the fields listed for that type:

| `type` | Fields | Effect |
|--------|--------|--------|
| `text` | `text` | Print a line of text. A line feed is added after it |
| `align` | `align`: `LEFT`, `CENTER` or `RIGHT` | Align what follows |
| `style` | `size`: `NORMAL` or `LARGE` | Set the size of what follows |
| `qr` | `qrData` | Print a QR code |
| `lineFeed` | `lineFeedCount` (default `1`) | Add empty lines |
| `cut` | — | Cut the paper |

`align` and `style` stay active until you change them. A `text` or `qr` element without content is skipped.

> The `style` element also shows `bold` and `underline`, but they currently have no effect on the generated commands.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The generated commands |
| `error` | `Error` | Emitted if the node fails |

### Output Structure

The same commands are returned in three formats:

| Field | Type | Description |
|-------|------|-------------|
| `buffer` | `string` | Commands in Base64 |
| `bufferHex` | `string` | Commands in hexadecimal |
| `raw` | `array` | Commands as a list of byte values |
| `length` | `number` | Number of bytes |

```json
{
  "buffer": "G0A=",
  "bufferHex": "1b40",
  "length": 2,
  "raw": [27, 64]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Simple Receipt

```json
{
  "elements": [
    { "type": "align", "align": "CENTER" },
    { "type": "style", "size": "LARGE" },
    { "type": "text", "text": "My Shop" },
    { "type": "style", "size": "NORMAL" },
    { "type": "text", "text": "Total: 120.50 MAD" },
    { "type": "lineFeed", "lineFeedCount": 2 }
  ],
  "includeInit": true,
  "includeCut": true
}
```

### Ticket with a QR Code

```json
{
  "elements": [
    { "type": "align", "align": "CENTER" },
    { "type": "qr", "qrData": "https://example.com" },
    { "type": "text", "text": "Scan to see your order" }
  ],
  "includeCut": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Build a receipt with ESC/POS Builder
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Nothing is printed

This node only creates the commands. Send `buffer` to the printer with another node, and decode the Base64 first if that node expects raw bytes.

#### Accents or symbols are wrong

Text is encoded in UTF-8, which some printers do not read. Try without accents, or check the character settings of your printer.

#### Text stays large or centred

`style` and `align` remain active. Add a new `style` or `align` element to go back to normal.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ZPL Builder](/docs/zpl-builder) - Build labels for Zebra printers
- [Function](/docs/function) - Create the elements from an order

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
