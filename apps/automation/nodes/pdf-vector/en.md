---
node_id: "pdf-vector"
title: "PDF Vector"
description: "Turn PDFs, Office files and images into text, ask questions and extract data with AI, read invoices, ID documents and bank statements, and search academic papers and grants, with PDF Vector."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - pdf-vector
  - pdf
  - ocr
  - documents
  - invoices
  - extraction
  - academic
related_nodes:
  - manual-trigger
  - log
  - http
  - pdf-extractor
---

<!-- SECTION: header -->
# PDF Vector

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Read any document with [PDF Vector](https://www.pdfvector.com): turn a PDF, a Word, Excel or PowerPoint file, or a scan or photo into clean Markdown text, ask a question about it, or get exactly the data you describe as JSON. Invoices, ID documents (passports, ID cards, driving licences) and bank statements have their own models that return their fields. The node also searches academic papers in 8 databases, reads full papers, finds citations for a text, and searches research grants.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You give PDF Vector a document, as a public link or as base64, and choose what you want: the text, an answer, or data. The answer comes back on the `success` output.

PDF Vector is paid in credits. The free plan gives 100 credits a month. What a call costs depends on the operation, the model and the number of pages; see [Credits](#credits).

### Key Features

- **Any file:** PDF, Word, Excel, PowerPoint, CSV, text, HTML and images (PNG, JPG, TIFF…), up to 50 MB
- **Text as Markdown:** Headings, lists and tables are kept, page by page if you want
- **Questions:** Ask in plain words, get the answer from the document
- **Data as JSON:** Describe the shape with a JSON Schema, get the data in that shape
- **Invoices, IDs and bank statements:** Models made for them, which return their fields and tables
- **Scans and handwriting:** The `pro` and `max` models read images and scans
- **Academic search:** Semantic Scholar, PubMed, arXiv, Google Scholar, ERIC, Europe PMC, OpenAlex and Crossref in one call
- **Papers:** Fetch by DOI or other id, read the full text, see who cites a paper, find similar papers
- **Grants:** Search Grants.gov, NIH RePORTER, CORDIS and UKRI

### Use Cases

- Turn the invoices of a mailbox into rows of a spreadsheet: number, date, total, currency
- Read the name, number and expiry date of an ID document during an onboarding
- Get the balances and the transactions of a bank statement
- Ask "what is the notice period?" about every new contract
- Turn reports into Markdown before you send them to an AI model or a knowledge base
- Watch new papers on a topic every week, or find sources for a paragraph

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Sign up at [app.pdfvector.com](https://app.pdfvector.com). Open **Overview**, choose **API**, then click **Create Key**, or copy the **Default** key.
2. Save the key as a Fusion secret.
3. Drag a **Manual Trigger**, a **PDF Vector** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **PDF Vector**, choose the secret in **API Key** with **Expression**. Keep **Operation** on `parseDocument` and **Document Type** on `document`.
5. Set **Document** to `https://pdfobject.com/pdf/sample.pdf` and **Model** to `nano`.
6. Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows the text of the file in `markdown`.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `parseDocument` | Turns a document into Markdown text; for invoices, IDs and bank statements, also into their fields | Document Type, Document, Model, Include Pages, Document ID, Callback URL |
| `askDocument` | Answers a question from a document | Document Type, Document, Question, Model, Document ID, Callback URL |
| `extractData` | Returns the data you describe, as JSON | Document Type, Document, Prompt, JSON Schema, Model, Document ID, Callback URL |
| `searchPapers` | Searches academic papers | Query, Databases, Limit, Offset, From Year, To Year, Fields |
| `fetchPapers` | Gets papers by their ids | Paper IDs, Fields |
| `parsePaper` | Reads the full text of a paper | Paper, Model, Include Pages |
| `findCitations` | Finds papers that back each sentence of a text | Text, Databases, Fields |
| `getPaperGraph` | Lists the papers that cite a paper, and the papers it cites | Paper, Citations Limit, Citations Offset, References Limit, References Offset, Fields |
| `findSimilarPapers` | Finds papers close to a paper | Paper, Limit, Include Edges, Fields |
| `searchGrants` | Searches research grants | Query, Grant Databases, Limit, Offset, Deadline From, Deadline To, Minimum Funding, Maximum Funding, Fields |
| `makeApiCall` | Calls any endpoint of the PDF Vector API | Path, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your PDF Vector API key. Use a Fusion secret |
| Operation | `operation` | `string` | ✅ Yes | `parseDocument` | One of the [operations](#operations) |
| Document Type | `documentType` | `string` | — | `document` | `document` (any file), `invoice`, `identity` (passport, ID card, driving licence) or `bankStatement` |
| Document | `document` | `string` | With `parseDocument`, `askDocument` and `extractData` | — | A public `http://` or `https://` link to the file, or its content as base64 (a `data:…;base64,` text works too). Up to 50 MB |
| Question | `question` | `string` | With `askDocument` | — | The question to answer from the document |
| Prompt | `prompt` | `string` | With `extractData` | — | What to take from the document, in plain words |
| JSON Schema | `schema` | `object` | With `extractData` | — | The shape of the data, as a JSON Schema, such as `{"type": "object", "properties": {"total": {"type": "number"}}}` |
| Model | `model` | `string` | — | `auto` | `auto` (PDF Vector picks), `nano` (cheapest, plain text), `mini` (tables), `pro` (scans, images, handwriting) or `max` (best). `parseDocument` of an invoice, ID or bank statement takes `auto`, `pro` or `max` |
| Include Pages | `includePages` | `boolean` | — | `false` | Also returns the text page by page in `pages` |
| Document ID | `documentId` | `string` | — | — | Your own id for the file. It comes back in the answer and in your usage page |
| Callback URL | `callbackUrl` | `string` | — | — | An `https://` address. When set, the node returns `{"status": "processing"}` at once, and PDF Vector sends the result to this address when it is ready, as a `POST` with the same JSON as the `success` output |
| Query | `query` | `string` | With `searchPapers` and `searchGrants` | — | Words to search for |
| Databases | `paperProviders` | `string` | — | `semantic-scholar` | Comma-separated: `semantic-scholar`, `pubmed`, `arxiv`, `google-scholar`, `eric`, `europe-pmc`, `openalex`, `crossref` |
| Grant Databases | `grantProviders` | `string` | — | all | Comma-separated: `grants-gov`, `nih-reporter`, `cordis`, `ukri` |
| Paper IDs | `paperIds` | `string` | With `fetchPapers` | — | Comma-separated ids, up to 100: DOI, PubMed, arXiv, Semantic Scholar, ERIC, Europe PMC or OpenAlex ids |
| Paper | `paper` | `string` | With `parsePaper`, `getPaperGraph` and `findSimilarPapers` | — | A paper id, such as `10.48550/arXiv.1706.03762` or `arXiv:1706.03762`. `parsePaper` also takes a link, such as `https://arxiv.org/abs/1706.03762` |
| Text | `paragraph` | `string` | With `findCitations` | — | The text that needs sources. Each sentence is searched |
| Limit | `limit` | `number` | — | see description | `searchPapers`: per database, 1 to 100, default 20. `searchGrants`: 1 to 50, default 10. `findSimilarPapers`: 1 to 100, default 30 |
| Offset | `offset` | `number` | — | `0` | Results to skip, for the next pages |
| From Year | `yearFrom` | `number` | — | — | Only papers published in or after this year |
| To Year | `yearTo` | `number` | — | — | Only papers published in or before this year |
| Citations Limit | `citationsLimit` | `number` | — | `100` | Citing papers to return, 0 to 1000 |
| Citations Offset | `citationsOffset` | `number` | — | `0` | Citing papers to skip |
| References Limit | `referencesLimit` | `number` | — | `100` | Cited papers to return, 0 to 1000 |
| References Offset | `referencesOffset` | `number` | — | `0` | Cited papers to skip |
| Include Edges | `includeEdges` | `boolean` | — | `false` | Also returns which papers cite which, to draw a graph |
| Deadline From | `deadlineFrom` | `string` | — | — | Only grants with a deadline on or after this date, such as `2026-01-01` |
| Deadline To | `deadlineTo` | `string` | — | — | Only grants with a deadline on or before this date |
| Minimum Funding | `fundingMin` | `number` | — | — | Only grants of at least this amount |
| Maximum Funding | `fundingMax` | `number` | — | — | Only grants of at most this amount |
| Fields | `fields` | `string` | — | all but `providerData` | Comma-separated fields to return. Papers: `doi`, `title`, `url`, `providerURL`, `authors`, `date`, `year`, `totalCitations`, `totalReferences`, `abstract`, `pdfURL`, `provider`, `providerData`. Grants: `sourceId`, `title`, `url`, `agency`, `program`, `description`, `eligibility`, `fundingAmountMin`, `fundingAmountMax`, `currency`, `deadlineDate`, `openDate`, `closeDate`, `grantType`, `region`, `keywords`, `piName`, `organizationName`, `provider`, `providerData` |
| Path | `path` | `string` | With `makeApiCall` | — | Path under `https://global.pdfvector.com/api`, such as `/academic/search`. The key is added for you |
| Method | `method` | `string` | — | `POST` | Every PDF Vector endpoint uses `POST` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON, such as `{"query": "transformers"}` |

The form only shows the fields of the selected operation. Lists such as **Databases** and **Paper IDs** also take a JSON array, such as `["arxiv", "pubmed"]`.

### Credits

| Operation | Credits |
|-----------|---------|
| `parseDocument` of a document, `parsePaper` | per page: `nano` 1, `mini` 2, `pro` 4, `max` 8 |
| `askDocument`, `extractData` of a document | per page: `nano` 2, `mini` 4, `pro` 8, `max` 16 |
| `parseDocument` of an invoice, ID or bank statement | per page: `pro` 6, `max` 10 |
| `askDocument`, `extractData` of an invoice, ID or bank statement | per page: `nano` 6, `mini` 10, `pro` 14, `max` 18 |
| `searchPapers`, `fetchPapers`, `searchGrants` | 2 |
| `findCitations` | 2 per sentence |
| `getPaperGraph` | 2 or more |
| `findSimilarPapers` | 3 |

The answers of document operations show the credits they used in `credits`. Your usage and the credits left are on [app.pdfvector.com](https://app.pdfvector.com/overview).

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
| `success` | `object` | The text, the answer, the data or the papers |
| `error` | `Error` | A missing or wrong field, a file PDF Vector cannot get or read, a refused key, or no credits left |

### Output Structure

**`parseDocument`** with **Include Pages** on

```json
{
  "markdown": "Fusion Test Report Project: Blue River Owner: Sara Test Budget: 12,500 EUR …",
  "pageCount": 1,
  "model": "nano",
  "credits": 1,
  "requestId": 345501,
  "documentId": "report-1",
  "pages": [
    { "pageNumber": 1, "markdown": "Fusion Test Report Project: Blue River …" }
  ]
}
```

With an invoice, ID or bank statement, `markdown` holds the fields as tables, and the answer also has the type of the document, such as `"documentType": "National ID Card"`.

**`askDocument`**

```json
{
  "markdown": "The invoice is due on December 31, 2026.",
  "pageCount": 1,
  "model": "nano",
  "credits": 6,
  "requestId": 345507
}
```

**`extractData`**

```json
{
  "data": { "invoiceNumber": "INV-2026-0042", "total": 480, "currency": "MAD" },
  "pageCount": 1,
  "model": "nano",
  "credits": 6,
  "requestId": 345508
}
```

**`searchPapers`** with **Fields** `title, doi, year, pdfURL`

```json
{
  "estimatedTotalResults": 749822,
  "results": [
    { "doi": "10.48550/arXiv.1706.03762", "title": "Attention is All you Need", "year": 2017, "pdfURL": "https://arxiv.org/pdf/1706.03762" }
  ]
}
```

**`fetchPapers`**

```json
{
  "results": [
    { "id": "10.48550/arXiv.1706.03762", "detectedProvider": "arxiv", "title": "Attention Is All You Need", "year": 2017 }
  ],
  "errors": []
}
```

An id that is not found goes in `errors`, such as `{ "id": "…", "error": "Publication not found", "code": "NOT_FOUND" }`; the others still come back in `results`.

**`parsePaper`**: the paper details (`title`, `url`, `pdfURL`, `detectedProvider`…) with `markdown`, `pageCount`, `model` and `credits`, like `parseDocument`.

**`findCitations`**

```json
{
  "results": [
    {
      "sentence": "Deep residual learning makes it easier to train very deep convolutional neural networks.",
      "citations": [
        { "score": 7, "doi": "10.3390/app12188972", "title": "Deep Residual Learning for Image Recognition: A Survey", "year": 2022 }
      ]
    }
  ],
  "sentenceCount": 1,
  "totalCitations": 1,
  "errors": []
}
```

**`getPaperGraph`** (shortened): `{ "paper": { … }, "citations": [ … ], "references": [ … ], "totalCitations": 213542, … }`. **`findSimilarPapers`** (shortened): `{ "seed": { … }, "results": [ { "publication": { "title": "…" }, "similarity": 1.45, "pageRank": 0.00003, "distance": 1 } ] }`. **`searchGrants`**: `{ "estimatedTotalResults": 3072, "results": [ { "title": "…", "url": "…" } ] }`.

With **Callback URL**: `{ "status": "processing" }`. **`makeApiCall`**: `{ "statusCode": 200, "headers": { … }, "body": { … } }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Invoice to a Spreadsheet Row

| Field | Value |
|-------|-------|
| Operation | `extractData` |
| Document Type | `invoice` |
| Document | the link or base64 of the invoice, from an earlier node |
| Prompt | `Get the invoice number, the date, the total and the currency.` |
| JSON Schema | `{"type": "object", "properties": {"invoiceNumber": {"type": "string"}, "date": {"type": "string"}, "total": {"type": "number"}, "currency": {"type": "string"}}}` |
| Model | `nano` |

`data` holds the four values, ready for a Google Sheets node.

### Example: Read an ID Document

| Field | Value |
|-------|-------|
| Operation | `parseDocument` |
| Document Type | `identity` |
| Document | the photo of the document, as base64 |
| Model | `pro` |

`markdown` lists the document number, names, date of birth and expiry date.

### Example: Ask About a Contract

| Field | Value |
|-------|-------|
| Operation | `askDocument` |
| Document | `https://example.com/contract.pdf` |
| Question | `What is the notice period?` |

### Example: New Papers on a Topic

| Field | Value |
|-------|-------|
| Operation | `searchPapers` |
| Query | `large language models in medicine` |
| Databases | `pubmed, arxiv` |
| Limit | `10` |
| From Year | `2026` |
| Fields | `title, doi, year, abstract, pdfURL` |

### Example: Grants Closing This Year

| Field | Value |
|-------|-------|
| Operation | `searchGrants` |
| Query | `water quality sensors` |
| Grant Databases | `cordis, ukri` |
| Deadline From | `2026-01-01` |
| Deadline To | `2026-12-31` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Turn a PDF into text
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **PDF Vector** | **API Key**: your secret, **Operation** `parseDocument`, **Document** `https://pdfobject.com/pdf/sample.pdf`, **Model** `nano` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows the text of the file in `markdown`.

### Common Patterns

- **Invoices from email:** Gmail Trigger (attachment) → PDF Vector (`extractData`, `invoice`) → Google Sheets
- **Onboarding:** Webhook (photo of the ID) → PDF Vector (`parseDocument`, `identity`, `pro`) → your CRM
- **Documents for AI:** Google Drive Trigger → PDF Vector (`parseDocument`) → an AI model with `markdown`
- **Paper watch:** Schedule → PDF Vector (`searchPapers`) → Slack
- **Chain papers:** PDF Vector (`searchPapers`) → PDF Vector (`fetchPapers` or `parsePaper` with the `doi` of a result)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### PDF Vector cannot get the file from the link

**Cause:** The link is not public, needs a login, or the site refuses PDF Vector's servers (`403 Forbidden`).

**Solution:** Open the link in a private browser window: it must download the file itself, not a web page. If the site refuses PDF Vector, download the file in an earlier node and give it to **Document** as base64.

#### The text of a scan or photo is empty or wrong

**Cause:** `nano` and `mini` read the text layer of a file. A scan or a photo has none.

**Solution:** Choose **Model** `pro` or `max`, or keep `auto`.

#### No credits left

**Cause:** The credits of the month are used.

**Solution:** The error says when the credits come back. You can also upgrade at [app.pdfvector.com/plan](https://app.pdfvector.com/plan). Use `nano` and short files to spend less. The usage page can take a few minutes to show the last calls, so the credits left there may be higher than the real number.

#### The node returns `{"status": "processing"}`

**Cause:** **Callback URL** is set. The result goes to that address, not to the `success` output.

**Solution:** Clear **Callback URL** to get the result in the workflow, or receive it with a Webhook node: PDF Vector sends a `POST` with the same JSON as the `success` output, such as `{"data": {…}, "credits": 6, "documentId": "…"}`. Set **Document ID** to know which file each result is for.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required. …` | **API Key** is empty | Choose the secret that holds your key |
| `PDF Vector API Error: 401 Invalid API key` | The key is wrong or deleted | Create a new key at [app.pdfvector.com](https://app.pdfvector.com/overview?tab=api) |
| `'document' is required: a link (https://…) to the file, or its content as base64.` | **Document** is empty | Give a link or the base64 of the file |
| `'document' must be a link (https://…) or base64 content.` | **Document** is neither | Give a full link, or the file as base64 |
| `'document' is larger than 50 MB. …` | The base64 file is too big | Give a link to the file |
| `PDF Vector API Error: 400 Failed to fetch document from URL: 404 Not Found` | The link gives no file | See [PDF Vector cannot get the file from the link](#pdf-vector-cannot-get-the-file-from-the-link) |
| `PDF Vector API Error: 400 Failed to fetch document from URL: 403 Forbidden. …` | The site refuses PDF Vector | Same as above |
| `Validation Error: Parse of an invoice takes Model auto, pro or max.` | `nano` or `mini` with `parseDocument` of an invoice, ID or bank statement | Choose `auto`, `pro` or `max` |
| `'question' is required.` | **Question** is empty | Write the question |
| `'schema' is required: a JSON Schema …` | **JSON Schema** is empty | Give the shape of the data |
| `'schema' must be a JSON object, …` | **JSON Schema** is not a JSON object | Check the JSON |
| `'paperProviders' has 'scopus'. Use: …` | A database name is wrong | Use the names in the message |
| `'limit' must be a whole number from 1 to 100.` | **Limit** is out of range | Use a number in the range |
| `'yearFrom' is after 'yearTo'.` | The years are swapped | Swap them |
| `'deadlineFrom' must be a date such as 2026-12-31.` | The date is in another format | Write the date as `YYYY-MM-DD` |
| `PDF Vector API Error: 404 Paper not found: Publication not found [NOT_FOUND]` | The paper id is wrong | Check the id, or search the paper first |
| `PDF Vector API Error: 402 Your workspace has used all 100 monthly credits. Credits reset on … [CREDITS_EXHAUSTED]` | No credits left | See [No credits left](#no-credits-left) |
| `PDF Vector network error: no answer in 5 minutes. …` | The file is long, or the model is slow | Set **Callback URL**, or choose `nano` |
| `PDF Vector API Error: 500 PDF Vector had a server problem. …` | A problem at PDF Vector | Try again in a few minutes |
| `'path' must be a path under https://global.pdfvector.com/api, …` | **Path** points to another site | Give a path such as `/academic/search` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [PDF Extractor](/docs/pdf-extractor) - Read the text of simple PDFs without credits
- [HTTP Request](/docs/http) - Download a file to give it as base64
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: parse, ask and extract for documents, invoices, IDs and bank statements; academic papers and grants; API calls |

<!-- /SECTION: changelog -->
