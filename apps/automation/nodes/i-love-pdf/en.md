---
node_id: "i-love-pdf"
title: "iLovePDF"
description: "Merge, split, compress, convert, OCR, watermark, number, protect, repair and validate PDF files from public URLs with the iLovePDF API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ilovepdf
  - pdf
  - documents
  - ocr
  - conversion
related_nodes:
  - http-request
  - pdf-extractor
  - google-drive-file
---

<!-- SECTION: overview -->
# iLovePDF

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Process PDF files with the **iLovePDF API** (iLoveAPI). Give one or more **public file URLs**, choose a **tool**, and the node runs the whole iLovePDF task: authentication, start, upload, process. It returns the **download link** of the result.

| Tool | What it does |
|------|--------------|
| `merge` | Merge several PDFs into one, in the order of the URLs. |
| `split` | Split a PDF by page ranges, or remove pages. |
| `compress` | Reduce the size of PDFs. |
| `pdfjpg` | Convert PDF pages to JPG images (or extract the images inside). |
| `imagepdf` | Convert images to a PDF. |
| `officepdf` | Convert Word, Excel, PowerPoint (and other Office) files to PDF. |
| `pdfocr` | Make scanned PDFs searchable (text recognition). |
| `watermark` | Add a text watermark. |
| `pagenumber` | Add page numbers. |
| `rotate` | Rotate pages. |
| `protect` | Add a password to PDFs. |
| `unlock` | Remove the security of PDFs. |
| `validatepdfa` | Check if PDFs follow the PDF/A standard. |
| `repair` | Repair damaged PDFs. |

### Use Cases

- **Reports:** Merge generated PDFs (invoice, terms, annex) into one file before sending it.
- **Archiving:** Compress and OCR scanned documents so they are small and searchable.
- **Conversion:** Turn uploaded Word or Excel files into PDF.
- **Branding:** Add a `CONFIDENTIAL` watermark or page numbers to documents.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `publicKey` | `string` | Yes | **Project public key** of your iLovePDF developer project. |

Get it on **developer.ilovepdf.com** (iLoveAPI) **→ Projects → your project → Public key**. The node exchanges it for a token on each run. Each processed file uses credits of the project.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tool` | `enum` | Yes | One of the tools above. Default: `merge`. |
| `fileUrls` | `string` | Yes | Comma-separated **public** URLs of the files, e.g. `https://example.com/a.pdf, https://example.com/b.pdf`. iLovePDF downloads them itself, so they must be reachable without login. |
| `splitMode` | `enum` | `split` | `ranges` (default) or `remove_pages`, see **Split**. |
| `ranges` | `string` | `split` | Pages to keep or remove, e.g. `1-3,5,8-10`. |
| `compressionLevel` | `enum` | `compress` | `extreme` (smallest, lowest quality), `recommended` (default) or `low` (best quality). |
| `password` | `string` | `protect` | Password needed to open the protected PDF. |
| `watermarkText` | `string` | `watermark` | Text of the watermark. Default `Watermark`. |
| `advancedParams` | `string` (JSON) | No | Extra iLovePDF process parameters as a JSON object, e.g. `{"dpi": 300}`. They are added to the request and override the fields above. |

### Tool options

#### Split

| `splitMode` | Fields | Result |
|-------------|--------|--------|
| `ranges` | `ranges`, e.g. `1-3,4-6` | One PDF per range (in a ZIP when there are several). Add `{"merge_after": true}` in `advancedParams` to get one PDF with the chosen pages. |
| `remove_pages` | `advancedParams`: `{"remove_pages": "2,5-7"}` | The PDF without these pages. |

To split every N pages, use `advancedParams`: `{"split_mode": "fixed_range", "fixed_range": 2}`.

#### PDF to JPG

The output is **JPG**. Default: one image per page (`pages`). To get the images contained in the PDF instead, use `advancedParams`: `{"pdfjpg_mode": "extract"}`. Change the resolution with `{"dpi": 300}` (24 to 500, default 150).

#### OCR

The default language is English. For other languages, use `advancedParams` with up to 3 codes: `{"ocr_languages": ["fra", "ara"]}`.

#### Watermark and page numbers

- Watermark text options in `advancedParams`, e.g. `{"font_size": 40, "transparency": 50, "rotation": 45, "vertical_position": "middle"}`.
- Page numbers: the text can use `{n}` (page number) and `{p}` (total), e.g. `{"text": "Page {n} of {p}"}`.

#### Protect

`password` is the password to open the file. Add `{"owner_password": "..."}` in `advancedParams` to also restrict permissions (printing, copying...).

#### Validate PDF/A

Default conformance: `pdfa-2b`. Choose another with `{"conformance": "pdfa-1b"}`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a file URL) in `fileUrls` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The task result (see below). |
| `error` | `Error` | `iLovePDF API Error (<status>): <message>` (bad key, file URL not reachable, wrong parameter, no credits), `Failed to authenticate with iLovePDF. Check Public Key.` or `Invalid JSON in Advanced Params`. |

### Output Example

```json
{
  "success": true,
  "tool": "merge",
  "taskId": "g27d4mrsg3ztmnzAgm5d3njAg75k1pv4q1hZ",
  "downloadUrl": "https://api11.ilovepdf.com/v1/download/g27d4mrsg3ztmnzAgm5d3njAg75k1pv4q1hZ",
  "fileSize": 482113,
  "outputFilename": "merged.pdf"
}
```

| Field | Description |
|-------|-------------|
| `taskId` | ID of the iLovePDF task. |
| `downloadUrl` | Link to the result file (a PDF, an image, or a ZIP when there are several output files). |
| `fileSize` | Size of the input files, in bytes. |
| `outputFilename` | Name of the result file, e.g. `merged.pdf` or `output.zip`. |

### Downloading the result

The download link needs an iLovePDF token by default. Two ways to get the file:

1. **Open download (simplest):** in your iLovePDF project settings, enable **Allow access to /download resource without Authentication needed**. Then `downloadUrl` works directly, e.g. in an **HTTP Request** node.
2. **With a token:** call `POST https://api.ilovepdf.com/v1/auth` with `{"public_key": "<your key>"}` (e.g. with an **HTTP Request** node), then `GET downloadUrl` with the header `Authorization: Bearer <token>`. Tokens are valid for 1 hour.

> With option 1, anyone who knows the task ID can download the file: use it only for non-sensitive files.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Process PDFs with iLovePDF
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **iLovePDF Node:** Runs the selected tool on the files.
3. **Log Node:** Displays the download link.

### Example Configurations

#### Merge two PDFs

```json
{
  "publicKey": "{{ secrets.ILOVEPDF_PUBLIC_KEY }}",
  "tool": "merge",
  "fileUrls": "https://example.com/invoice.pdf, https://example.com/terms.pdf"
}
```

#### Compress a PDF

```json
{
  "publicKey": "{{ secrets.ILOVEPDF_PUBLIC_KEY }}",
  "tool": "compress",
  "fileUrls": "{{ input.fileUrl }}",
  "compressionLevel": "recommended"
}
```

#### Keep pages 1 to 3 in one file

```json
{
  "publicKey": "{{ secrets.ILOVEPDF_PUBLIC_KEY }}",
  "tool": "split",
  "fileUrls": "https://example.com/report.pdf",
  "splitMode": "ranges",
  "ranges": "1-3",
  "advancedParams": "{\"merge_after\": true}"
}
```

#### OCR a French scan

```json
{
  "publicKey": "{{ secrets.ILOVEPDF_PUBLIC_KEY }}",
  "tool": "pdfocr",
  "fileUrls": "https://example.com/scan.pdf",
  "advancedParams": "{\"ocr_languages\": [\"fra\"]}"
}
```

#### Add a watermark

```json
{
  "publicKey": "{{ secrets.ILOVEPDF_PUBLIC_KEY }}",
  "tool": "watermark",
  "fileUrls": "https://example.com/contract.pdf",
  "watermarkText": "CONFIDENTIAL"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the public key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Files are sent to iLovePDF for processing: check that your rules allow it for confidential documents.
- `fileUrls` must be public: prefer short-lived signed links (e.g. from cloud storage) over permanent public links.
- If you enable download without authentication, task IDs become enough to download results: do not log or share them.
- Passwords set in `password` or `advancedParams` are stored in the workflow: put them in **Secrets**.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `iLovePDF API Error (401): ...` / `Failed to authenticate with iLovePDF. Check Public Key.`
- **Cause:** Wrong public key, or the secret key was pasted instead.
- **Solution:** Copy the **public** key of the project.

#### `iLovePDF API Error (400): ...` on upload
- **Cause:** A file URL cannot be downloaded by iLovePDF (private, needs login, wrong link).
- **Solution:** Open the URL in a private browser window: it must download the file directly.

#### `iLovePDF API Error (400): ... WrongPassword ...`
- **Cause:** The file is password-protected and the password is missing or wrong.
- **Solution:** Use a file without password, or give the right password.

#### `iLovePDF API Error (400): ...` on process
- **Cause:** A tool parameter is missing or not valid (e.g. `remove_pages` mode without the pages, wrong ranges, wrong file type for the tool).
- **Solution:** Check the **Tool options** and the file type: `officepdf` needs Office files, `imagepdf` needs images, the others need PDFs.

#### `iLovePDF API Error (401)` when opening `downloadUrl`
- **Cause:** Downloads need a token by default.
- **Solution:** See **Downloading the result**.

#### `Invalid JSON in Advanced Params`
- **Cause:** `advancedParams` is not valid JSON (single quotes, trailing comma).
- **Solution:** Use double quotes, e.g. `{"dpi": 300}`.

#### `iLovePDF API Error (402/429): ...`
- **Cause:** No credits left on the project, or too many requests.
- **Solution:** Check the plan and usage on the iLoveAPI dashboard.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: 14 tools, tool options, download of the result |

<!-- /SECTION: changelog -->
