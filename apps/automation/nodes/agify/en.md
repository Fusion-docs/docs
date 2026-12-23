---
node_id: "agify"
title: "Agify.io"
description: "Estimate the age of a person from the first name."
category: "Web Search & Information"
subcategory: "Name Analysis"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - age
  - name
  - prediction
  - statistics
  - demography
related_nodes:
  - genderize
  - nationalize
  - if-else
  - function
---

<!-- SECTION: header -->
# Agify.io

> **Category:** Web Search & Information | **Subcategory:** Name Analysis | **Type:** Action Node

Estimate an age from a first name with [Agify.io](https://agify.io). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Some first names were popular 60 years ago, others are recent. The service knows the ages of many people and returns the average age for a name. For `Sara`, the answer is 38, from more than 260,000 people.

This is a statistic about a name, not the age of a real person. Do not use it to make a decision about someone.

### Key Features

- **One field:** Only the first name is needed
- **Size of the data:** See how many people the answer is based on
- **No key:** A few names per day are free

### Use Cases

- Describe the average public of a mailing list
- Add an estimation to sample data
- Study how names change with time

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Agify.io** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Agify.io** node, type `Sara` in **Name** and save.
3. Start the workflow, then click the **Manual Trigger**.
4. The age appears in the **Log** node, in `age`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Name | `name` | `string` | ✅ Yes | — | One first name, without the last name |

### Daily Limit

The service is free for 10 names per day from the same internet address. The count starts again at midnight UTC. After the limit, the node returns an error until the next day.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The estimated age |
| `error` | `Error` | The limit is reached, or the service did not answer |

### Output Structure

```json
{
  "success": true,
  "name": "Sara",
  "age": 38,
  "count": 263640
}
```

| Field | Description |
|-------|-------------|
| `name` | The name you gave |
| `age` | The estimated age. `null` when the name is not known |
| `count` | How many people with this name the service knows. A small number means a weak estimation |

The numbers can change when the service updates its data.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Use a Name from the Previous Step

The previous step returns this object:

```json
{ "user": "Sara" }
```

1. In **Agify.io**, click **Expression** next to **Name**.
2. Under `outputs`, open the previous step, then `success`, and choose `user`.

`age` is `38`.

---

### Example: Ignore Weak Estimations

1. Add an **If-Else** node after **Agify.io**, with this **Condition**:

```javascript
input.count > 100
```

2. Connect its `true` output to the next step.

For an unknown name, `count` is `0` and `age` is `null`, so the workflow does not continue.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Estimate the age for a first name
```

Start the workflow, then click the **Manual Trigger**. The estimated age appears in the **Log** node.

### Common Patterns

- **Complete a contact:** get the contact → Agify.io → If-Else (`count` above 100) → save the age
- **Full picture of a name:** Agify.io → Genderize.io → Nationalize.io

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `age` is `null`

**Cause:** The service does not know this name.

**Solution:** Check the spelling, and give only the first name.

#### The age is wrong for the person

**Cause:** The answer is an average for everyone with this name.

**Solution:** Ask the person if you need the real age.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `name: String is required` | **Name** is empty | Type a first name |
| `name: Invalid string` | The value chosen with **Expression** is not a text, or does not exist | Choose a field that contains a text |
| `Agify.io request failed: Agify.io API error: 429` | The daily limit is reached | Wait until midnight UTC |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Genderize.io](/docs/genderize) - Estimate the gender from a first name
- [Nationalize.io](/docs/nationalize) - Estimate the country from a name
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
