---
node_id: "supabase-storage-upload"
title: "Supabase Storage Upload"
description: "Upload text, base64 content or a file from a URL to a Supabase Storage bucket"
category: "data"
subcategory: "storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - supabase
  - storage
  - files
  - upload
  - action
related_nodes:
  - supabase-storage-get-url
  - supabase-storage-list
  - supabase-storage-info
---

<!-- SECTION: header -->
# Supabase Storage Upload

> **Category:** Data | **Type:** Action Node

Upload a file to a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Upload** node saves a file in a bucket. The content can be text, base64, the file at a URL, or the incoming data. It returns the path of the new file.

### Key Features

- **Four content sources:** text, base64, a URL, or the incoming data
- **Overwrite option:** replace a file at the same path with `upsert`
- **Content type and cache control:** set how the file is served
- **Custom metadata:** attach your own key-value pairs

### Use Cases

- Save a generated report, CSV or JSON export
- Copy an image or PDF from a URL into your bucket
- Store a file received as base64 from an API or an email
- Keep a JSON snapshot of the workflow data

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection and Bucket

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `serviceRole` | `string` | One of the two keys | `""` | Service role key of the project |
| `anonKey` | `string` | One of the two keys | `""` | Anon (public) key of the project. Used first when both keys are set |
| `bucketId` | `string` | ✅ Yes | — | Name of the storage bucket, e.g. `reports` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

### File

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filePath` | `string` | ✅ Yes | — | Path of the new file in the bucket, without the bucket name, e.g. `reports/2026-12.csv` |
| `fileContentType` | `enum` | ❌ No | `text` | Where the content comes from: `text`, `base64`, `url` or `binary` |
| `fileContent` | `string` | ❌ No | `""` | With `text`: the text to save. With `base64`: the content in base64 |
| `fileUrl` | `string` | ❌ No | `""` | With `url`: address of the file to download and upload |

| `fileContentType` | Content uploaded |
|-------------------|------------------|
| `text` | `fileContent`. When it is empty, the incoming data: as is for a string, as JSON for an object |
| `base64` | `fileContent`, decoded from base64 |
| `url` | The file downloaded from `fileUrl` |
| `binary` | The incoming data as is, when a previous node outputs binary data |

### Upload Options

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `upsert` | `boolean` | ❌ No | `false` | Replace the file when one already exists at `filePath` |
| `contentType` | `string` | ❌ No | `""` | MIME type, e.g. `application/pdf`, `image/png`, `text/csv` |
| `cacheControl` | `string` | ❌ No | `""` | Cache time in seconds for the file's URL, e.g. `3600` |
| `metadata` | `string` | ❌ No | `""` | Custom metadata as a JSON object, e.g. `{"source": "fusion"}`. Plain text is saved as `{"description": "<text>"}` |

Set `contentType` so browsers open the file correctly. Without it, Supabase uses `text/plain` for text and the type of the downloaded file for `url`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the upload. With `text` and an empty `fileContent`, or with `binary`, it is the content to save |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ path, id, fullPath }` of the uploaded file |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "path": "exports/contacts.csv",
  "id": "3b1f5c2e-8a4d-4f7b-9c1e-2d6a7b8c9d0e",
  "fullPath": "reports/exports/contacts.csv"
}
```

`fullPath` starts with the bucket name. Pass `path` to [Supabase Storage Get URL](/docs/supabase-storage-get-url) to get a link.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Save a CSV

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "reports",
  "filePath": "exports/contacts.csv",
  "fileContentType": "text",
  "fileContent": "name,email\nAda Lovelace,ada@example.com",
  "contentType": "text/csv",
  "upsert": true
}
```

### Example: Copy an Image from a URL

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "filePath": "users/{{input.userId}}/avatar.jpg",
  "fileContentType": "url",
  "fileUrl": "{{input.pictureUrl}}",
  "contentType": "image/jpeg",
  "upsert": true
}
```

### Example: Save a Base64 PDF

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "invoices",
  "filePath": "2026/invoice-1042.pdf",
  "fileContentType": "base64",
  "fileContent": "{{input.pdfBase64}}",
  "contentType": "application/pdf",
  "metadata": "{\"orderId\": \"1042\"}"
}
```

### Example: Save the Incoming Data as JSON

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "snapshots",
  "filePath": "orders/latest.json",
  "fileContentType": "text",
  "contentType": "application/json",
  "upsert": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Upload a file with Supabase Storage Upload
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Upload** saves a small text file at `fusion/hello.txt` in the `documents` bucket, replacing it if it exists.
3. **Log** shows the path of the file.

Set `host`, a key, and a bucket of your project before running it.

### Common Patterns

- **Report:** Schedule → build a CSV in a Function → Supabase Storage Upload → [Supabase Storage Get URL](/docs/supabase-storage-get-url) → Slack
- **Mirror a file:** Webhook (file URL) → Supabase Storage Upload (`url`)
- **Attachment:** email trigger (base64 attachment) → Supabase Storage Upload (`base64`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### `Supabase error: The resource already exists`

**Cause:** A file already exists at `filePath`.

**Solution:** Set `upsert: true` to replace it, or choose another path.

#### `Supabase error: new row violates row-level security policy`

**Cause:** With the anon key, the bucket's policies do not allow the upload.

**Solution:** Add an insert policy on `storage.objects` (and an update policy for `upsert`), or use the service role key.

#### `Failed to fetch file from URL: ...`

**Cause:** The file at `fileUrl` could not be downloaded.

**Solution:** Check that the URL is public and reachable.

#### `Supabase error: The object exceeded the maximum allowed size` / `mime type ... is not supported`

**Cause:** The bucket limits the file size or the allowed types.

**Solution:** Change the bucket's limits in **Storage → bucket settings**, or set the right `contentType`.

#### `Supabase serviceRole or anonKey is required`

**Cause:** Both keys are empty.

**Solution:** Set `anonKey` or `serviceRole`, copied from **Project Settings → API**.

#### `Supabase error: Invalid API key`

**Cause:** The key is wrong or belongs to another project than `host`.

**Solution:** Copy the key from the same project as `host`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Supabase Storage Get URL](/docs/supabase-storage-get-url) - Get a public or signed URL
- [Supabase Storage List](/docs/supabase-storage-list) - List files in a bucket
- [Supabase Storage Info](/docs/supabase-storage-info) - Check if a file exists
- [Supabase Storage Download](/docs/supabase-storage-download) - Download a file
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
