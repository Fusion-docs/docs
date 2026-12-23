---
node_id: "cdnjs"
title: "Cdnjs"
description: "Search JavaScript and CSS libraries on cdnjs and get the address of their latest version."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - cdnjs
  - cdn
  - javascript
  - library
  - web
related_nodes:
  - http-request
  - if-else
  - function
---

<!-- SECTION: header -->
# Cdnjs

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Find a web library on [cdnjs](https://cdnjs.com) and get the link to use it. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

cdnjs is a free service that hosts the files of popular web libraries. The node searches by name and returns the latest version of each library, with an address ready for a `<script>` or a `<link>` tag.

### Key Features

- **Latest version:** Always the current number and file
- **More details on demand:** License, website, author and keywords
- **Free service:** No account needed

### Use Cases

- Get the current link of a library
- Know when a new version is available
- Check the license of a library

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Cdnjs** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Cdnjs** node and type `jquery` in **Search**.
3. Type `2` in **Limit** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, the first result is `jquery`, and `latest` is the address of its file.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Search | `search` | `string` | ✅ Yes | — | The name of the library, or a part of it |
| Fields | `fields` | `string` | ❌ No | `version,description` | The details to return, separated by commas |
| Limit | `limit` | `number` | ❌ No | `10` | The maximum number of libraries |

### Fields

`name` and `latest` are always returned. Add the other details you need:

| Field | You get |
|-------|---------|
| `version` | The number of the latest version |
| `description` | What the library does |
| `filename` | The name of its main file |
| `license` | The license, such as `MIT` |
| `homepage` | The website |
| `repository` | The type and the address of the source code |
| `author` | Who made it |
| `keywords` | A list of keywords |

For example, `version,license,homepage`. A detail that the library did not give is not in the result.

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
| `success` | `object` | The libraries found |
| `error` | `Error` | The search is empty, or the service did not answer |

### Output Structure

```json
{
  "success": true,
  "query": "jquery",
  "total": 1085,
  "results": [
    {
      "name": "jquery",
      "latest": "https://cdnjs.cloudflare.com/ajax/libs/jquery/4.1.0/jquery.min.js",
      "description": "JavaScript library for DOM operations",
      "version": "4.1.0"
    }
  ],
  "total_results": 1
}
```

| Field | Description |
|-------|-------------|
| `query` | The text you searched |
| `total` | How many libraries match |
| `results` | The libraries, up to **Limit** |
| `total_results` | The number of libraries in `results` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check the License of a Library

```json
{
  "search": "react",
  "fields": "version,license,homepage",
  "limit": 1
}
```

The first result has `license` with the value `MIT`, and `homepage` with the address of the website.

---

### Example: Create the Script Tag

1. In **Cdnjs**, type `jquery` in **Search** and `1` in **Limit**.
2. Add a **Function** node after it:

```javascript
return `<script src="${input.results[0].latest}"></script>`;
```

Result: `<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/4.1.0/jquery.min.js"></script>`

---

### Example: Use a Name from the Previous Step

The previous step returns this object:

```json
{ "lib": "vue" }
```

1. In **Cdnjs**, click **Expression** next to **Search**.
2. Under `outputs`, open the previous step, then `success`, and choose `lib`.
3. Type `1` in **Limit**.

The first result is `vue`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find the latest version of a library
```

Start the workflow, then click the **Manual Trigger**. The libraries appear in the **Log** node, in `results`.

### Common Patterns

- **New version alert:** a trigger every day → Cdnjs → If-Else (`version` is different from the one you use) → send a message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The library I want is not the first one

**Cause:** Several names contain the same text.

**Solution:** Type the full name in **Search**, or find it in `results` with its `name`.

#### A detail is missing

**Cause:** It is not in **Fields**, or the library did not give it.

**Solution:** Add it to **Fields**, with commas between the names.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `search: String is required` | **Search** is empty | Type the name of a library |
| `search: Invalid string` | The value chosen with **Expression** is not a text | Choose a field that contains a text |
| `Cdnjs search failed: Cdnjs API error: 503` | The service is not available. The number can be different | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Download the file of a library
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
