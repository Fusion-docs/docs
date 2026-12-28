---
node_id: "news-article"
title: "News Article Parser"
description: "Extracts an article’s headline and body from a public URL."
category: "Web Search & Information"
subcategory: "Content & Feeds"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
---

<!-- SECTION: header -->
# News Article Parser

> **Category:** Web Search & Information | **Subcategory:** Content & Feeds | **Type:** Action Node

Extracts an article’s headline and body from a public URL.
<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Read a public article before sending its content to a summary, search, or notification step. Choose the output format needed by the next node.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | What it does |
| --- | --- |
| URL | Public address of the article to parse. Fill the field directly or supply it from an earlier node. |
| Include HTML | Includes the extracted article body as HTML. |
| Include Markdown | Includes a Markdown version of the extracted article body. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the example with the settings shown above. |
| Success | Returns the headline and article body, plus metadata such as the source URL, author, or excerpt when available. |
| Error | Receives failures such as an unavailable service. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: News Article Parser
```

Once starts the parser. For **URL**, use [NASA’s Perseverance Has Landed article](https://science.nasa.gov/blogs/perseverance-mars-rover/2021/02/18/blog-nasas-perseverance-has-landed/). Turn **Include HTML** on and leave **Include Markdown** off. Run the unpublished draft and check that Log shows the article headline and HTML body, then stop the draft. No API key is needed.
<!-- /SECTION: workflow-example -->
