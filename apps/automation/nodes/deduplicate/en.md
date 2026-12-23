---
node_id: "deduplicate"
title: "Deduplicate"
description: "Remove the duplicates from a list, by comparing whole items or one field such as email."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - deduplicate
  - duplicates
  - unique
  - list
  - clean
related_nodes:
  - limit
  - split
  - join-text
  - function
---

<!-- SECTION: header -->
# Deduplicate

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Remove the items that appear more than once in a list. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node a list and choose how to compare the items: the whole item, or only one field. The node keeps the first item of each group of duplicates and removes the others. The order of the list does not change.

| Before | After |
|--------|-------|
| `["red", "green", "red"]` | `["red", "green"]` |

### Key Features

- **Two modes:** Compare whole items, or one field such as `email`
- **First item kept:** The first item stays, and the next duplicates are removed
- **Any kind of list:** Texts, numbers or objects
- **Flexible source:** Type the list as JSON, or use the result of the previous step

### Use Cases

- Send only one email to each address
- Remove contacts imported twice
- Get the list of different values, such as cities or tags

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Deduplicate** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Deduplicate** node and type `["red", "green", "red"]` in **Data**.
3. Set **Mode** to `whole` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `["red", "green"]`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The list to clean, written as JSON. Leave it empty to use the result of the previous step |
| Mode | `mode` | `string` | ✅ Yes | — | How to compare the items: `whole` or `byKey` |
| Key | `key` | `string` | Only for `byKey` | — | The field to compare, such as `email` |

### Modes

| Mode | Two items are duplicates when | Use it for |
|------|-------------------------------|------------|
| `whole` | Everything in them is the same | Lists of texts or numbers, and objects that are exact copies |
| `byKey` | The field in **Key** has the same value | Lists of objects, such as contacts or orders |

In `byKey` mode, choose a field that:

- is at the first level of the item. For a field inside another object, see [Compare a Field Inside Another Object](#example-compare-a-field-inside-another-object)
- holds a text or a number

Items that do not have this field are all kept.

### How Values Are Compared

Two values must be exactly the same to be duplicates:

| Values | Duplicates? |
|--------|-------------|
| `"red"` and `"red"` | ✅ Yes |
| `"Red"` and `"red"` | ❌ No, capital letters count |
| `"red"` and `"red "` | ❌ No, spaces count |
| `1` and `"1"` | ❌ No, one is a number and the other is a text |

To ignore capital letters and spaces, see [Ignore Capital Letters and Spaces](#example-ignore-capital-letters-and-spaces).

### Which List Is Cleaned

| Previous step returns | Data | The node cleans |
|-----------------------|------|-----------------|
| A list | Filled in or empty | The list from the previous step |
| Anything else | Filled in | The list in **Data** |
| A JSON text that holds a list | Empty | The list written in that text |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. When it is a list, it is also the list to clean |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The list without duplicates |
| `error` | `Error` | There is no data, the data is not a list, or **Key** is missing |

### Output Structure

The result is a list. The items themselves are not changed:

```json
["red", "green"]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Remove Repeated Texts

| Field | Value |
|-------|-------|
| Data | `["red", "green", "red"]` |
| Mode | `whole` |

Result: `["red", "green"]`

---

### Example: Keep One Contact per Email

The previous step returns this list:

```json
[
  { "id": 1, "email": "jane@example.com" },
  { "id": 2, "email": "omar@example.com" },
  { "id": 3, "email": "jane@example.com" }
]
```

1. Connect the previous step to **Deduplicate**.
2. Leave **Data** empty.
3. Set **Mode** to `byKey` and type `email` in **Key**.

Result:

```json
[
  { "id": 1, "email": "jane@example.com" },
  { "id": 2, "email": "omar@example.com" }
]
```

---

### Example: Clean a List Inside an Object

The previous step returns this object, and the list is in `contacts`:

```json
{
  "status": 200,
  "contacts": [
    { "email": "jane@example.com" },
    { "email": "jane@example.com" }
  ]
}
```

1. Add a **Function** node before **Deduplicate** with this code:

```javascript
return input.contacts;
```

2. In **Deduplicate**, leave **Data** empty, set **Mode** to `byKey` and type `email` in **Key**.

Result: `[{"email": "jane@example.com"}]`

---

### Example: Ignore Capital Letters and Spaces

The previous step returns the same email written in two ways:

```json
[
  { "id": 1, "email": "Jane@Example.com " },
  { "id": 2, "email": "jane@example.com" }
]
```

1. Add a **Function** node before **Deduplicate** to write every email in the same way:

```javascript
return input.map((item) => ({ ...item, email: item.email.trim().toLowerCase() }));
```

2. In **Deduplicate**, leave **Data** empty, set **Mode** to `byKey` and type `email` in **Key**.

Result: `[{"id": 1, "email": "jane@example.com"}]`

---

### Example: Compare a Field Inside Another Object

The previous step returns this list, and the email is inside `user`:

```json
[
  { "id": 1, "user": { "email": "jane@example.com" } },
  { "id": 2, "user": { "email": "jane@example.com" } }
]
```

1. Add a **Function** node before **Deduplicate** to copy the email to the first level:

```javascript
return input.map((item) => ({ ...item, email: item.user.email }));
```

2. In **Deduplicate**, leave **Data** empty, set **Mode** to `byKey` and type `email` in **Key**.

Result: `[{"id": 1, "user": {"email": "jane@example.com"}, "email": "jane@example.com"}]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep one contact per email
```

Start the workflow, then click the **Manual Trigger**. The list without duplicates appears in the **Log** node.

### Common Patterns

- **Clean a text list:** Split → Deduplicate → Join Text
- **Take the first different items:** Deduplicate → Limit

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Some duplicates are still in the list

**Cause:** The values are not exactly the same. A capital letter or a space is different, or another field of the object is different in `whole` mode.

**Solution:** For objects, use `byKey` with the field to compare. For capital letters and spaces, see [Ignore Capital Letters and Spaces](#example-ignore-capital-letters-and-spaces).

#### No item is removed in `byKey` mode

**Cause:** The name in **Key** is not a field of the items, or the field is inside another object.

**Solution:** Check the spelling and the capital letters of **Key**. For a field inside another object, see [Compare a Field Inside Another Object](#example-compare-a-field-inside-another-object).

#### The list in **Data** is not used

**Cause:** The previous step returns a list, and that list is used first.

**Solution:** Leave **Data** empty to clean the list from the previous step, or connect the node to a step that does not return a list.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data must be a valid JSON array or array for deduplication` | The text is not a valid JSON list | Write the list between `[` and `]`, with double quotes around the texts, for example `["red", "green"]` |
| `Data must be an array for deduplication` | The data is an object or another value, not a list | Give the node a list. For a list inside an object, see [Clean a List Inside an Object](#example-clean-a-list-inside-an-object) |
| `Data is required for deduplication` | **Data** is empty and the previous step returned nothing | Type a list in **Data**, or check the previous step |
| `Key is required when mode is 'byKey'` | **Mode** is `byKey` and **Key** is empty | Type the name of the field to compare |
| `mode: Invalid enum value` | No **Mode** is chosen | Choose `whole` or `byKey` |
| `data: Invalid string` | An expression in **Data** points to a list | Leave **Data** empty and follow [Clean a List Inside an Object](#example-clean-a-list-inside-an-object) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Limit](/docs/limit) - Keep only the first items of a list
- [Split](/docs/split) - Turn a text into a list
- [Join Text](/docs/join-text) - Turn a list into one text
- [Function](/docs/function) - Change the list with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
