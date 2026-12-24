---
node_id: "plant-net"
title: "Pl@ntNet ID"
description: "Identify a plant species from a photo with Pl@ntNet."
category: "Healthcare & Life Sciences"
subcategory: "Biodiversity"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - plants
  - identification
  - biodiversity
  - images
  - science
related_nodes:
  - gbif
  - gbif-occurrence
  - bio-api
---

<!-- SECTION: header -->
# Pl@ntNet ID

> **Category:** Healthcare & Life Sciences | **Subcategory:** Biodiversity | **Type:** Action Node

Identify a plant species from a photo with [Pl@ntNet](https://plantnet.org/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Pl@ntNet compares a photo against a collection built by botanists and by its own users, and returns the species it considers most likely, each with a score.

The node takes the **address of an image**, not the image itself, so the photo has to be online and reachable without a password. Telling it which part of the plant is in the photo makes the answer much better.

### Use Cases

- Identify a plant from a photo sent by a user
- Check the species on pictures collected in the field
- Add a species name to a photo library automatically

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | Pl@ntNet API key |
| `imageUrl` | `string` | Yes | — | Public URL of the photo |
| `organ` | `enum` | Yes | `auto` | Part of the plant in the photo: `leaf`, `flower`, `fruit`, `bark` or `auto` |
| `includeRelatedImages` | `boolean` | Yes | `true` | Also return reference photos of each match |

### API Key

Create a free account at [my.plantnet.org](https://my.plantnet.org). The free plan allows 500 identifications a day and asks for no payment card. The key is on your account page.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

`organ` is worth setting when you know it. A close-up of a flower identified as `auto` can be matched against leaves and give a weaker answer.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The species that match the photo |
| `error` | `Error` | The image could not be read, or the request was refused |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `bestMatch` | `object` | The most likely species: `scientificName`, `commonNames`, `score` |
| `fullResults` | `array` | All the matches, best first |

Each entry of `fullResults` carries a `score` between 0 and 1, a `species` object with the names of the species, the genus and the family, and the ids of the record in `gbif` and `powo`:

```json
{
  "bestMatch": {
    "scientificName": "Hibiscus rosa-sinensis",
    "commonNames": ["Hawaiian hibiscus", "Shoeblackplant", "Hibiscus"],
    "score": 0.44239
  },
  "fullResults": [
    {
      "score": 0.44239,
      "species": {
        "scientificNameWithoutAuthor": "Hibiscus rosa-sinensis",
        "scientificNameAuthorship": "L.",
        "genus": { "scientificName": "Hibiscus" },
        "family": { "scientificName": "Malvaceae" },
        "commonNames": ["Hawaiian hibiscus", "Shoeblackplant", "Hibiscus"],
        "scientificName": "Hibiscus rosa-sinensis L."
      },
      "gbif": { "id": "3152559" },
      "powo": { "id": "560756-1" }
    }
  ]
}
```

Read the name with `{{input.bestMatch.scientificName}}` and the confidence with `{{input.bestMatch.score}}`.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Identify a Flower

```json
{
  "imageUrl": "https://example.com/photos/flower.jpg",
  "organ": "flower",
  "includeRelatedImages": false
}
```

### Photo From the Previous Node

```json
{
  "imageUrl": "{{input.photoUrl}}",
  "organ": "auto"
}
```

### Keep Only the Name and the Score

Add a **Function** node after this one:

```javascript
const best = (input.results || [])[0];
if (!best) return "No match";
return { name: best.species?.scientificNameWithoutAuthor, score: best.score };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Identify a plant from a photo
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The image cannot be read

The URL must be public and point directly at the image file. A link to a page, or to a photo in a private drive, does not work.

#### `Failed to download image`

The node downloads the photo from the server, not from a browser, and some hosts refuse that. Wikimedia (`upload.wikimedia.org`) answers such a request with an error, so a Wikimedia link fails here even though it opens normally in a browser. Host the photo somewhere that allows direct access, or use the sample images of the Pl@ntNet documentation, for example `https://my.plantnet.org/images/image_1.jpeg`.

#### The species is wrong or the score is low

Use one clear subject per photo, and set `organ` instead of leaving it on `auto`. A photo with several plants in it rarely gives a good answer.

#### `401` or `403`

The key is missing or no longer valid. Check it on your account page at [my.plantnet.org](https://my.plantnet.org).

#### `429 Too Many Requests`

The free plan allows 500 identifications a day. Wait, or spread the requests out.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [GBIF](/docs/gbif) - Species records from the global biodiversity database
- [GBIF Occurrence](/docs/gbif-occurrence) - Where a species has been observed
- [Bio API](/docs/bio-api) - Other biological data sources

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
