---
node_id: "html-sanitize"
title: "HTML Sanitize"
description: "Remove dangerous code from HTML and keep only the tags you allow."
category: "Data Transformation (ETL)"
subcategory: "Validation & Cleaning"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - html
  - sanitize
  - security
  - xss
  - clean
related_nodes:
  - html-to-text
  - http-request
  - trim
  - function
---

<!-- SECTION: header -->
# HTML Sanitize

> **Category:** Data Transformation (ETL) | **Subcategory:** Validation & Cleaning | **Type:** Action Node

Clean HTML that comes from outside, before you show it or save it. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

HTML written by someone else can contain code that runs in the browser of your visitors. The node keeps a short list of safe tags and attributes, and removes the rest.

| Before | After |
|--------|-------|
| `<p onclick="steal()">Hello <b>Jane</b></p><script>alert(1)</script>` | `<p>Hello <b>Jane</b></p>` |

The text inside a removed tag stays: `<div>One</div>` becomes `One`. Only the content of `<script>` and `<style>` is removed with the tag, because it is code.

### Key Features

- **Safe by default:** Text formatting, lists, titles and links are kept, and nothing else
- **Your own list:** Choose the tags and the attributes to keep
- **Safe links:** Addresses that run code, such as `javascript:`, are removed

### Use Cases

- Show the comments of your visitors on a page
- Clean the HTML of an email before saving it
- Keep only bold and italic in a description

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **HTML Sanitize** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **HTML Sanitize** node and type `<p onclick="steal()">Hello <b>Jane</b></p><script>alert(1)</script>` in **Data**.
3. Leave the other fields empty and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows `<p>Hello <b>Jane</b></p>`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The HTML to clean. Leave it empty to use the text from the previous step |
| Allowed Tags | `allowedTags` | `array` of texts | ❌ No | See below | The tags to keep, without `<` and `>` |
| Allowed Attributes | `allowedAttributes` | `object` | ❌ No | See below | For each tag, the attributes to keep |

### What Is Kept by Default

| Field left empty | Kept |
|------------------|------|
| Allowed Tags | `b`, `i`, `u`, `em`, `strong`, `p`, `br`, `a`, `ul`, `ol`, `li`, `h1` to `h6` |
| Allowed Attributes | `href` and `title` on `a`, and `src`, `alt` and `title` on `img` |

Images are removed by default. To keep them, add `img` to **Allowed Tags**.

When you fill in one of these fields, your list replaces the default list. Add every tag you want to keep, not only the new one.

### Fill In Allowed Tags

Click **Add Item** and type one tag in each line, such as `p`, then `span`.

### Fill In Allowed Attributes

1. Type the name of the tag, such as `span`, and click **Add entry**. A block with this name appears.
2. In this block, click **Add Item** and type one attribute, such as `class`.

### What Is Always Removed

- `<script>` and `<style>`, with their content
- attributes that run code, such as `onclick` and `onerror`
- comments
- addresses that do not start with `http`, `https`, `mailto` or `tel`. Addresses of your own site, such as `/contact`, are kept

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the HTML to clean when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The clean HTML |
| `error` | `Error` | There is no HTML to clean |

### Output Structure

The result is a text, not an object:

```json
"<p>Hello <b>Jane</b></p>"
```

A `<` that is not part of a tag is written `&lt;`. The browser shows it as `<`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Clean a Link

```json
{
  "data": "<a href=\"https://example.com\" target=\"_blank\" title=\"Site\">Site</a>"
}
```

Result: `<a href="https://example.com" title="Site">Site</a>`

The attribute `target` is removed because it is not in the default list. For `<a href="javascript:alert(1)">Offer</a>`, the result is `<a>Offer</a>`.

---

### Example: Keep Only Bold Text

1. Type `<p>One <b>two</b> <i>three</i></p>` in **Data**.
2. In **Allowed Tags**, click **Add Item** and type `b`.

Result: `One <b>two</b> three`

---

### Example: Keep the Class of a Tag

1. Type `<p>One <span class="note" id="z">two</span></p>` in **Data**.
2. In **Allowed Tags**, add `p` and `span`.
3. In **Allowed Attributes**, type `span`, click **Add entry**, then **Add Item**, and type `class`.

Result: `<p>One <span class="note">two</span></p>`

---

### Example: Clean One Field from the Previous Step

The previous step returns this object:

```json
{ "bio": "<p>Hi</p><script>x</script>" }
```

1. In **HTML Sanitize**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `bio`.

Result: `<p>Hi</p>`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Clean HTML before showing it
```

Start the workflow, then click the **Manual Trigger**. The clean HTML appears in the **Log** node.

### Common Patterns

- **Comments on a page:** receive the comment → HTML Sanitize → save it in a database
- **Clean articles:** Markdown to HTML → HTML Sanitize → publish

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A tag I need disappears

**Cause:** It is not in the list of tags.

**Solution:** Add it to **Allowed Tags**, with the other tags you want to keep.

#### The links have no address

**Cause:** **Allowed Attributes** is filled in, but without `href` for `a`.

**Solution:** Add an entry `a` with `href`, or leave the field empty.

#### The result is `[object Object]`

**Cause:** **Data** is empty and the previous step returns an object, not a text.

**Solution:** Click **Expression** next to **Data** and choose the field with the HTML.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for HTML sanitization` | **Data** is empty and the previous step returned nothing | Type HTML in **Data**, or check the previous step |
| `data: Invalid string` | The value chosen with **Expression** is not a text | Choose a field that contains a text |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTML to Text](/docs/html-to-text) - Remove every tag and keep only the text
- [HTTP Request](/docs/http-request) - Get the HTML of a page
- [Trim](/docs/trim) - Remove the spaces around a text
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
