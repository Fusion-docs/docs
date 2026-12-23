---
node_id: "astm-builder"
title: "ASTM Message Builder"
description: "Fill in a form to make an ASTM order message, ready to send to a laboratory analyzer."
category: "Data Transformation (ETL)"
subcategory: "EDI & Structured Messages"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - astm
  - laboratory
  - order
  - lis
  - lis2-a2
related_nodes:
  - json-to-astm
  - astm-mapper
  - astm-to-json
  - function
---

<!-- SECTION: header -->
# ASTM Message Builder

> **Category:** Data Transformation (ETL) | **Subcategory:** EDI & Structured Messages | **Type:** Action Node

Make an ASTM order message by filling in a form. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Laboratory systems send orders to analyzers as ASTM text messages (LIS2-A2 format): this patient, this sample, these tests. You fill in the form and the node writes the message. Each line is a record:

| Letter | Record | Part of the form |
|--------|--------|------------------|
| `H` | Header | **Header** |
| `P` | Patient | **Patient** |
| `O` | Order, one line per order | **Orders** |
| `L` | End | **Termination** |

### Key Features

- **No format to learn:** Each field of the form goes to its place in the message
- **Several orders and tests:** Add as many as you need
- **Details of the patient:** Doctor, diagnosis, service and location
- **Special characters handled:** A `|` or a `^` in a text does not break the message

### Use Cases

- Order tests on an analyzer from your own application
- Create test messages for a laboratory system
- Send the orders of a hospital to the laboratory

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **ASTM Message Builder** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the node. In **Header**, type `LIS01` in **Sender Name**.
3. In **Patient**, type `P100` in **Patient ID**. In **Name**, type `Doe` in **Last** and `Jane` in **First**.
4. In **Orders**, click **Add Item**, type `S001` in **Sample ID**, then add a test with `GLU` in **Host Test ID**. Save.
5. Start the workflow, then click the **Manual Trigger**. The **Log** node shows the message.

All the fields are optional. Every field can use the result of the previous step with **Expression**.

### Header

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Processing ID | `processingId` | `P` for production, `T` for training, `D` for debugging |
| Timestamp | `timestamp` | The time of the message: `YYYYMMDDHHMMSS` |
| Message Control ID | `messageControlId` | Your ID for this message |
| Sender Name | `senderName` | The system that sends the message |
| Sender Manufacturer | `senderManufacturer` | The maker of this system |
| Sender Version | `senderVersion` | The version of this system |

### Patient

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Sequence | `sequence` | The number of the patient, usually `1` |
| Sample ID | `sampleId` | The ID given by the practice or for the sample |
| Patient ID | `patientId` | The ID of the patient in the laboratory |
| Name | `name` | **Last** (`last`), **Second Surname** (`secondSurname`) and **First** (`first`), written in this order |
| Birth Date | `birthDate` | `YYYYMMDD` |
| Gender | `gender` | `M`, `F` or `U` (unknown) |
| Attending ID | `attendingId` | The ID of the doctor |
| Diagnosis | `diagnosis` | `code` and `description`, such as `E11` and `Type 2 diabetes` |
| Registered Date | `registeredDate` | The admission date: `YYYYMMDD` |
| Origin | `origin` | Where the patient comes from: `code` and `description` |
| Hospital Service | `hospitalService` | The service in charge: `code` and `description` |
| Destination | `destination` | Where the results go: `code` and `description` |
| Location | `location` | Where the patient is: `code` and `description` |

### Orders

Click **Add Item** for each order.

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Sequence | `sequence` | The number of the order: `1`, `2`… |
| Sample ID | `sampleId` | The ID of the sample, often its barcode |
| Rack | `rack` | The place of the sample: **Rack Number** (`rackNumber`) and **Position** (`position`) |
| Tests | `tests` | The tests to run on this sample |
| Priority | `priority` | `R` for routine, `S` for urgent |
| Requested Time | `requestedTime` | When the test was ordered: `YYYYMMDDHHMMSS` |
| Collection Time | `collectionTime` | When the sample was taken: `YYYYMMDDHHMMSS` |
| Action | `action` | `N` for a new sample, `A` to add tests, `C` to cancel |
| Sample Type | `sampleType` | The kind of sample, such as `serum` |
| Rerun Flag | `rerunFlag` | Fill it in to run the test again, with the code of the analyzer |
| Report Type | `reportType` | `O` for an order, `F` for a final result |

Each item of **Tests** has:

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Host Test ID | `hostTestId` | The code of the test in your system, such as `GLU` |
| Dilution | `dilution` | The dilution, such as `1:10`. Leave it empty for none |
| Instrument ID | `instrumentId` | The code of the test on the analyzer |

### Termination

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Code | `code` | Why the message ends. Type `N` for a normal end |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Its values can be used in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The ASTM message |
| `error` | `Error` | A field does not have the right type |

### Output Structure

The result is a text. Each record ends with a line break (`\r\n`):

```text
H|\^&|MSG001||LIS01^^^|||||||P||20261223101500
P|1||P100||Doe^^Jane||19900514|F||||||||||^|||||||^|||||||^|^|^
O|1|S001|^^|^^^GLU^^^^\^^^CHOL^1:10^^^|R|20261223093000|||||N||||serum||||||||||O
L|1|N
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Order Two Tests for a Patient

| Part | Field | Value |
|------|-------|-------|
| Header | Processing ID | `P` |
| Header | Timestamp | `20261223101500` |
| Header | Message Control ID | `MSG001` |
| Header | Sender Name | `LIS01` |
| Patient | Sequence | `1` |
| Patient | Patient ID | `P100` |
| Patient | Name | Last `Doe`, First `Jane` |
| Patient | Birth Date | `19900514` |
| Patient | Gender | `F` |
| Orders | Sequence | `1` |
| Orders | Sample ID | `S001` |
| Orders | Tests, first item | Host Test ID `GLU` |
| Orders | Tests, second item | Host Test ID `CHOL`, Dilution `1:10` |
| Orders | Priority | `R` |
| Orders | Requested Time | `20261223093000` |
| Orders | Action | `N` |
| Orders | Sample Type | `serum` |
| Orders | Report Type | `O` |
| Termination | Code | `N` |

Result:

```text
H|\^&|MSG001||LIS01^^^|||||||P||20261223101500
P|1||P100||Doe^^Jane||19900514|F||||||||||^|||||||^|||||||^|^|^
O|1|S001|^^|^^^GLU^^^^\^^^CHOL^1:10^^^|R|20261223093000|||||N||||serum||||||||||O
L|1|N
```

---

### Example: Use Values from the Previous Step

The previous step returns `{"patientId": "P100", "sample": "S001"}`.

1. In **Patient**, click **Expression** next to **Patient ID**.
2. Under `outputs`, open the previous step, then `success`, and choose `patientId`.
3. In **Orders**, do the same for **Sample ID**, and choose `sample`.

---

### Example: Write the Current Time

1. Add a **Function** node before this node with this code:

```javascript
return { now: new Date().toISOString().replace(/\D/g, "").slice(0, 14) };
```

2. In **Header**, click **Expression** next to **Timestamp** and choose `now` in the `success` output of **Function**.

The time is in UTC, for example `20261223101500`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Order two tests for a patient
```

Start the workflow, then click the **Manual Trigger**. The message appears in the **Log** node.

### Common Patterns

- **Order from an application:** Webhook Trigger → ASTM Message Builder → send the text to the analyzer
- **Check a message:** ASTM Message Builder → ASTM Mapper → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The analyzer refuses the message

**Cause:** Each analyzer has its own codes for the tests, the sample types and the actions.

**Solution:** Compare with an example message from the manual of the analyzer, and use the same codes.

#### The analyzer does not find the test

**Cause:** Some analyzers read the test in **Host Test ID**, others in **Instrument ID**.

**Solution:** Fill in the field that your analyzer uses, or both.

#### The message ends with `L|1|` and nothing after

**Cause:** **Code** is empty in **Termination**.

**Solution:** Type `N` for a normal end.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `patient.birthDate: Invalid string` | An expression gives a number or an object instead of a text. The message starts with the name of the field | Turn the value into a text before, with a **Function** node: `String(value)` |
| `orders: Expected an array` | The expression in **Orders** does not point to a list | Choose a list, or add the orders with **Add Item** |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [JSON to ASTM](/docs/json-to-astm) - Make an ASTM message from JSON
- [ASTM Mapper](/docs/astm-mapper) - Read an ASTM message as JSON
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
