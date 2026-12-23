---
node_id: "json-to-astm"
title: "JSON to ASTM"
description: "Turn a JSON object or a list of results into an ASTM message for laboratory systems."
category: "Data Transformation (ETL)"
subcategory: "EDI & Structured Messages"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - astm
  - laboratory
  - lis
  - lis2-a2
  - convert
related_nodes:
  - astm-mapper
  - astm-builder
  - astm-to-json
  - function
---

<!-- SECTION: header -->
# JSON to ASTM

> **Category:** Data Transformation (ETL) | **Subcategory:** EDI & Structured Messages | **Type:** Action Node

Make an ASTM message, the text format used between analyzers and laboratory systems (LIS). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a patient, an order and a result, as JSON or in the form. The node writes the ASTM message (ASTM E1394, also called LIS2-A2). Each line of the message is a record, and its first letter says what it holds:

| Letter | Record | Holds |
|--------|--------|-------|
| `H` | Header | Who sends the message, and when |
| `P` | Patient | The patient |
| `O` | Order | The sample and the tests |
| `R` | Result | A measured value |
| `L` | End | The end of the message |

### Key Features

- **Three ways to give the data:** The form, a JSON text, or the result of the previous step
- **One result or a list:** A list of results becomes one message
- **Special characters handled:** A `|` or a `^` in a name does not break the message
- **Ready to read back:** The **ASTM Mapper** node reads the message

### Use Cases

- Send the results of a database to a laboratory system
- Create test messages for an analyzer
- Move results from an API to a LIS

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **JSON to ASTM** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **JSON to ASTM** node. In **Header**, type `LAB01` in **Sender ID**.
3. In **Patient**, type `P100` in **ID**, `Doe` in **Last Name** and `Jane` in **First Name**.
4. In **Order**, type `S001` in **Sample ID** and add `GLU` in **Tests**. Then save.
5. Start the workflow, then click the **Manual Trigger**. The **Log** node shows the message in `astm`.

### Where the Data Comes From

| Source | How |
|--------|-----|
| The form | Fill in **Header**, **Patient**, **Order** and **Result** |
| A JSON text | Paste an object or a list in **JSON Data** |
| The previous step | Leave **JSON Data** empty. The object or the list of the previous step is used |

You can use the form and the JSON together: a field filled in the form replaces the same field of the JSON. For a list, only the list is used.

All the fields are optional. A record is written only when it has data, except the header and the end, which are always there.

### Header

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Sender ID | `senderId` | — | The system that sends the message |
| Receiver ID | `receiverId` | — | The system that receives it |
| Processing ID | `processingId` | `P` | `P` for production, `T` for training, `D` for debugging |
| Version | `version` | `H2.2` | The version of the format, as asked by the receiver |
| Timestamp | `timestamp` | Now, in UTC | The time of the message: `YYYYMMDDHHMMSS` |

### Patient

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Sequence | `sequence` | `1` | The number of the patient in the message |
| ID | `id` | — | The ID of the patient |
| Last Name | `lastName` | — | The last name |
| First Name | `firstName` | — | The first name |
| Birth Date | `birthDate` | — | `YYYYMMDD` |
| Sex | `sex` | — | `M`, `F` or `U` (unknown) |
| Physician | `physician` | — | The doctor: `id`, `lastName` and `firstName` |

### Order

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Sequence | `sequence` | `1` | The number of the order |
| Sample ID | `sampleId` | — | The ID of the sample |
| Action Code | `actionCode` | `A` | `A` to add, `C` to cancel, `N` for a new sample |
| Specimen Date | `specimenDate` | — | When the sample was taken: `YYYYMMDDHHMMSS` |
| Tests | `tests` | — | The codes of the tests, such as `GLU` |
| ID | `id` | — | Used as the sample ID when **Sample ID** is empty |
| Test Panel Name | `testPanelName` | — | Used as the test when **Tests** is empty |
| Sample Type | `sampleType` | — | The kind of sample, such as `serum` |

### Result

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Sequence | `sequence` | `1` | The number of the result |
| Value ID | `valueId` | — | The code of the test |
| Unit Of Measurement | `unitOfMeasurement` | — | The unit, such as `mg/dL` |
| Result | `result` | — | The measured value |
| Test Completion Date | `testCompletionDate` | — | When the test finished: `YYYYMMDDHHMMSS` |

### List of Results

For several results, give a list. Each item is one patient with one order and one result. The names of the fields are:

| Field | Goes to |
|-------|---------|
| `facility_name` | The sender, taken from the first item |
| `date_created` | The time of the message, taken from the first item |
| `patient_id`, `patient_name`, `patient_birthday`, `patient_sex` | The patient |
| `id` | The sample ID |
| `test_panel_name` | The test |
| `sample_type` | The kind of sample |
| `result`, `unit_of_measurement` | The result and its unit |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. When it is an object or a list and **JSON Data** is empty, it is also the data |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The message in `astm`, and the data used in `json` |
| `error` | `Error` | There is no data, or the JSON is not valid |

### Output Structure

```json
{
  "astm": "H|\\^&|||LAB01...",
  "json": { "patient": { "id": "P100" } }
}
```

| Field | Description |
|-------|-------------|
| `astm` | The message. There is a line break between the records |
| `json` | The data used to make the message |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: One Result from the Previous Step

The previous step returns this object:

```json
{
  "header": { "senderId": "LAB01", "receiverId": "LIS01", "timestamp": "20261223101500" },
  "patient": { "id": "P100", "lastName": "Doe", "firstName": "Jane", "birthDate": "19900514", "sex": "F" },
  "order": { "sampleId": "S001", "tests": ["GLU", "CHOL"] },
  "result": { "valueId": "GLU", "result": 105, "unitOfMeasurement": "mg/dL" }
}
```

Leave all the fields of the node as they are.

Result in `astm`:

```text
H|\^&|||LAB01|||||LIS01||P|H2.2|20261223101500
P|1|P100|||Doe^Jane||19900514|F|||||
O|1|S001||^^^GLU\^^^CHOL|||||||A||||
R|1|^^^GLU|105|mg/dL||||||||
L|1|N
```

---

### Example: A List of Results

Paste this list in **JSON Data**, or let the previous step return it:

```json
[
  {
    "facility_name": "Lab A",
    "date_created": "20261223101500",
    "patient_id": "P100",
    "patient_name": "Jane Doe",
    "patient_birthday": "19900514",
    "patient_sex": "F",
    "id": "S001",
    "test_panel_name": "GLU",
    "sample_type": "serum",
    "result": 105,
    "unit_of_measurement": "mg/dL"
  }
]
```

Result in `astm`:

```text
H|\^&|||Lab A|||||||P|H2.2|20261223101500
P|1|P100|||Jane Doe||19900514|F|||||
O|1|S001||^^^GLU|||||||A||||serum
R|1|^^^GLU|105|mg/dL||||||||
L|1|N
```

---

### Example: Add a Field to the JSON

The previous step returns `{"patient": {"id": "P1", "sex": "F"}}`, and the message must have the test `NA`.

| Field | Value |
|-------|-------|
| Order → Tests | `NA` |

The message has the patient `P1` from the previous step, and the order with the test `NA` from the form.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Make an ASTM message for one patient
```

Start the workflow, then click the **Manual Trigger**. The message appears in the **Log** node, in `astm`.

### Common Patterns

- **Send results to a LIS:** read the results from a database → JSON to ASTM → send the text
- **Check a message:** JSON to ASTM → ASTM Mapper → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The receiver refuses the message

**Cause:** Laboratory systems often ask for their own codes and version.

**Solution:** Compare with an example message of the receiver, and fill in **Version**, **Sender ID** and the codes in **Tests** in the same way.

#### `&F&` or `&S&` appears in a name

**Cause:** The name has a `|` or a `^`. These characters separate the fields, so ASTM writes them with a code.

**Solution:** Nothing to change. The receiver, and the **ASTM Mapper** node, turn the code back into the character.

#### The time of the message is not the local time

**Cause:** An empty **Timestamp** uses the current time in UTC.

**Solution:** Fill in **Timestamp** with the local time.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `JSON to ASTM conversion failed: No JSON data provided. Please provide jsonData parameter or input data.` | There is nothing to write: the form is empty, and the data has no `header`, `patient`, `order` or `result` | Fill in the form, or check the names of the fields of the JSON |
| `JSON to ASTM conversion failed: The list is empty.` | The list has no item | Check the previous step |
| `JSON to ASTM conversion failed: … in JSON at position …` | The text in **JSON Data** is not valid JSON | Check the double quotes, the commas and the brackets |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ASTM Mapper](/docs/astm-mapper) - Read an ASTM message as JSON
- [ASTM Message Builder](/docs/astm-builder) - Make an ASTM order message with a form
- [ASTM to JSON](/docs/astm-to-json) - Another way to read an ASTM message
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
