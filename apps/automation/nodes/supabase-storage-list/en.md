---
node_id: "supabase-storage-list"
title: "Supabase Storage List"
description: "List the files and folders of a Supabase Storage bucket"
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
  - list
  - action
related_nodes:
  - supabase-storage-info
  - supabase-storage-download
  - supabase-storage-delete
---

<!-- SECTION: header -->
# Supabase Storage List

> **Category:** Data | **Type:** Action Node

List the files and folders in a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage List** node lists the content of one folder of a bucket, with optional search, sorting and pagination. It returns files and sub-folders.

### Key Features

- **One folder at a time:** the bucket root or any folder
- **Search:** keep only names that start with a text
- **Sorting:** by name, date or other columns
- **Pagination:** `limit` and `offset`

### Use Cases

- Find the files uploaded today
- Process every file of a folder
- Check what a user has uploaded
- Clean up old files with Storage Delete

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
| `path` | `string` | ❌ No | `""` | Folder to list, e.g. `users/42`. Empty lists the bucket root |
| `search` | `string` | ❌ No | `""` | Only names that start with this text |
| `limit` | `number` | ❌ No | `100` | Maximum number of items |
| `offset` | `number` | ❌ No | `0` | Number of items to skip |
| `sortBy.column` | `string` | ❌ No | `name` | `name`, `created_at`, `updated_at` or `last_accessed_at` |
| `sortBy.order` | `enum` | ❌ No | `asc` | `asc` or `desc` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the listing. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | Files and folders. Folders have `id: null` and no `metadata` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  { "name": "archive", "id": null, "updated_at": null, "created_at": null, "last_accessed_at": null, "metadata": null },
  {
    "name": "avatar.png",
    "id": "3b1f5c2e-8a4d-4f7b-9c1e-2d6a7b8c9d0e",
    "updated_at": "2026-12-20T10:15:00.000Z",
    "created_at": "2026-12-20T10:15:00.000Z",
    "last_accessed_at": "2026-12-20T10:15:00.000Z",
    "metadata": { "size": 48213, "mimetype": "image/png", "eTag": "\"d41d8cd98f00b204\"", "cacheControl": "max-age=3600" }
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List a User's Folder

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "path": "users/{{input.userId}}"
}
```

### Example: Newest Files First

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "path": "uploads",
  "limit": 20,
  "sortBy": { "column": "created_at", "order": "desc" }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List files with Supabase Storage List
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage List** lists up to 20 items at the root of the `avatars` bucket.
3. **Log** shows the files and folders.

Set `host`, a key, and a bucket of your project before running it.

### Common Patterns

- **Process a folder:** Supabase Storage List → Loop → [Supabase Storage Download](/docs/supabase-storage-download)
- **Cleanup:** Supabase Storage List → Function (old files) → [Supabase Storage Delete](/docs/supabase-storage-delete)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### The output is an empty array

**Cause:** The folder is empty or does not exist, or, with the anon key, the bucket's policies hide the files.

**Solution:** Check `path` (no leading `/`, no bucket name). With the anon key, add a select policy on `storage.objects`, or use the service role key.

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

- [Supabase Storage Info](/docs/supabase-storage-info) - Check if a file exists
- [Supabase Storage Download](/docs/supabase-storage-download) - Download a file
- [Supabase Storage Get URL](/docs/supabase-storage-get-url) - Get a public or signed URL
- [Supabase Storage Delete](/docs/supabase-storage-delete) - Delete files
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
