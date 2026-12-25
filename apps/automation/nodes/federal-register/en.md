---
node_id: "federal-register"
title: "Federal Register Node"
description: "Search US federal documents (rules, proposed rules, notices, presidential documents) in the Federal Register public API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - federal-register
  - government
  - regulations
  - legal
  - search
related_nodes:
  - http-request
  - duck-duck-go-search
---

<!-- SECTION: overview -->
# Federal Register Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search the **Federal Register**, the official daily journal of the US government, through its free public API (`https://www.federalregister.gov/api/v1/documents`). You get rules, proposed rules, notices and presidential documents (executive orders, proclamations…) that match a search term, with title, abstract, agencies, publication date and links to the HTML page and the PDF.

No API key is needed.

### Use Cases

- **Regulatory watch:** Each morning, list the new rules that mention a topic (e.g. `artificial intelligence`).
- **Compliance research:** Find the rules published by an agency on a subject.
- **Summaries:** Send the abstracts to an LLM node and email a digest.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `term` | `string` | Yes | — | Words to search for (full-text search). |
| `per_page` | `number` | No | `20` | Results per page. Kept between `1` and `1000`. |
| `page` | `number` | No | `1` | Page of results. |
| `order` | `string` | No | `newest` | `newest`, `oldest`, `relevance` or `executive_order_number`. An unknown value is ignored by the API. |
| `type` | `string` | No | all | Document type: `RULE`, `PRORULE` (proposed rule), `NOTICE` or `PRESDOCU` (presidential document). |

The node calls `GET /api/v1/documents?conditions[term]=<term>&per_page=..&page=..&order=..` and adds `conditions[type]=<type>` when set.

The API returns at most **10,000** results for one search (`count` stops at 10000). To go further, make the search more precise (add a `type` or more words).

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
| `success` | `object` | Search result (below). |
| `error` | `Error` | `Federal Register search failed: Federal Register API error: <status>`. |

#### Output format (`term: climate`, `type: RULE`, shortened)

```json
{
  "success": true,
  "query": "climate",
  "count": 2805,
  "total_pages": 141,
  "current_page": 1,
  "results": [
    {
      "abstract": "The U.S. Environmental Protection Agency (EPA) is finalizing amendments to the procedural framework rule for conducting risk evaluations...",
      "agencies": [
        {
          "raw_name": "ENVIRONMENTAL PROTECTION AGENCY",
          "name": "Environmental Protection Agency",
          "id": 145,
          "url": "https://www.federalregister.gov/agencies/environmental-protection-agency",
          "json_url": "https://www.federalregister.gov/api/v1/agencies/145",
          "parent_id": null,
          "slug": "environmental-protection-agency"
        }
      ],
      "document_number": "2026-26197",
      "html_url": "https://www.federalregister.gov/documents/2026/12/23/2026-26197/procedures-for-chemical-risk-evaluation-under-the-toxic-substances-control-act-tsca",
      "pdf_url": "https://www.govinfo.gov/content/pkg/FR-2026-12-23/pdf/2026-26197.pdf",
      "publication_date": "2026-12-23",
      "title": "Procedures for Chemical Risk Evaluation Under the Toxic Substances Control Act (TSCA)",
      "type": "Rule"
    }
  ],
  "total_results": 20
}
```

| Field | Description |
|-------|-------------|
| `count` | Total matches (max 10000). |
| `total_pages` | Number of pages for this `per_page`. |
| `current_page` | Page returned. |
| `total_results` | Number of documents in this page. |
| `results[].type` | `Rule`, `Proposed Rule`, `Notice` or `Presidential Document`. |

> **Fields not returned:** The node lists more fields per document (`agency_names`, `citation`, `cfr_references`, `comment_url`, `effective_on`, `start_page`, `end_page`, `executive_order_number`, `presidential_document_number`, `regulation_id_number`, `significant`, `topics`, `url`, `volumes`), but it does not ask the API for them, so they are always missing from the output. Only `title`, `type`, `abstract`, `document_number`, `html_url`, `pdf_url`, `publication_date` and `agencies` are filled.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search the Federal Register
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Federal Register Node Node:** Searches the newest rules about a topic.
3. **Log Node:** Displays the result.

### Example Configurations

#### Newest rules on a topic

```json
{
  "term": "artificial intelligence",
  "type": "RULE",
  "per_page": 20,
  "order": "newest"
}
```

#### Most relevant executive documents

```json
{
  "term": "cybersecurity",
  "type": "PRESDOCU",
  "order": "relevance",
  "per_page": 10
}
```

#### Search term from the previous node

```json
{
  "term": "{{ input.topic }}",
  "per_page": 50
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The API is public.
- Federal Register documents are public domain, but always check the official PDF (`pdf_url`) before relying on a text legally.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Federal Register API error: 400`
- **Cause:** `page` × `per_page` is above 10,000 (the API answers *Pagination limit exceeded*), or a parameter is invalid.
- **Solution:** Check `type` (`RULE`, `PRORULE`, `NOTICE`, `PRESDOCU`) and keep `page` × `per_page` within 10,000 results.

#### `Federal Register API error: 429` / `5xx`
- **Cause:** Too many requests or temporary server problem.
- **Solution:** Wait and run again; avoid tight loops.

#### Results do not match the term
- **Cause:** `term` is empty and the input is an object: the node then searches for the text `[object Object]`.
- **Solution:** Always set `term`, e.g. `{{ input.topic }}`.

#### `citation`, `topics`, `effective_on`… are missing
- **Cause:** The node does not request these fields from the API (see Inputs and Outputs).
- **Solution:** Open `html_url`, or call the API with the HTTP Request node and add `fields[]=citation&fields[]=effective_on…`.

#### `count: 0` with a type set
- **Cause:** Wrong `type` value (e.g. `Rule` instead of `RULE`).
- **Solution:** Use the codes in capitals.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
