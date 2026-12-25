---
node_id: "aws-rekognition"
title: "AWS Rekognition"
description: "Find the objects, the faces and the text of an image with AWS Rekognition."
category: "Generative AI & LLMs"
subcategory: "Multimodal AI"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - rekognition
  - image
  - face
  - ocr
related_nodes:
  - aws-iam
  - aws-textract
  - http-request
  - function
  - if-else
---

<!-- SECTION: header -->
# AWS Rekognition

> **Category:** Generative AI & LLMs | **Subcategory:** Multimodal AI | **Type:** Action Node

Read what an image contains with [AWS Rekognition](https://aws.amazon.com/rekognition/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node sends an image to AWS and returns what AWS found in it: objects, faces or text. It can also compare the faces of two images.

### Key Features

- **Objects:** List what is in the image, such as a car, a phone or a beach
- **Text:** Read the words written in the image
- **Faces:** Find the faces, compare two faces, or recognize celebrities

### Use Cases

- Add tags to the photos of a shop
- Read the text of a sign or a label
- Check that two photos show the same person

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS Rekognition** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS Rekognition** node. Type your access key, your region and the link of an image in **Image URL**. Keep the operation `detectLabels`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows what AWS found in the image.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `detectLabels` | List the objects, the places and the actions of the image | **Image URL** or **Image Base64** |
| `detectFaces` | Find up to 100 faces, with their position and their quality | **Image URL** or **Image Base64** |
| `detectText` | Read up to 100 words | **Image URL** or **Image Base64** |
| `compareFaces` | Search the face of the first image in the second image | **Image URL** or **Image Base64**, and **Target Image URL** |
| `recognizeCelebrities` | Give the names of the celebrities of the image | **Image URL** or **Image Base64** |

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

| Operation | Permission |
|-----------|------------|
| `detectLabels` | `rekognition:DetectLabels` |
| `detectFaces` | `rekognition:DetectFaces` |
| `detectText` | `rekognition:DetectText` |
| `compareFaces` | `rekognition:CompareFaces` |
| `recognizeCelebrities` | `rekognition:RecognizeCelebrities` |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Key ID | `accessKeyId` | `string` | ✅ Yes | — | The ID of your access key |
| Secret Access Key | `secretAccessKey` | `string` | ✅ Yes | — | The secret of the access key |
| Region | `region` | `string` | ❌ No | `us-east-1` | The AWS region to use: see below |
| Operation | `operation` | `string` | ✅ Yes | `detectLabels` | What to do: see the table above |
| Image URL | `imageUrl` | `string` | If **Image Base64** is empty | — | The public link of the image |
| Image Base64 | `imageBase64` | `string` | If **Image URL** is empty | — | The image itself, in base64. It is used first when both fields are filled in |
| Target Image URL | `targetImageUrl` | `string` | For `compareFaces` | — | The public link of the second image |

### Region

Rekognition does not exist in all the regions of AWS. In Europe, use one of these:

| Region | Place |
|--------|-------|
| `eu-west-1` | Ireland |
| `eu-west-2` | London |
| `eu-central-1` | Frankfurt |
| `eu-south-2` | Spain |

Paris (`eu-west-3`) does not have it.

### Image

| Rule | Value |
|------|-------|
| Format | JPEG or PNG |
| Size | 5 MB maximum |
| Dimensions | 80 × 80 pixels minimum |

The link must open the image directly, without a login.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of AWS |
| `error` | `Error` | The image could not be read, or AWS refused the request |

### Output Structure

**`detectLabels`:** `Confidence` goes from 0 to 100. AWS returns the labels from 55.

```json
{
  "Labels": [
    {
      "Name": "Mobile Phone",
      "Confidence": 99.94,
      "Instances": [
        {
          "BoundingBox": { "Width": 0.27, "Height": 0.86, "Left": 0.36, "Top": 0.09 },
          "Confidence": 99.94
        }
      ],
      "Parents": [{ "Name": "Phone" }],
      "Aliases": [{ "Name": "Cell Phone" }],
      "Categories": [{ "Name": "Technology and Computing" }]
    }
  ],
  "LabelModelVersion": "3.0"
}
```

`BoundingBox` is the position of the object, as a part of the image: `0.36` is 36% of the width or the height.

| Operation | Result |
|-----------|--------|
| `detectFaces` | `FaceDetails`: one item for each face, with `BoundingBox`, `Landmarks` (eyes, nose, mouth), `Pose` and `Quality` |
| `detectText` | `TextDetections`: each line (`Type` is `LINE`), then each word (`Type` is `WORD`), with the text in `DetectedText` |
| `compareFaces` | `FaceMatches`: the faces that look like the first one, with `Similarity` from 80 to 100. The other faces are in `UnmatchedFaces` |
| `recognizeCelebrities` | `CelebrityFaces`: the celebrities, with `Name`, `Urls` and `MatchConfidence`. The other faces are in `UnrecognizedFaces` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Keep Only the Names

Add a **Function** node after **AWS Rekognition**, with the operation `detectLabels`:

```javascript
const names = input.Labels.filter((label) => label.Confidence >= 80).map((label) => label.Name);
return { names, hasPhone: names.includes("Mobile Phone") };
```

Result:

```json
{ "names": ["Mobile Phone"], "hasPhone": true }
```

---

### Example: Read the Text of an Image

Choose the operation `detectText`, then add a **Function** node:

```javascript
const lines = input.TextDetections.filter((item) => item.Type === "LINE").map((item) => item.DetectedText);
return { text: lines.join("\n") };
```

Result:

```json
{ "text": "SALE 50%" }
```

---

### Example: Check That Two Photos Show the Same Person

1. Choose the operation `compareFaces`.
2. Type the link of the first photo in **Image URL**, and the link of the second photo in **Target Image URL**.
3. Add a **Function** node:

```javascript
const best = input.FaceMatches[0];
return { samePerson: Boolean(best), similarity: best ? best.Similarity : 0 };
```

Result:

```json
{ "samePerson": true, "similarity": 99.8 }
```

When the first photo has several faces, AWS uses the largest one. Ask a person to check the result before an important decision.

---

### Example: Use a Private Image

1. Add an **HTTP Request** node before **AWS Rekognition**. Type the link and the login of the image, and choose `binary` in **Response Format**.
2. In **AWS Rekognition**, leave **Image URL** empty.
3. Click **Expression** next to **Image Base64**, open **HTTP Request**, then `success`, and choose `body`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List what an image contains
```

Start the workflow, then click the **Manual Trigger**. The names of the objects appear in the **Log** node. Type your own access key and region first.

### Common Patterns

- **Tags for new photos:** Webhook Trigger → AWS Rekognition → Function → a database node
- **Refuse a photo without a face:** AWS Rekognition (`detectFaces`) → If-Else → an email node

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `FaceMatches` is empty

**Cause:** No face of the second image looks like the first one at 80% or more.

**Solution:** Use two clear photos, taken from the front. The faces found in the second image are in `UnmatchedFaces`.

#### A face is not found

**Cause:** The face is too small, turned or hidden.

**Solution:** Use a larger photo. In an image of 1920 × 1080 pixels, a face needs at least 40 × 40 pixels.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Image URL or Image Base64 is required` | The two fields are empty | Fill in one of them |
| `Target Image URL is required for compareFaces` | The second image is missing | Type its link in **Target Image URL** |
| `Could not download the image (HTTP 404)` | The link is wrong. With `401` or `403`, the image is private | Open the link in a private browser window to check it |
| `fetch failed` | The region does not have Rekognition, or the site of the image does not answer | Check **Region**, then the link |
| `AWS Rekognition error: … InvalidImageFormatException …` | The file is not a JPEG or PNG image, or the link opens a web page | Use the direct link of a JPEG or PNG image |
| `AWS Rekognition error: … ImageTooLargeException …` | The image is larger than 5 MB | Use a smaller image |
| `AWS Rekognition error: … InvalidParameterException …` | For `compareFaces`, an image has no face | Use photos with a visible face |
| `AWS Rekognition error: … UnrecognizedClientException …` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `AWS Rekognition error: … InvalidSignatureException …` | **Secret Access Key** is wrong | Copy the secret again, without spaces |
| `AWS Rekognition error: … AccessDeniedException …` | Your user does not have this permission | Add the permission of the operation |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS Textract](/docs/aws-textract) - Read the text of a document
- [AWS IAM](/docs/aws-iam) - Manage the access to your account
- [HTTP Request](/docs/http-request) - Download a private image
- [Function](/docs/function) - Keep only the values you need
- [If-Else](/docs/if-else) - Continue only when a condition is true

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
