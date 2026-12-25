---
node_id: "duck-duck-go-search"
title: "DuckDuckGo Search"
description: "Get instant answers from DuckDuckGo: short summaries, definitions, answers and related topics for a query, with no API key."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - duckduckgo
  - search
  - instant-answers
  - free
related_nodes:
  - jina-search
  - image-search
  - http-request
---

<!-- SECTION: overview -->
# DuckDuckGo Search

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Ask **DuckDuckGo's Instant Answer API** about a topic. It returns a **short summary** (often from Wikipedia), a direct **answer** for some queries (calculations, conversions…), a **definition**, and **related topics** with links. No account or key is needed.

> This API is **not a full web search**: it does not return the list of web results you see on duckduckgo.com. Many queries return empty fields. For real web results, use **Jina AI Search**.

### Use Cases

- **Chatbots:** Add a short, sourced description of a known topic (a country, a company, a person).
- **Enrichment:** Get a summary and a Wikipedia link for a list of names.
- **!bangs:** Get the redirect URL of a DuckDuckGo !bang (e.g. `!w fusion`).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | Yes | — | Text to look up, e.g. `Morocco` or `!w automation`. |
| `format` | `enum` | No | `json` | `json` (recommended) or `xml`. `html` returns the raw page text. |
| `noHtml` | `boolean` | No | `true` | Remove HTML tags from the texts. |
| `noRedirect` | `boolean` | No | `false` | For !bang queries, return the redirect URL in `Redirect` instead of following it. |
| `skipDisambig` | `boolean` | No | `false` | Skip disambiguation pages (several meanings). |

If `query` is empty and the input is plain text, that text is used.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | With `json`: the DuckDuckGo answer (see below). With `xml` / `html`: `{ "xml": "..." }` / `{ "html": "..." }`. |
| `error` | `Error` | `DuckDuckGo search failed: <reason>`, e.g. `Search query is required` or an HTTP error. |

Main fields:

| Field | Description |
|-------|-------------|
| `Heading` | Title of the topic. |
| `AbstractText` / `AbstractSource` / `AbstractURL` | Summary, its source and link. |
| `Answer` / `AnswerType` | Direct answer, for queries like calculations. |
| `Definition` / `DefinitionURL` | Definition, when available. |
| `RelatedTopics` | Related topics (`Text`, `FirstURL`), sometimes grouped by `Name`. |
| `Redirect` | Redirect URL for !bang queries. |
| `Type` | `A` article, `D` disambiguation, `C` category, `N` name, `E` exclusive, or empty. |

### Output Example

Query `Morocco` (shortened; real answer):

```json
{
  "Abstract": "",
  "AbstractSource": "Wikipedia",
  "AbstractText": "",
  "AbstractURL": "https://en.wikipedia.org/wiki/Morocco_(disambiguation)",
  "Answer": "",
  "AnswerType": "",
  "Definition": "",
  "Entity": "",
  "Heading": "Morocco",
  "Image": "",
  "Infobox": "",
  "Redirect": "",
  "RelatedTopics": [
    {
      "FirstURL": "https://duckduckgo.com/Morocco",
      "Icon": {
        "Height": "",
        "URL": "/i/6b662500.png",
        "Width": ""
      },
      "Result": "<a href=\"https://duckduckgo.com/Morocco\">Morocco</a> A country in the Maghreb region of North Africa.",
      "Text": "Morocco A country in the Maghreb region of North Africa."
    },
    {
      "Name": "Places",
      "Topics": [
        {
          "FirstURL": "https://duckduckgo.com/Morocco%2C_Indiana",
          "Text": "Morocco, Indiana A town in Beaver Township, Newton County, in the U.S. state of Indiana."
        }
      ]
    }
  ],
  "Results": [],
  "Type": "D"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up a topic
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **DuckDuckGo Search Node:** Looks up the topic.
3. **Log Node:** Displays the result.

### Example Configurations

#### Summary of a topic

```json
{
  "query": "Morocco",
  "skipDisambig": true
}
```

#### Get a !bang redirect URL

```json
{
  "query": "!w workflow automation",
  "noRedirect": true
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends only the query; no key is needed.
- Respect DuckDuckGo's terms: the Instant Answer API is meant for light use with attribution of the sources (e.g. Wikipedia).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `AbstractText` and `Answer` are empty
- **Cause:** DuckDuckGo has no instant answer for this query; it is not a full search engine API.
- **Solution:** Use simpler topic names (`Paris`, `Python programming language`), set `skipDisambig: true`, or use **Jina AI Search** for web results.

#### `Type` is `D` with many `RelatedTopics`
- **Cause:** The word has several meanings.
- **Solution:** Make the query more precise, or set `skipDisambig: true`.

#### The search is for `[object Object]`
- **Cause:** `query` is empty and the input is an object.
- **Solution:** Set `query`, e.g. `{{ input.topic }}`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
