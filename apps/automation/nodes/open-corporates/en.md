---
node_id: "open-corporates"
title: "OpenCorporates"
description: "Search the largest open database of companies worldwide. KYC and due diligence."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - opencorporates
  - companies
  - kyc
  - due-diligence
  - registry
  - search
related_nodes:
  - alpha-vantage
  - currency-converter
---

<!-- SECTION: header -->
# OpenCorporates

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Search registered companies in the open OpenCorporates database, by name and by jurisdiction.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node searches OpenCorporates, an open database of registered companies gathered from official registers around the world. It is used to check that a company exists, to read its registration number and to tell apart two companies with a similar name.

### Use Cases

- Check a customer or a supplier before opening an account (KYC).
- Fill a form with the registered name and number of a company.
- Find the jurisdiction of a company from its name alone.

### How It Works

1. The node sends the search term, with the jurisdiction when one is given.
2. OpenCorporates answers with the companies that match, page by page.
3. The list leaves on `success`; a refusal leaves on `error`.

The data comes from public registers, so the fields that are filled differ from one country to another.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `q` | `string` | Yes | — | Name of the company to look for |
| `apiKey` | `string` | No | — | API token of your OpenCorporates account |
| `jurisdictionCode` | `string` | No | — | Where the company is registered, for example `gb`, `fr` or `us_de` |
| `perPage` | `number` | No | `10` | Results per page |
| `page` | `number` | No | `1` | Page to return |

### API key

The field is marked optional in the node, but OpenCorporates asks for a token on the search endpoint, and access to the API is granted per account. Without an accepted token the node answers `401` or `403`.

### Jurisdiction code

The code is the country, sometimes with the state or the province: `gb` for the United Kingdom, `fr` for France, `us_de` for Delaware. Leaving it empty searches every jurisdiction at once, which returns many near-matches.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The companies that match the search |
| `error` | `Error` | The token was refused, or the service answered an error |

### Output Structure

Each company carries its registered `name`, its `company_number`, the `jurisdiction_code`, the current status, the date of incorporation and the address of the registered office, together with the link to its page on OpenCorporates.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Search a company

```json
{
  "q": "Acme",
  "apiKey": "your-token",
  "jurisdictionCode": "gb",
  "perPage": 10
}
```

### Name coming from the previous node

```json
{
  "q": "{{input.companyName}}",
  "apiKey": "your-token",
  "jurisdictionCode": "{{input.country}}"
}
```

### Read the next page

```json
{
  "q": "Acme",
  "apiKey": "your-token",
  "perPage": 30,
  "page": 2
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Search a company and log the matches
```

The workflow is **Manual Trigger -> open-corporates -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401` or `403`

The token is missing, wrong, or the account is not allowed on this endpoint. Access to the OpenCorporates API is granted per account and the paid plans have their own limits.

#### Too many results, none of them right

Add `jurisdictionCode`. A name alone matches companies in every country at once.

#### The company is missing

Only what the official register publishes is there, and some registers are behind. Try the legal name rather than the trade name.

#### `429 Too Many Requests`

The plan has a rate limit. Space the calls out, or read more results per page instead of asking page after page.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [alpha-vantage](/docs/alpha-vantage)
- [currency-converter](/docs/currency-converter)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
