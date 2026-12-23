---
node_id: "generate-uuid"
title: "Generate UUID"
description: "Generate one or more unique IDs (UUID version 4)."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - uuid
  - unique-id
  - identifier
  - random
  - generate
related_nodes:
  - function
  - set-variable
  - loop
  - join-text
---

<!-- SECTION: header -->
# Generate UUID

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Generate one or more unique IDs. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A UUID is a long random ID, such as `c405f356-83f0-4a06-87bc-8cd82d00eb01`. It is so unlikely to be generated twice that you can use it to identify an order, a file or a request. The node creates new UUIDs (version 4) each time it runs.

### Key Features

- **One or many:** Generate from 1 to 1000 IDs at a time
- **Always new:** Every run gives different IDs
- **Standard format:** Accepted by databases and most applications

### Use Cases

- Give an ID to a new order, ticket or customer
- Create a file name that is never used twice
- Follow one request through several systems

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Generate UUID** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Leave **Count** on `1`.
3. Save and start the workflow, then click the **Manual Trigger**.
4. A new ID appears in the **Log** node. Click the **Manual Trigger** again to get a different one.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Count | `count` | `number` | ❌ No | `1` | How many IDs to generate. A whole number from 1 to 1000 |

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
| `success` | `string` or `string[]` | One ID, or a list of IDs |
| `error` | `Error` | The IDs could not be generated |

### Output Structure

The form of the result depends on **Count**:

| Count | Result |
|-------|--------|
| `1` | One text |
| `2` or more | A list of texts |

With a count of 1:

```json
"c405f356-83f0-4a06-87bc-8cd82d00eb01"
```

With a count of 3:

```json
[
  "df39a144-6680-437e-aac9-bb494314e0a3",
  "9be0d26a-3032-4d02-8454-e56ece939743",
  "aaa7d67a-7c6e-4a7e-be37-4e5e0133245a"
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Generate Three IDs

```json
{
  "count": 3
}
```

Result: a list of three different IDs.

---

### Example: Add an ID to Your Data

The node returns only the ID. To add it to data from an earlier step, place a **Function** node after **Generate UUID**:

```javascript
return { ...outputs["Get Customer"].success, id: input };
```

Replace `Get Customer` with the **Label** of the step that returns your data. If that step returns `{"name":"Jane"}`, the result is:

```json
{
  "name": "Jane",
  "id": "c405f356-83f0-4a06-87bc-8cd82d00eb01"
}
```

---

### Example: Use the ID in Another Node

1. In the other node, click **Expression** next to the field that needs the ID.
2. Under `outputs`, open **Generate UUID** and choose `success`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a unique ID
```

Start the workflow, then click the **Manual Trigger**. The new ID appears in the **Log** node.

### Common Patterns

- **New record with an ID:** Webhook → Generate UUID → Function (add the ID) → Database
- **Reuse the same ID:** Generate UUID → Set Variable → the next steps

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The ID changes every time I use the workflow

**Cause:** The node creates a new ID on every run.

**Solution:** Save the ID in your database, or store it with a **Set Variable** node to use it again in the same workflow.

#### I expected a list but got one text

**Cause:** With a **Count** of 1, the node returns the ID alone.

**Solution:** Set **Count** to 2 or more to get a list.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Count: Number must be greater than or equal to 1` | **Count** is 0 or negative | Use a number from 1 to 1000 |
| `Count: Number must be less than or equal to 1000` | **Count** is above 1000 | Use 1000 or less. Run the node several times if you need more |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Add the ID to your data
- [Set Variable](/docs/set-variable) - Store the ID for later steps
- [Loop](/docs/loop) - Go through a list of IDs
- [Join Text](/docs/join-text) - Join a list of IDs into one text

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
