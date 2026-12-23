---
node_id: "astm-mapper"
title: "ASTM Mapper"
description: "Read an ASTM message from an analyzer and get the patient, the orders and the results as JSON."
category: "Data Transformation (ETL)"
subcategory: "EDI & Structured Messages"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - astm
  - laboratory
  - parser
  - lis
  - lis2-a2
related_nodes:
  - json-to-astm
  - astm-builder
  - astm-to-json
  - edi-parse-hl7
  - function
---

<!-- SECTION: header -->
# ASTM Mapper

> **Category:** Data Transformation (ETL) | **Subcategory:** EDI & Structured Messages | **Type:** Action Node

Read an ASTM message, the text format of laboratory analyzers, and get its data as JSON. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An analyzer sends its results as a text with one record per line. The node reads this text (ASTM E1394, also called LIS2-A2) and returns fields with clear names, such as `patient.name.last` or `results[0].value`.

| Letter | Record | In the result |
|--------|--------|---------------|
| `H` | Header | `friendly.header` |
| `P` | Patient | `friendly.patients` |
| `O` | Order | `friendly.orders` |
| `R` | Result | `friendly.results` |
| `C` | Comment | `friendly.comments` |
| `L` | End | `friendly.terminator` |

### Key Features

- **Clear names:** The values are ready to use in the next steps
- **Everything kept:** The `raw` part has all the fields, also of the other records
- **Several patients:** Each patient has its orders, and each order has its results
- **Messages from a connection:** Reads bytes and ASTM frames, and checks their checksum

### Use Cases

- Save the results of an analyzer in a database
- Send an alert when a result is out of range
- Check a message that a laboratory system refuses

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **ASTM Mapper** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **ASTM Mapper** node and paste this message in **Message**:

```text
H|\^&|||LAB01|||||||P||20261223101500 P|1|P100|||Doe^Jane||19900514|F O|1|S001||^^^GLU|R R|1|^^^GLU|105|mg/dL|70-99|H||F L|1|N
```

3. Save and start the workflow, then click the **Manual Trigger**.
4. In the **Log** node, open `friendly`: the patient is `Doe`, and the first result is `105`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Message | `message` | `string` | ❌ No | — | The ASTM message. Leave it empty to use the result of the previous step |
| Encoding | `encoding` | `string` | ❌ No | `utf8` | `utf8` or `latin1`. Used when the message arrives as bytes |

### Which Message Is Read

| Message | Previous step returns | The node reads |
|---------|-----------------------|----------------|
| Filled in | Anything | The text in **Message** |
| Empty | A text or bytes | This text or these bytes |
| Empty | An object | The first field found among `message`, `astmData`, `astm`, `data` and `content` |

### Format of the Message

- The message must have a header: a line that starts with `H` and the separator, such as `H\|`.
- The separators are read from the header, so they can be different from `\|`, `\`, `^` and `&`.
- The records can be separated by line breaks, or by spaces when the text is on one line.
- A message with ASTM frames (the characters STX, ETX and a checksum) is also accepted. The checksum must be right.

### Encoding

Choose `latin1` when letters with accents are wrong, such as `Ã©` in place of `é`, or a strange character in a name. Older analyzers often use it.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. When **Message** is empty, it is also the message |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The data of the message |
| `error` | `Error` | There is no message, it has no header, or a frame is damaged |

### Output Structure

The result has three parts:

| Part | Description |
|------|-------------|
| `friendly` | The data with clear names. Use this one in most cases |
| `raw` | All the records, with their fields by number |
| `delimiters` | The separators of the message |

This is the most useful part of `friendly`, for the message of the Quick Start:

```json
{
  "header": { "sender": { "name": "LAB01" }, "processingId": "P", "dateTime": "20261223101500" },
  "patient": {
    "patientId": "P100",
    "name": { "last": "Doe", "first": "Jane" },
    "dob": "19900514",
    "gender": "F"
  },
  "results": [
    {
      "universalTestId": [["", "", "", "GLU"]],
      "value": "105",
      "units": "mg/dL",
      "referenceRange": "70-99",
      "abnormalFlags": "H",
      "resultType": "F"
    }
  ],
  "terminator": { "code": "N" }
}
```

| Field of `friendly` | Description |
|---------------------|-------------|
| `header` | The sender, the receiver, and the time of the message |
| `patient` | The first patient |
| `patients` | All the patients. Each one has its `orders` and `comments` |
| `orders` | All the orders: sample in `containerId`, tests in `testId`, `priority`, `actionCode`, `sampleType`, and their `results` |
| `results` | All the results: `value`, `units`, `referenceRange`, `abnormalFlags`, `completedAt` and their `comments` |
| `comments` | The comments, sorted by record: `patient`, `order`, `result` and `unknown` |
| `terminator` | The end of the message |

- All the values are texts, also the numbers: `"105"`. An empty field is `""`.
- A field with several parts, such as `^^^GLU`, is a list of lists. The code `GLU` is in `universalTestId[0][3]`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get the Code and the Value of Each Result

1. Add a **Function** node after **ASTM Mapper** with this code:

```javascript
return input.friendly.results.map((result) => ({
  test: result.universalTestId[0][3],
  value: Number(result.value),
  unit: result.units,
  flag: result.abnormalFlags,
}));
```

2. For the message of the [Quick Start](#quick-start), the result is:

```json
[{ "test": "GLU", "value": 105, "unit": "mg/dL", "flag": "H" }]
```

---

### Example: Read the Message of the Previous Step

The previous step returns `{"message": "H|\\^&|||LAB01..."}`.

1. Connect it to **ASTM Mapper**.
2. Leave **Message** empty.

The node finds the text in `message` by itself. For a field with another name, click **Expression** next to **Message** and choose it.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read the result of an analyzer
```

Start the workflow, then click the **Manual Trigger**. The data of the message appears in the **Log** node.

### Common Patterns

- **Save results:** receive the message → ASTM Mapper → Function → save in a database
- **Alert:** ASTM Mapper → Function → If-Else on `abnormalFlags` → send a message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `first` is empty and the first name is in `middle`

**Cause:** The sender writes a second last name between the last name and the first name.

**Solution:** Read the first name in `patient.name.middle` for this sender.

#### A result is missing in `results`

**Cause:** The record does not start with `R`, or its line is joined to another one.

**Solution:** Open `raw` to see the records that were read, and check the line breaks of the message.

#### Letters with accents are wrong

**Cause:** The message is in another encoding.

**Solution:** Choose `latin1` in **Encoding**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `No ASTM message provided` | **Message** is empty and the previous step has no message | Paste a message, or check the names in [Which Message Is Read](#which-message-is-read) |
| `No H header line found` | The text has no header, or it is not an ASTM message | Check that the message starts with `H` and a separator |
| `ASTM frame 1 checksum mismatch (received …).` | The message was damaged during the transfer, or was changed by hand | Ask the analyzer to send it again, or remove the frame characters and the checksum |
| `Malformed ASTM frame: every STX must be followed by a frame number, text, ETB/ETX and a 2-digit checksum.` | A frame is not complete | Check that the whole message was received |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [JSON to ASTM](/docs/json-to-astm) - Make an ASTM message from JSON
- [ASTM Message Builder](/docs/astm-builder) - Make an ASTM order message with a form
- [ASTM to JSON](/docs/astm-to-json) - Another way to read an ASTM message
- [Advanced HL7 v2.x Parser](/docs/edi-parse-hl7) - Read an HL7 message
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
