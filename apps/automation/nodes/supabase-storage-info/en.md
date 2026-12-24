---
node_id: "supabase-storage-info"
title: "Supabase Storage Info"
description: "Check if a file exists in Supabase Storage and get its metadata"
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
  - metadata
  - action
related_nodes:
  - supabase-storage-list
  - supabase-storage-download
  - supabase-storage-get-url
---

<!-- SECTION: header -->
# Supabase Storage Info

> **Category:** Data | **Type:** Action Node

Check if a file exists in a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket and read its metadata.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Info** node looks for a file in a bucket. It returns `exists` and the file's metadata: size, type, dates and more.

### Key Features

- **Exists check:** `exists` is `true` or `false`, never an error for a missing file
- **Metadata:** size, MIME type, eTag, cache control and dates

### Use Cases

- Skip an upload when the file is already there
- Check a file's size or type before processing it
- Verify that a generated file was saved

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
| `filePath` | `string` | ✅ Yes | — | Path of the file, e.g. `users/42/avatar.png` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the check. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ exists, metadata }`. `metadata` is `null` when the file is not found |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "exists": true,
  "metadata": {
    "name": "avatar.png",
    "id": "3b1f5c2e-8a4d-4f7b-9c1e-2d6a7b8c9d0e",
    "updated_at": "2026-12-20T10:15:00.000Z",
    "created_at": "2026-12-20T10:15:00.000Z",
    "last_accessed_at": "2026-12-20T10:15:00.000Z",
    "metadata": {
      "size": 48213,
      "mimetype": "image/png",
      "eTag": "\"d41d8cd98f00b204\"",
      "cacheControl": "max-age=3600",
      "lastModified": "2026-12-20T10:15:00.000Z",
      "contentLength": 48213,
      "httpStatusCode": 200
    }
  }
}
```

When the file is not found: `{ "exists": false, "metadata": null }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check a User's Avatar

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "filePath": "users/{{input.userId}}/avatar.png"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check a file with Supabase Storage Info
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Info** looks for `public/avatar1.png` in the `avatars` bucket.
3. **Log** shows `exists` and the metadata.

Set `host`, a key, and a bucket and file path of your project before running it.

### Common Patterns

- **Upload once:** Supabase Storage Info → Function (`exists` is `false`) → upload
- **Check then share:** Supabase Storage Info → [Supabase Storage Get URL](/docs/supabase-storage-get-url)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### `exists` is `false` for a file that is there

**Cause:** The path is not the file's full path in the bucket, or, with the anon key, the bucket's policies hide it.

**Solution:** Use the full path without the bucket name and without a leading `/`. With the anon key, add a select policy on `storage.objects`, or use the service role key.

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
- [Supabase Storage Download](/docs/supabase-storage-download) - Download a file
- [Supabase Storage Get URL](/docs/supabase-storage-get-url) - Get a public or signed URL
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
