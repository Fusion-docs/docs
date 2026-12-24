---
node_id: "supabase-storage-delete"
title: "Supabase Storage Delete"
description: "Delete one or more files from a Supabase Storage bucket"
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
  - delete
  - action
related_nodes:
  - supabase-storage-list
  - supabase-storage-move
  - supabase-storage-info
---

<!-- SECTION: header -->
# Supabase Storage Delete

> **Category:** Data | **Type:** Action Node

Delete files from a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Delete** node deletes one or more files of a bucket in one call. It returns the files that were deleted.

### Key Features

- **Several files at once:** paths separated by commas, or a JSON array
- **Deleted files in the output:** see what was removed

### Use Cases

- Remove a user's files when the account is deleted
- Clean up temporary files after processing
- Delete old exports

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
| `filePaths` | `string` | ✅ Yes | — | Paths of the files to delete, separated by commas (`a.png, b.png`) or as a JSON array (`["a.png","b.png"]`) |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

Paths that match no file are skipped without an error. Folders are not deleted: delete the files inside them.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the delete. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The deleted files, with their metadata. An empty array when no path matched |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  {
    "name": "temp/export-1.csv",
    "bucket_id": "exports",
    "id": "3b1f5c2e-8a4d-4f7b-9c1e-2d6a7b8c9d0e",
    "created_at": "2026-12-20T10:15:00.000Z",
    "updated_at": "2026-12-20T10:15:00.000Z",
    "metadata": { "size": 1024, "mimetype": "text/csv" }
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete One File

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "filePaths": "users/{{input.userId}}/avatar.png"
}
```

### Example: Delete Several Files

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "exports",
  "filePaths": "[\"temp/export-1.csv\", \"temp/export-2.csv\"]"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete a file with Supabase Storage Delete
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Delete** deletes `backup/avatar1.png` from the `avatars` bucket.
3. **Log** shows the deleted files.

Set `host`, a key, and a bucket and file path of your project before running it. The files are deleted for good.

### Common Patterns

- **Cleanup:** [Supabase Storage List](/docs/supabase-storage-list) → Function (old files, joined with commas) → Supabase Storage Delete
- **Account removal:** [Supabase Delete](/docs/supabase-delete) (user row) → Supabase Storage Delete (user files)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### The output is an empty array

**Cause:** No file matched the paths, or, with the anon key, the bucket's policies hide them.

**Solution:** Check the paths with [Supabase Storage List](/docs/supabase-storage-list): full path, no bucket name, no leading `/`. With the anon key, add a delete policy on `storage.objects`, or use the service role key.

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
- [Supabase Storage Move/Copy](/docs/supabase-storage-move) - Move or copy a file
- [Supabase Storage Info](/docs/supabase-storage-info) - Check if a file exists
- [Supabase Delete](/docs/supabase-delete) - Delete rows
- [Supabase Storage docs](https://supabase.com/docs/guides/storage) - Buckets, policies and file paths

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
