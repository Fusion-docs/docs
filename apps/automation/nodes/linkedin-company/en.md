---
node_id: "linkedin-company"
title: "LinkedIn Company"
description: "Get the public LinkedIn profile of a company, with its details and related companies."
category: "Business & Commerce"
subcategory: "Business Apps"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - linkedin
  - company
  - business
  - profile
  - enrichment
related_nodes:
  - linkedin-job-tools
  - clearbit
  - brandfetch
---

<!-- SECTION: header -->
# LinkedIn Company

> **Category:** Business & Commerce | **Subcategory:** Business Apps | **Type:** Action Node

Get the LinkedIn profile of a company, with its details, related companies and, optionally, employees.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads the LinkedIn page of a company from its name in the page address.

### Use Cases

- Complete a company record in a CRM
- Prepare a sales or partnership meeting
- Discover related companies

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `companyName` | `string` | Yes, unless it comes from the input | — | Name of the company in its LinkedIn address, e.g. `docker` |
| `getEmployees` | `boolean` | No | `false` | Also read the employees. Slower, and may need a session cookie |
| `cookie` | `string` | No | — | LinkedIn session cookie (`li_at`) |
| `maxRetries` | `number` | No | `3` | Number of attempts when a page cannot be read |
| `requestTimeout` | `number` | No | `20000` | Time limit of each request, in milliseconds. Minimum `5000` |

### Find the Company Name

Open the company page on LinkedIn and copy the last part of the address. For `https://www.linkedin.com/company/docker`, use `docker`.

When `companyName` is empty, the incoming data can be a string, or an object with a `companyName` or `company` field.

### Session Cookie

LinkedIn often blocks requests that are not signed in. The `cookie` field accepts the value of your `li_at` cookie, found in the browser developer tools under **Application > Cookies**.

> This cookie gives access to your LinkedIn account, like a password. Store it as a secret, never share it and never commit it in a workflow file. Automated access can also be against LinkedIn's terms and lead to a restricted account, so check them before using this node.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` or `object` | Company name, used when `companyName` is empty |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Company information, related companies and, if requested, employees |
| `error` | `Error` | Missing name, unknown company, or request blocked by LinkedIn |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Get a Company

```json
{
  "companyName": "docker"
}
```

### Get a Company with Its Employees

```json
{
  "companyName": "docker",
  "getEmployees": true,
  "cookie": "{{secrets.linkedinCookie}}"
}
```

### Use a Name from a Previous Node

```json
{
  "companyName": "{{input.company}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a company profile on LinkedIn
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `LinkedIn error: captcha_required`

LinkedIn asked for a human check and blocked the request. This is common without a session cookie. Wait before trying again, and reduce the number of requests.

#### `HTTP 404: Not Found`

No company page has this name. Copy the name from the address of the LinkedIn page.

#### `companyName is required`

Fill in `companyName`, or send it from the previous node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Clearbit](/docs/clearbit) - Get company data from another source
- [Brandfetch](/docs/brandfetch) - Get the logo and colours of a company
- [Hunter.io](/docs/hunter) - Find professional email addresses

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
