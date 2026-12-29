---
node_id: "ftp-sftp-watch-folder"
title: "FTP/SFTP Watch Folder"
description: "Watches a folder on FTP/SFTP server for new files and returns file path and content when detected"
category: "triggers-ingress"
subcategory: "file-storage-watchers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["ftp-sftp-watch-folder"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# FTP/SFTP Watch Folder

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Watches a folder on FTP/SFTP server for new files and returns file path and content when detected.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a temporary SFTP server and a scoped test login. Set Protocol to SFTP, bind the password with Fusion Secrets, and choose the folder. Start the workflow, then upload one small text file to that folder.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `protocol` | choice | Yes | `"ftp"` | Choices: `ftp`, `sftp`. |
| `host` | text | Yes | — | Address of the service to connect to. |
| `port` | number | No | — | Sets port. |
| `username` | text | Yes | — | Sets username. |
| `password` | text | No | — | Connection credential. Bind securely through Fusion Secrets. |
| `privateKey` | text | No | — | Sets privateKey. |
| `passphrase` | text | No | — | Sets passphrase. |
| `folderPath` | text | Yes | — | Sets folderPath. |
| `pollInterval` | number | Yes | `5000` | Sets pollInterval. |
| `timeout` | number | Yes | `10000` | Sets timeout. |
| `fileExtensions` | list | No | — | Sets fileExtensions. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Watch an SFTP folder for a new file
```

Use a temporary SFTP server and a scoped test login. Set Protocol to SFTP, bind the password with Fusion Secrets, and choose the folder. Start the workflow, then upload one small text file to that folder.

Log shows the file path, name and contents.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
