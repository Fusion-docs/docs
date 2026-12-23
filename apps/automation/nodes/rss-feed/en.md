---
node_id: "rss-feed"
title: "RSS Feed Parser"
description: "Download an RSS feed from a URL and return its articles as JSON."
category: "Web Search & Information"
subcategory: "Content & Feeds"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - rss
  - feed
  - news
  - content
  - parser
related_nodes:
  - news-api
  - loop
  - function
---

<!-- SECTION: header -->
# RSS Feed Parser

> **Category:** Web Search & Information | **Subcategory:** Content & Feeds | **Type:** Action Node

Download an RSS feed and return its details and latest items as JSON.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node fetches a feed URL, reads the RSS content and returns the items in feed order. No API key is required for public feeds.

### Use Cases

- Send new articles to a chat or by email
- Collect headlines from several sites
- Give recent news to an AI node to summarise

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `url` | `string` | No | — | Link of the RSS feed. Leave empty to use the incoming data |
| `maxItems` | `number` | No | `10` | Maximum number of items to return. `0` uses the default of `10` |

When `url` is empty, the incoming data can be the URL as a string, or an object with a `url` field. If there is no URL in either place, the node fails.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` or `object` | Feed URL, used when `url` is empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The feed and its items |
| `error` | `Error` | Missing URL, or the feed could not be downloaded |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `title`, `link`, `description` | `string` | Feed details |
| `language` | `string` | Feed language |
| `pubDate`, `lastBuildDate` | `string` | Feed dates |
| `items` | `array` | Articles, each with `title`, `link`, `description`, `pubDate` and `guid` |

Fields that the feed does not provide can be missing.

```json
{
  "title": "Example News",
  "link": "https://example.com/news",
  "description": "Latest technology news",
  "language": "en-gb",
  "lastBuildDate": "Wed, 23 Dec 2026 11:43:45 GMT",
  "pubDate": "Wed, 23 Dec 2026 09:57:01 GMT",
  "items": [
    {
      "title": "Article title",
      "link": "https://example.com/news/article-1",
      "description": "Short summary of the article.",
      "pubDate": "Wed, 23 Dec 2026 09:57:01 GMT",
      "guid": "https://example.com/news/article-1"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Get the Five Latest Articles

```json
{
  "url": "https://feeds.bbci.co.uk/news/technology/rss.xml",
  "maxItems": 5
}
```

### Return Only the Titles

Add a **Function** node after this one:

```javascript
return input.items.map(item => item.title);
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read the latest articles with RSS Feed Parser
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `RSS feed URL is required. Please provide it in the node parameters or as input data.`

No URL was set, and the incoming data contains none. Fill in `url` or pass it from the previous node.

#### `RSS feed parsing failed: Failed to fetch RSS feed: 404 Not Found`

The feed does not exist at this address. Open the URL in a browser to check it.

#### `items` is empty

The page is not an RSS feed, or it uses the **Atom** format, which this node does not read. It returns an empty list instead of an error. Use the site's RSS link.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [News API](/docs/news-api) - Search news by keyword
- [Loop](/docs/loop) - Process articles one by one
- [Function](/docs/function) - Filter or reshape the items

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
