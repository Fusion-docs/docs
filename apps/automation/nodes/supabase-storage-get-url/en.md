---
node_id: "supabase-storage-get-url"
title: "Supabase Storage Get URL"
description: "Get a public URL or a time-limited signed URL for a file in Supabase Storage"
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
  - url
  - action
related_nodes:
  - supabase-storage-download
  - supabase-storage-list
  - supabase-storage-info
---

<!-- SECTION: header -->
# Supabase Storage Get URL

> **Category:** Data | **Type:** Action Node

Get a link to a file in a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Get URL** node builds a link to a file: a permanent public URL for public buckets, or a signed URL that expires after a chosen time, for private buckets.

### Key Features

- **Public URLs:** permanent links for files in public buckets
- **Signed URLs:** temporary links to files in private buckets
- **Expiry:** choose how long a signed URL stays valid

### Use Cases

- Send a download link by email or Slack instead of the file
- Show an image stored in Supabase on a web page
- Share a private report for one hour
- Pass a file URL to an API that downloads it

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
| `urlType` | `enum` | ❌ No | `public` | `public`: permanent URL, for public buckets. `signed`: URL that expires |
| `expiresIn` | `number` | ❌ No | `3600` | With `signed`: validity in seconds, e.g. `3600` for one hour |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

A public URL is built without a request to Supabase: it only works when the bucket is public. For a private bucket, use `signed`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the call. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ publicUrl }` for `public`, `{ signedUrl }` for `signed` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`public`)

```json
{
  "publicUrl": "https://abcdefghijkl.supabase.co/storage/v1/object/public/avatars/public/avatar1.png"
}
```

### Output Example (`signed`)

```json
{
  "signedUrl": "https://abcdefghijkl.supabase.co/storage/v1/object/sign/reports/2026-12.pdf?token=eyJhbGciOi..."
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Public URL of an Image

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "filePath": "users/{{input.userId}}/avatar.png",
  "urlType": "public"
}
```

### Example: Link Valid for 24 Hours

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "reports",
  "filePath": "monthly/2026-12.pdf",
  "urlType": "signed",
  "expiresIn": 86400
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a file URL with Supabase Storage Get URL
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Get URL** builds the public URL of `public/avatar1.png` in the `avatars` bucket.
3. **Log** shows the URL.

Set `host`, a key, and a public bucket and file path of your project before running it.

### Common Patterns

- **Share a report:** Supabase Storage Get URL (`signed`) → Slack or email with the link
- **Check then link:** [Supabase Storage Info](/docs/supabase-storage-info) → Supabase Storage Get URL

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### The public URL returns an error in the browser

**Cause:** The bucket is private, or the path is wrong.

**Solution:** Make the bucket public in **Storage**, or use `urlType: signed`. Check the path with [Supabase Storage List](/docs/supabase-storage-list).

#### `Supabase error: Object not found` (signed)

**Cause:** No file at `filePath`, or, with the anon key, the bucket's policies hide it.

**Solution:** Check the path, add a select policy on `storage.objects`, or use the service role key.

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

- [Supabase Storage Download](/docs/supabase-storage-download) - Download a file
- [Supabase Storage Info](/docs/supabase-storage-info) - Check if a file exists
- [Supabase Storage List](/docs/supabase-storage-list) - List files in a bucket
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
