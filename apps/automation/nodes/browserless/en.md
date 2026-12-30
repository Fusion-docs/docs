---
node_id: "browserless"
title: "Browserless"
description: "Render pages, scrape selectors, take screenshots and PDFs, run Puppeteer code and get past bot detection with a Browserless headless browser."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - browserless
  - headless
  - chrome
  - scraping
  - screenshot
  - pdf
related_nodes:
  - playwright-browser
  - tavily
---

<!-- SECTION: overview -->
# Browserless

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Run a real headless Chrome through **Browserless** without managing browsers yourself: get the rendered HTML of JavaScript pages, scrape CSS selectors, take screenshots and PDFs, run your own Puppeteer code, get past bot detection, or audit a page with Lighthouse. Works with Browserless Cloud and with a self-hosted Browserless (Docker). Pick an **Operation**; only its fields are shown.

### Use Cases

- **Scraping JavaScript sites:** Read prices, titles or listings from pages that need a browser to render.
- **Reports:** Turn a dashboard or an HTML template into a PDF and send it by email.
- **Monitoring:** Take a daily screenshot of a page, or watch its Lighthouse scores.
- **Automation:** Log in, click and fill forms with Puppeteer code, then return the result.
- **Protected pages:** Get the HTML and cookies of a page behind bot detection.

### Operations

| Operation | Endpoint | Output |
|-----------|----------|--------|
| `content` | `/content` | Rendered HTML |
| `scrape` | `/scrape` | Text, HTML and attributes of each CSS selector |
| `screenshot` | `/screenshot` | Image (Base64) |
| `pdf` | `/pdf` | PDF (Base64) |
| `function` | `/function` | Whatever your code returns |
| `unblock` | `/unblock` | HTML and cookies past bot detection |
| `performance` | `/performance` | Lighthouse scores and report |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | No | `https://production-sfo.browserless.io` (US West, default), `https://production-lon.browserless.io` (London), `https://production-ams.browserless.io` (Amsterdam), or your self-hosted URL, e.g. `http://localhost:3000`. |
| `token` | `string` | Yes | API token from your Browserless account page, or the `TOKEN` of your Docker container. Sent as `?token=`. |
| `operation` | `enum` | Yes | `content` (default), `scrape`, `screenshot`, `pdf`, `function`, `unblock` or `performance`. |

The free Browserless Cloud plan has 1,000 units a month and 2 browsers at a time; one unit is up to 30 seconds of browser time.

### Page

| Parameter | Type | Operations | Description |
|-----------|------|------------|-------------|
| `url` | `string` | all but function | Page to open. Required unless `html` is given. |
| `html` | `string` | content, scrape, screenshot, pdf | HTML to render instead of a URL. |
| `waitUntil` | `enum` | all but function | `load`, `domcontentloaded`, `networkidle0` or `networkidle2` (waits for most requests; good for JavaScript sites). |
| `waitForSelector` | `string` | content, scrape, screenshot, pdf | Wait until this CSS selector appears. |
| `waitForTimeout` | `number` | content, scrape, screenshot, pdf | Extra wait after loading (ms). |
| `userAgent` | `string` | content, scrape, screenshot, pdf | User agent to send. |
| `rejectResourceTypes` | `string` | content, scrape, screenshot, pdf | Resource types not to load, comma-separated: `image, font, media`. |
| `viewportWidth` / `viewportHeight` | `number` | content, scrape, screenshot, pdf | Browser size (default 1280 × 800 when one is set). |
| `blockAds` | `boolean` | all but function | Block ads and trackers. |
| `bestAttempt` | `boolean` | content, scrape, screenshot, pdf | Go on when a wait step times out instead of failing. |
| `timeout` | `number` | all | Maximum time for the whole job (ms). |
| `extraJson` | `string` | all | Other Browserless body options, merged into the request (e.g. `cookies`, `authenticate`, `setExtraHTTPHeaders`). |

### Scrape

| Parameter | Type | Description |
|-----------|------|-------------|
| `elements` | `string` | CSS selectors, comma-separated, e.g. `h1, .price, a` (required). |

### Screenshot

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fullPage` | `boolean` | `false` | Capture the whole page. |
| `imageType` | `enum` | `png` | `png`, `jpeg` or `webp`. |
| `quality` | `number` | | 0–100, jpeg and webp only. |
| `selector` | `string` | | Capture only this element. |

### PDF

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | `enum` | `A4` | `A4`, `A3`, `A5`, `Letter`, `Legal` or `Tabloid`. |
| `landscape` | `boolean` | `false` | Landscape orientation. |
| `printBackground` | `boolean` | `false` | Include background colors and images. |

### Function

| Parameter | Type | Description |
|-----------|------|-------------|
| `code` | `string` | Puppeteer code (ES module) exporting a default function that receives `{ page, context }` and returns `{ data, type }` (required). |
| `contextJson` | `string` | Values passed to the code as `context`, e.g. `{"url": "https://example.com"}`. |

### Unblock

| Parameter | Type | Description |
|-----------|------|-------------|
| `unblockScreenshot` | `boolean` | Also return a Base64 screenshot of the page. |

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
| `success` | `object` | `{ success, operation, data }` (see below). |
| `error` | `Error` | Missing field, or the Browserless error, e.g. `Browserless error (408): Timed out waiting for selector`. |

| Operation | `data` |
|-----------|--------|
| `content` | `{ html, length }` |
| `scrape` | `{ results: [{ selector, count, texts, results }] }` |
| `screenshot` / `pdf` | `{ mimeType, fileName, size, base64 }` |
| `function` | `{ type, result }`, or `{ type, size, base64 }` for a binary result |
| `unblock` | `{ content, cookies, screenshot, ... }` |
| `performance` | `{ scores: { performance, accessibility, best-practices, seo, ... }, report }` |

#### Scrape (shortened)

```json
{
  "success": true,
  "operation": "scrape",
  "data": {
    "results": [
      {
        "selector": ".price",
        "count": 1,
        "texts": [
          "42 MAD"
        ],
        "results": [
          {
            "text": "42 MAD",
            "html": "42 MAD",
            "attributes": [
              {
                "name": "class",
                "value": "price"
              }
            ],
            "top": 46,
            "left": 8,
            "width": 1035,
            "height": 18
          }
        ]
      }
    ]
  }
}
```

#### Screenshot (shortened)

```json
{
  "success": true,
  "operation": "screenshot",
  "data": {
    "mimeType": "image/png",
    "fileName": "screenshot.png",
    "size": 105542,
    "base64": "iVBORw0KGgoAAAANSUhEUg..."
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
title: Scrape a page with Browserless
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Browserless Node:** Renders the page and returns the selector results.
3. **Log Node:** Displays the result.

### Example Configurations

#### Rendered HTML of a JavaScript page

```json
{
  "token": "{{ secrets.BROWSERLESS_TOKEN }}",
  "operation": "content",
  "url": "{{ input.url }}",
  "waitUntil": "networkidle2"
}
```

#### Scrape prices

```json
{
  "token": "{{ secrets.BROWSERLESS_TOKEN }}",
  "operation": "scrape",
  "url": "https://shop.example.com/product/42",
  "elements": "h1, .price",
  "bestAttempt": true
}
```

#### Full-page screenshot

```json
{
  "token": "{{ secrets.BROWSERLESS_TOKEN }}",
  "operation": "screenshot",
  "url": "{{ input.url }}",
  "fullPage": true,
  "imageType": "png"
}
```

#### HTML report to PDF

```json
{
  "token": "{{ secrets.BROWSERLESS_TOKEN }}",
  "operation": "pdf",
  "html": "{{ input.reportHtml }}",
  "format": "A4",
  "printBackground": true
}
```

#### Custom Puppeteer code

```json
{
  "token": "{{ secrets.BROWSERLESS_TOKEN }}",
  "operation": "function",
  "code": "export default async function ({ page, context }) { await page.goto(context.url); return { data: { title: await page.title() }, type: \"application/json\" }; }",
  "contextJson": "{\"url\": \"https://example.com\"}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token can spend your plan's units: keep it private and rotate it if shared.
- Code in the `function` operation runs in a real browser: only run code you trust.
- Respect the terms of use and `robots.txt` of the sites you scrape; do not collect personal data you do not need.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Browserless error (401): Invalid API key`
- **Cause:** Wrong token, or a token of another region.
- **Solution:** Copy the token again from your account page and check `baseUrl`.

#### `Browserless error (408): Timed out waiting for selector`
- **Cause:** The selector is not on the page (or appears later).
- **Solution:** Check the selector in the browser, raise `timeout`, or turn on `bestAttempt`.

#### `Browserless error (400): Element not found on page!`
- **Cause:** The screenshot `selector` does not exist.
- **Solution:** Check the selector, or leave it empty to capture the page.

#### `Browserless error (429)`
- **Cause:** More browsers at once than your plan allows, or no units left.
- **Solution:** Run fewer jobs in parallel or upgrade the plan.

#### The HTML is empty or partial
- **Cause:** The page renders content with JavaScript after loading.
- **Solution:** Set `waitUntil` to `networkidle2` or set `waitForSelector`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
