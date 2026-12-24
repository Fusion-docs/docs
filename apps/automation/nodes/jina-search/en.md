---
node_id: "jina-search"
title: "Jina AI Search"
description: "Search the web with Jina AI and get the top results with their full page content in LLM-friendly Markdown."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - web-search
  - search
  - rag
  - ai
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-embeddings
---

<!-- SECTION: overview -->
# Jina AI Search

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search the **web** with Jina AI. For each top result, the node returns the title, URL, description and the **content of the page** in clean Markdown, ready for an LLM. Use it to ground an AI answer in up-to-date information.

### Use Cases

- **Grounded answers:** Search, then send the results to an LLM node to answer with sources.
- **Monitoring:** Look for news about a company or a topic.
- **Site search:** Search only one site with `site`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Jina AI API key, sent as `Authorization: Bearer <key>`. |

Get a key at **jina.ai** (a free key comes with free tokens). The same key works for every Jina AI node; usage is counted in tokens from one shared balance.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | `string` | Yes | Words to search for. |
| `num` | `number` | No | Number of results. |
| `page` | `number` | No | Page of results. |
| `site` | `string` | No | Search only this site, e.g. `example.com`. |
| `gl` / `hl` / `location` | `string` | No | Country code (e.g. `ma`), language code (e.g. `fr`), place to search from (e.g. `Casablanca`). |
| `useEU` | `boolean` | No | Use Jina's EU servers. Default `false`. |
| `returnFormat` | `enum` | No | Format of each page: `markdown`, `html`, `text`, `screenshot` or `pageshot`. |
| `respondWith` | `string` | No | e.g. `no-content` to get only titles, URLs and descriptions (faster, fewer tokens). |
| `engine` | `enum` | No | `browser` (runs JavaScript) or `direct` (faster). |
| `timeout` | `number` | No | Seconds to wait for the pages. |
| `withLinksSummary` / `withImagesSummary` | `boolean` \| `all` | No | Add the list of links / images of each page. |
| `retainImages` | `none` | No | `none` removes all images. |
| `withGeneratedAlt` | `boolean` | No | Write alt text for images that have none. |
| `withFavicon` / `withFavicons` | `boolean` | No | Add each site's icon. |
| `noCache` | `boolean` | No | Load the pages again instead of using the cache. |
| `locale` | `string` | No | Browser language, e.g. `fr-FR`. |
| `setCookie` / `proxyUrl` | `string` | No | Cookie to send / your own proxy. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.text }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Jina answer: `data` is the list of results, each with `title`, `url`, `description`, `content` and `usage.tokens`; `meta.usage.tokens` gives the total. |
| `error` | `Error` | `Jina Search API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Search with `num: 1` (shortened):

```json
{
  "code": 200,
  "status": 20000,
  "data": [
    {
      "title": "Jina AI - Search Foundation",
      "url": "https://jina.ai/",
      "description": "Embeddings, rerankers and readers for search and RAG.",
      "content": "# Jina AI\n\nYour search foundation, supercharged...",
      "usage": {
        "tokens": 1500
      }
    }
  ],
  "meta": {
    "usage": {
      "tokens": 10000
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search the web
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Search Node:** Searches and reads the results.
3. **Log Node:** Displays the result.

### Example Configurations

#### Top 5 results

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "query": "Fusion automation platform",
  "num": 5,
  "retainImages": "none"
}
```

#### Titles and URLs only, in French

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "query": "{{ input.topic }}",
  "respondWith": "no-content",
  "gl": "ma",
  "hl": "fr"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Search results come from public web pages: check important facts.
- `setCookie` and `proxyUrl` can contain credentials: store them in **Secrets** too.
<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `... API error: {"code":401, ...}`
- **Cause:** Missing, wrong or revoked API key.
- **Solution:** Copy the key again from jina.ai.

#### `... API error: {"code":402, ...}` / insufficient balance
- **Cause:** The token balance of the key is used up.
- **Solution:** Top up the key on jina.ai, or use another key.

#### `... API error: {"code":429, ...}`
- **Cause:** Rate limit of the key reached.
- **Solution:** Slow down the workflow, e.g. with a Delay node in loops.

#### The node is slow
- **Cause:** Jina reads every result page.
- **Solution:** Use `respondWith: no-content`, a smaller `num`, or `engine: direct`.

#### `content` is missing for some results
- **Cause:** The page could not be read in time.
- **Solution:** Raise `timeout`, or read that URL with **Jina AI Reader**.

#### Many tokens used
- **Cause:** Each search costs a fixed amount of tokens plus the page contents.
- **Solution:** Use `respondWith: no-content` when you only need links.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
