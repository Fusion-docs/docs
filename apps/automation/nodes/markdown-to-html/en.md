---
node_id: "markdown-to-html"
title: "Markdown to HTML Converter"
description: "The Markdown to HTML Converter action transforms Markdown text into HTML for use in documents, web content, notifications or downstream workflow actions."
category: "Data Transformation (ETL)"
subcategory: "Text & Document Transform"
language: "en"
---

# Markdown to HTML Converter

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Markdown to HTML Converter action transforms Markdown text into HTML for use in documents, web content, notifications or downstream workflow actions. It supports GitHub Flavored Markdown (GFM), HTML sanitization and configurable line breaks.

| Property | Value |
|---|---|
| Package | markdown |
| Node ID | markdown-to-html |
| Type | Action node |

### Configuration

The fields and displayed defaults below correspond to the node configuration interface.

| Parameter | Type | Required / default | Description |
|---|---|---|---|
| label | String | Yes | Display name. |
| description | String | Yes | Description of the conversion. |
| markdown | String | Yes | Markdown content to convert; enter text or choose an expression. |
| sanitize | Boolean | On | Enable HTML sanitization for generated output. |
| gfm | Boolean | On | Enable GitHub Flavored Markdown, including tables. |
| breaks | Boolean | Off | Convert ordinary line breaks to HTML line breaks when enabled. |

### Inputs and outputs

| Port | Description |
|---|---|
| Input | Receives the upstream workflow event. Markdown content is supplied through the configuration. |
| Success | Returns the conversion result; see the example on page 2. |
| Error | Receives failures from the action. |

The basic example requires no external API key. Keep sanitization enabled for untrusted Markdown; apply appropriate output security controls where HTML is rendered.

## 2. Basic workflow example

```fusion-workflow
src: example.workflow.json
```

Manual Trigger → Markdown to HTML Converter

Connect the trigger’s Success port to the converter’s Input port. Paste the text below in Markdown, enable Sanitize and GitHub Flavored Markdown, and leave Line Breaks disabled. Run the workflow and inspect the converter’s Success output.

### Markdown input

```text
# Fusion Automation

This is a **test document** with *italic text*.

## Features

- Node testing
- Documentation
- Workflow validation

| Node | Status |
| --- | --- |
| JWT | Done |
| Markdown | In progress |

[Visit Fusion AI](https://cloud.fusion-ai.com)
```

### Observed result

The execution returned html (converted text), markdown (the original text above) and length (reported value: 448). The HTML field is shown below with JSON escapes decoded and some line breaks condensed for readability.

```text
<h1>Fusion Automation</h1>
<p>This is a <strong>test document</strong> with <em>italic text</em>.</p>
<h2>Features</h2>
<ul>
<li>Node testing</li>
<li>Documentation</li>
<li>Workflow validation</li>
</ul>
<table>
<thead><tr><th>Node</th><th>Status</th></tr></thead>
<tbody><tr><td>JWT</td><td>Done</td></tr>
<tr><td>Markdown</td><td>In progress</td></tr>
</tbody></table>
<p><a href="https://cloud.fusion-ai.com">Visit Fusion AI</a></p>
```

The example demonstrates headings, emphasis, lists, a GFM table and a hyperlink. Other option combinations were not exercised.
