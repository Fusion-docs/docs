---
node_id: "jina-reader"
title: "Jina AI Reader"
description: "Read any web page and get its main content as clean Markdown, text, HTML or a screenshot, ready for LLMs."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - reader
  - web-scraping
  - markdown
  - rag
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-embeddings
---

<!-- SECTION: overview -->
# Jina AI Reader

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Give a **URL** and get the **main content of the page** as clean **Markdown** (or text, HTML, a screenshot). Jina Reader removes menus and ads, can run JavaScript, and works on PDFs too. The result is ready to send to an LLM or to store for RAG.

### Use Cases

- **RAG:** Turn web pages into Markdown before chunking and embedding them.
- **Summaries:** Read an article and send it to an LLM node.
- **Monitoring:** Check a page every day for changes.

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
| `url` | `string` | Yes | Page to read, e.g. `https://example.com`. |
| `useEU` | `boolean` | No | Use Jina's EU servers. Default `false`. |
| `returnFormat` | `enum` | No | `markdown`, `html`, `text`, `screenshot` or `pageshot`. |
| `engine` | `enum` | No | `browser` (runs JavaScript), `direct` (faster) or `cf-browser-rendering`. |
| `targetSelector` | `string` | No | Read only the part matching this CSS selector, e.g. `article`. |
| `removeSelector` | `string` | No | Remove parts matching this CSS selector, e.g. `nav, footer`. |
| `waitForSelector` | `string` | No | Wait until this CSS selector appears. |
| `timeout` | `number` | No | Seconds to wait for the page. |
| `withLinksSummary` / `withImagesSummary` | `boolean` \| `all` | No | Add the list of links / images at the end. |
| `withGeneratedAlt` | `boolean` | No | Write alt text for images that have none. |
| `retainImages` | `none` | No | `none` removes all images. |
| `noCache` | `boolean` | No | Load the page again instead of using the cache. |
| `withIframe` / `withShadowDom` | `boolean` | No | Also read iframes / shadow DOM. |
| `tokenBudget` | `number` | No | Fail if the result is longer than this many tokens. |
| `locale` | `string` | No | Browser language, e.g. `fr-FR`. |
| `setCookie` | `string` | No | Cookie to send, e.g. `session=abc`. |
| `proxyUrl` / `proxy` | `string` | No | Your own proxy URL / country of the Jina proxy (e.g. `us`). |
| `dnt` | `boolean` | No | Ask Jina not to cache or track the request. |
| `robotsTxt` | `string` | No | User agent to check `robots.txt` with. |
| `viewport` | `object` | No | Browser size, `{ "width": 1280, "height": 800 }`. |
| `injectPageScript` | `string` | No | JavaScript to run on the page before reading. |
| `noGfm`, `base`, `md*` options | — | No | Markdown style: headings, bullets, emphasis, links (`mdLinkStyle: discarded` removes links). |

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
| `success` | `object` | The Jina answer: `data` has `title`, `description`, `url`, `content` (the page in the chosen format) and `usage.tokens`. |
| `error` | `Error` | `Jina Reader API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Reading `https://example.com`:

```json
{
  "code": 200,
  "status": 20000,
  "data": {
    "title": "Example Domain",
    "description": "",
    "url": "https://example.com/",
    "content": "This domain is for use in illustrative examples in documents. You may use this domain in literature without prior coordination or asking for permission.\n\n[More information...](https://www.iana.org/domains/example)",
    "usage": {
      "tokens": 42
    }
  },
  "meta": {
    "usage": {
      "tokens": 42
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
title: Read a web page
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Reader Node:** Reads the page.
3. **Log Node:** Displays the result.

### Example Configurations

#### Article as Markdown

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "url": "https://example.com/blog/post",
  "returnFormat": "markdown",
  "targetSelector": "article",
  "retainImages": "none"
}
```

#### JavaScript page, wait for content

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "url": "{{ input.url }}",
  "engine": "browser",
  "waitForSelector": ".content",
  "timeout": 20
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Only read pages you are allowed to process, and respect the sites' terms.
- `setCookie` and `proxyUrl` can contain credentials: store them in **Secrets** too.
- `injectPageScript` runs code on the page: only use scripts you trust.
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

#### `API error` with code `422` or `451`
- **Cause:** The page cannot be read (blocked by the site, `robots.txt`, or not allowed).
- **Solution:** Try `engine: browser`, another URL, or check the site's terms.

#### `content` is empty or only a cookie banner
- **Cause:** The page loads its content with JavaScript, or a consent screen hides it.
- **Solution:** Use `engine: browser` with `waitForSelector`, or `targetSelector` on the main block.

#### The result is too long for the LLM
- **Cause:** Long page.
- **Solution:** Use `targetSelector` / `removeSelector`, or split the text with **Jina AI Segmenter**.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
