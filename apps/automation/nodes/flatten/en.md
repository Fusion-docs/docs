---
node_id: "flatten"
title: "Flatten"
description: "Turn a nested object into a simple object with one level of keys, such as user.name."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - flatten
  - object
  - json
  - nested
  - keys
related_nodes:
  - unflatten
  - map-keys
  - select-fields
  - function
---

<!-- SECTION: header -->
# Flatten

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Turn an object that contains other objects into a simple object with only one level. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give the node an object. It joins the names of the nested keys with a separator, so `user` → `name` becomes `user.name`. The values do not change.

| Before | After |
|--------|-------|
| `{"user": {"name": "Jane"}}` | `{"user.name": "Jane"}` |

### Key Features

- **Every level:** Objects inside objects are flattened, however deep they are
- **Five separators:** Join the keys with `.`, `_`, `-`, `/` or `|`
- **Lists are kept:** A list inside the object stays a list
- **Flexible source:** Type the object as JSON, or use the result of the previous step

### Use Cases

- Prepare the answer of an API for a table, where each key becomes a column
- Send nested data to a service that accepts only simple fields
- Read deep values with one short key

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Flatten** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Flatten** node and type `{"user": {"name": "Jane"}}` in **Data**.
3. Leave **Separator** on `.` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `{"user.name": "Jane"}`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The object to flatten, written as JSON. Leave it empty to use the result of the previous step |
| Separator | `separator` | `string` | ❌ No | `.` | The character placed between the keys |

### Separators

These results are for the object `{"user": {"name": "Jane"}}`:

| Separator | Result |
|-----------|--------|
| `.` | `{"user.name": "Jane"}` |
| `_` | `{"user_name": "Jane"}` |
| `-` | `{"user-name": "Jane"}` |
| `/` | `{"user/name": "Jane"}` |
| `\|` | `{"user\|name": "Jane"}` |

### What Happens to Each Value

| Value in the object | Result |
|---------------------|--------|
| Text, number, `true` or `false` | Kept as it is |
| `null` | Kept as `null` |
| A list | Kept as a list. The objects inside it are not flattened |
| An object | Replaced by its own keys, with the parent key in front |
| An empty object `{}` | Kept as `{}` |

### Which Object Is Flattened

| Previous step returns | Data | The node flattens |
|-----------------------|------|-------------------|
| An object | Filled in | The object in **Data** |
| An object | Empty | That object |
| A JSON text | Empty | The object written in that text |

To flatten a list, see [Flatten Every Object in a List](#example-flatten-every-object-in-a-list).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the object to flatten when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The object with one level of keys |
| `error` | `Error` | There is no data, or the data is not an object |

### Output Structure

```json
{
  "id": 7,
  "user.name": "Jane",
  "user.address.city": "Rabat"
}
```

### Use a Flattened Value in the Next Step

In a **Function** node placed after **Flatten**, write the full key between brackets and quotes:

```javascript
return input["user.name"];
```

Result: `"Jane"`

With the separator `_`, you can also write `input.user_name`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Flatten an Object Typed in the Form

| Field | Value |
|-------|-------|
| Data | `{"user": {"name": "Jane", "address": {"city": "Rabat"}}, "tags": ["new", "vip"]}` |
| Separator | `.` |

Result:

```json
{
  "user.name": "Jane",
  "user.address.city": "Rabat",
  "tags": ["new", "vip"]
}
```

---

### Example: Flatten the Result of the Previous Step

The previous step returns this object:

```json
{
  "id": 7,
  "user": {
    "name": "Jane",
    "address": { "city": "Rabat" }
  }
}
```

1. Connect the previous step to **Flatten**.
2. Leave **Data** empty.
3. Set **Separator** to `_`.

Result:

```json
{
  "id": 7,
  "user_name": "Jane",
  "user_address_city": "Rabat"
}
```

---

### Example: Flatten Only One Part of the Previous Step

The previous step returns this object, and you want only `body`:

```json
{
  "status": 200,
  "body": { "user": { "name": "Jane" } }
}
```

1. Add a **Function** node before **Flatten** with this code:

```javascript
return input.body;
```

2. In **Flatten**, leave **Data** empty.

Result: `{"user.name": "Jane"}`

---

### Example: Flatten Every Object in a List

**Flatten** works on one object. For a list of objects, use a **Function** node with this code instead:

```javascript
const flatten = (object, prefix = "") =>
  Object.entries(object).reduce((result, [key, value]) => {
    const isObject = value && typeof value === "object" && !Array.isArray(value);
    return isObject
      ? { ...result, ...flatten(value, prefix + key + ".") }
      : { ...result, [prefix + key]: value };
  }, {});

return input.map((item) => flatten(item));
```

For the list `[{"user": {"name": "Jane"}}, {"user": {"name": "Omar"}}]`, the result is:

```json
[{ "user.name": "Jane" }, { "user.name": "Omar" }]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Flatten a nested object
```

Start the workflow, then click the **Manual Trigger**. The flattened object appears in the **Log** node.

### Common Patterns

- **Keep only some values:** Flatten → Select Fields
- **Rename the keys:** Flatten → Map Keys
- **Go back to a nested object:** Flatten → Unflatten, with the same separator in both nodes

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is `{"tick":1,"timestamp":…}`

**Cause:** **Data** is empty, so the node used the result of the **Manual Trigger**.

**Solution:** Type an object in **Data**, or place a step that returns an object before this node.

#### `input.user.name` is empty in the next step

**Cause:** After **Flatten**, `user.name` is one single key.

**Solution:** Write `input["user.name"]`. See [Use a Flattened Value in the Next Step](#use-a-flattened-value-in-the-next-step).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data must be a valid JSON object or object for flatten operation` | The text is not valid JSON | Put the keys and the texts between double quotes, for example `{"name": "Jane"}`, and remove any comma after the last value |
| `Data must be an object for flatten operation` | The data is a list, a number or another simple value | Give the node an object. For a list, see [Flatten Every Object in a List](#example-flatten-every-object-in-a-list) |
| `Data is required for flatten operation` | **Data** is empty and the previous step returned nothing | Type an object in **Data**, or check the previous step |
| `data: Invalid string` | An expression in **Data** points to an object | Leave **Data** empty and follow [Flatten Only One Part of the Previous Step](#example-flatten-only-one-part-of-the-previous-step) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Unflatten](/docs/unflatten) - Turn keys such as `user.name` back into a nested object
- [Map Keys](/docs/map-keys) - Rename the keys of an object
- [Select Fields](/docs/select-fields) - Keep only the fields you need
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
