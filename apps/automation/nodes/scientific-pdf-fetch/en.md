---
node_id: "scientific-pdf-fetch"
title: "Scientific PDF Fetch"
description: "Find the free PDF of a research article from its metadata, or from a link, and download it as base64 to save it."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - pdf
  - research
  - open-access
  - download
related_nodes:
  - scientific-semantic-scholar
  - scientific-pubmed
  - scientific-pdf-archive-finalize
  - google-drive-file
  - loop
---

<!-- SECTION: header -->
# Scientific PDF Fetch

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Download the free PDF of a research article. The node finds the PDF link in the data of the article, downloads the file, and returns it as base64, ready to be saved.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node receives one article from a research node of Fusion, such as Semantic Scholar Research, arXiv Research or PubMed Research. It looks for an open PDF link in the article, downloads the PDF, and checks that the file is really a PDF.

It downloads only files that are free to read. It does not get around paywalls, and it refuses the addresses of private networks.

### Key Features

- **Finds the link:** In the open access fields of the article (Semantic Scholar, OpenAlex, Crossref, Europe PMC, arXiv), or in **PdfUrl**
- **Safe download:** Size and time limits, 5 redirects at most, private and local addresses refused
- **Four outputs:** The summary, the file with its base64, the articles without a PDF, and the errors
- **Keeps the article:** The data of the article comes out with the PDF, with a `metadata.pdf` part added

### Use Cases

- Download the free PDFs of the papers found by a search, and save them in Google Drive
- Build a folder of the articles of a literature review
- Count how many articles of a list have a free PDF

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **arXiv Research** node, a **Function** node, a **Scientific PDF Fetch** node and a **Log** node to the canvas, and connect them in this order. Connect the `file` output of **Scientific PDF Fetch** to **Log**.
2. In **arXiv Research**, type `attention is all you need` in **Query** and `1` in **Limit**. In the **Function** node, type `return { article: input.results[0] };`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the PDF, with its base64.

A search node returns a list of articles in `results`. Scientific PDF Fetch takes **one** article: put a **Loop** before it to download the PDF of each article.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| PdfUrl | `pdfUrl` | `string` | ❌ No | — | A direct PDF link. When it is set, the node tries it first |
| Max Size Mb | `maxSizeMb` | `number` | ❌ No | `25` | The largest PDF to download, in MB, from 1 to 100 |
| Timeout (ms) | `timeoutMs` | `number` | ❌ No | `30000` | How long to wait for the PDF, in milliseconds, from 1000 to 120000 |
| Strict | `strict` | `boolean` | ❌ No | `false` | Send the articles without a PDF to `error` instead of `unavailable` |

### Where the Node Looks for the PDF

The node uses the first valid link of this list:

| Order | Place in the article | `source` in the result |
|-------|----------------------|------------------------|
| 1 | **PdfUrl** | `configured` |
| 2 | `metadata.openAccessPdf` | `open-access-pdf` |
| 3 | `metadata.enrichment.semanticScholar.openAccessPdf` | `semantic-scholar` |
| 4 | `metadata.bestOpenAccessLocation.pdf_url`, `metadata.primaryLocation.pdf_url` | `openalex` |
| 5 | `metadata.fullTextLinks` | `crossref-full-text` |
| 6 | `metadata.fullTextUrls` | `europe-pmc-full-text` |
| 7 | `metadata.links` | `provider-link` |
| 8 | `url`, when it is an arXiv page or a `.pdf` link | `arxiv` or `record-url` |

The article can be the input itself, or be in `item` or `article` of the input, as with a **Loop**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | One article, in the shape of the research nodes, or `{ "article": ... }` or `{ "item": ... }` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | A summary for each article, with or without a PDF. It has no base64 |
| `file` | `object` | Only when the PDF is downloaded: the summary, and the file in `pdf.base64` |
| `unavailable` | `object` | Only when there is no free PDF, or the download failed: the article and the reason |
| `error` | `Error` | The input is not an article, or there is no PDF and **Strict** is on |

### Output Structure

**`file`:**

```json
{
  "success": true,
  "article": {
    "title": "Do You Even Need Attention? A Stack of Feed-Forward Layers Does Surprisingly Well on ImageNet",
    "doi": "10.48550/arXiv.2105.02723",
    "metadata": {
      "pdf": {
        "status": "downloaded",
        "sourceUrl": "https://arxiv.org/pdf/2105.02723v1",
        "finalUrl": "https://arxiv.org/pdf/2105.02723v1",
        "source": "provider-link",
        "fileName": "Do-You-Even-Need-Attention-A-Stack-of-Feed-Forward-Layers-Does-Surprisingly-Well-on-ImageNet.pdf",
        "contentType": "application/pdf",
        "sizeBytes": 193690
      }
    }
  },
  "pdf": {
    "available": true,
    "url": "https://arxiv.org/pdf/2105.02723v1",
    "finalUrl": "https://arxiv.org/pdf/2105.02723v1",
    "source": "provider-link",
    "fileName": "Do-You-Even-Need-Attention-A-Stack-of-Feed-Forward-Layers-Does-Surprisingly-Well-on-ImageNet.pdf",
    "contentType": "application/pdf",
    "sizeBytes": 193690,
    "base64": "JVBERi0xLjUKJY8KOCAwIG9iago8PCAvVHlwZSAvWE9iamVjdCAv..."
  }
}
```

The `success` output has the same data, without `pdf.base64`.

**`unavailable`** (and `success` for the same article):

```json
{
  "success": true,
  "article": { "title": "...", "metadata": { "pdf": { "status": "unavailable", "reason": "No direct open PDF URL was present in the article metadata." } } },
  "pdf": {
    "available": false,
    "reason": "No direct open PDF URL was present in the article metadata.",
    "sourceUrl": null,
    "source": null
  }
}
```

| Field | Description |
|-------|-------------|
| `pdf.available` | `true` when the PDF is downloaded |
| `pdf.fileName` | A file name made from the title of the article |
| `pdf.finalUrl` | The address of the file after the redirects |
| `pdf.base64` | The file, in base64. Only in `file` |
| `pdf.reason` | Why there is no PDF. Only when `available` is `false` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Download a PDF from a Link

| Field | Value |
|-------|-------|
| PdfUrl | `https://arxiv.org/pdf/1706.03762` |

The input must still be an object, such as `{ "title": "Attention Is All You Need" }`.

---

### Example: Allow Big Files

| Field | Value |
|-------|-------|
| Max Size Mb | `60` |
| Timeout (ms) | `90000` |

---

### Example: Stop the Workflow When a PDF Is Missing

| Field | Value |
|-------|-------|
| Strict | On |

The articles without a PDF go to `error`, with the reason.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find an arXiv article and download its PDF
```

Start the workflow and click the **Manual Trigger**. **arXiv Research** finds one article, the **Function** node gives it to **Scientific PDF Fetch**, which downloads its PDF, and the **Log** node shows the summary. No key is needed. To save the file, connect the `file` output to a storage node.

### Common Patterns

- **Save the PDFs:** Semantic Scholar Research → Loop → Scientific PDF Fetch (`file`) → Google Drive File
- **Missing PDFs:** Scientific PDF Fetch (`unavailable`) → Google Sheets Values, to find them by hand
- **Research archive:** Scientific PDF Fetch → PDF Archive Finalize

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Most articles go to `unavailable`

**Cause:** The articles have no free PDF, or their data has no open access link.

**Solution:** Use a search node that gives open access links, such as Semantic Scholar Research, and keep **Enrich Missing Fields** on in the other research nodes.

#### `Downloaded content is not a PDF`

**Cause:** The link opens a web page, often a login page or a page with a "Download" button.

**Solution:** Use the direct link of the file in **PdfUrl**.

#### The base64 is too big for the next node

**Cause:** Each PDF of 1 MB gives about 1.4 MB of base64 text.

**Solution:** Lower **Max Size Mb**, or save the file at once with a storage node.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `A normalized research article is required.` | The input is not an object | Give one article, not the list of a search: use a **Loop** |
| `No direct open PDF URL was present in the article metadata.` | No free PDF link was found | Fill in **PdfUrl**, or skip this article |
| `exceeding the` … `-byte limit`, `PDF download exceeded` | The PDF is bigger than **Max Size Mb** | Raise **Max Size Mb** |
| `PDF request failed with` | The server refused the download, such as `403` or `404` | Open the link in a browser to check it |
| `Private or reserved PDF hosts are not allowed.`, `Local PDF URLs are not allowed.` | The link points to a private or local address | Use a public link |
| `Only HTTP and HTTPS PDF URLs are supported.` | The link is not `http` or `https` | Use a web link |
| `PDF URLs containing credentials are not allowed.` | The link has a user name or a password | Remove them from the link |
| `PDF URL exceeded the five-redirect limit.` | The link redirects too many times | Use the final link of the file |

Without **Strict**, these messages are in `pdf.reason` of the `unavailable` output, not in `error`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Semantic Scholar Research](/docs/scientific-semantic-scholar) - Find papers with their free PDF link
- [PubMed Research](/docs/scientific-pubmed) - Find biomedical articles
- [PDF Archive Finalize](/docs/scientific-pdf-archive-finalize) - Finish a research archive
- [Google Drive File](/docs/google-drive-file) - Save the PDF files
- [Loop](/docs/loop) - Download the PDF of each article

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
