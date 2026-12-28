---
node_id: "dropbox"
title: "Dropbox"
description: "List, search, create, copy, move and delete Dropbox files and folders, and read the content of a file."
category: "Storage & Files"
subcategory: "Cloud Drives"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - dropbox
  - files
  - folders
  - storage
  - cloud-drive
related_nodes:
  - schedule-trigger
  - split-out
  - if-else
---

<!-- SECTION: header -->
# Dropbox

> **Category:** Storage & Files | **Subcategory:** Cloud Drives | **Type:** Action Node

Manage the files and folders of a Dropbox account. You need a Dropbox account and an access token.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[Dropbox](https://www.dropbox.com) stores files online. The **Dropbox** node works on those files and folders from a workflow.

### Use Cases

- List the new files of a folder every morning
- Move a file to an archive folder once it is processed
- Read the content of a file and use it in the next nodes

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an Access Token

1. Open the [Dropbox App Console](https://www.dropbox.com/developers/apps) and click **Create app**.
2. Choose **Scoped access**, then **App folder**. The node will only see the folder of this app, not your whole Dropbox.
3. Open the **Permissions** tab, tick the four permissions below, and save.
4. Open the **Settings** tab and generate the token under **Generated access token**.
5. Paste it into `accessToken`.

| Permission | Needed to |
|------------|-----------|
| `files.metadata.read` | List and search |
| `files.metadata.write` | Change file and folder information |
| `files.content.read` | Read a file |
| `files.content.write` | Create, copy, move, delete and upload |

> ⚠️ **Save the permissions before you generate the token.** A token keeps the permissions it had when it was created. If you change them, generate a new token.

> ⚠️ Do not tick any **team** permission. Only a team admin can then generate the token.

A generated token stops working after about 4 hours. Remove it before you export or share the workflow.

### Operations

| `operation` | What it does | Also needs |
|-------------|--------------|------------|
| `listFolder` (default) | Lists the content of a folder | `path` |
| `getNested` | Lists a folder and all its subfolders | `path` |
| `searchFolder` | Searches in a folder | `path`, `search` |
| `createFolder` | Creates a folder | `path` |
| `copyFolder`, `copyFile` | Makes a copy | `path`, `toPath` |
| `moveFolder`, `moveFile` | Moves or renames | `path`, `toPath` |
| `deleteFolder`, `deleteFile` | Deletes | `path` |
| `downloadFile` | Returns the content of a file | `path` |
| `uploadFile` | Sends a file from the server to Dropbox | `path`, `filePath`, `fileName` |
| `getProfile` | Gets the account details | — |

> ⚠️ `deleteFolder` also deletes everything inside the folder.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | ✅ Yes | — | Dropbox access token |
| `refreshToken` | `string` | ❌ No | — | Dropbox refresh token, to get a new access token when it expires |
| `operation` | `select` | ✅ Yes | `listFolder` | What to do. See the table above |
| `path` | `string` | See above | — | File or folder to work on. Starts with `/`. Use `/` alone for the main folder. For `uploadFile`, the folder to upload into |
| `toPath` | `string` | See above | — | Full new path, with the name, e.g. `/archive/report.txt` |
| `search` | `string` | See above | — | Text to look for |
| `filePath` | `string` | For `uploadFile` | — | Path of the file on the server that runs Fusion |
| `fileName` | `string` | For `uploadFile` | — | Name of the file in Dropbox |
| `localPath` | `string` | ❌ No | — | Path on the server that runs Fusion: the file to upload, or where to save a downloaded file |
| `uploadMode` | `select` | ❌ No | `add` | If the file already exists: `add` keeps both, `overwrite` replaces it |

> ⚠️ **On Fusion Cloud, leave `localPath` empty.** The server is read-only, so saving a file there fails. Without `localPath`, `downloadFile` returns the content in `contents`. `uploadFile` only accepts a file that is already on the server, so it is mainly useful when you host Fusion yourself.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result, **including when Dropbox refuses the request** |
| `error` | `Error` | The node itself could not run |

> ⚠️ **Always check the `success` field.** When an operation fails, the node still uses the `success` output, with `"success": false` and an `error` message. Add an **If-Else** after the node to stop the workflow in that case.

### Output Structure

| Operation | Main fields |
|-----------|-------------|
| `listFolder`, `getNested` | `entries`, `hasMore`, `cursor` |
| `searchFolder` | `matches`, `hasMore` |
| `createFolder` | `folder` |
| Copy, move and delete | `metadata` |
| `downloadFile` | `name`, `size`, `contents` (the file, encoded in Base64) |
| `getProfile` | `account` |
| Any failed operation | `success` (`false`), `error`, `operation` |

Each item of `entries` contains:

| Field | Description |
|-------|-------------|
| `.tag` | `file` or `folder` |
| `name` | Name |
| `path_display` | Full path, to use in `path` |
| `size` | Size in bytes (files only) |
| `server_modified` | Date of the last change in Dropbox (files only) |

> ⚠️ `getProfile` returns your name and email. Do not send this result to a public place.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List a Folder

```json
{
  "operation": "listFolder",
  "path": "/fusion-docs-test"
}
```

**Output** (some fields are left out):

```json
{
  "success": true,
  "entries": [
    {
      ".tag": "file",
      "name": "test.txt",
      "path_display": "/fusion-docs-test/test.txt",
      "server_modified": "2026-12-24T16:35:35Z",
      "is_downloadable": true,
      "size": 4
    }
  ],
  "hasMore": false
}
```

### Example: Read a File

```json
{
  "operation": "downloadFile",
  "path": "/fusion-docs-test/test.txt"
}
```

**Output** (some fields are left out):

```json
{
  "success": true,
  "name": "test.txt",
  "filePath": "/fusion-docs-test/test.txt",
  "size": 4,
  "contents": "dGVzdA==",
  "localPath": null
}
```

`contents` is encoded in Base64. Here, `dGVzdA==` means `test`.

### Example: Move a File

```json
{
  "operation": "moveFile",
  "path": "/fusion-docs-test/test-copy.txt",
  "toPath": "/fusion-docs-test/test-moved.txt"
}
```

**Output** (some fields are left out):

```json
{
  "success": true,
  "metadata": {
    ".tag": "file",
    "name": "test-moved.txt",
    "path_display": "/fusion-docs-test/test-moved.txt",
    "size": 4
  }
}
```

### Example: Folder Not Found

This result comes out of the `success` output:

```json
{
  "success": false,
  "error": "Response failed with a 409 code",
  "operation": "listFolder"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List a Dropbox folder
```

1. Add a file to the folder of your app, in **Apps** in your Dropbox.
2. Open the **Dropbox** node, paste your token into `accessToken`, and save.
3. Start the workflow and fire the **Manual Trigger**.
4. The **Log** shows your files in `entries`.

### Common Patterns

- **Handle each file of a folder:** Schedule Trigger → Dropbox (`listFolder`) → Split Out (`entries`) → your steps
- **Stop when Dropbox refuses:** Dropbox → If-Else (is `success` true?) → your steps

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Response failed with a 401 code`

**Cause:** The token has expired, or it does not have the right permissions. If `getProfile` works and `listFolder` does not, the permissions are missing.

**Solution:** Check the **Permissions** tab, save, then generate a new token.

#### `Response failed with a 409 code`

**Cause:** Dropbox cannot do the operation on this path. Most often, the file or folder does not exist.

**Solution:** Run `listFolder` on the parent folder and copy `path_display`.

#### `EROFS: read-only file system`

**Cause:** `localPath` is filled in, and the server does not accept new files.

**Solution:** Empty `localPath` and use `contents`.

#### `ENOENT: no such file or directory`

**Cause:** With `uploadFile`, `filePath` is not a file on the server that runs Fusion. A path on your own computer does not work.

**Solution:** Use a file that exists on the server.

#### A folder named `my-folder (1)` appears

**Cause:** `createFolder` was run on a folder that already exists. Dropbox creates a second one instead of failing.

**Solution:** Run `listFolder` first to see if the folder exists.

#### The search does not find a new item

**Cause:** Dropbox needs a moment before new items appear in the search.

**Solution:** Search again a little later, or use `listFolder`.

#### The **Generate access token** button is grey

**Cause:** The app has team permissions, so only a team admin can generate a token.

**Solution:** Create a new app with only the four permissions listed in [Get an Access Token](#get-an-access-token).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Schedule Trigger](/docs/schedule-trigger) - Check a folder at regular times
- [Split Out](/docs/split-out) - Handle the files one by one
- [If-Else](/docs/if-else) - Check that the operation worked

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
