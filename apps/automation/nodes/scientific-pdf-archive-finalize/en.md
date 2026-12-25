---
node_id: "scientific-pdf-archive-finalize"
title: "Scientific PDF Archive Finalize"
description: "Attach Drive metadata or preserve the article when PDF archival is unavailable or fails."
category: "scientific-research"
subcategory: "research-workflow"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - scientific-research
  - scholarly-articles
  - research-automation
related_nodes:
  - scientific-research-state-prepare
  - scientific-relevance-filter
  - scientific-pagination-checkpoint
---

<!-- SECTION: header -->
# Scientific PDF Archive Finalize

> **Category:** Scientific Research → Research Workflow | **Type:** Workflow Node

Attach Drive metadata or preserve the article when PDF archival is unavailable or fails.
<!-- /SECTION: header -->

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|---|---|---:|---|---|
| `status` | `enum` | No | `unavailable` | archived, unavailable, or upload-error. |
| `article` | `object` | No | `—` | Original article from the PDF loop. |
| `pdf` | `object` | No | `—` | Downloaded PDF metadata. |
| `reason` | `string` | No | `—` | Fallback failure reason. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

- **Input:** Google Drive upload output, Fusion Data Platform document upload output, PDF unavailable output, or an error response.
- **Output:** The original article enriched with PDF status and Drive (`driveFileId`, `driveUrl`) or Data Platform (`dataPlatformDocumentId`, `sourceUrl`) metadata, with base64 removed. If `status` is `archived` but no file or document ID is found, the status is recorded as `upload-error`.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: behavior -->
## Behavior and usage

Use this node on every PDF branch so an unavailable file never blocks article metadata storage.
<!-- /SECTION: behavior -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Record an unavailable PDF for an article
```

The example marks an article as `unavailable` with a reason. In a real research workflow, put this node after the PDF upload step and after the "PDF unavailable" branch, and pass the article with an expression.
<!-- /SECTION: workflow-example -->

