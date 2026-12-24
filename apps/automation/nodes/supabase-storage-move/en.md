---
node_id: "supabase-storage-move"
title: "Supabase Storage Move/Copy"
description: "Move, rename or copy a file inside a Supabase Storage bucket"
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
  - move
  - copy
  - action
related_nodes:
  - supabase-storage-list
  - supabase-storage-delete
  - supabase-storage-info
---

<!-- SECTION: header -->
# Supabase Storage Move/Copy

> **Category:** Data | **Type:** Action Node

Move, rename or copy a file inside a [Supabase Storage](https://supabase.com/docs/guides/storage) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Storage Move/Copy** node moves a file to a new path, which also renames it, or copies it to a new path and keeps the original. Both paths are in the same bucket.

### Key Features

- **Move:** change a file's folder or name
- **Copy:** duplicate a file to a new path
- **Any folder depth:** folders in the new path are created as needed

### Use Cases

- Move processed uploads from `inbox/` to `done/`
- Rename a file after a review
- Keep a backup copy before changing a file
- Archive files by date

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
| `operation` | `enum` | ❌ No | `move` | `move` or `copy` |
| `fromPath` | `string` | ✅ Yes | — | Current path of the file, e.g. `inbox/invoice.pdf` |
| `toPath` | `string` | ✅ Yes | — | New path, e.g. `done/2026/invoice.pdf` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the storage policies of the bucket apply. The service role key bypasses them: keep it in a secret.

File paths are relative to the bucket, without the bucket name, e.g. `users/42/avatar.png`.

The new path must be free: Supabase does not overwrite an existing file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the move or copy. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Supabase's response: a message for `move`, the new path for `copy` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`move`)

```json
{ "message": "Successfully moved" }
```

### Output Example (`copy`)

```json
{ "path": "avatars/backup/avatar1.png" }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Move a Processed File

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "uploads",
  "operation": "move",
  "fromPath": "inbox/{{input.fileName}}",
  "toPath": "done/{{input.fileName}}"
}
```

### Example: Make a Backup Copy

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "bucketId": "avatars",
  "operation": "copy",
  "fromPath": "public/avatar1.png",
  "toPath": "backup/avatar1.png"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Copy a file with Supabase Storage Move/Copy
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Storage Move/Copy** copies `public/avatar1.png` to `backup/avatar1.png` in the `avatars` bucket.
3. **Log** shows Supabase's response.

Set `host`, a key, and a bucket and paths of your project before running it.

### Common Patterns

- **Inbox processing:** [Supabase Storage List](/docs/supabase-storage-list) (`inbox`) → process → Supabase Storage Move/Copy (`done/`)
- **Backup before delete:** Supabase Storage Move/Copy (`copy`) → [Supabase Storage Delete](/docs/supabase-storage-delete)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: Bucket not found`

**Cause:** `bucketId` is wrong.

**Solution:** Use the bucket name shown in **Storage** in the Supabase dashboard.

#### `Supabase error: Object not found`

**Cause:** No file at `fromPath`, or, with the anon key, the bucket's policies hide it.

**Solution:** Check the path with [Supabase Storage List](/docs/supabase-storage-list).

#### `Supabase error: The resource already exists`

**Cause:** A file already exists at `toPath`.

**Solution:** Choose another `toPath`, or delete the existing file first.

#### `Supabase error: new row violates row-level security policy`

**Cause:** With the anon key, the bucket's policies do not allow this change.

**Solution:** Add insert and update policies on `storage.objects`, or use the service role key.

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
- [Supabase Storage Delete](/docs/supabase-storage-delete) - Delete files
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
