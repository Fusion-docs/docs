---
node_id: "yourls"
title: "YOURLS"
description: "Make short links with your own YOURLS site and count the clicks."
category: "Utilities & Misc"
subcategory: "General Utilities"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - yourls
  - short-link
  - url
  - links
  - statistics
related_nodes:
  - bitly
  - url-encode
  - http-request
---

<!-- SECTION: header -->
# YOURLS

> **Category:** Utilities & Misc | **Subcategory:** General Utilities | **Type:** Action Node

Make short links with your own YOURLS site, find the long link behind a short one, and count the clicks.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

YOURLS is a free program that you install on your own website to make short links. The **YOURLS** node connects a workflow to this site.

### Use Cases

- Shorten the links of a newsletter before you send it
- Give a link a name that is easy to remember
- Read the number of clicks every week

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiUrl` | `string` | ✅ Yes | — | Address of your YOURLS site, e.g. `https://links.example.com`. The full address of `yourls-api.php` is accepted too |
| `signatureToken` | `string` | ✅ Yes | — | Signature token of your YOURLS user |

> ⚠️ Keep the token private. Remove it before you export or share the workflow.

### How to Get the Token

1. Open the admin page of your YOURLS site: its address followed by `/admin/`.
2. Log in and open **Tools**.
3. Copy the **signature token** and paste it in `signatureToken`.

You need a YOURLS site. You can [install YOURLS](https://yourls.org/) on your own web hosting, or open a [free demo site](https://www.softaculous.com/demos/YOURLS) to try the node. The demo site is deleted after some time.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `shorten` | What to do. See the list below |
| `url` | `string` | For `shorten` | — | The long link |
| `keyword` | `string` | For `expand` and `getStats` | — | The end of the short link, e.g. `sale` for `https://links.example.com/sale`. With `shorten`, it is optional: the name you want |
| `title` | `string` | ❌ No | — | Title of the link. Only for `shorten` |

| Operation | What it does | Fields used |
|---|---|---|
| `shorten` | Make a short link | `url`, `keyword`, `title` |
| `expand` | Find the long link | `keyword` |
| `getStats` | Read the clicks of one link | `keyword` |
| `getDbStats` | Count all the links and all the clicks | — |

When `keyword` is empty, `shorten` lets YOURLS choose the end of the link.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from YOURLS |
| `error` | `Error` | YOURLS refused the request, or a setting is wrong |

With `shorten`, the short link is in `shorturl`. With `expand`, the long link is in `longurl`. With `getStats`, the number of clicks is in `link.clicks`.

> ⚠️ The answers of `shorten` and `getStats` also hold the IP address that made the link.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These are real results. Only the site address and the IP address were changed, and the token is left out.

### Example: Shorten a Link

```json
{
  "apiUrl": "https://links.example.com",
  "operation": "shorten",
  "url": "https://en.wikipedia.org/wiki/URL_shortening",
  "title": "URL shortening"
}
```

**Output:**

```json
{
  "status": "success",
  "code": "",
  "message": "https://en.wikipedia.org/wiki/URL_shortening added to database",
  "errorCode": "",
  "statusCode": "200",
  "url": {
    "keyword": "1",
    "url": "https://en.wikipedia.org/wiki/URL_shortening",
    "title": "URL shortening",
    "date": "2026-12-29 08:09:36",
    "ip": "203.0.113.10"
  },
  "title": "URL shortening",
  "shorturl": "https://links.example.com/1"
}
```

### Example: Find the Long Link

```json
{
  "apiUrl": "https://links.example.com",
  "operation": "expand",
  "keyword": "1"
}
```

**Output:**

```json
{
  "keyword": "1",
  "shorturl": "https://links.example.com/1",
  "longurl": "https://en.wikipedia.org/wiki/URL_shortening",
  "title": "URL shortening",
  "message": "success",
  "statusCode": "200"
}
```

### Example: Count the Clicks of a Link

```json
{
  "apiUrl": "https://links.example.com",
  "operation": "getStats",
  "keyword": "1"
}
```

**Output:**

```json
{
  "statusCode": "200",
  "message": "success",
  "link": {
    "shorturl": "https://links.example.com/1",
    "url": "https://en.wikipedia.org/wiki/URL_shortening",
    "title": "URL shortening",
    "timestamp": "2026-12-29 08:09:36",
    "ip": "203.0.113.10",
    "clicks": 0
  }
}
```

### Example: Count All the Links

```json
{
  "apiUrl": "https://links.example.com",
  "operation": "getDbStats"
}
```

**Output:**

```json
{
  "db-stats": {
    "total_links": 4,
    "total_clicks": 0
  },
  "statusCode": "200",
  "message": "success"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Shorten a link with YOURLS
```

1. Open the **YOURLS** node. Fill in `apiUrl` and `signatureToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the short link in `shorturl`. If you run it again, YOURLS says that the link already exists.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `YOURLS error (error:url): ... already exists in database`

**Cause:** This long link already has a short link. YOURLS makes only one short link per address by default.

**Solution:** Use the short link shown at the end of the message.

#### `YOURLS error (404): Error: short URL not found`

**Cause:** No short link has this `keyword`.

**Solution:** Write only the end of the short link, e.g. `sale`, and check it on the admin page.

#### YOURLS asks you to log in

**Cause:** `signatureToken` is wrong.

**Solution:** Copy the token again from **Tools**.

#### The site gives a web page and not an answer

**Cause:** Some free web hosts block programs and only accept browsers.

**Solution:** Use another web host.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Bitly](/docs/bitly) - Short links with the Bitly service
- [URL Encode](/docs/url-encode) - Prepare a text to use it in a link
- [HTTP Request](/docs/http-request) - Call any other API

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
