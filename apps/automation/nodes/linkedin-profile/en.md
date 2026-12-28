---
node_id: "linkedin-profile"
title: "LinkedIn Profile"
description: "Read a person's LinkedIn profile. The node could not read a profile in our tests."
category: "Storage & Files"
subcategory: "Files & Documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - linkedin
  - profile
  - scraping
  - contacts
  - recruiting
related_nodes:
  - linkedin-company
  - linkedin-job-scraper
  - if-else
---

<!-- SECTION: header -->
# LinkedIn Profile

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Read a person's LinkedIn profile: experience, education, skills and contact details.

> ⚠️ **This node could not read a profile in our tests.** With `useBrowser` on, it fails because the `puppeteer` package is missing on Fusion. With `useBrowser` off, LinkedIn refused each request, with and without a cookie. The settings below are listed for reference, and no successful result could be tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **LinkedIn Profile** node opens the LinkedIn page of a person and should return its content. It does not use an official LinkedIn API: it reads the web page.

> ⚠️ LinkedIn [does not allow tools that copy its pages](https://www.linkedin.com/help/linkedin/answer/a1341387), and it can restrict an account that uses one.

### Use Cases

- Read the experience and skills of a person
- Fill in a contact list with public details

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `linkedinUsername` | `string` | ❌ No | — | Last part of the profile address. For `linkedin.com/in/your-linkedin-username`, write `your-linkedin-username`. Fill it in unless the input data gives it |
| `cookie` | `string` | ❌ No | — | Value of the `li_at` cookie of your LinkedIn session |
| `useBrowser` | `boolean` | ❌ No | `false` | Open the page with a browser. This option fails at the moment, see [Troubleshooting](#troubleshooting) |
| `delayBeforeRequest` | `number` | ❌ No | `1000` | Time to wait before the request, in milliseconds |
| `maxRetries` | `number` | ❌ No | `3` | Maximum number of attempts, at least 1 |
| `requestTimeout` | `number` | ❌ No | `20000` | Maximum time for each request, in milliseconds, at least 5000 |

> ⚠️ **The `li_at` cookie gives access to your LinkedIn account, like a password.** Never share it, and remove it before you export or share the workflow. To cancel it, sign out of LinkedIn in the browser you copied it from.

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
| `success` | `object` | The answer of the node. **It also receives the errors from LinkedIn**, with `success` set to `false` |
| `error` | `Error` | Not seen in our tests |

A failed request gives these fields:

| Field | Description |
|---|---|
| `success` | `false` when the profile was not read |
| `error` | Short name of the error, e.g. `captcha_required` or `scraping_failed` |
| `message` | Details of the error |
| `resolution` | Advice from the node |
| `profile_url` | Address of the profile |
| `username` | The username you gave |
| `scraped_at` | Date and time of the request |

Check the `success` field with an [If-Else](/docs/if-else) node before you use the result.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read a Profile

```json
{
  "linkedinUsername": "your-linkedin-username",
  "useBrowser": false,
  "delayBeforeRequest": 1000,
  "maxRetries": 1,
  "requestTimeout": 20000
}
```

**Output we received with a cookie:**

```json
{
  "success": false,
  "error": "captcha_required",
  "message": "LinkedIn error: captcha_required",
  "resolution": "LinkedIn is showing a captcha. Try again later, use authenticated requests with a valid cookie, or reduce request frequency.",
  "profile_url": "https://www.linkedin.com/in/your-linkedin-username/",
  "username": "your-linkedin-username",
  "scraped_at": "2026-12-28T17:20:15.477Z"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a LinkedIn profile
```

1. Open the **LinkedIn Profile** node and put a username in `linkedinUsername`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer. In our tests, it was always an error.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Cannot find package 'puppeteer'`

**Cause:** `useBrowser` is on, but the package it needs is not installed on Fusion.

**Solution:** Turn `useBrowser` off. The option can work only after the package is added to the node.

#### `captcha_required`

**Cause:** According to the node, LinkedIn is asking for a check that you are a person. We received this error with a cookie and `useBrowser` off.

**Solution:** No setting solved it in our tests. Do not run the node again and again, because LinkedIn can restrict your account.

#### `HTTP 999`

**Cause:** LinkedIn refused the request. We received this error without a cookie.

**Solution:** The node says that a cookie is needed, but with a cookie we received `captcha_required`.

#### The workflow continues after an error

**Cause:** The node sends these errors to the `success` output.

**Solution:** Check the `success` field with an [If-Else](/docs/if-else) node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [LinkedIn Company](/docs/linkedin-company) - Read the page of a company on LinkedIn
- [LinkedIn Job Scraper](/docs/linkedin-job-scraper) - Read job offers on LinkedIn
- [If-Else](/docs/if-else) - Check the `success` field

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
