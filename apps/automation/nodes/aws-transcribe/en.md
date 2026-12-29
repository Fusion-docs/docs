---
node_id: "aws-transcribe"
title: "AWS Transcribe"
description: "Start, look up, and list Amazon Transcribe jobs for speech-to-text workflows."
category: "generative-ai-llms"
subcategory: "multimodal-ai"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - aws
  - transcribe
  - speech-to-text
related_nodes:
  - log
  - once
---

<!-- SECTION: overview -->
# AWS Transcribe

> **Category:** Generative AI & LLMs | **Type:** Action Node

Start a batch transcription job for an audio or video file in Amazon S3, check the job by name, or list jobs in an AWS Region.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use AWS credentials with permission for the selected Transcribe operation. For a new job, provide an S3 object that Amazon Transcribe can read. If using an output bucket, authorize writing the transcript there. Bind keys with Fusion Secrets rather than entering them in a shared workflow.

| Field | Required | Description |
| --- | --- | --- |
| Access Key ID | Yes | AWS access key ID. |
| Secret Access Key | Yes | AWS secret access key. |
| Region | Yes | AWS Region for the Transcribe request. Default: `us-east-1`. |
| Operation | Yes | `startTranscription`, `getTranscription`, or `listTranscriptions` (default). |
| Job Name | For Start and Get | A unique name for a new job, or the exact name of an existing job. |
| Media URI | For Start | S3 URI of the input recording, such as `s3://example-input/sample.wav`. |
| Language Code | For Start | Language spoken in the recording, such as `en-US`. |
| Output Bucket Name | No | Optional S3 bucket for the transcript. |

| Operation | Result |
| --- | --- |
| Start Transcription | Submits the media and returns the new job. Starting a job does not wait for the transcript. |
| Get Transcription | Returns the named job and its status. A completed job includes the transcript location. |
| List Transcriptions | Returns transcription job summaries for the configured Region. |
<!-- /SECTION: configuration -->

<!-- SECTION: workflow-integration -->
## Workflow Integration

**Input:** Connect a trigger or an upstream action to **Input**. **Success** returns the operation response; **Error** receives rejected requests or connection failures.

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List transcription jobs in an AWS Region
```

1. Create an AWS test identity allowed to run `transcribe:ListTranscriptionJobs`.
2. Import the example, bind the access key and secret through Fusion Secrets, and select the Region to inspect.
3. Set **Operation** to **List Transcriptions**. **Once** starts the request and **Log** shows the job summaries. A Region with no jobs can return an empty list.
<!-- /SECTION: workflow-integration -->

<!-- SECTION: related -->
## Related

- [Once](/docs/once): Start a workflow once.
- [Log](/docs/log): Inspect the operation response.
<!-- /SECTION: related -->
