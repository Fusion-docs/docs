---
node_id: "agent-nexus"
title: "Agent Nexus"
description: "Find health-checked APIs, MCP servers and CLIs for a need, and read their contracts and reliability."
category: "ai"
subcategory: "agents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - agent-nexus
  - agents
  - api
  - mcp
  - registry
  - discovery
  - reliability
related_nodes:
  - manual-trigger
  - log
  - if-else
  - agent
---

<!-- SECTION: header -->
# Agent Nexus

> **Category:** Generative AI & LLMs | **Subcategory:** Agents & Chat | **Type:** Action Node

Describe what you want to do, in plain words, and get the APIs, MCP servers and command-line tools that can do it, with how to call them and how reliable they are. The node uses the public API of [Agent Nexus](https://agentnexus.app). It works without an account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Agent Nexus is a registry of about 950 interfaces that it checks on a schedule. Give the node a need such as `send a transactional email`. It returns the best matches on the `success` output, each with its endpoint, its authentication, its pricing and its reliability score.

### Key Features

- **Search by need:** Plain words, such as `geocode an address`, not product names
- **Ready-to-use contract:** Endpoint, authentication, input and output format, rate limit and pricing of each match
- **Reliability:** Score from 0 to 100, uptime, average latency and last check, from Agent Nexus's own checks
- **Filters:** Only APIs, MCP servers or CLIs, and only a minimum reliability
- **Status and incidents:** Uptime of the last 30 days, day by day
- **Report back:** Tell Agent Nexus how your call went, to keep the scores true
- **No account needed:** 100 calls a day without a key, 1,000 with a free key

### Use Cases

- Let an AI agent find a tool for a task, then call it with the returned contract
- Pick the most reliable provider for a need before you build an integration
- Check every morning that the APIs your workflows use are still up
- Report failures of the APIs you call, so other users see them

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, an **Agent Nexus** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
2. In **Agent Nexus**, keep **Operation** on `discover`.
3. In **Need**, type `send a transactional email`. In **Limit**, type `3`.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `matches`, with `smtp2go-api` among them.

No key is needed for this test.

### Get a Free Key (Optional)

Without a key, Agent Nexus allows 100 calls a day from the address of the server that runs Fusion. A free key raises this to 1,000 calls a day. It needs no account and no card.

1. Open [agentnexus.app/free-key](https://agentnexus.app/free-key) and follow the steps. The key starts with `nx_` and is shown only once: copy it at once.
2. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

The key is sent in the `x-api-key` header. A wrong key is not refused: the call counts as a call without a key. The daily count starts again at 00:00 UTC. `getStatus` is not counted.

### Operations

| Operation | In n8n | What it does | Fields used |
|-----------|--------|--------------|-------------|
| `discover` | Discover | Finds interfaces for a need, best first | Need, Category, Minimum Reliability, Limit |
| `searchRegistry` | — | Searches the registry by keyword | Search, Category, Limit |
| `getEntry` | Get Entry | Returns one entry in full | Slug |
| `getStatus` | Get Status | Uptime and incidents of the last 30 days, for one entry or all | Slug |
| `getHealthCard` | — | Health evidence of one entry: last probe, schema, outages | Slug |
| `listCapabilities` | — | The categories, capabilities and tags of the registry | — |
| `reportOutcome` | — | Tells Agent Nexus how your call to an entry went | Slug, Outcome, Latency In Milliseconds, HTTP Status Code, Note |
| `makeApiCall` | — | Calls any endpoint of the Agent Nexus public API | URL, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | — | — | Your free key. Empty: 100 calls a day |
| Operation | `operation` | `string` | ✅ Yes | `discover` | One of the [operations](#operations) |
| Need | `need` | `string` | With `discover` | — | What you want to do, in plain words, 3 to 300 characters |
| Search | `query` | `string` | — | — | Keyword, up to 120 characters. Empty: the whole registry |
| Category | `category` | `string` | — | `any` | `api`, `mcp` (MCP server), `cli`, or `any` for all |
| Minimum Reliability | `minReliability` | `number` | — | — | Only matches with a reliability score of at least this, from 0 to 100 |
| Limit | `limit` | `number` | — | `5` / `50` | Most results. `discover`: 1 to 20, default 5. `searchRegistry`: 1 to 100, default 50 |
| Slug | `slug` | `string` | With `getEntry`, `getHealthCard`, `reportOutcome` | — | ID of an entry, such as `smtp2go-api`. In `getStatus`, empty means every entry |
| Outcome | `outcome` | `string` | — | `success` | `success`, `failure`, `auth_error`, `rate_limited` or `timeout` |
| Latency In Milliseconds | `latencyMs` | `number` | — | — | How long your call took |
| HTTP Status Code | `statusCode` | `number` | — | — | Status code your call got, such as `200` or `503` |
| Note | `note` | `string` | — | — | A short note about the call |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://agentnexus.app/api/public`, such as `/registry` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The key is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation. Slugs are lowercase letters, digits and hyphens. Get them from `discover` or `searchRegistry`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Agent Nexus |
| `error` | `Error` | A missing or wrong field, an unknown slug, or the daily limit reached |

A need with no good match is not an error: `coverage` is `none` and `count` is `0`.

### Output Structure

**`discover`** (one match shown, shortened)

```json
{
  "need": "send a transactional email",
  "coverage": "exact",
  "count": 1,
  "matches": [
    {
      "slug": "smtp2go-api",
      "name": "SMTP2GO",
      "category": "api",
      "summary": "Transactional email over a JSON endpoint or plain SMTP relay.",
      "match_score": 25.56,
      "matched_on": "capability",
      "capabilities": ["send email", "transactional email", "smtp relay"],
      "call": {
        "endpoint": "https://api.smtp2go.com/v3/email/send",
        "auth_mode": "API key header",
        "auth_params": [{ "name": "X-Smtp2go-Api-Key", "location": "header", "required": true }],
        "input_format": "application/json",
        "output_format": "application/json",
        "rate_limit": "Plan dependent",
        "pricing": "1k emails/month free",
        "docs_url": "https://apidoc.smtp2go.com/documentation/"
      },
      "trust": {
        "verified": false,
        "reliability_score": 78,
        "uptime": 1,
        "samples": 106,
        "avg_latency_ms": 1404,
        "last_probe_ok": true,
        "last_probe_at": "2026-12-31T00:20:53.81+00:00"
      },
      "current_health": { "status": "up", "reasons": [] }
    }
  ],
  "uncovered": false,
  "next_steps": ["report_invocation after calling", "submit_entry if you know a better interface"]
}
```

| Field | Description |
|-------|-------------|
| `coverage` | `exact`, `partial` or `none`: how well the registry covers the need |
| `count` | Number of good matches. With `coverage` `none`, `matches` may still hold the closest entries, with `matched_on` `fallback` and `match_score` `0` |
| `matches[].slug` | ID of the entry, for `getEntry`, `getStatus`, `getHealthCard` and `reportOutcome` |
| `matches[].call` | How to call it: `endpoint`, `auth_mode`, `auth_params`, formats, `rate_limit`, `pricing`, `docs_url` |
| `matches[].trust` | `reliability_score` (0 to 100), `uptime` (0 to 1), `samples` (number of checks), `avg_latency_ms`, `last_probe_ok` |
| `matches[].current_health.status` | `up` or another state, with `reasons` |

The answer also has notes for AI agents, such as `note`, `follow` and, without a key, `quota_notice` and `free_key`.

**`searchRegistry`**

```json
{
  "count": 1,
  "results": [
    {
      "slug": "abstract-email-validation-api",
      "name": "Abstract Email Validation",
      "category": "api",
      "summary": "Checks deliverability, syntax and disposable status of an email address.",
      "endpoint": "https://emailvalidation.abstractapi.com/v1/",
      "auth_mode": "api_key query parameter",
      "tags": ["email", "validation"],
      "capabilities": ["validate email address", "check deliverability", "detect disposable email"],
      "checks_total": 105,
      "checks_ok": 105,
      "avg_latency_ms": 396,
      "health_ok": true
    }
  ]
}
```

**`getEntry`** returns `{ "entry": { … } }` with the same fields as a `searchRegistry` result, and `watch`.

**`getStatus`** with a slug

```json
{
  "generated_at": "2026-12-31T16:20:50.435Z",
  "window_days": 30,
  "entry": {
    "slug": "smtp2go-api",
    "name": "SMTP2GO",
    "health_ok": true,
    "checks_total": 106,
    "checks_ok": 106,
    "avg_latency_ms": 1404,
    "window_uptime": 1,
    "days": [{ "day": "2026-12-02", "checks": 1, "ok": 1, "avg_latency": 1243 }]
  },
  "incidents": []
}
```

Without a slug, `getStatus` returns `totals`, `entries` (every entry), `schema_validation` and `incidents`.

**`getHealthCard`** returns `slug`, `name`, `last_probe`, `expiry` (when to fetch the card again, and `stale`), `transport`, `auth_shape`, `schema`, `data_quality`, `outage`, `publisher_proof`, `failing_example`, `retry_cost` and `links`.

**`listCapabilities`** returns `total_entries`, `categories` (count per category) and the lists `capabilities` and `tags`, each item with `name` and `entries`. This answer is large, about 250 KB.

**`reportOutcome`**

```json
{ "success": true, "bonus_calls_today": 0, "note": "Thanks. …" }
```

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "x-ratelimit-limit": "100", "x-ratelimit-remaining": "84" },
  "body": { "count": 0, "results": [] }
}
```

`body` is the answer of Agent Nexus as it is. `headers` has the response headers, such as `x-ratelimit-remaining`, the calls left today.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Only Reliable APIs

| Field | Value |
|-------|-------|
| Operation | `discover` |
| Need | `geocode an address` |
| Category | `api` |
| Minimum Reliability | `70` |
| Limit | `3` |

### Example: Details of the First Match

Put a second **Agent Nexus** node after a `discover` node:

| Field | Value |
|-------|-------|
| Operation | `getEntry` |
| Slug | the `slug` of the first item of `matches`, from the first node, with **Expression** |

### Example: Uptime of One API

| Field | Value |
|-------|-------|
| Operation | `getStatus` |
| Slug | `smtp2go-api` |

`entry.window_uptime` is the share of good checks in the last 30 days, from 0 to 1.

### Example: Report a Failed Call

After an **HTTP Request** to an API found with `discover`:

| Field | Value |
|-------|-------|
| Operation | `reportOutcome` |
| Slug | the slug of the API |
| Outcome | `failure` |
| Latency In Milliseconds | `1200` |
| HTTP Status Code | `503` |

Agent Nexus takes one report per entry per hour.

### Example: Search MCP Servers

| Field | Value |
|-------|-------|
| Operation | `makeApiCall` |
| URL | `/registry` |
| Query String | `q` = `github`, `category` = `mcp` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find an API for a need
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Agent Nexus** | **Operation** `discover`, **Need**: `send a transactional email`, **Category** `api`, **Minimum Reliability** `50`, **Limit** `3` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows up to 3 matches, each with its `call` contract and `trust` score.

### Common Patterns

- **Agent tool search:** Agent → Agent Nexus (`discover`) → HTTP Request to `matches[0].call.endpoint` → Agent Nexus (`reportOutcome`)
- **Daily health check:** Cron → Agent Nexus (`getStatus` with a slug) → If-Else on `entry.health_ok` → Gmail
- **Provider choice:** Agent Nexus (`discover` with **Minimum Reliability**) → Split Out on `matches` → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The daily limit is reached (429)

**Cause:** Without a key, Agent Nexus allows 100 calls a day from the address of the Fusion server, shared by every workflow on it.

**Solution:** Add a [free key](#get-a-free-key-optional) for 1,000 calls a day, or wait for 00:00 UTC. `makeApiCall` shows the calls left in the `x-ratelimit-remaining` header, and `x-nexus-tier` shows `free` when your key is used, `anon` when it is not.

#### `discover` returns matches that do not fit

**Cause:** No entry covers the need, so Agent Nexus returns its closest entries: `coverage` is `none`, `count` is `0` and `matched_on` is `fallback`.

**Solution:** Check `coverage` and `count` with an **If-Else** node before you use `matches`. Describe the need with other words.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'need' is required.` | **Need** is empty | Type what you want to do |
| `'need' must be at least 3 characters.` | **Need** is too short | Use a few words |
| `'limit' must be a whole number from 1 to 20.` | **Limit** of `discover` is out of range | Use 1 to 20 |
| `'slug' is required.` | **Slug** is empty | Map a slug from `discover` or `searchRegistry` |
| `'slug' must be lowercase letters, digits and hyphens …` | **Slug** has other characters | Use a slug such as `smtp2go-api` |
| `Agent Nexus API Error: 404 Not found. No registry entry has this slug …` | No entry has this slug | Find it with `discover` or `searchRegistry` |
| `Agent Nexus API Error: 429 Already reported this listing in the last hour …` | This entry was already reported in the last hour | Report it again later |
| `Agent Nexus API Error: 429 Daily quota exceeded (100 calls a day without a key, resets at 00:00 UTC) …` | The daily limit is reached | See [The daily limit is reached](#the-daily-limit-is-reached-429) |
| `'url' must be a path under https://agentnexus.app/api/public …` | **URL** of `makeApiCall` points to another site | Type only the path, such as `/registry` |
| `Agent Nexus network error: …` | The server running Fusion cannot reach Agent Nexus | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Agent](/docs/agent) - Let an AI agent use the tools it finds
- [If-Else](/docs/if-else) - Check `coverage` or `health_ok`
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
