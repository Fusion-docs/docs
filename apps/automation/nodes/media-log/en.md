---
node_id: "media-log"
title: "Media Viewer"
description: "Display the data reaching it as rich media in the builder — image, video, audio, map, code, JSON, Markdown, 3D model or molecule."
category: "Data Transformation (ETL)"
subcategory: "EDI & Structured Messages"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - media-log
  - media-viewer
  - display
  - preview
  - image
  - video
  - 3d
  - molecule
  - debugging
related_nodes:
  - log
  - lorem-picsum
  - qr-server
  - function
---

<!-- SECTION: header -->
# Media Viewer

> **Category:** Data Transformation (ETL) | **Subcategory:** EDI & Structured Messages | **Type:** Display Node

Show the data that reaches this node as rich media on the canvas — a photo, a video, a map, a 3D model, a protein, a block of code and more — instead of raw JSON.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Media Viewer is a **display** node: it sits at the end of a branch and lets you *see* a result while you build and test a workflow. You choose a **Media Type**, and the builder renders the incoming data with the matching viewer inside the node. The node can be resized on the canvas.

The node does not change, store or forward the data:

- It has **no outputs**, so nothing can be connected after it.
- It calls no external service.
- On the runner it only writes short status lines to the console, such as `[MediaNode:photo] Received data`.

### Key Features

- **12 viewers** for images, video, audio, maps, code, JSON, Markdown, 3D and chemistry
- **Resizable** on the canvas
- **Safe to leave in place** — it doesn't affect the rest of the workflow

### Use Cases

- Preview a generated or downloaded image, video or audio clip
- Check a generated 3D model or a predicted protein structure
- Read Markdown or code produced by an LLM, rendered properly
- Inspect a large JSON response in a collapsible tree
- Plot coordinates or GeoJSON on a map

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `mediaType` | `enum` | ❌ No | `json_viewer` | Which viewer to use |
| `preserveLogs` | `boolean` | ❌ No | `false` | Reserved for future use |
| `dataPath` | `string` | ❌ No | `""` | Reserved for future use |
| `isBase64` | `boolean` | ❌ No | `false` | Reserved for future use |
| `mimeType` | `string` | ❌ No | `""` | Reserved for future use |

`mediaType` selects the viewer. The node displays the whole input it receives, so send it exactly what should be shown (see [Tips](#tips)).

### Media Types

| Value | Viewer | Typical data |
|-------|--------|--------------|
| `photo` | Image | Image URL or `data:image/...;base64,` URI |
| `video` | Video player | Video URL |
| `audio` | Audio player | Audio URL or `data:audio/...` URI |
| `map` | Map | Coordinates or GeoJSON |
| `code_viewer` | Code with syntax highlighting | Source code as text |
| `json_viewer` | Collapsible JSON tree (default) | Any object or array |
| `markdown` | Rendered Markdown | Markdown text |
| `3d_viewer` | 3D model | Model URL (e.g. GLB) |
| `protein_viewer` | Protein structure | PDB data or URL |
| `molecule_viewer` | Small molecule | Molecule data such as SMILES or MOL |
| `sdf_viewer` | SDF structure | SDF file content |
| `mmcif_viewer` | mmCIF structure | mmCIF file content |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` (Media Data) | `any` | The content to display |

### Outputs

None. The Media Viewer ends its branch. To keep processing the same data, connect the upstream node to both the Media Viewer and the next node.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Inspect JSON (default)

```json
{
  "mediaType": "json_viewer"
}
```

---

### Example: Preview an Image

```json
{
  "mediaType": "photo"
}
```

Feed it an image URL or data URI. If the upstream node returns an object (like Lorem Picsum's `{ "url": "..." }`), extract the URL first — see Tips.

---

### Example: Render an LLM Answer as Markdown

```json
{
  "mediaType": "markdown"
}
```

---

### Example: View a Protein Structure

```json
{
  "mediaType": "protein_viewer"
}
```

Connect it after a structure-prediction node that returns PDB data.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

The sample gets a random photo from **Lorem Picsum**, uses a **Function** node to pass on only its `url`, and shows the image with `mediaType` set to `photo`.

```fusion-workflow
src: example.workflow.json
title: Show a Lorem Picsum image in the Media Viewer
```

### Common Patterns

- **Image preview:** Lorem Picsum / QR Server → Media Viewer (`photo`)
- **Video check:** Video generation → HTTP Request (poll) → Media Viewer (`video`)
- **3D check:** Meshy → Media Viewer (`3d_viewer`)
- **Side by side:** Any node → Media Viewer **and** Log, to see both the rendering and the raw data

### Tips

- **Send only the content.** The viewer shows the whole input, so put a **Function** or **Map Keys** node in front to pass just the URL or text, e.g. `input.url` or `input.model_urls.glb`.
- **Branch, don't chain.** The node has no output, so give it its own branch.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Nothing is displayed, or the viewer shows an error

**Cause:** The data doesn't match the selected type — e.g. an object sent to `photo` instead of a URL.

**Solution:** Switch to `json_viewer` to see what actually arrives, then extract the right field upstream.

#### I can't connect anything after the Media Viewer

**Cause:** The node has no outputs by design.

**Solution:** Connect the next node to the Media Viewer's upstream node instead.

#### Changing Data Path, Mime Type or Is Base64 has no effect

**Cause:** Those parameters are reserved and not implemented yet.

**Solution:** Shape the data before it reaches the node.

#### A large file is slow to render

**Cause:** Big videos, models or base64 strings take time to load in the browser.

**Solution:** Prefer URLs over base64, and use smaller files while testing.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Log](/docs/log) - Show the raw data
- [Lorem Picsum](/docs/lorem-picsum) - Sample images to preview
- [QR Server](/docs/qr-server) - Generate QR codes to display
- [Function](/docs/function) - Extract the field to show

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
