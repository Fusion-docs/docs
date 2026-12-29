---
node_id: "ftp-sftp-write-file"
title: "FTP/SFTP Write File"
description: "Creates a file with specified content and filename in a folder on FTP/SFTP server"
category: "storage-files"
subcategory: "ftp-sftp"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["ftp-sftp-write-file"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# FTP/SFTP Write File

> **Category:** Storage & Files | **Type:** Action Node

Creates a file with specified content and filename in a folder on FTP/SFTP server.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a disposable SFTP server and a login allowed to write only in the test folder. Set Protocol, Host, Username and Folder Path, and bind the password with Fusion Secrets. In **Build sample file**, set the Function code to `return { filename: "sample.txt", content: "Sample text" };` so the Write File node receives both values.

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
| `filename` | text | Yes | — | Sets filename. |
| `content` | text | Yes | — | Sets content. |
| `timeout` | number | Yes | `10000` | Sets timeout. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Write one small text file to SFTP
```

Use a disposable SFTP server and a login allowed to write only in the test folder. Set Protocol, Host, Username and Folder Path, and bind the password with Fusion Secrets. In **Build sample file**, set the Function code to `return { filename: "sample.txt", content: "Sample text" };` so the Write File node receives both values.

Log shows the file path and size. A readback of the test file shows the same bytes.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
