---
node_id: "html-to-text"
title: "HTML to Text"
description: "Remove the HTML tags from a text and keep only what people read."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - html
  - text
  - strip-tags
  - email
  - clean
related_nodes:
  - regex-replace
  - trim
  - split
  - function
---

<!-- SECTION: header -->
# HTML to Text

> **Category:** Data Transformation (ETL) | **Subcategory:** Text & Document Transform | **Type:** Action Node

Remove the HTML tags from a text and keep only what people read. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

HTML is the code used by web pages and many emails. This node takes a text such as `<p>Welcome to <b>Fusion</b></p>` and returns `Welcome to Fusion`.

### Key Features

- **Removes tags:** `<p>`, `<b>`, `<a>` and all other tags
- **Removes page code:** Styles, scripts and comments
- **Keeps line breaks:** On request, each paragraph, title and list item stays on its own line
- **Reads HTML codes:** `&amp;` becomes `&`, and `&lt;` becomes `<`
- **Cleans spaces:** Extra spaces are reduced to one, and spaces at the start and end are removed

### Use Cases

- Turn an HTML email into a message for Slack or SMS
- Clean a product description before you save it
- Prepare the content of a web page for an AI model

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **HTML to Text** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **HTML to Text** node and type `<p>Welcome to <b>Fusion</b></p>` in **Data**.
3. Save and start the workflow, then click the **Manual Trigger**.
4. `Welcome to Fusion` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The HTML to convert. Leave it empty to use the text from the previous step |
| Preserve Line Breaks | `preserveLineBreaks` | `boolean` | ❌ No | Off | Turn it on to keep each paragraph, title, list item and `<br>` on its own line |

### Preserve Line Breaks

These results are for `<h1>News</h1><p>First line<br>Second line</p><ul><li>Red</li><li>Blue</li></ul>`.

Off, everything is on one line:

```text
News First line Second line Red Blue
```

On, each part has its own line, and list items start with `-`:

```text
News
First line
Second line
- Red
- Blue
```

### What the Node Changes

| In the HTML | In the result |
|-------------|---------------|
| `<p>Hello</p>` | `Hello` |
| `<a href="https://example.com">our site</a>` | `our site` |
| `<style>…</style>`, `<script>…</script>` and `<!-- note -->` | Nothing |
| `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&#39;`, `&nbsp;` | `&`, `<`, `>`, `"`, `'` and a space |
| Number codes, such as `&#233;` or `&#xe9;` | The character, here `é` |

### Which HTML Is Converted

| Previous step returns | Data | What to do |
|-----------------------|------|------------|
| Anything except a list | Filled in | Nothing. The node converts **Data** |
| A text | Empty | Nothing. The node converts that text |
| An object | Empty | Choose the field that holds the HTML. See [Convert the Body of an Email](#example-convert-the-body-of-an-email) |
| A list | Filled in or empty | Place a **Loop** node before this one to convert each item |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the HTML to convert when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The text without HTML |
| `error` | `Error` | There is nothing to convert |

### Output Structure

The result is a text, not an object:

```json
"Welcome to Fusion"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Convert a Simple Text

```json
{
  "data": "<p>Tom &amp; Jerry</p>"
}
```

Result: `Tom & Jerry`

---

### Example: Convert the Body of an Email

The previous step returns this object:

```json
{
  "subject": "Hi",
  "body": "<p>Hello <i>Jane</i></p>"
}
```

1. In **HTML to Text**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `body`.

Result: `Hello Jane`

---

### Example: Keep the Lines of a Message

```json
{
  "data": "<p>Hello Jane,</p><p>Your order is ready.</p>",
  "preserveLineBreaks": true
}
```

Result:

```text
Hello Jane,
Your order is ready.
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Turn an HTML message into plain text
```

Start the workflow, then click the **Manual Trigger**. The text appears in the **Log** node.

### Common Patterns

- **Email to chat:** Email trigger → HTML to Text → Slack Action
- **Web page for an AI model:** HTTP Request → HTML to Text → AI model

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is `[object Object]`

**Cause:** **Data** is empty and the previous step returned an object.

**Solution:** Use **Expression** to choose the field that holds the HTML.

#### All the paragraphs are on one line

**Cause:** **Preserve Line Breaks** is off.

**Solution:** Turn it on. See [Preserve Line Breaks](#preserve-line-breaks).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for HTML to text conversion` | **Data** is empty and the previous step returned nothing | Type the HTML in **Data**, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Regex Replace](/docs/regex-replace) - Replace text that matches a pattern
- [Trim](/docs/trim) - Remove the spaces around a text
- [Split](/docs/split) - Split the text into a list
- [Function](/docs/function) - Change a text with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
