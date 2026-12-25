---
node_id: "ebsco"
title: "EBSCOhost / EDS API"
description: "Search EBSCO Discovery Service (EDS) for articles, books and other records, and retrieve the full details of a record, with your institution's EBSCO API account."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ebsco
  - eds
  - library
  - research
  - academic
related_nodes:
  - jina-deep-search
  - duck-duck-go-search
  - http-request
---

<!-- SECTION: overview -->
# EBSCOhost / EDS API

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search **EBSCO Discovery Service (EDS)**, the library search used by many universities, for **articles, books and other records**, and **retrieve** the full details of one record (abstract, links, full text when the licence allows). The node uses your institution's **EDS API** account and handles login, sessions and token renewal for you.

### Use Cases

- **Research assistants:** Find articles on a topic and send their abstracts to an AI node.
- **Library alerts:** Check new publications on a subject every week.
- **Reading lists:** Retrieve the details and links of chosen records.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

EDS API access is given by EBSCO to subscribing institutions. Ask your library or EBSCO administrator (EBSCOadmin) for:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userId` | `string` | Yes | EDS API user ID. |
| `password` | `string` | Yes | Password of that user. |
| `profileId` | `string` | Yes | EDS API profile ID (e.g. `edsapi`), set up for the API in EBSCOadmin. |
| `interfaceId` | `string` | No | Interface ID, default `wsapi`. |

The node logs in (`uidauth`), opens a session (`createsession`) and ends it when the workflow stops.

### Parameters

| Parameter | Type | Operation | Required | Default | Description |
|-----------|------|-----------|----------|---------|-------------|
| `operation` | `enum` | all | Yes | `search` | `search` or `retrieve`. |
| `query` | `string` | search | Yes | — | Words to search for. |
| `page` | `number` | search | No | `1` | Page of results. |
| `pageSize` | `number` | search | No | `20` | Results per page. |
| `sort` | `enum` | search | No | `relevance` | `relevance`, `date` (newest first) or `date2` (oldest first). |
| `an` | `string` | retrieve | Yes | — | Accession number of the record (`id` in search results). |
| `dbid` | `string` | retrieve | Yes | — | Database code (`dbId` in search results). |

For `retrieve`, if `an` is empty the node reads `an` / `id` and `dbid` / `dbId` from the input object, so a search result item can be passed directly.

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
| `success` | `object` | See below. |
| `error` | `Error` | `EBSCO <operation> failed: <reason>`, e.g. `EBSCO UserID and Password are required.` or `EBSCO API Request failed: 400 ...`. |

#### search

```json
{
  "results": [
    {
      "id": "152874931",
      "dbId": "a9h",
      "title": "Machine learning in public health surveillance",
      "authors": "Benali, Sara; Haddad, Omar",
      "source": "Journal of Public Health Informatics, 2025, Vol. 17, Issue 2, p45-61",
      "pubDate": "2025",
      "abstract": "This review examines how machine learning methods are used in disease surveillance...",
      "url": "https://search.ebscohost.com/login.aspx?direct=true&site=eds-live&db=a9h&AN=152874931",
      "pdfAvailable": true,
      "metadata": {
        "accessionNumber": "152874931",
        "databaseId": "a9h"
      }
    }
  ],
  "total": 1284,
  "page": 1,
  "pageSize": 20
}
```

#### retrieve

```json
{
  "id": "152874931",
  "title": "Machine learning in public health surveillance",
  "authors": "Benali, Sara; Haddad, Omar",
  "abstract": "This review examines how machine learning methods are used in disease surveillance...",
  "fullText": null,
  "links": [
    {
      "Type": "pdflink",
      "Url": "https://content.ebscohost.com/..."
    }
  ],
  "customLinks": [],
  "pubDate": "2025",
  "source": "Journal of Public Health Informatics, 2025, Vol. 17, Issue 2, p45-61"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search EBSCO
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **EBSCOhost / EDS API Node:** Searches the records.
3. **Log Node:** Displays the result.

### Example Configurations

#### Search articles

```json
{
  "userId": "{{ secrets.EBSCO_USER_ID }}",
  "password": "{{ secrets.EBSCO_PASSWORD }}",
  "profileId": "edsapi",
  "operation": "search",
  "query": "machine learning public health",
  "pageSize": 10,
  "sort": "date"
}
```

#### Retrieve a record

```json
{
  "userId": "{{ secrets.EBSCO_USER_ID }}",
  "password": "{{ secrets.EBSCO_PASSWORD }}",
  "profileId": "edsapi",
  "operation": "retrieve",
  "an": "152874931",
  "dbid": "a9h"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the EBSCO user ID and password in Fusion's **Secrets** vault.

- Use the records according to your institution's EBSCO licence: full text and PDF links are for authorised users only.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `EBSCO Auth failed`
- **Cause:** Wrong user ID or password, or the account is not enabled for the API.
- **Solution:** Check the credentials with your EBSCO administrator.

#### `EBSCO Session Create failed`
- **Cause:** Wrong or missing `profileId`.
- **Solution:** Use the API profile ID set up in EBSCOadmin.

#### `EBSCO API Request failed: 400` on search
- **Cause:** The search request is rejected by the EDS API (see the note from the Fusion team about the search parameters).
- **Solution:** Use `retrieve` for known records, or call `/edsapi/rest/search` with an HTTP Request node and `query-1=AND,<words>`.

#### `fullText` is empty
- **Cause:** The record has no full text in EDS, or your licence does not include it.
- **Solution:** Use `links` (PDF / link resolver) instead.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
