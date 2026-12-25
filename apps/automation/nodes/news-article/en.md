---
node_id: "news-article"
title: "News Article Parser"
description: "Extracts an article’s headline and body from a public URL."
category: "Web Search & Information"
subcategory: "Content & Feeds"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
---

<!-- SECTION: header -->
# News Article Parser

> **Category:** Web Search & Information | **Subcategory:** Content & Feeds | **Type:** Action Node

Extracts an article’s headline and body from a public URL.
<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Example |
| --- | --- |
| URL | [NASA’s Perseverance Has Landed article](https://science.nasa.gov/blogs/perseverance-mars-rover/2021/02/18/blog-nasas-perseverance-has-landed/) |
| Include Markdown | On |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the example with the settings shown above. |
| Success | Returns the headline and extracted article text. |
| Error | Receives failures such as an unavailable service. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: News Article Parser
```

Once starts the parser. Log shows the title “Blog: NASA’s Perseverance Has Landed - NASA Science” and the article text in Markdown. No API key is needed for this public article.
<!-- /SECTION: workflow-example -->
