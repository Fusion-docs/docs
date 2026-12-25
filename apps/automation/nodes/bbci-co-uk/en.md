---
node_id: "bbci-co-uk"
title: "BBCi.co.uk"
description: "Find the radio and TV programmes of the BBC. This service is closed."
category: "Web Search & Information"
subcategory: "BBC"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - bbc
  - programme
  - tv
  - radio
related_nodes:
  - http-request
  - rss-feed
  - function
---

<!-- SECTION: header -->
# BBCi.co.uk

> **Category:** Web Search & Information | **Subcategory:** BBC | **Type:** Action Node

Find the radio and TV programmes of the BBC.

> **This service is closed.** The BBC API that this node uses, called Nitro, is not open to the public, and its address does not answer any more. Use [HTTP Request](/docs/http-request) for a programme and [RSS Feed Parser](/docs/rss-feed) for the news, as explained below.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node searched the programmes of the BBC, read one programme, and checked if it was available to watch or listen to.

The nodes **BBC.com**, **BBC.co.uk** and **BBCi.co.uk** do the same work with the same address.

### Use Cases

- Read an old workflow that contains this node
- Read the page of a programme or the news of the BBC with nodes that work

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

| Old operation | Now |
|---------------|-----|
| `getProgramme` | An **HTTP Request** node, with the address of the programme: see the first example |
| `searchProgrammes` | Search on the [BBC website](https://www.bbc.co.uk/programmes), and copy the ID of the programme from its address |
| `getAvailability` | No free replacement |

Then change the next steps and delete the old node.

### Parameters

These are the fields of the old node:

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| apiKey | `apiKey` | `string` | ❌ No | — | A key of the BBC API |
| Operation | `operation` | `string` | ✅ Yes | `searchProgrammes` | `searchProgrammes`, `getProgramme` or `getAvailability` |
| Search Params → Q | `searchParams.q` | `string` | ❌ No | — | The words to search for |
| Search Params → Page | `searchParams.page` | `number` | ❌ No | — | The page of the results |
| Search Params → Per Page | `searchParams.per_page` | `number` | ❌ No | — | The number of results in a page |
| Pid | `pid` | `string` | For `getProgramme` | — | The ID of the programme: `b006q2x0` |
| Availability Params → Sort | `availabilityParams.sort` | `string` | ❌ No | — | The order of the results |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of the BBC |
| `error` | `Error` | The service refused the request. This is always the case since it closed |

### Output Structure

**With HTTP Request:** the programme is in `body.programme`. This example shows the most useful fields.

```json
{
  "status": 200,
  "body": {
    "programme": {
      "type": "brand",
      "pid": "b006q2x0",
      "title": "Doctor Who (2005–2022)",
      "short_synopsis": "Adventures in Space and Time.",
      "first_broadcast_date": "2005-03-26T19:00:00Z",
      "aggregated_episode_count": 186
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read a Programme

The ID of a programme is at the end of its address on the BBC website: `https://www.bbc.co.uk/programmes/b006q2x0`. Add `.json` to get its data.

| Field | Value |
|-------|-------|
| URL | `https://www.bbc.co.uk/programmes/b006q2x0.json` |
| Method | `GET` |

Keep the useful fields in a **Function** node:

```javascript
const { title, short_synopsis } = input.body.programme;

return { title, summary: short_synopsis };
```

---

### Example: Read the News of the BBC

Use an **RSS Feed Parser** node:

| Field | Value |
|-------|-------|
| URL | `https://feeds.bbci.co.uk/news/rss.xml` |
| Max Items | `5` |

The articles are in `items`. Read the [conditions of the BBC](https://www.bbc.co.uk/usingthebbc/terms-of-use/) before you publish them.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old BBCi.co.uk workflow
```

This example shows how the node was used. It cannot give a result, because the service is closed.

### Common Patterns

- **Before:** Manual Trigger → BBCi.co.uk → Log
- **Now:** Manual Trigger → HTTP Request → Function → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `BBC API error (404)` | The service is closed. Your key is not the cause | Replace the node, as explained in **Configuration** |
| `Programme ID is required` | **Pid** is empty | Replace the node |
| `404` in **HTTP Request** | The programme does not exist | Check the ID on the BBC website |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Read the page of a BBC programme
- [RSS Feed Parser](/docs/rss-feed) - Read the news of the BBC
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
