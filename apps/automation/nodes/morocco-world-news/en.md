---
node_id: "morocco-world-news"
title: "Morocco World News"
description: "Get the latest articles of Morocco World News from its RSS feed."
category: "Media / News"
subcategory: "RSS"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - news
  - rss
  - morocco
  - media
related_nodes:
  - news-api
---

<!-- SECTION: header -->
# Morocco World News

> **Category:** Media / News | **Type:** Action Node

Get the latest articles of [Morocco World News](https://www.moroccoworldnews.com/), an English-language news site about Morocco.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Morocco World News** node reads the site's RSS feed and returns the feed details and its latest articles. No API key is needed.

### Key Features

- **No setup:** no key, no URL to enter
- **Clean fields:** title, link, description, date, author, categories
- **Limit:** choose how many articles to keep

### Use Cases

- Send a daily news digest by email
- Post new articles in a Slack or Teams channel
- Feed an AI summary of Moroccan news

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `maxItems` | `number` | ❌ No | `10` | Maximum number of articles to return |

The feed address is built into the node.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Feed details and the list of articles |
| `error` | `object` | `Morocco World News feed parsing failed: <message>` |

### Output Example

```json
{
  "title": "Morocco World News",
  "link": "https://www.moroccoworldnews.com",
  "description": "Morocco's leading English-language news source",
  "language": "en-US",
  "lastBuildDate": "Thu, 24 Dec 2026 18:02:11 +0000",
  "items": [
    {
      "title": "Marrakech Hosts International Film Festival",
      "link": "https://www.moroccoworldnews.com/2026/12/…",
      "description": "The festival opened on…",
      "pubDate": "Thu, 24 Dec 2026 17:40:00 +0000",
      "guid": "https://www.moroccoworldnews.com/?p=123456",
      "category": ["Culture", "Marrakech"]
    }
  ]
}
```

A field missing from an article in the feed is missing from the output too.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: 5 Latest Articles

```json
{
  "maxItems": 5
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Latest Morocco World News articles
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Morocco World News** reads the feed and keeps the 5 latest articles.
3. **Log** shows the feed and its articles.

No setup is needed: run the workflow.

### Common Patterns

- **Cron Trigger → Morocco World News → Email**: morning digest
- **Morocco World News → LLM**: summarize the headlines

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to fetch RSS feed: 403 Forbidden`

**Cause:** The site refused the request. It protects its pages against automated access.

**Solution:** Retry later. If it keeps failing from your server, read the feed with another RSS source.

#### `items` is empty

**Cause:** The site returned a page that is not an RSS feed.

**Solution:** Open `https://www.moroccoworldnews.com/feed/` in a browser to check the feed.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [News API](/docs/news-api) - Search news from thousands of sources

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
