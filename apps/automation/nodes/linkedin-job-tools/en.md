---
node_id: "linkedin-job-tools"
title: "LinkedIn Job Tools"
description: "Search LinkedIn jobs, read the details of a job, or get recommended jobs."
category: "Business & Commerce"
subcategory: "Business Apps"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - linkedin
  - jobs
  - recruitment
  - search
  - career
related_nodes:
  - linkedin-company
  - loop
  - function
---

<!-- SECTION: header -->
# LinkedIn Job Tools

> **Category:** Business & Commerce | **Subcategory:** Business Apps | **Type:** Action Node

Search LinkedIn jobs, read the details of one job, or get the jobs recommended for your account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

One node offers three tools. Choose a `mode`, then fill in the fields it needs.

### Use Cases

- Receive new job offers that match a search
- Follow the offers published in a city
- Collect the details of a job for an AI node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `mode` | `enum` | Yes | `search_jobs` | Tool to run. See *Modes* |
| `searchTerm` | `string` | With `search_jobs` | — | Words to search for, e.g. `software engineer` |
| `location` | `string` | No | — | Place, e.g. `Casablanca`, `France` or `Remote` |
| `datePosted` | `enum` | No | — | Age of the offer. See *Search Filters* |
| `experienceLevel` | `enum` | No | — | Level required. See *Search Filters* |
| `jobType` | `enum` | No | — | Kind of contract. See *Search Filters* |
| `jobId` | `string` | With `job_details` | — | Number of the job, e.g. `4252026496` |
| `cookie` | `string` | With `recommended_jobs` | — | LinkedIn session cookie (`li_at`) |
| `maxJobs` | `number` | No | `50` | Maximum number of jobs to return |
| `maxRetries` | `number` | No | `3` | Number of attempts when a page cannot be read |
| `requestTimeout` | `number` | No | `20000` | Time limit of each request, in milliseconds. Minimum `5000` |
| `delayMinMs` | `number` | No | `500` | Shortest pause between two pages, in milliseconds |
| `delayMaxMs` | `number` | No | `1500` | Longest pause between two pages, in milliseconds |

### Modes

| Mode | What it does |
|------|--------------|
| `search_jobs` | Search jobs by keyword |
| `job_details` | Read one job from its ID |
| `recommended_jobs` | Get the jobs recommended for the account of the cookie |

### Search Filters

| Field | Values |
|-------|--------|
| `datePosted` | `r86400` (24 hours), `r604800` (week), `r2592000` (month), `all` |
| `experienceLevel` | `1` internship, `2` entry, `3` associate, `4` mid-senior, `5` director, `6` executive |
| `jobType` | `F` full-time, `C` contract, `P` part-time, `T` temporary, `I` internship, `V` volunteer, `O` other |

### Session Cookie

LinkedIn often blocks requests that are not signed in. The `cookie` field accepts the value of your `li_at` cookie, found in the browser developer tools under **Application > Cookies**.

> This cookie gives access to your LinkedIn account, like a password. Store it as a secret, never share it and never commit it in a workflow file. Automated access can also be against LinkedIn's terms and lead to a restricted account, so check them before using this node.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `string` or `object` | Search words, used when `searchTerm` is empty. An object must have a `query` field |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` or `array` | The jobs, or the details of one job |
| `error` | `Error` | A value is missing or wrong, or LinkedIn blocked the request |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Search for Recent Jobs

```json
{
  "mode": "search_jobs",
  "searchTerm": "software engineer",
  "location": "Casablanca",
  "datePosted": "r604800",
  "maxJobs": 10
}
```

### Read One Job

```json
{
  "mode": "job_details",
  "jobId": "4252026496"
}
```

### Get Recommended Jobs

```json
{
  "mode": "recommended_jobs",
  "cookie": "{{secrets.linkedinCookie}}",
  "maxJobs": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search jobs on LinkedIn
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `LinkedIn error: captcha_required`

LinkedIn asked for a human check and blocked the request. This is common without a session cookie. Wait before trying again, and reduce the number of requests.

#### `searchTerm is required for mode 'search_jobs'`

Fill in `searchTerm`, or send the words from the previous node.

#### `LinkedIn session cookie (li_at) is required for 'recommended_jobs' mode`

Recommended jobs depend on an account, so this mode needs `cookie`.

#### `Invalid job ID format`

`jobId` must contain only digits. Copy it from the address of the job page.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Loop](/docs/loop) - Process the jobs one by one
- [Function](/docs/function) - Filter or reshape the jobs

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
