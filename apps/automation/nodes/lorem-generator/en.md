---
node_id: "lorem-generator"
title: "Lorem Ipsum Generator"
description: "Create placeholder text: words, sentences, paragraphs or a list."
category: "Data Transformation (ETL)"
subcategory: "Data Shaping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - lorem
  - ipsum
  - placeholder
  - text
  - sample
related_nodes:
  - lorem-picsum
  - html-to-text
  - generate-uuid
  - function
---

<!-- SECTION: header -->
# Lorem Ipsum Generator

> **Category:** Data Transformation (ETL) | **Subcategory:** Data Shaping | **Type:** Action Node

Create text without meaning, to fill a page or a message before the real text is ready. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Lorem ipsum looks like Latin, but it means nothing. Designers use it to see how a page looks with text in it. The node takes random words from the usual lorem ipsum vocabulary, so the text changes on every run.

### Key Features

- **Four kinds of text:** Words, sentences, paragraphs and lists
- **Known opening:** The text can start with `Lorem ipsum dolor sit amet`
- **HTML or plain text:** Paragraphs can be ready for a web page

### Use Cases

- Test an email before the real text is written
- Fill a page to check its layout
- Create sample data for a database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Lorem Ipsum Generator** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Lorem Ipsum Generator** node and choose `sentences` in **Operation**.
3. Type `2` in **Count** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. In the **Log** node, `text` has two sentences and starts with `Lorem ipsum dolor sit amet`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `paragraphs` | What to create |
| Count | `count` | `number` | ✅ Yes | `3` | How many words, sentences, paragraphs or items. A whole number from 1 to 1000 |
| Start With Lorem | `startWithLorem` | `boolean` | ❌ No | On | Start the text with `Lorem ipsum dolor sit amet`. Not used for `list` |
| Format | `format` | `string` | ❌ No | `plain` | `plain`, `html` or `markdown`. Used for `paragraphs` and `generate` |
| Type | `type` | `string` | ❌ No | `paragraphs` | `words`, `sentences` or `paragraphs`. Used only for `generate` |

### Operations

| Operation | You get |
|-----------|---------|
| `words` | Words separated by spaces |
| `sentences` | Sentences of about 5 to 14 words |
| `paragraphs` | Paragraphs of 3 to 7 sentences |
| `list` | A list of short lines of 3 to 7 words |
| `generate` | The text chosen in **Type**. The form of the text and its format are two separate choices, useful with **Expression** |

### Formats

| Format | Between paragraphs |
|--------|--------------------|
| `plain` | An empty line |
| `html` | Each paragraph is inside `<p>` and `</p>` |
| `markdown` | An empty line, which is how Markdown separates paragraphs |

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
| `success` | `object` | The text, or the list |
| `error` | `Error` | **Count** is not a number that the node accepts |

### Output Structure

For `words`, `sentences`, `paragraphs` and `generate`:

```json
{
  "success": true,
  "text": "Lorem ipsum dolor sit amet, quis culpa enim aliqua minim. Magna sint velit nulla in.",
  "type": "sentences",
  "count": 2,
  "wordCount": 15,
  "charCount": 84
}
```

For `list`:

```json
{
  "success": true,
  "items": ["Magna sint velit", "Aliqua enim quis culpa"],
  "count": 2
}
```

| Field | Description |
|-------|-------------|
| `text` | The text |
| `items` | For `list`: the lines |
| `type` | What was created: `words`, `sentences` or `paragraphs` |
| `count` | The number asked in **Count** |
| `wordCount` | The number of words in the text, opening included |
| `charCount` | The number of characters, tags included |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Eight Words

```json
{
  "operation": "words",
  "count": 8,
  "startWithLorem": true
}
```

`text` has eight words, and the first five are always the same: `Lorem ipsum dolor sit amet`.

---

### Example: Two Paragraphs for a Web Page

```json
{
  "operation": "paragraphs",
  "count": 2,
  "format": "html"
}
```

`text` looks like this:

```html
<p>Lorem ipsum dolor sit amet, quis culpa enim aliqua. …</p>
<p>Magna sint velit nulla in. …</p>
```

---

### Example: Sample Titles

```json
{
  "operation": "list",
  "count": 3
}
```

`items` has three short lines. To turn them into records, add a **Function** node after:

```javascript
return input.items.map((title, index) => ({ id: index + 1, title }));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create two sentences of placeholder text
```

Start the workflow, then click the **Manual Trigger**. The text appears in the **Log** node, in `text`.

### Common Patterns

- **Test an email:** Lorem Ipsum Generator (`paragraphs`, `html`) → send the email
- **Sample records:** Lorem Ipsum Generator (`list`) → Function → save in a database

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The text is different on every run

**Cause:** The words are random.

**Solution:** To keep one text, copy it from the **Log** node and use it directly.

#### There are no `<p>` tags in the text

**Cause:** **Operation** is `words` or `sentences`, which are always plain text.

**Solution:** Choose `paragraphs`, or choose `generate` and select the unit in **Type**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `count: Number must be greater than or equal to 1` | **Count** is `0` or negative | Type a number from 1 to 1000 |
| `count: Number must be less than or equal to 1000` | **Count** is above `1000` | Type a number from 1 to 1000 |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lorem Picsum](/docs/lorem-picsum) - Get placeholder images
- [HTML to Text](/docs/html-to-text) - Remove the tags from HTML
- [Generate UUID](/docs/generate-uuid) - Create a random ID for sample data
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
