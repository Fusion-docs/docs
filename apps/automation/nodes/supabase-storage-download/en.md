---
node_id: "supabase-storage-download"
title: "Supabase Storage Download"
description: "Download a file from Supabase Storage as base64"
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
  - download
  - action
related_nodes:
  - supabase-storage-list
  - supabase-storage-get-url
  - supabase-storage-info
---

<!-- SECTION: header -->
# Supabase Storage Download

> **Category:** Data | **Type:** Action Node

Download a file from a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Download** node downloads a file and returns its content as a base64 string, with its MIME type and size. It works with public and private buckets.

### Key Features

- **Any file type:** images, PDFs, CSV, JSON and more
- **Base64 output:** ready to attach to an email or send to another API
- **Private buckets:** downloads with the project's keys, no URL needed

### Use Cases

- Attach a stored file to an email
- Send an image to an AI vision model
- Parse a CSV or JSON file in a Function node
- Copy a file to another service

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `serviceRole` | `string` | One of the two keys | `""` | Service role key of the project |
| `anonKey` | `string` | One of the two keys | `""` | Anon (public) key of the project. Used first when both keys are set |
| `bucketId` | `string` | ✅ Yes | — | Name of the storage bucket, e.g. `avatars` |
| `filePath` | `string` | ✅ Yes | — | Path of the file, e.g. `reports/2026-12.pdf` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the download. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ data, contentType, size }`: content in base64, MIME type and size in bytes |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "data": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
  "contentType": "image/png",
  "size": 70
}
```

To read a text file in a Function node: `Buffer.from(input.data, "base64").toString("utf-8")`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Download a Report

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "reports",
  "filePath": "monthly/{{input.month}}.pdf"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Download a file with Supabase Storage Download
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Download** downloads `public/avatar1.png` from the `avatars` bucket.
3. **Log** shows the base64 content, MIME type and size.

Set `host`, a key, and a bucket and file path of your project before running it.

### Common Patterns

- **Email attachment:** Supabase Storage Download → email node (attachment from `data`)
- **Parse a file:** Supabase Storage Download → Function (decode base64, parse CSV)
- **Process a folder:** [Supabase Storage List](/docs/supabase-storage-list) → Loop → Supabase Storage Download

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### `Supabase error: Object not found`

**Cause:** No file at `filePath`, or, with the anon key, the bucket's policies hide it.

**Solution:** Check the path with [Supabase Storage List](/docs/supabase-storage-list). With the anon key, add a select policy on `storage.objects`, or use the service role key.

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

- [Supabase Storage List](/docs/supabase-storage-list) - List files in a bucket
- [Supabase Storage Get URL](/docs/supabase-storage-get-url) - Get a public or signed URL
- [Supabase Storage Info](/docs/supabase-storage-info) - Check if a file exists
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
